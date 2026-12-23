# core.classes.MotionDirector

The animation scheduler: one timer, every animation, one off-switch.

Every piece of motion in the application -- host chrome and extensions alike --
is scheduled here. Nothing else owns an animation timer.

### One timer, not one per animation

The obvious design gives each animation its own `iup.timer`. It does not scale:
Windows timers are a limited per-process resource, each one costs a `WM_TIMER`
dispatch, and independent timers drift against each other so animations that
should move together visibly desynchronise. This class runs a **single** shared
timer and ticks every active animation from it, so concurrent motion is frame-
locked by construction and the cost of ten animations is barely more than one.

The timer is stopped whenever the queue empties, so an idle application pays
nothing at all -- no wakeups, no scheduler pressure, no battery drain.

### Time-based, not frame-based

Progress is computed from the clock, not from a frame counter. Under load, or
when Windows coalesces timer messages, frames are simply dropped: a 240 ms
animation still finishes in 240 ms, having rendered fewer intermediate steps.
A frame-counting driver would instead stretch that animation to 400 ms, which
is precisely when the UI feels sluggish -- the moment it is already busy.

### The off-switch is structural

When motion is disabled, `animate()` invokes `on_frame(to)` and `on_done(true)`
**synchronously** and returns an already-completed handle. Because every caller
in the codebase goes through `animate()`, and because the final value is still
delivered, disabling motion cannot leave a widget stranded mid-animation and no
call site needs its own `if enabled` branch. That is what makes the setting
trustworthy rather than merely mostly-effective.

### `core.classes.motiondirector:initialize(opts)`

Create a director.

`opts` fields:

  * `iup` -- the IUP binding (required for real animation; without it the
    director still works but completes every animation immediately)
  * `enabled` -- master switch, default `true`
  * `scale` -- duration multiplier, default `1.0`
  * `respect_system` -- honour the OS reduce-motion setting, default `true`
  * `clock` -- injectable time source `fn() -> seconds`, for tests

**Parameters**

- `opts` `table`: construction options (see above)

### `core.classes.motiondirector:configure(cfg)`

Update motion settings live.

Only the keys present in `cfg` are changed. Disabling motion immediately
finishes every in-flight animation at its end value rather than freezing it
part-way, so the UI lands in the same state it would have reached anyway.

**Parameters**

- `cfg` `table`: `{ enabled = bool, scale = number, respect_system = bool }`

### `core.classes.motiondirector:enabled()`

Is motion currently active?

False when the user has switched it off, when they have asked the operating
system to reduce motion and the app is configured to honour that, or when no
precise clock is available to time frames with. Callers do
**not** need to check this before calling `animate()` -- it is enforced there.
It exists for code that can choose a cheaper representation entirely, such as
skipping a snapshot capture it would only throw away.

**Returns**

- `boolean`

### `core.classes.motiondirector:scale()`

The current duration multiplier.

**Returns**

- `number`

### `core.classes.motiondirector:setRoles([roles])`

Install the active theme's per-role motion overrides.

Called by `core.classes.ThemeManager` on every apply. Overrides are merged over
the Carbon defaults per field, so a theme that names one role changes only that
role and only the fields it lists.

In-flight animations are **not** disturbed: they were scheduled against the
outgoing theme and are measured in tens of milliseconds, so retiming them
mid-flight would produce a visible stutter to no benefit. The next animation
picks the new values up.

**Parameters**

- `roles` `table`: Role name → motion spec, or `nil` to clear back to
  the Carbon defaults.

### `core.classes.motiondirector:role(name)`

The resolved motion spec for a role, after theme overrides.

Returns a fresh table each call, so callers may read role-specific extras (a
travel fraction, a fade flag) and mutate the result freely.

**Parameters**

- `name` `string`: Role name, e.g. `"tab_transition"`.

**Returns**

- `table`: Resolved spec.

### `core.classes.motiondirector:pageTransition()`

The tab page transition to play: the kind (core.lib.PageTransitions), its spec (the
kind's timing under the theme's `tab_transition` fields) and its name.

The user's
choice (configure{ page_transition = }) wins over the theme's; with motion off the
kind is `none`.

**Returns**

- `table`: def, table spec, string name

### `core.classes.motiondirector:activeCount()`

Number of animations currently running.

Mainly for tests and diagnostics.

**Returns**

- `number`

### `core.classes.motiondirector:animate(spec)`

Schedule an animation.

`spec` fields:

  * `role` -- a named motion role (`"tab_transition"`, `"settings_expand"`,
    ...). Fills in `duration`, `curve`, `style` and `delay` from the Carbon
    defaults as overridden by the active theme. Anything given explicitly in
    the spec wins over the role.
  * `duration` -- milliseconds. Omit and supply `distance` to let
    `core.lib.MotionTokens` derive a Carbon-correct duration instead.
  * `distance` -- pixels of travel, used when `duration` is absent
  * `easing` -- a function, a `{x1,y1,x2,y2}` array, or a curve name
    (`"standard"`, `"entrance"`, `"exit"`); defaults to `"standard"`
  * `style` -- `"productive"` (default) or `"expressive"`
  * `delay` -- milliseconds to wait before the first frame
  * `from`, `to` -- numeric endpoints, default 0 and 1
  * `on_frame(value, t)` -- called per frame with the eased value and raw
    progress. **Required** to be cheap: it runs up to 60 times a second.
  * `on_done(completed)` -- called once; `completed` is `false` if cancelled
  * `tag`, `target`, `owner` -- cancellation scopes (see `cancel`)

Scheduling a new animation with the same `target` cancels the one already
running on it. Without that, a user clicking rapidly between tabs stacks
animations that fight over the same pixels.

**Parameters**

- `spec` `table`: animation specification (see above)

**Returns**

- `table`: handle with `:cancel()`, `:finish()` and `:done()`

### `core.classes.motiondirector:cancel([filter])`

Cancel matching animations without delivering their end value.

`filter` may carry any combination of `tag`, `target` and `owner`; an animation
must match **all** supplied fields. An empty filter cancels everything.

Cancelled animations leave their property wherever it had reached. Use
`finish` instead when the end state matters -- which is usually the case for
anything affecting layout.

**Parameters**

- `filter` `table`: `{ tag = ..., target = ..., owner = ... }`

**Returns**

- `number`: Count of animations cancelled.

### `core.classes.motiondirector:finish([filter])`

Immediately complete matching animations at their end value.

Each matching animation gets a final `on_frame(to, 1)` and `on_done(true)`, so
the UI lands exactly where the animation was heading. This is the safe way to
collapse motion when something more important needs the widget now.

**Parameters**

- `filter` `table`: `{ tag = ..., target = ..., owner = ... }`

**Returns**

- `number`: Count of animations finished.

### `core.classes.motiondirector:finishAll()`

Complete every running animation at its end value.

**Returns**

- `number`: Count of animations finished.

### `core.classes.motiondirector:tick([now])`

Advance every running animation to time `now`.

Normally called by the shared timer, but exposed so tests can drive the
director deterministically with an injected clock instead of waiting on real
frames.

**Parameters**

- `now` `number`: Time in seconds; defaults to the director's clock.

**Returns**

- `number`: Count of animations still running afterwards.

### `core.classes.motiondirector:atFrameEnd(fn)`

Run `fn` once at the end of the current frame, after every animation's
`on_frame` -- or right away when no frame is being ticked.

The same function
queued several times in one frame runs once. This is how effects that share
one compositor (`core.lib.Compositor:schedule`) present a single frame per tick.

**Parameters**

- `fn` `function`

### `core.classes.motiondirector:frameStats()`

Frame-delivery statistics for the most recent burst of motion.

Returns `nil` when nothing has been animated yet.

**Returns**

- `table|nil`: `{ frames, mean_ms, worst_ms, fps, target_ms }`

### `core.classes.motiondirector:shutdown()`

Release the shared timer and any held system resources.

Cancels everything in flight. Called on shutdown; the director is unusable
afterwards only in the sense that it has no timer until the next `animate()`.


[← API Reference](API-Reference)
