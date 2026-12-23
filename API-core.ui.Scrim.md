# core.ui.Scrim

Background dimming: the page receding behind a modal surface.

Carbon's rule for layered content is unambiguous: *"always dim the content below
when a new layer is introduced above."* Dimming is what tells the user that the
thing which just appeared is on a **higher layer** rather than beside them in the
same one -- without it a modal reads as a widget that happened to land on top,
and the page behind it still looks live and clickable when it is neither.

### Why this is the slowest thing in the app

`slow_02` (700 ms) exists in Carbon's duration scale for exactly one stated
purpose -- background dimming -- and this module is its only consumer. That is
deliberate and it is not an oversight that it is four times longer than anything
else here.

A scrim is *context*, not content. It carries no information the user is waiting
for, so it is free to take its time, and taking its time is what makes it read as
the page receding rather than as a light being switched off. A scrim that snaps
to 50% grey is perceived as a flash -- the eye registers the discontinuity, not
the depth -- which is the precise opposite of what the dim is for.

Lifting it uses `scrim_out` instead, at `moderate_02`, and the asymmetry is the
point. Raising the dim is scene-setting and can be luxurious; lowering it is the
user getting control back, and holding a page dim for 700 ms after they have
dismissed something reads as the application being slow to respond. Nothing else
in the UI is allowed to be the reason a dismissal feels sluggish.

### Depth counting

`raise`/`lower` are counted, not boolean. A modal that opens another modal is not
hypothetical here -- `core.ui.FolderDialog` pops a name prompt while it is itself
up -- and with a plain flag the inner dialog closing would lift the dim while the
outer one was still on screen, leaving a modal floating over an undimmed page.

The dim is also **not** re-animated for a nested raise. It is already at rest at
the right opacity, and re-running the entrance would pulse the whole page darker
and back for no reason the user could name.

### How it draws

The dim is one `fill` sprite in the dialog's compositor (`core.lib.Compositor`,
band `Z_SCRIM`) over the cover widget's rectangle, with **passive** input: the
`iup.Popup` behind it already makes the page modal, so the scrim never takes a
click. The fade animates the group's opacity, which the compositor turns into a
constant-alpha layer fade -- no pixel is re-rendered per frame, so a 700 ms
full-window dim costs the same at 4K as at 720p.

### Failing closed

Everything here is decoration layered on top of a modal that works without it.
Where there is no compositor (no native backend on this platform yet, or the
overlay window couldn't be made) this module simply reports false and does
nothing. The modal still opens; it opens over an undimmed page.

### `core.ui.scrim:initialize(opts)`

Create a scrim bound to a host dialog.

`opts` fields:

  * `iup` -- the IUP binding (required)
  * `dialog` -- the main application dialog, whose compositor draws the dim
  * `cover` -- the widget whose area is dimmed. Defaults to `dialog`, but a
    caller that wants the title bar left alone should pass the content
    container instead -- Carbon dims the page, and the window chrome is not
    part of the page.
  * `director` -- `core.classes.MotionDirector`
  * `compositor` -- optional `fn() -> manager|nil, why`; defaults to
    `Compositor.forDialog(iup, dialog)` (tests pass a fake)
  * `log` -- optional `fn(msg)` for diagnostics

Construction is cheap and creates no window; see `prepare`.

**Parameters**

- `opts` `table`: construction options (see above)

### `core.ui.scrim:setCover(widget)`

Point the scrim at a different widget to cover.

**Parameters**

- `widget` `ihandle`: the widget whose area should be dimmed

### `core.ui.scrim:setDirector(director)`

Attach the motion director.

Separate from construction because the director and the scrim are built at
different points in the host's startup, and neither is useful without a dialog.

**Parameters**

- `director` `table`: `core.classes.MotionDirector`

### `core.ui.scrim:director()`

The attached motion director, if any.

**Returns**

- `table|nil`: `core.classes.MotionDirector`

### `core.ui.scrim:prepare()`

Create the compositor's window now, ahead of any modal.

Creating a native window from inside an event callback is a genuine
re-entrancy hazard, and the first modal of a session would otherwise do exactly
that from a menu or button handler.

**Returns**

- `boolean`: true when the compositor is ready

### `core.ui.scrim:visible()`

Is the scrim currently dimming anything?

**Returns**

- `boolean`

### `core.ui.scrim:depth()`

How many surfaces are currently holding the scrim up.

Mainly for diagnostics.

**Returns**

- `number`

### `core.ui.scrim:raise()`

Dim the page.

Counted: the first call animates the dim in, later calls only note that another
surface now depends on it. Safe to call when the overlay is unavailable, in
which case it reports false and the caller carries on undimmed.

**Returns**

- `boolean`: true when the scrim is up (or already was)

### `core.ui.scrim:lower([role="scrim_out"])`

Undim the page.

The counterpart to `raise`, and likewise counted: the dim only lifts once the
last surface holding it has gone. Extra calls are harmless.

`role` lets the caller time the lift from a role other than `scrim_out`. That is
how `core.ui.ModalMotion` carries Carbon's affirm/cancel distinction: the page
coming back is the last thing the user sees of a modal, so timing it from
`modal_exit` or `modal_cancel` is what makes confirming and cancelling feel
different without either of them animating the dialog itself.

**Parameters**

- `role` `string`: motion role to time the fade from

### `core.ui.scrim:reset()`

Drop the dim immediately, whatever the depth.

For teardown and for error paths that have lost track of how many surfaces were
holding it. Not for ordinary dismissal -- that is `lower`.

### `core.ui.scrim:destroy()`

Drop the dim and let go of the compositor (it belongs to the dialog and
closes with it).


[← API Reference](API-Reference)
