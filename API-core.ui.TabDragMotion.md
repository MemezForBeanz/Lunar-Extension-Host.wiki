# core.ui.TabDragMotion

Drag feedback and folder-creation motion for the tab strips.

`core.classes.TabOrder` already decides what a drag *means* -- reorder, combine
into a new group, or move into an existing one. It just never showed the user
which of the three was about to happen: the only feedback was a cursor shape,
and the outcomes look identical until the mouse is released. Dropping a tab a few
pixels off silently created a group instead of reordering.

This module renders that decision. It owns no drop logic and changes none; it
reads what `TabOrder` resolved and draws it.

### Two outcomes, two deliberately different visuals

Carbon calls this *intentional inconsistency*: when one gesture can produce
meaningfully different results, the motion should not be uniform. So the two
outcomes are drawn as differently as possible.

  * **Reorder** -- a thin vertical caret between two tabs, which *slides* from one
    gap to the next (standard/productive). It reads as "the tab lands here".
  * **Combine** -- a filled highlight that *scales up* over the target tab
    (entrance/expressive). It reads as "these two become one thing".

Nobody has to learn this. A line between things means insertion and a box around
a thing means containment, and the difference is legible before the mouse button
comes up -- which is the entire point.

### Spring-open gets a countdown

Hovering a group tab opens it after 500 ms so a tab can be dropped at a chosen
position inside. Unannounced, that delay reads as the app being stuck. A progress
bar drawn under the hovered group tab turns an unexplained wait into a visible
one, and shows that releasing early is an option.

### Folder creation is the one expressive moment

Combining two tabs into a group is a structural change to the user's workspace,
and it is the moment users most often report as surprising. It gets Carbon's
expressive treatment (400 ms, `slow_01`): the new group tab's highlight expands
from the width of the two source tabs down to its own. That is the "these two are
now one" story told in one gesture, and it is rare enough not to wear out.

Everything else in the app is productive motion; this is deliberately the
exception.

### `core.ui.tabdragmotion:initialize(opts)`

Create the drag-motion renderer.

`opts` fields:

  * `iup` -- the IUP binding
  * `director` -- `core.classes.MotionDirector`
  * `dialog` -- the dialog whose compositor draws the feedback
  * `compositor` -- optional `fn() -> manager|nil, why`; defaults to
    `Compositor.forDialog(iup, dialog)` (tests pass a fake)
  * `spring_ms` -- spring-open delay to visualise, in milliseconds
  * `log` -- optional `fn(msg)` for diagnostics

Without a compositor every feedback call does nothing: the drag still works, the
user just gets the cursor shape and no caret.

**Parameters**

- `opts` `table`: construction options (see above)

### `core.ui.tabdragmotion:setVertical(vertical)`

Say which way the strip under the pointer runs.

**Parameters**

- `vertical` `boolean`: its tabs are down its side

### `core.ui.tabdragmotion:showCaret(strip, x, band)`

Show the insertion caret at `x` within `strip`'s tab band.

Repeated calls slide the existing caret to the new position rather than jumping
it, which is what makes scrubbing along a strip feel continuous instead of
flickering between discrete states.

**Parameters**

- `strip` `ihandle`: the tab strip being dragged over
- `x` `number`: caret X in strip-local coordinates
- `band` `number`: height of the tab band in pixels

### `core.ui.tabdragmotion:showCombine(strip, x, w, band)`

Show the combine highlight over a target tab.

Scales up with entrance/expressive easing, so it announces itself as a different
kind of outcome than the reorder caret.

**Parameters**

- `strip` `ihandle`: the tab strip being dragged over
- `x` `number`: target tab left edge, strip-local
- `w` `number`: target tab width
- `band` `number`: height of the tab band in pixels

### `core.ui.tabdragmotion:showSpring(strip, x, w, band)`

Show the spring-open countdown under a hovered group tab.

Runs for the same duration as the spring timer it visualises, so the bar fills
exactly as the group opens.

**Parameters**

- `strip` `ihandle`: the tab strip being dragged over
- `x` `number`: group tab left edge, strip-local
- `w` `number`: group tab width
- `band` `number`: height of the tab band in pixels

### `core.ui.tabdragmotion:clearSpring()`

Clear the spring-open countdown without disturbing the rest of the feedback.

### `core.ui.tabdragmotion:playMerge(strip, from, to, band, done)`

Play the folder-creation flourish, then invoke `done`.

The highlight contracts from the combined span of both source tabs to the bounds
the new group tab will occupy, which is the "two things became one" story told as
a single movement. This is the app's one expressive moment, per Carbon's guidance
to reserve expressive motion for significant, occasional events.

`done` is always called exactly once, even when motion is disabled or the
compositor is unavailable, so callers can rely on it to carry out the real work.

**Parameters**

- `strip` `ihandle`: the strip the group is being created in
- `from` `table`: `{ x, w }` combined span of the two source tabs
- `to` `table`: `{ x, w }` bounds the new group tab will occupy
- `band` `number`: height of the tab band in pixels
- `done` `function`: called once when the flourish completes

### `core.ui.tabdragmotion:clear()`

Remove all drag feedback.

Called when a drag ends, is cancelled, or leaves every valid target. Cancels the
module's animations rather than finishing them: a caret sliding toward a target
the user has abandoned should disappear, not complete its journey.

Nothing is captured, so there is nothing to release: the feedback is a handful
of sprites over the live strip, removed here.


[← API Reference](API-Reference)
