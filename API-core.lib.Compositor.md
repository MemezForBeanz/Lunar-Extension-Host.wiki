# core.lib.Compositor

Per-dialog retained scene manager over a platform backend.

Backend methods: `geometry()` returns `{w,h,scale}` in device pixels;
`present(scene, regions, opacity)` displays a frame (`opacity` 0..1 is the
whole layer's alpha; the frame number is `scene.generation`); `hide()` hides
it; `events()` may return queued resize, dpi, and action events. A backend may
instead supply `on(event, callback)` and push those events directly.

Optional: `fade(opacity)` re-shows the last frame at a new layer alpha without
rendering it again. When one group is on screen alone and only its opacity
changed, `commit` uses it, which is what makes a full-window scrim fade cost
nothing per frame even at 4K. Otherwise a group's opacity is multiplied into
its sprites' alpha. `rect(widget)` maps a widget to overlay pixels and
`snapshot([widget])` captures the dialog (or a widget) without the overlay.

`forDialog` builds a manager over the native module (`require("compositor")`)
for one IUP dialog.

### `Z_LIST_ENTRANCE()`

Fixed group z bands.

### `new(backend)`

Construct a manager for one dialog backend.

**Parameters**

- `backend` `table`: Backend implementing geometry, present, and hide.

**Returns**

- `table`: Manager.

### `set(group_id, group)`

Set or replace only the named group's retained content.

**Parameters**

- `group_id` `string|number`: Stable owner identifier.
- `group` `table`: `{z, sprites, regions}`.

### `setOpacity(group_id, opacity)`

Change one group's opacity (0..1) without touching its content.

**Parameters**

- `group_id` `string|number`: Owner identifier.
- `opacity` `number`: New opacity; ignored for a group that isn't set.

### `remove(group_id)`

Remove one owner's group.

**Parameters**

- `group_id` `string|number`: Owner identifier.

### `rect(widget)`

A widget's rectangle in overlay pixels, when the backend can map it.

**Parameters**

- `widget`: IUP handle

**Returns**

- `table|nil`: `{x, y, w, h}`

### `snapshot([widget])`

A snapshot of the dialog (or one widget's part of it), without the overlay.

Best effort: nil and a reason where the backend can't capture. The caller owns
the snapshot and must `release()` it; it works as an `image` sprite's `snap`.

**Parameters**

- `widget`: IUP handle

**Returns**

- `table|nil`: snapshot with `w`, `h` and `release()`
- `string|nil`: why not

### `geometry()`

Return current device geometry and scale.

**Returns**

- `table`: `{w,h,scale}` from the backend.

### `on(event, fn)`

Subscribe to resize, dpi, or action events.

**Parameters**

- `event` `string`: Event name.
- `fn` `function`: Called with the event payload.

### `poll()`

Deliver queued backend events, if the backend exposes `events()`.

### `schedule([director])`

Commit at the end of the director's current frame (once, however many effects
ask), or now when no frame is running.

Effects animating on the same dialog
call this from `on_frame` so the dialog presents one frame per tick.

**Parameters**

- `director` `table`: `core.classes.MotionDirector`; without one, commits now

### `commit()`

Present a coalesced scene, or hide an empty one.

Calling commit again without changes has no backend effect. The generation
advances once for each changed frame, including a hide; an opacity-only
`fade` of the frame already on screen keeps it (the regions are unchanged).

**Returns**

- `boolean`: True if a changed frame was submitted.

### `close()`

Stop the pump and drop retained content (the dialog is going away).

### `forDialog(iup, dialog[, native])`

The compositor for an IUP dialog, created on first use.

The dialog must be shown (the backend needs its native window). Returns nil
and a reason where the platform has no compositor backend yet (Linux until
the GTK backend lands) or the overlay can't be created.

**Parameters**

- `iup` `table`: the IUP binding (for the resize pump)
- `dialog`: IUP dialog handle
- `native` `table`: the native module (default `require("compositor")`)

**Returns**

- `table|nil`: manager
- `string|nil`: why not


[← API Reference](API-Reference)
