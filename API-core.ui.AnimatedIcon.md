# core.ui.AnimatedIcon

Icons that move: a play and pause morph, and now-playing equalizer bars.

Shapes are point lists, so the morph is plain arithmetic that a spec can check. NanoSVG has
no animation, so each frame is an SVG written once to a private folder and rasterised by
`core.ui.VectorIcon`, which caches by path. Frames are quantised: a morph redraws at most
`FRAMES` images, however fast the display runs.

Motion runs on the host's director through the `animate` function you pass in, normally
`function(spec) return ctx:animate(spec, M) end`. With motion off, the director delivers the
end value at once, so the icon lands on its end state. The equalizer holds still.

Designed by LongCat 2.5 of the Lunar council; the frame cache and two-bar shapes were added
in review.

```lua
local icon = AnimatedIcon.new(iup, { animate = animate, size = 20, role = "neutral" })
box:append(icon:widget())
icon:setPlaying(true)      -- shows pause, the action the button now offers
icon:setEqualizer(true)    -- three moving bars for the row that is playing
```

### `resample(points, count)`

Resample a closed point loop to `count` points, evenly along its perimeter.

**Parameters**

- `points` `table`: list of `{ x, y }`
- `count` `number`: points wanted

**Returns**

- `table`: the new list

### `lerpPoints(a, b, t)`

Interpolate two point lists of equal length.

**Parameters**

- `a`
- `b`
- `t`

### `morphPoints(a, b, t)`

Interpolate two closed shapes, resampling them to a common point count.

**Parameters**

- `a`
- `b`
- `t`

### `glyphShapes(t)`

The play and pause glyph at `t`: 0 is play, 1 is pause.

**Parameters**

- `t`

**Returns**

- `table`: a list of shapes

### `barHeights(phase)`

The three bar heights at `phase`, 0 to 1.

Each bar is a third of a cycle behind the last.

**Parameters**

- `phase`

### `glyphSVG(t)`

SVG text for frame `t` of the morph.

**Parameters**

- `t`

### `barsSVG(phase)`

SVG text for the equalizer at `phase`.

**Parameters**

- `phase`

### `frame()`

Store one frame's SVG and return its path.

Written once: the name is the key.

### `new(iup[, opts])`

Create an icon.

**Parameters**

- `iup` `userdata`
- `opts` `table`: `animate` (see the module note), `size` (default 20), `role` (a
  `VectorIcon` colour role, default "neutral"), `playing`, `paint(path)` to draw somewhere
  other than a `VectorIcon`, and `frame(name, svg)` to store frames somewhere else

### `widget()`

The widget to put in a layout.

Created on first use.

### `setPlaying(playing)`

Show the playing state.

Playing shows pause, which is what a press will do.

**Parameters**

- `playing`

### `setEqualizer(active)`

Show or hide the moving bars.

Without motion they hold one still frame.

**Parameters**

- `active`

### `stop()`

Stop any animation; call before the widget goes away.


[← API Reference](API-Reference)
