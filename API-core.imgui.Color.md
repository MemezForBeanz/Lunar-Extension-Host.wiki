# core.imgui.Color

IUP colour strings to packed ImGui colours.

IUP takes `"r g b"`, `"r g b a"`, `"#rrggbb"`, `"#rrggbbaa"` and the names of
global colours (`"DLGBGCOLOR"`, `"TXTHLCOLOR"`...). ImGui wants a 32-bit
`0xAABBGGRR`. Parsing is cached: the same few dozen theme colours are converted
thousands of times a frame.

### `globals()`

Globals a colour name may refer to (`Element.globals`, set by the runtime).

### `pack(r, g, b, a)`

Pack r, g, b, a (0..255) into 0xAABBGGRR, as a non-negative Lua number.

**Parameters**

- `r`
- `g`
- `b`
- `a`

### `unpack(c)`

Unpack 0xAABBGGRR into r, g, b, a.

**Parameters**

- `c`

### `parse(value)`

Parse an IUP colour (string or packed number).

Returns nil for an empty/invalid one.

**Parameters**

- `value`

### `flush()`

Forget cached parses (a theme switch redefines global colours).

### `alpha(c, a)`

The colour with its alpha multiplied by `a` (0..1).

**Parameters**

- `c`
- `a`

### `mix(c1, c2, t)`

Mix two colours: t = 0 gives `c1`, t = 1 gives `c2`.

**Parameters**

- `c1`
- `c2`
- `t`

### `shade(c, amount)`

IUP's `iupFlatDrawGetIconColor`-style darken/lighten: the offset IUP uses when it
derives a pressed or highlight colour from a background (iupDrawCalcShadows).

**Parameters**

- `c`
- `amount`

### `isDark(c)`

Luminance 0..255 (IUP's `iupDrawIsDark` threshold is 128...

it uses r+g+b < 3*128).

**Parameters**

- `c`

### `tostring(c)`

Back to IUP's "r g b" string.

**Parameters**

- `c`

### `inactive(fg, bg)`

IUP's inactive look: blend toward the background (patch 0005 fades a disabled
control toward its surface on dark themes rather than graying it out).

**Parameters**

- `fg`
- `bg`


[← API Reference](API-Reference)
