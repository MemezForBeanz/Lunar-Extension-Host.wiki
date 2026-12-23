# core.imgui.widgets.rawutil

Shared pieces of the ports of Lunar's own IUP controls (iup_flatgrid.c, iup_flatrows.c,
iup_flatseek.c, iup_flatsegmented.c): C integer arithmetic, iupdrvDrawText's flags, and the
provider callbacks `iupraw` installs (src/c/libs/iupraw_wrap.c).

Coordinates follow the C: relative to the control, inclusive rectangles, and `ox, oy` (the
control's origin in the dialog) added when drawing.

### `idiv(a, b)`

C's int division (truncates toward zero).

**Parameters**

- `a`
- `b`

### `imod(a, b)`

C's % on ints (sign follows the dividend).

**Parameters**

- `a`
- `b`

### `atoi(v)`

atoi: leading integer, 0 when there is none.

**Parameters**

- `v`

### `int(e, n)`

iupAttribGetInt / IupGetInt: YES is 1, a number is its integer part.

**Parameters**

- `e`
- `n`

### `eqnc(a, b)`

iupStrEqualNoCase

**Parameters**

- `a`
- `b`

### `rgba(r, g, b, a)`

iupDrawColor(r, g, b, a)

**Parameters**

- `r`
- `g`
- `b`
- `a`

### `strcolor(str, default)`

iupDrawStrToColor(str, default)

**Parameters**

- `str`
- `default`

### `font(e)`

The control's font (FONT), as IupGetAttribute(ih, "FONT") reads it.

**Parameters**

- `e`

### `charsize(e)`

iupdrvFontGetCharSize: average width and line height.

**Parameters**

- `e`

### `stringwidth(font, s)`

iupdrvFontGetStringWidth

**Parameters**

- `font`
- `s`

### `text(dc, ox, oy, s, x, y, w, h, color, font, flags)`

iupdrvDrawText (the Windows GDI driver): DrawText in (x, y, w, h).

LAYOUTCENTER centres a
single line vertically; WRAP lays out word wrapped lines from the top; CLIP clips to the box.

**Parameters**

- `dc`
- `ox`
- `oy`
- `s`
- `x`
- `y`
- `w`
- `h`
- `color`
- `font`
- `flags`

### `fill(dc, ox, oy, x1, y1, x2, y2, color)`

iupdrvDrawRectangle(dc, x1, y1, x2, y2, color, IUP_DRAW_FILL, 1)

**Parameters**

- `dc`
- `ox`
- `oy`
- `x1`
- `y1`
- `x2`
- `y2`
- `color`

### `arrow(dc, ox, oy, x, y, size, color_str, bgcolor, active, dir)`

iupFlatDrawArrow (iup_draw.c): a filled and stroked triangle in a size x size box.

**Parameters**

- `dc`
- `ox`
- `oy`
- `x`
- `y`
- `size`
- `color_str`
- `bgcolor`
- `active`
- `dir`

### `focusrect(dc, ox, oy, x1, y1, x2, y2, color)`

iupdrvDrawFocusRect (inclusive corners)

**Parameters**

- `dc`
- `ox`
- `oy`
- `x1`
- `y1`
- `x2`
- `y2`
- `color`

### `call(e, name, ...)`

Call callback `name` and return all its results, or nothing when it is missing or fails.

**Parameters**

- `e`
- `name`
- `...`

### `value(e, cbname, pos, field)`

A provider value as provider_value returns it: a string, or nil.

**Parameters**

- `e`
- `cbname`
- `pos`
- `field`

### `bits(e, cbname, pos, w, h)`

provider_bits: pixels (a lightuserdata, cdata or, in tests, a string) and a stride.

**Parameters**

- `e`
- `cbname`
- `pos`
- `w`
- `h`


[← API Reference](API-Reference)
