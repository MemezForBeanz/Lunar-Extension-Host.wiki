# core.ui.TabTransition

Sliding-pane motion for tab switches.

Switching a tab replaces the whole content area instantly, which gives the user
no cue about where the old content went or where the new content came from. On a
strip with a dozen tabs and nested groups, that costs real orientation. This
module reintroduces the missing spatial information: pages slide horizontally in
the direction implied by their position in the strip.

### Carbon "pushing", not "sliding"

Carbon distinguishes two same-direction transitions. A panel on a *higher* layer
**slides** over the content below, which stays put and is dimmed. Content on the
*same* layer **pushes**: both the outgoing and incoming panes translate together,
revealed through a mask, with nothing dimmed.

Tab pages are peers -- the same layer, one replacing another -- so this is a push.
Both snapshots move together and the page's rectangle acts as the mask. Dimming,
or moving only the new page, would imply a depth relationship that does not exist.

### Why the pages do not travel a full page width

The literal reading of a push is a rigid pair exactly one page width apart, so
the outgoing page exits precisely as the incoming one arrives. That is what this
module did first, and on a small window it looks right.

It does not survive a large one. Carbon's productive band tops out at 240 ms, and
a maximised page on a 4K display is close to 3800 px wide -- so the literal push
works out at roughly 16,000 px/s. Past a few thousand px/s the eye stops tracking
the movement and sees only a smear, which destroys the one thing the transition
exists to communicate: *where the content went*. Scaling the duration up until it
is trackable, per Carbon's dynamic-duration guidance, lands somewhere north of
600 ms for the app's single most repeated navigation. Neither end of that trade
is acceptable.

So the pages travel a **fraction** of the width (`travel`, 32%) capped in
absolute pixels (`max_travel`, 360), and the incoming page cross-fades in over
the outgoing one. The spatial story is unchanged -- content still enters from the
side the new tab sits on -- but it is told at a speed the eye can follow.

The pixel cap, not the fraction, is what makes this feel the same everywhere.
Perceived speed is absolute distance over time, so a fraction alone either whips
on a large display or -- as an earlier 14% did -- becomes so short that the slide
is barely present and the whole transition reads as a plain dissolve.

All of these are fields of the `tab_transition` motion role, so a theme can
restore the literal full-width push with `{ travel = 1, fade = false }`, which
reproduces the rigid pair exactly (see `_play`).

### Why snapshots

The real widgets cannot be in two places at once, and IUP offers no way to draw
a page at an offset. So the transition is a picture: capture the outgoing page,
let IUP perform the real switch instantly behind the compositor, capture the
incoming page, then animate the two bitmaps as image sprites in the dialog's
compositor (`core.lib.Compositor`, band `Z_TAB`), clipped to the page's
rectangle. When the animation ends the group is removed and the live widgets -- which have been correctly switched the whole time --
are revealed exactly where the incoming snapshot came to rest.

A consequence worth knowing: the pages are *pictures* during the transition, so
anything that repaints mid-flight (a spinner, a progress bar) is frozen for its
duration. At 150-240 ms that is imperceptible, and it is the reason the duration
is clamped rather than scaled freely with width.

### Failing closed

No compositor (no native backend, or the overlay couldn't be made), or a capture
that comes back empty, means no animation: the switch happens instantly, exactly
as it did before this module existed. Each reason is logged once.

### Interruption

A user clicking quickly through tabs must not queue up transitions. A switch
arriving mid-flight finishes the running one immediately (landing it at its
destination) and starts fresh, so the UI always tracks the last thing asked of
it rather than replaying a backlog.

### `core.ui.tabtransition:initialize(opts)`

Create a tab transition controller.

`opts` fields:

  * `iup` -- the IUP binding
  * `director` -- `core.classes.MotionDirector`
  * `dialog` -- the dialog whose compositor draws the transition
  * `compositor` -- optional `fn() -> manager|nil, why`; defaults to
    `Compositor.forDialog(iup, dialog)` (tests pass a fake)
  * `log` -- optional `fn(msg)` for diagnostics

**Parameters**

- `opts` `table`: construction options (see above)

### `core.ui.tabtransition:disarm()`

Discard a pending capture without animating.

Called when the gesture that armed it turns out not to be a navigation: the
user started dragging rather than clicking. The page change that follows a drag
is a consequence of the tree being rearranged, and animating it would slide the
pane sideways while the tab is still under the cursor.

### `core.ui.tabtransition:report()`

A snapshot of everything that gates the transition, for the diagnostics dialog.

Answers "why is nothing moving?" without a debugger: exactly one of these lines
is the reason.

**Returns**

- `table`: `{ label = value }` pairs, all strings.

### `core.ui.tabtransition:busy()`

Is a transition currently playing?

**Returns**

- `boolean`

### `core.ui.tabtransition:settle()`

Finish any in-flight transition immediately.

Call this before anything that rearranges or repaints the widget tree -- a theme
apply, a group operation, a tab being destroyed. The snapshots would otherwise
keep showing stale pixels over a tree that no longer matches them, and the
overlay would cover widgets that have since moved.

### `core.ui.tabtransition:suspend()`

Suspend transitions while the widget tree is being rearranged.

### Why this is necessary

`core.classes.TabGroups` calls `reveal()` at the end of a move, which sets
`VALUEPOS` on each strip in the chain -- and IUP fires `TABCHANGE_CB`
**synchronously** from inside that call. So a page change is reported in the
middle of `moveInto`, while pages are detached, re-parented and not yet
re-mapped, and before the tree has been refreshed.

Animating there means capturing and compositing widgets that are mid-surgery,
and holding snapshots of pages that the rest of the operation is still moving or
destroying. That is a use-after-free waiting to happen, and it presented exactly
as one: an intermittent hard crash when dragging tabs around.

A tab change during surgery is also not something the user should see animated.
It is bookkeeping -- the tree settling into its new shape -- not navigation.

Counted rather than boolean so nested operations (a merge is two moves inside a
group creation) resume only once the outermost one is finished.

### `core.ui.tabtransition:resume()`

Resume transitions after a `suspend`.

Safe to over-call.

### `core.ui.tabtransition:suspended()`

Are transitions currently suspended for tree surgery?

**Returns**

- `boolean`

### `core.ui.tabtransition:around(fn)`

Run `fn` with transitions suspended, resuming even if it throws.

**Parameters**

- `fn` `function`: work to run

**Returns**

- `boolean`: ok
- `any`: error, when `fn` threw

### `core.ui.tabtransition:arm(strip)`

Capture the outgoing page, ahead of a switch this module does not control.

IUP reports a tab change only *after* it has happened (`TABCHANGE_CB`), by which
point the outgoing page is already hidden and capturing it yields blank pixels.
So a native click has to be caught on the way in: `core.classes.TabOrder` hooks
`FLAT_BUTTON_CB`, which runs *before* the control performs the switch, and calls
this. `commit` then completes the transition once the switch has happened.

Cheap and side-effect-free when motion is off, so it is safe to call on every
mouse-down on a tab strip.

**Parameters**

- `strip` `ihandle`: the `iup.flattabs` about to change page

### `core.ui.tabtransition:commit(strip)`

Animate the switch that has just happened on `strip`.

Pairs with `arm`. Does nothing unless a matching capture is waiting, so an
unarmed or superseded change simply falls through to today's instant switch.

### Why the animation starts on a timer rather than here

`TABCHANGE_CB` is delivered SYNCHRONOUSLY from inside the control's button-down
handling, while the strip holds the Win32 mouse capture and IUP is still
dispatching the event. Starting the transition inline meant creating and showing
a layered window, and beginning a 60 Hz animation, from inside that handler --
and then the user's drag continued on top of it.

That is the same hazard `core.classes.TabOrder:_scheduleDrop` already documents
for widget-tree surgery, and it produced the same result: an intermittent hard
crash while dragging tabs. One frame of delay moves all of it onto the main loop,
after the event has fully unwound -- and if the press turns out to be the start of
a drag, `disarm` cancels it before it ever runs.

### Why VALUEPOS is not read here

`iFlatTabsCallTabChange` in iup_flattabs.c fires `TABCHANGE_CB` *before*
`iFlatTabsSetCurrentTab` updates `VALUE`/`VALUEPOS`. Reading VALUEPOS here
would therefore return the outgoing position (the one `arm` already captured),
making `to_pos == armed.pos` on every click and silently dropping every
transition. `_startPending` runs 1 ms later, after the button handler has
returned and `iFlatTabsSetCurrentTab` has run, so it sees the correct new
position and does the final sanity-check there instead.

**Parameters**

- `strip` `ihandle`: the `iup.flattabs` whose page changed

**Returns**

- `boolean`: true when a transition was scheduled

### `core.ui.tabtransition:run(strip, to_pos, switch)`

Run a sliding transition around a switch this module performs itself.

`switch` is invoked between the two captures and **must** perform the actual tab
change. It is always called exactly once, whether or not the animation runs, so
this is safe to wrap around any programmatic switch -- if motion is off, the
compositor is unavailable, or a capture fails, the switch still happens and only
the animation is skipped.

**Parameters**

- `strip` `ihandle`: the `iup.flattabs` whose page is changing
- `to_pos` `number`: destination tab position (0-based)
- `switch` `function`: performs the real switch; called exactly once

**Returns**

- `boolean`: true when a transition was animated


[← API Reference](API-Reference)
