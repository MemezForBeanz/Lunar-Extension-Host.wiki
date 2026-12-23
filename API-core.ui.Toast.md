# core.ui.Toast

Carbon toast notification: the one animated surface the host was missing.

IBM Carbon names "system alerts and the appearance of notification boxes" as
great cases for expressive motion. A toast is deliberately visible — it slides
into the top-right corner over the live page and later dismisses itself. That
arc (enter → hold → exit) is what the `toast_enter` and `toast_exit` roles in
`core.lib.MotionTokens` encode.

### The two-layer design

The pure arithmetic lives in `Toast.layout` — a set of stateless functions over
plain tables. They compute where toast N sits and where survivors slide to after
a dismissal. No IUP, no director, no global state: the spec covers them directly.

The GUI layer (`Toast.show`) owns the window, the animations and the lifetime.
It is not testable under busted because it needs a live IUP dialog, but it is
thin: every interesting decision is delegated down to `layout`.

### Stacking and reflow

Toasts accumulate in a vertical column just inside the top-right corner of the
main dialog. When one dismisses, the survivors above it reflow downward. Carbon
says elements never travel diagonally, so every reflow leg is split with
`MotionTokens.cornerPath` even when the horizontal offset is zero (it still
keeps the API contract and makes the reflow composable if a future theme adds
horizontal shift).

### Failing closed

Window creation may fail in locked-down environments. `Toast.show` wraps every
IUP call in `pcall` and latches `_failed` on the host instance rather than
raising into the caller, mirroring `core.lib.Compositor`.

### Focus and taskbar

IUP `TOOLBOX="YES"` removes the toast from the taskbar and alt-tab. It is
enough on its own: we do not need the WS_EX_NOACTIVATE FFI dance that
the compositor uses for its click-through overlay, because a toast accepts
exactly one kind of interaction (the close button) and TOOLBOX already prevents
it from stealing keyboard focus on show.

### `layout.toastY(index, height)`

Y coordinate (from the top of the dialog) of the Nth toast in the stack.

Toasts accumulate top-to-bottom. Toast 1 is closest to the top edge; its
successor sits one `height + GAP` further down.

This form assumes a uniform height for every toast. Use `layout.stackY` when
toasts in the stack have different heights.

**Parameters**

- `index` `number`: 1-based position in the live stack.
- `height` `number`: Height of each toast in pixels.

**Returns**

- `number`: Y in pixels from the dialog's top edge.

### `layout.stackY(index, heights, fallback)`

Y coordinate of slot `index` in a mixed-height stack.

`heights` is a sparse array keyed by slot number; missing slots fall back to
the Carbon default (48 px, the no-body height). When all heights are the same
this produces the same result as `toastY`, so it is the general form the GUI
layer uses instead of `toastY`.

**Parameters**

- `index` `number`: 1-based slot number.
- `heights` `table`: Sparse per-slot heights, e.g. `{ [1]=64, [3]=48 }`.
- `fallback` `number`: Height for any slot missing from `heights`.

**Returns**

- `number`: Y in pixels from the dialog's top edge.

### `layout.toastX(dialog_w)`

X coordinate (from the left of the dialog) for a toast, given dialog width.

Toasts are right-aligned with a Carbon margin. The X is dialog-relative —
callers must add the main dialog's screen origin before handing this to
`ShowXY` or `SCREENPOSITION`.

**Parameters**

- `dialog_w` `number`: Width of the main dialog in pixels.

**Returns**

- `number`: X in pixels from the dialog's left edge.

### `layout.reflowTargets(survivors, removed_index, dialog_w, height)`

Where each surviving toast should move after one toast is removed.

When the toast at `removed_index` dismisses, every toast below it moves up.
The gap closed is exactly `removed_h + GAP` where `removed_h` is the dismissed
toast's height — independent of the survivor's own height or position.

Survivor descriptors: `{ index = N [, height = H [, removed_h = R]] }`.

  * `index`     Original 1-based slot (before removal).
  * `height`    This toast's own height in px; falls back to `height` arg.
  * `removed_h` Height of the dismissed toast in px; falls back to `height` arg.

The fall-back to the scalar `height` argument keeps every existing uniform-
height call site and test working without change.

The return value is an array parallel to `survivors`, each entry either
`nil` (toast does not move) or `{x, y, dx, dy}` where dx and dy are the
signed deltas — what `cornerPath` expects.

**Parameters**

- `survivors` `table`: Array of `{ index = N [, height = H, removed_h = R] }`.
- `removed_index` `number`: Original 1-based slot of the dismissed toast.
- `dialog_w` `number`: Width of the main dialog in pixels.
- `height` `number`: Fallback uniform height in pixels.

**Returns**

- `table`: Array of `{x, y, dx, dy}|nil`, parallel to `survivors`.

### `ToastHost.new(opts)`

Create a ToastHost.

`opts` fields:

  * `iup`      — the IUP binding (required for real windows)
  * `director` — the `core.classes.MotionDirector` (optional; nil = instant)
  * `dialog`   — the main application dialog (for PARENTDIALOG and sizing)
  * `notify_tree_change` — `fn(widget)` so ThemeManager colours new windows

**Parameters**

- `opts` `table`

**Returns**

- `ToastHost`

### `ToastHost:setDirector(director)`

Update the director reference (called by HostAPI:setMotionDirector when the
director is set after the host is constructed).

**Parameters**

- `director` `MotionDirector|nil`

### `ToastHost:_dialogW()`

Current dialog width, or a safe fallback.

### `ToastHost:_dialogOrigin()`

Screen-coordinate origin of the main dialog, or (0, 0) when unavailable.

`layout.toastX/Y` return dialog-relative offsets. `ShowXY` and
`SCREENPOSITION` are screen coordinates. Adding the dialog's origin converts
between the two. Reading it here rather than inside the pure layout functions
keeps the arithmetic testable without IUP.

**Returns**

- `number`: sx, sy — screen X and Y of the dialog's top-left corner.

### `ToastHost:_toastH(has_body)`

Height of a toast given whether it has a body line.

**Parameters**

- `has_body` `heading row + optional body + vertical padding. Carbon notification spec`: 64 px with one line of body, 48 px without.

### `ToastHost:show(spec)`

Post a toast notification.

`spec` fields:

  * `title`   — required; heading-compact-01 text
  * `body`    — optional; body-compact-01 text
  * `kind`    — `"error"` | `"success"` | `"warning"` | `"info"` (default `"info"`)
  * `timeout` — ms before auto-dismiss; overrides the role's `hold` extra
  * `owner`   — owning extension (for `removeOwned` cleanup)

Silent no-op on any construction failure.

**Parameters**

- `spec` `table`: notification specification

### `ToastHost:_exitToast(rec)`

Run the exit animation for `rec` then destroy it and reflow survivors.

**Parameters**

- `rec` `table`: the toast record

### `ToastHost:dismissOwned(owner)`

Dismiss and destroy all toasts owned by `owner`.

Called by `HostAPI:removeOwned` on extension unload, matching how animations
are cancelled. Toasts without an owner (`owner == nil`) are never removed here.

**Parameters**

- `owner` `table`: extension owner

### `ToastHost:count()`

Number of live toasts in the stack.

Mainly for tests and diagnostics.

**Returns**

- `number`


[← API Reference](API-Reference)
