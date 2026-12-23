# core.ui.Background

Reactive backgrounds: a theme's declared background layers, bound to signals.

A palette may carry `background = { id = ..., layers = { ... } }` (see docs/theming.md,
"Reactive backgrounds"). Each layer is a gradient fill, an SVG element, a procedural
star field or a video, and any of its properties (position, offset, scale, rotation,
opacity, tint) may be bound to a signal instead of a constant:

  time        seconds since the scene started (0 while static)
  clock       time of day, 0..1 (changes once a minute)
  mode        0 dark .. 1 light, eased while the theme switches between the two
  mouse_x/y   the pointer, -1..1 across the window (0 while static or away)
  width/height  the window, px
  rail        the sidebar, 0 collapsed .. 1 extended (follows its motion)
  rail_settled  0 .. 1 once the sidebar has finished extending (0 as it starts to collapse)
  rail_room   px free below the sidebar's entries (read from the rail's layout)
  fullscreen  0 or 1

More signals are one call: `Scene.signal(name, { read = function(ctx) ... end })`, or a
pushed value, `Scene.set(name, value)`.

Efficiency: each layer knows the signals it reads. The scene is drawn again only when
one of those changed: an idle window with a static scene draws nothing; a time-bound
layer redraws at the scene's `fps` (default 24) and no faster; a mouse-bound one only
when the pointer moved. On a device with a scene target (D3D11) the layers are drawn
into it, the floor and chrome glass sample it, and a frame whose only change is the
scene is presented without a frame of the UI (`Scene.tick`, from the runtime's idle
loop). SVGs are rasterized and uploaded once per size; nothing uploads after warm-up.
With motion off, on WARP or with hardware acceleration off, the scene is static: time
and the pointer read 0, so it is drawn once per window size, mode or rail change.

### `signal(name, def)`

Register a signal: `def.read(ctx)` returns its number now.

`ctx`: { now, w, h, static }.

**Parameters**

- `name`
- `def`

### `set(name, value)`

Push a signal's value (the rail, fullscreen, or a theme's own); a frame follows when a
layer reads it.

**Parameters**

- `name`
- `value`

### `reset()`

Forget textures (a device reset, a new backend).

### `of(p)`

Is `p`'s scene live on this backend (it has a background)?

**Parameters**

- `p`

### `shared(a, b)`

Do palettes `a` and `b` show one scene (a switch between them eases it, not a fade)?

**Parameters**

- `a`
- `b`

### `lag(now)`

How far the sky still is from the mode the UI shows: 0 at rest, 1 when it has not
started to move (a switch's first MODE_DELAY).

**Parameters**

- `now`

### `deactivate()`

Drop the active scene and its idle scheduling, keeping pushed signals (the rail) for
when a scene shows again: the theme left it (Lunar -> Carbon).

### `due()`

When should the scene be drawn again (M.now seconds), or nil: never on its own.

### `floor(dc, x, y, w, h, p, live)`

Paint the floor at (x, y, w, h) of the main window on `dc` with `p`'s scene; false
when `p` has none.

`live`: the GPU path (time and the pointer may move it).

**Parameters**

- `dc`
- `x`
- `y`
- `w`
- `h`
- `p`
- `live`

### `textures(B)`

The scene target for chrome glass: sharp id, blur id, and px -> uv (ku, kv); nil when
the scene is not in a target.

**Parameters**

- `B`

### `tick(B)`

From the runtime's idle loop, when M.due() has come: draw the scene again and present
it without a frame of the UI.

Returns true when done (or nothing changed), false when a
full frame is needed instead: during a mode ease (the frame's tint and the chrome follow
the sky, see M.frameAlpha), when the size changed since the last full frame (its lists'
uvs are for the old size), when the theme left the scene.

**Parameters**

- `B`

### `coverage(x0, y0, x1, y1, rects)`

How much of box (x0, y0, x1, y1) `rects` ({ x0, y0, x1, y1 }, ...) cover: "clear",
"covered" or "partial".

Exact: the rects that overlap the box are cut to it, and the box
is split along every edge they have; each cell is in one rect or none, so a gap of any
width between two rects is found.

**Parameters**

- `x0`
- `y0`
- `x1`
- `y1`
- `rects`

### `cover(rects)`

After a frame of the UI: `rects`, the opaque fills laid over the scene (screen px).

Starts the fades of the `whole` layers whose coverage changed; true when one did.

**Parameters**

- `rects`

### `coverState(i)`

A `whole` layer's last coverage ("clear", "covered", "partial") and visibility now.

**Parameters**

- `i`

### `wantsPointer()`

Does a pointer move change the scene (a parallax layer, motion on)?

### `hot(tint, alpha, hi, lo)`

Where the scene may be brighter (or darker) than a glass body's bounds allow under its
tint: screen rects (x0, y0, x1, y1) of the layers whose brightest pixel (`peak`, a glow's
`glow`, else white), under `tint` (sRGB) at `alpha`, leaves luminance above `hi` or below
`lo`, as drawn now, over the sky's brightest / darkest; nil when the sky alone under the
tint is outside them.

A star field is never listed: its opacity must keep it inside (a
spec checks Lunar's). The glass draws its clamped body only over these.

**Parameters**

- `tint`
- `alpha`
- `hi`
- `lo`

### `frameAlpha(p, now)`

The frame's tint alpha now: `glassFrameAlpha` at rest; while a switch's sky has not yet
reached the mode the UI shows, as much more as keeps the palette's text and muted text
at FRAME_CONTRAST over the worst pixel the sky can show anywhere on its way (the most
any step of the ease needs, held for the whole ease: one frame of the UI then serves
every frame of it, the sky moving under it in scene-only presents).

**Parameters**

- `p`
- `now`

### `clear()`

Forget the active scene (theme without one, tests).


[← API Reference](API-Reference)
