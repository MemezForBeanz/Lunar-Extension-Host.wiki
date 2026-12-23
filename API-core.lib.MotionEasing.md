# core.lib.MotionEasing

Cubic-bezier easing evaluation for the motion system.

Turns the `{x1, y1, x2, y2}` control points published by
`core.lib.MotionTokens` into a function `f(t) -> eased`, where `t` and the
result both run 0..1.

### Why a lookup table

A CSS-style cubic bezier is a *parametric* curve: the control points define
`x(s)` and `y(s)` for a parameter `s`, but an animation needs `y` as a function
of `x` (elapsed fraction). There is no closed form, so every evaluation has to
numerically invert `x(s)` first.

This is the hottest path in the whole system -- it runs once per animation per
frame, so a handful of concurrent animations at 60 fps is thousands of
inversions a second, every second, while the user is also dragging something.
Doing Newton-Raphson each time is affordable but wasteful, and worse, it
allocates nothing predictable for the GC to ignore.

So each curve is sampled **once** into a fixed FFI `double[]` of `x` values at
evenly spaced `s`, and evaluation becomes a binary search plus two linear
interpolations: no iteration, no allocation, no garbage. The table is built
lazily on first use and cached forever -- there are only six Carbon curves, so
the cache is bounded by design.

When LuaJIT's FFI is unavailable the module falls back to a plain Lua table and
the same algorithm -- only the storage differs, the results are identical. Both
agree with the analytic solver to within `5e-5` across all six Carbon curves,
which is under a hundredth of a pixel on a 1000 px movement. That fallback is
what lets the busted suite exercise this module on any host, and the agreement
is pinned by `spec/motion_easing_spec.lua`.

### `ffi()`

True when the FFI-backed (allocation-free) sample table is in use.

### `curve(x1, y1, x2, y2)`

Build (or fetch from cache) an easing function for four bezier control points.

The returned function is pure, allocation-free and safe to call from a timer
callback. It clamps its input, so callers do not need to guard the final frame
of an animation against floating-point overshoot.

Linear motion (`0,0,1,1`) short-circuits to the identity function: it appears
unnatural to the eye and Carbon does not use it, but it is genuinely useful for
non-visual interpolation, so it is supported rather than forbidden.

**Parameters**

- `x1` `number`: First control point X (0..1).
- `y1` `number`: First control point Y.
- `x2` `number`: Second control point X (0..1).
- `y2` `number`: Second control point Y.

**Returns**

- `function`: `f(t) -> eased`, both 0..1.

### `fromPoints(points)`

Build an easing function from a `{x1, y1, x2, y2}` array.

Convenience wrapper for the tables `core.lib.MotionTokens` publishes.

**Parameters**

- `points` `table`: Four-element control-point array.

**Returns**

- `function`: `f(t) -> eased`.

### `solve(t, x1, y1, x2, y2)`

Evaluate a bezier curve analytically, without the sample table.

Slower than `curve()` (it iterates), and intended for verification rather than
animation: `spec/motion_easing_spec.lua` uses it as the independent reference
the sample table is checked against.

**Parameters**

- `t` `number`: Input, 0..1.
- `x1` `number`: First control point X.
- `y1` `number`: First control point Y.
- `x2` `number`: Second control point X.
- `y2` `number`: Second control point Y.

**Returns**

- `number`: Eased output, 0..1.


[← API Reference](API-Reference)
