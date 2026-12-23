# core.lib.winbatch

Paint a burst of window moves at once.

### The problem

A layout pass moves many child windows, and the `WM_PAINT`s that follow are
dispatched **individually** by the message loop. Each child therefore appears at
its new position at a slightly different moment, and on a split drag -- where this
happens continuously -- the panes visibly tear.

`WS_CLIPCHILDREN` (which IUP always sets on native parents) does not help: it stops
the parent painting over its children, and says nothing about children painting at
different times from each other.

### The fix

The moves themselves are already atomic. IUP's layout pass commits them together
with the top-level window's redraw off, and invalidates exactly the windows that
moved (fork patch 0008, `winLayoutCommit` in `iupwin_common.c`). That leaves the
paints, so this runs the layout and then paints what it left dirty, synchronously:

    move children  ->  RedrawWindow(RDW_UPDATENOW | RDW_ALLCHILDREN)

`RDW_UPDATENOW` is the load-bearing flag: without it the paints are delivered one
per child by the message loop -- precisely the behaviour being removed. With it,
every dirty window is painted before `RedrawWindow` returns, so the subtree reaches
the screen as a single visual state.

There is deliberately no `RDW_INVALIDATE` here. This module used to suppress
painting itself and then invalidate the nearest native ancestor's whole subtree,
which for a pane split is the dialog: every control in every pane repainted on every
mouse sample, whichever panes the sash had actually moved, and that is what made a
drag stutter once two tabs were open.

### Why not the alternatives

  * `LockWindowUpdate` -- what `winredraw` uses -- is **process-global**, holds one
    window system-wide, and is documented for drag-feedback rendering only. Right
    for `ThemeManager`'s one-shot whole-dialog walk; wrong at drag rate.
  * `WS_EX_COMPOSITED` (IUP's `COMPOSITED=YES`) double-buffers all children, which
    would also solve this, but it is incompatible with `CS_OWNDC` windows and
    IupCanvas uses `CS_OWNDC` -- every flat control in this application is
    canvas-backed. `core.main` sets `COMPOSITED=NO` deliberately, having already
    found it made tearing worse here.

### The target is an ANCESTOR, not the widget itself

Most IUP containers own no window (`ic->nativetype = IUP_TYPEVOID`), and `IupSplit`
-- the caller this exists for -- is one of them. The target is resolved by walking up
to the nearest ancestor that does have an `HWND`, which is the window whose children
are actually moving.

### Degradation

Without LuaJIT FFI, `iupraw`, or any native ancestor, `batch` still runs its
function, just unbatched. Callers never need to check `available`.

Not covered by the busted suite: `iupraw` and a real HWND exist only inside the
host executable, so `available` is always false under the test runner.

### `batchable(iup, widget)`

Does `widget` (or an ancestor) own a native window this module can batch?

**Parameters**

- `iup` `userdata`: the IUP binding, for the ancestor walk
- `widget` `ihandle`

**Returns**

- `boolean`

### `batch(iup, widget, fn)`

Run `fn`, then paint what it left dirty under `widget`'s nearest native ancestor.

Re-entrant; nested calls join the outer batch rather than repainting early. An error
from `fn` still paints, then is re-raised.

**Parameters**

- `iup` `userdata`: the IUP binding
- `widget` `ihandle`: the widget whose layout is changing
- `fn` `function`: the layout work to perform

**Returns**

- whatever `fn` returned


[← API Reference](API-Reference)
