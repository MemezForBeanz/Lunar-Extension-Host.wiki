# core.ui.ListEntrance

Staggered entrance animation for a set of sibling IUP widgets.

Carbon's choreography guidance is explicit: "When multiple elements need to
animate, distribute their entrances over time instead of introducing
everything at once." Their canonical example is a data table whose rows
cascade in at 20 ms apart. This module is the single implementation of that
for every list in the app, so the timing and cut-off are consistent
everywhere and live next to the `list_stagger` role that owns them.

### What the host's own lists actually get from this

Worth stating plainly, because the module name oversells it for the two
callers that exist today: `core.ui.CheckList` and `core.ui.ReorderableList`
are each a **single** `IupFlatList`. Their rows are internal to one native
control and are not addressable as separate widgets from Lua, so both pass a
one-element array -- and `MotionTokens.stagger(1, 1)` is zero. What those two
surfaces get is a single grow-in, not a row-by-row cascade.

That is a limit of the control, not of this module: the stagger is real for
any caller that hands over genuine sibling widgets, which is why `play` takes
an array rather than a list handle. Nothing in the host does that yet. Do not
"fix" the apparent no-op by reaching into the list control -- the honest fix
is a surface built from real per-row widgets.

### What animates — and why height, not opacity

IUP has no per-widget opacity. A true fade would require a GDI snapshot per
row, an alpha-blending pass every frame, and a layered-window compositing
surface — the machinery `core.ui.TabTransition` uses for page
transitions. That overhead is acceptable for one fullscreen transition; it
is not acceptable for up to forty rows running concurrently.

Instead, each row enters by growing from zero to its natural height,
following the same `RASTERSIZE` / `FLOATING` / `iup.Refresh` dance that
`core.ui.SettingsView._setOpen` uses. A row that grows upward from nothing
reads as appearing: it is entering the view, not just getting taller. The
entrance easing on `list_stagger` (`{0,0,0.38,0.9}`) starts fast and slows
to a stop, which is exactly the "lands softly" feel Carbon shows in its
reference video.

### One shared refresh per tick, not one per row

The naive approach calls `iup.Refresh` inside every row's `on_frame`,
which is O(rows²) relayouts per second — each refresh measures and relays
the entire container. Instead, we pin a shared flag in the closure and let
all the `on_frame` callbacks in a single tick mark it dirty; a dedicated
finishing callback flushes one `iup.Refresh(container)` at the end of the
tick. Because the director's `_runPass` calls every `on_frame` in a single
synchronous sweep before returning, the flag is always flushed within the
same tick it was set.

A MotionDirector callback that schedules another animation achieves this
naturally: the per-row callbacks only set `RASTERSIZE`, and one extra
animation (duration=0, delay=0, same tick) does the single refresh.
The simpler approach chosen here — a Lua closure shared across all callbacks
— avoids that extra allocation and is safe because all the `on_frame` calls
happen synchronously before control leaves `director:tick()`.

### The limit

Past `list_stagger.limit` rows (40 by default) the list is a scrollable
catalogue, not a content reveal. Animating four hundred rows at 20 ms apart
would take 8 seconds and serve no one. Above the limit every row lands
immediately — which the director handles automatically when animations with
`duration = 0` are scheduled, but here we just skip `play` entirely and
call the settle helper directly.

### Motion off is not a special case

When motion is disabled, the director calls `on_frame(to)` then
`on_done(true)` synchronously inside `animate()`, before it returns. Every
row therefore settles at its natural height within `play()` itself, with no
branching needed anywhere in this module. This is the fundamental contract
of the motion system; see `docs/motion.md` §"Motion off is not a special
case".

### `play(director, items[, opts])`

Animate a set of sibling widgets in as a staggered cascade.

Each widget grows from zero to its natural height, with a delay computed by
`MotionTokens.stagger` so the first row starts at 0 ms, the second at 20 ms,
etc., automatically compressed if the list is long enough that the raw delay
would breach the 500 ms Carbon ceiling.

When `#items` exceeds `opts.limit` (default: the `list_stagger` role's
`limit` extra, currently 40), every widget lands immediately without
animation — past that count the list is scrolled rather than read in, and
the stagger would run longer than the ceiling it exists to enforce.

Re-entrancy: each widget is registered as the `target` of its animation, so
calling `play` again while a prior entrance is in flight supersedes the old
animation on each row rather than stacking on top of it.

Fail-soft: a widget destroyed between scheduling and playback does not raise;
the bad `on_frame` is silently dropped by the director's `pcall` discipline.

**Parameters**

- `director` `table`: `core.classes.MotionDirector` instance.
- `items` `table`: Array of IUP widget handles, or records with a `widget`
  field. Mixed formats are supported: if `items[i]` has a `.widget` field
  that field is used; otherwise `items[i]` is treated as the widget directly.
- `opts` `table`: Options:
  * `container` — the parent IUP widget to refresh after each frame. When
    omitted each widget refreshes itself, so callers that forget the container
    still land visible rather than collapsed. The refresh is batched to one
    call per tick to avoid O(rows²) relayout (see module header).
  * `step` — ms between rows; defaults to `list_stagger.step` (20).
  * `limit` — max rows to stagger; defaults to `list_stagger.limit` (40).
  * `sequence` — a `MotionTokens.SEQUENCE` category name (`"shell"`, `"body"`,
    `"dynamic"`, `"primary"`, `"visual"`). Offsets the whole cascade by that
    category's delay, so a page composed of several of these lists enters in
    Carbon's published running order -- static content first, the primary
    action last -- without each caller working out its own delay. A list is
    `"dynamic"` unless it is something else, which is why omitting this costs
    nothing.


[← API Reference](API-Reference)
