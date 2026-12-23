# core.imgui.Fonts

IUP font strings to ImGui fonts.

IUP describes a font as `"Typeface, Styles Size"`: `"Segoe UI, Bold 10"`,
`"IBM Plex Sans, 9"`, `"Courier New, Italic -14"` (a negative size is pixels, a
positive one points). ImGui 1.92 renders any size from one loaded face, so a font
here is a (face file, pixel size) pair; faces are loaded once and shared.

Metrics follow IUP's Windows driver: `charsize()` is (`tmAveCharWidth`, `tmHeight`),
which is what SIZE units and every flat control's text box are measured in.

### `backend()`

The backend (set by the runtime; tests set the Null backend).

### `dpi()`

Screen DPI.

IUP converts points with the system DPI: px = pt * dpi / 72.

### `fallback()`

The face used when a font string names nothing usable.

### `parse(s)`

Parse a font string the way IUP does (iupGetFontInfo: iupFontParseWin, then
iupFontParsePango; the X form is not used on Windows).

**Parameters**

- `s`

**Returns**

- `table`: { face, size (points, or negative pixels; nil when absent), bold, italic, underline, strikeout }

### `register(path)`

Make a font file's faces findable by the names it carries (family, full name).

**Parameters**

- `path`

### `get(s)`

A font object for an IUP font string.

**Parameters**

- `s`

### `forElement(el)`

The font an element draws with (its FONT, inherited, else DEFAULTFONT).

**Parameters**

- `el`

### `Font:measure(text, wrap)`

Measure `text` (multi-line aware).

`wrap` is a wrap width in pixels or nil.

**Parameters**

- `text`
- `wrap`

### `Font:charsize()`

IUP character size: average width and line height in pixels.

### `Font:with(opts)`

A variant of this font (used by widgets that bold a selected item).

**Parameters**

- `opts`


[← API Reference](API-Reference)
