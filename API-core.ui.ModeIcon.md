# core.ui.ModeIcon

The moon and sun: a mark that turns from one into the other.

At rest the button shows the real icons, `lunar-mark` and Carbon's `light`. These
frames only exist between the two, and start and end on the same shapes: a crescent
whose cut slides away to leave a disc, which shrinks into the sun's ring while the
rays grow and turn into place. NanoSVG has no animation, so each frame is a small
SVG, written once and cached by `core.ui.VectorIcon`.

### `crescent(x, y, r, cut_x, cut_y, cut_r)`

A circle with a second circle cut out of it, as a closed point list.

**Parameters**

- `x`
- `y`
- `r`
- `cut_x`
- `cut_y`
- `cut_r`

**Returns**

- `table`: `{ { x, y }, ... }`

### `shapes(t)`

The glyph at `t`: 0 is the moon, 1 the sun.

**Parameters**

- `t`

**Returns**

- `table`: list of closed point lists, drawn even-odd

### `svg(t)`

SVG text for frame `t`.

**Parameters**

- `t`


[← API Reference](API-Reference)
