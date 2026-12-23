# core.lib.MotionTokens

IBM Carbon Design System motion tokens: durations, easing curves, choreography.

The single source of truth for every duration and easing curve in the app. This
module is **data plus arithmetic only** -- it never touches IUP, FFI or the
clock, which is what makes the whole motion vocabulary testable under plain
busted.

### Productive vs expressive

Carbon recognises two motion styles, and the choice is a design decision, not a
tuning knob:

  * **productive** -- efficient and out of the way. Use for anything the user
    does repeatedly while concentrating on a task: switching tabs, reordering,
    hover feedback. If a user notices it twice, it is wrong.
  * **expressive** -- deliberately visible. Reserve it for occasional, significant
    moments where the movement itself carries meaning: forming a tab group,
    a system alert. Overusing it is what makes an interface feel slow.

### Easing curves

Strictly linear movement reads as mechanical, so every curve here accelerates and
decelerates. Which of the three to use is decided by whether the element is
present at both ends of the motion:

  * **standard** -- visible from start to finish (a tab sliding to a new position).
  * **entrance** -- appears and slows to a stop (a drop indicator appearing).
  * **exit**     -- speeds up as it leaves, implying it is gone for good.
    Exception: something that leaves but stays nearby ready to return (a side
    panel) uses **standard**, because it should read as coming to rest just
    offscreen rather than departing.

### `DURATION(fast_01, fast_02, moderate_01, moderate_02, slow_01, slow_02)`

Carbon duration tokens, in milliseconds.

Keyed by Carbon's own token names. Callers should prefer `M.duration()`, which
picks and scales a token by travel distance; reach for a literal token only when
the motion has no meaningful distance (a fade, a color change).

  * `fast_01`     70 ms  -- micro-interactions: buttons, toggles
  * `fast_02`    110 ms  -- micro-interactions: fades
  * `moderate_01` 150 ms  -- small expansions, short-distance movement
  * `moderate_02` 240 ms  -- expansion, system communication, toasts
  * `slow_01`    400 ms  -- large expansion, important notifications
  * `slow_02`    700 ms  -- background dimming

**Parameters**

- `fast_01`
- `fast_02`
- `moderate_01`
- `moderate_02`
- `slow_01`
- `slow_02`

### `EASING(standard, entrance, exit)`

Cubic-bezier control points for every Carbon easing curve.

Indexed `M.EASING[curve][style]`, each a four-element array
`{x1, y1, x2, y2}` matching the CSS `cubic-bezier()` notation Carbon publishes.
Feed these to `core.lib.MotionEasing.curve()`.

Fields are listed explicitly: left to infer them, LDoc reads the nested
control-point arrays as array entries of this table and rejects it.

**Parameters**

- `standard`: `{productive=, expressive=}` -- elements moving within view
- `entrance`: `{productive=, expressive=}` -- elements entering the view
- `exit`: `{productive=, expressive=}` -- elements leaving the view

### `easing([curve="standard"[, style="productive"]])`

Look up the bezier control points for a curve/style pair.

**Parameters**

- `curve` `string`: `"standard"`, `"entrance"` or `"exit"`.
- `style` `string`: `"productive"` or `"expressive"`.

**Returns**

- `table`: Four-element `{x1, y1, x2, y2}` array.

### `duration([distance=0[, style="productive"]])`

Duration in milliseconds for a motion travelling `distance` pixels.

Carbon scales duration with the size of the movement -- the further an element
travels, the longer it takes -- but **sub-linearly**, on a non-linear scale that
keeps long and short movements feeling equally brisk. A linear scale makes large
movements feel sluggish long before they look wrong on paper.

The square-root relationship below is that non-linear scale: doubling the
distance multiplies the duration by ~1.4, not 2. Results are clamped to the
published token range so no motion can undershoot perceptibility or overstay
its welcome.

Expressive motion is significantly slower than productive, per the spec.

**Parameters**

- `distance` `number`: Travel distance (or size change) in pixels.
- `style` `string`: `"productive"` or `"expressive"`.

**Returns**

- `number`: Duration in milliseconds.

### `ROLES(tab_transition, tab_drag_caret, tab_drag_combine, tab_group_merge, settings_expand, settings_collapse, scrim_in, scrim_out, modal_enter, modal_exit, modal_cancel, toast_enter, toast_exit, list_stagger, progress_advance, status_change)`

Default motion for each animated surface in the host, keyed by role name.

A **role** is a named moment in the UI -- switching a tab, opening a settings
section -- rather than a widget. Naming the moment is what lets a theme restyle
it: `core.classes.Themes.Theme:motion()` returns a table of the same shape whose
entries are merged over these, so a theme can slow one surface down or give it a
different curve without knowing which module implements it.

Every field is optional in an override. Anything a theme leaves out keeps the
Carbon-correct default below, so a theme that only cares about one role writes
exactly one line.

Recognised fields:

  * `duration` -- milliseconds, or `nil` to derive from distance
  * `curve` -- `"standard"`, `"entrance"`, `"exit"`, or raw `{x1,y1,x2,y2}` points
  * `style` -- `"productive"` or `"expressive"`
  * `delay` -- milliseconds before the first frame
  * plus any role-specific extras, which are passed through untouched (see
    `travel` and `fade` on `tab_transition`)

Fields are listed explicitly; the rationale for each default lives in the
comments beside it in the source, which LDoc would otherwise misparse.

**Parameters**

- `tab_transition`: switching tabs
- `tab_drag_caret`: the insertion caret sliding between tabs during a drag
- `tab_drag_combine`: the highlight over a tab that a drop would group with
- `tab_group_merge`: the highlight contracting as a tab group forms
- `settings_expand`: a settings section or row opening
- `settings_collapse`: a settings section or row closing
- `scrim_in`: dimming the page behind a modal
- `scrim_out`: lifting that dim
- `modal_enter`: a modal arriving
- `modal_exit`: a modal dismissed by completing it
- `modal_cancel`: a modal dismissed by backing out
- `toast_enter`: a notification arriving
- `toast_exit`: a notification leaving on its own
- `list_stagger`: one row of a list or table arriving
- `progress_advance`: a progress bar moving between values
- `status_change`: the status line changing text

### `SEQUENCE(shell, body, dynamic, primary, visual, total)`

Carbon's recommended order for content entering a view.

Choreography is not only about how one element moves but about which element
moves first. Carbon publishes a fixed running order and a reason for it: begin
with what is most stable so the frame of reference is established before
anything is poured into it, and end with what matters most, because whatever
arrives last is what the eye is left on.

Sequencing the primary action *last* is the load-bearing part. It is the one
thing on the page the user is being asked to do, and arriving last is what
directs attention to it without a highlight, a pulse or any other decoration.

Values are the `index` to hand to `M.stagger`, so a caller groups its widgets
by category and lets the same ceiling-aware helper space them out:

    local delay = Tokens.stagger(Tokens.SEQUENCE.dynamic, Tokens.SEQUENCE.total)

  1. `shell`   -- UI shell, top and side navigation
  2. `body`    -- headers, written content, images
  3. `dynamic` -- data table contents, query results
  4. `primary` -- the primary action button
  5. `visual`  -- data visualisations

**Parameters**

- `shell`
- `body`
- `dynamic`
- `primary`
- `visual`
- `total`

### `sequence(category[, step=90])`

Delay before a given content category should enter.

A thin wrapper over `M.stagger` that names the category rather than making
every call site remember which number it was. Unknown names sort to the end
rather than raising, so a typo delays a widget instead of breaking the page.

**Parameters**

- `category` `string`: A key of `M.SEQUENCE`.
- `step` `number`: Milliseconds between categories.

**Returns**

- `number`: Delay in milliseconds.

### `role(name[, overrides])`

Resolve a role's motion, with optional theme overrides layered on top.

Merging is a single shallow pass, deliberately: a role spec is flat, and a deep
merge would make a theme unable to *remove* an inherited field.

Unknown role names return the overrides alone rather than raising, so a theme
naming a role the host has since renamed degrades to Carbon defaults instead of
taking the theme switch down with it.

**Parameters**

- `name` `string`: Role name (a key of `M.ROLES`).
- `overrides` `table`: Theme motion table, keyed by role name.

**Returns**

- `table`: A fresh spec table; never the stored default, so callers may
  mutate it freely.

### `stagger(index[, total=1[, step=20]])`

Delay before the `index`-th element of a staggered sequence starts.

Introducing many elements at once costs the user a spike of cognitive load;
distributing their entrances over time lets the eye follow the content in. The
catch is that a fixed per-item delay turns a long list into an unbearable wait,
so Carbon caps the **total** sequence at 500 ms. This compresses the step
automatically once `total` would breach that ceiling, which is why `total` must
be passed rather than inferred.

**Parameters**

- `index` `number`: 1-based position in the sequence.
- `total` `number`: Number of elements in the sequence.
- `step` `number`: Preferred delay between elements, in milliseconds.

**Returns**

- `number`: Delay in milliseconds before this element should start.

### `cornerPath(dx, dy[, style="productive"])`

Split a two-axis movement into staggered legs so the path has a rounded corner.

Elements in Carbon move along the grid and **never diagonally**: a diagonal path
breaks the grid and reads as harsh. Offsetting the vertical leg against the
horizontal one bends the path into a rounded corner instead of a straight
diagonal, which is the difference between a movement that looks organised and
one that looks sporadic.

The returned legs overlap deliberately -- the second starts before the first
finishes -- which is what rounds the corner rather than squaring it.

**Parameters**

- `dx` `number`: Horizontal travel in pixels.
- `dy` `number`: Vertical travel in pixels.
- `style` `string`: `"productive"` or `"expressive"`.

**Returns**

- `table`: `{ x = {delay, duration}, y = {delay, duration}, total = ms }`


[← API Reference](API-Reference)
