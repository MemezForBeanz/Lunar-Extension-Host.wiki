# core.lib.SplitMotion

Smooth dragging for `iup.split` dividers.

Apply this to every split in the application. It is a small module with one
job: keep IUP's live-layout drag behaviour, minus the one call in it that
causes the tearing.

### What IUP does by default, and why it tears

`IupSplit` defaults to `LAYOUTDRAG=YES`. Its motion callback
(`iup_split.c`, `iSplitMotion_CB`) then runs, **on every mouse-move sample**:

    if (ih->data->layoutdrag) { IupRefreshChildren(ih); IupFlush(); }

`IupRefreshChildren` is not the problem. All it does is reposition the panes'
children with one `SetWindowPos` each (`iupLayoutUpdate` ->
`iupdrvBaseLayoutUpdateMethod`); none of those paint anything. They post
`WM_PAINT`, and Windows coalesces those into a single repaint once the message
loop next runs.

`IupFlush` is the problem. It drains the entire message queue synchronously,
from inside a mouse handler, dozens of times a second -- so those `WM_PAINT`s
are dispatched *while the relayout is still in progress*, and each child is
painted at its new position one at a time. That sequential repaint is the
tearing. It also starves everything else on the thread, including the
animation driver's frames, which arrive on the low-priority `WM_TIMER`.

### What this does instead

`LAYOUTDRAG=NO` stops IUP relaying out and flushing; it then tracks the drag by
moving only the divider bar (`iSplitSetBarPosition`). We relayout the panes
ourselves from `VALUECHANGED_CB` -- on **every** sample, exactly as IUP did --
and never flush. Each relayout is wrapped in `core.lib.winbatch`, which paints
what the pass left dirty in one synchronous step, so the panes reach the screen
as a single visual state instead of child by child, and a pane the sash did not
touch is not repainted at all.

### Why the panes are not relaid out at a reduced rate

They were, briefly, at ~30 fps, on the theory that the divider bar tracks the
mouse at full rate anyway so the panes could lag behind it unnoticed. That was
wrong, and is worth recording: rationing the relayout does not read as a lower
frame rate, it reads as the panes JUMPING to catch up with a divider that is
already somewhere else. The content and the bar visibly disagree about where
the split is, which is a worse artefact than the tearing it was meant to fix.

Responsiveness and tearing are independent problems here, and each has its own
fix: relayout every sample for the first, batch the repaint for the second.
Trading one against the other -- which the throttle did -- solves neither.

### Degradation

`LAYOUTDRAG=NO` is a plain attribute write; the callback falls back to
`iup.Refresh` on a binding without `iup.RefreshChildren`; and `winbatch`
passes the work straight through when FFI is unavailable. The drag always
works, with or without the smoothing.

### `snap(value)`

Pull a split position onto a snap point when it is close to one.

**Parameters**

- `value` `number`: 0 to 1000

**Returns**

- `number`

### `attach(iup, split[, opts])`

Attach smooth drag behaviour to a split.

`opts` fields:

  * `on_change` -- optional `fn(split)` called after each relayout, for
    callers that need to react to the new geometry

**Parameters**

- `iup` `userdata`: the IUP binding
- `split` `ihandle`: the `iup.split` to attach to
- `opts` `table`: see above

**Returns**

- `ihandle`: `split`, for chaining


[← API Reference](API-Reference)
