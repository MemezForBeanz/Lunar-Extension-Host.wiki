# core.imgui.widgets.flatbutton

IupFlatButton on the ImGui host: a port of iup_flatbutton.c (IUP 3.32 + Lunar fork).

The redraw (iFlatButtonRedraw_CB), natural size (iFlatButtonComputeNaturalSizeMethod)
and input (button, motion, enter/leave, focus, activation keys) follow the C source
line by line, drawing through core.imgui.widgets.flatdraw, which ports iup_draw.c.

The module also exports a few helpers other flat widgets use (icon_size, draw_icon,
draw_box, draw_border, pair, yes, attr, pos).

### `icon_size(e, title, img, spacing, hp, vp, image_position)`

Natural size of an image + title block, as iupFlatDrawGetIconSize.

**Parameters**

- `e`
- `title`
- `img`
- `spacing`
- `hp`
- `vp`
- `image_position`

### `draw_icon(e, dc, x, y, w, h, title, img, fg, inactive, image_position, text_alignment, text_wrap, text_ellipsis)`

Draw an image + title block in (x, y, w, h) (dialog coordinates), as iupFlatDrawIcon.

**Parameters**

- `e`
- `dc`
- `x`
- `y`
- `w`
- `h`
- `title`
- `img`
- `fg`
- `inactive`
- `image_position`
- `text_alignment`
- `text_wrap`
- `text_ellipsis`

### `draw_box(e, dc, x, y, w, h, fill, active)`

Fill (x, y, w, h) honouring CORNERRADIUS / GRADIENTCOLOR (iupFlatDrawBoxAttrib).

**Parameters**

- `e`
- `dc`
- `x`
- `y`
- `w`
- `h`
- `fill`
- `active`

### `draw_border(e, dc, x, y, w, h, color, width, active)`

Border around (x, y, w, h) honouring CORNERRADIUS / BORDERSHEENCOLOR.

**Parameters**

- `e`
- `dc`
- `x`
- `y`
- `w`
- `h`
- `color`
- `width`
- `active`


[← API Reference](API-Reference)
