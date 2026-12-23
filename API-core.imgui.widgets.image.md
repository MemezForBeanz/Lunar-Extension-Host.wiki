# core.imgui.widgets.image

Image classes: `iup.imagergba`, `iup.imagergb` and `iup.image`.

An image keeps its pixels as one RGBA byte string in `st.data.pixels`; the draw
context uploads it to a texture the first time it is drawn (`Draw.texture`).
iuplua accepts the pixels as a flat table of numbers, a table of rows, or (here)
a binary string, which is what the SVG/PNG decoders hand over.

### `imagergba(init)`

Build an RGBA image element directly (used by the SVG and PNG decoders).

**Parameters**

- `init`


[← API Reference](API-Reference)
