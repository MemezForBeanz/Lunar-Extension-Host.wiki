# core.imgui.widgets.flatdraw

IUP's flat-control drawing (iup_draw.c and the fork's GDI+ paths), on the draw context.

Every flat control in IUP paints through the same few functions: a box, a border, a
rounded/gradient box (patch 0001), a rounded border, the corner sheen (patch 0005), the
icon (image + text laid out together) and the text. Porting those once, with IUP's
inclusive pixel coordinates (xmin..xmax), keeps every control built on them where IUP
put it, to the pixel.

Coordinates here are IUP's: relative to the control (0..currentwidth-1), and the
functions take the control's origin (ox, oy) to place them in the dialog.

### `intint(v)`

"WxH" -> w, h (IupGetIntInt).

**Parameters**

- `v`

### `inactive(c, bgcolor)`

iFlatDrawColorMakeInactive (patch 0005): halfway to the surface behind, or half alpha.

**Parameters**

- `c`
- `bgcolor`

### `fillRect(dc, ox, oy, x1, y1, x2, y2, c)`

iupdrvDrawRectangle FILL

**Parameters**

- `dc`
- `ox`
- `oy`
- `x1`
- `y1`
- `x2`
- `y2`
- `c`

### `strokeRect(dc, ox, oy, x1, y1, x2, y2, c)`

iupdrvDrawRectangle STROKE, 1px

**Parameters**

- `dc`
- `ox`
- `oy`
- `x1`
- `y1`
- `x2`
- `y2`
- `c`

### `line(dc, ox, oy, x1, y1, x2, y2, c)`

iupdrvDrawLine, 1px, inclusive end points

**Parameters**

- `dc`
- `ox`
- `oy`
- `x1`
- `y1`
- `x2`
- `y2`
- `c`

### `border(dc, ox, oy, xmin, xmax, ymin, ymax, border_width, fgcolor, bgcolor, active)`

iupFlatDrawBorder

**Parameters**

- `dc`
- `ox`
- `oy`
- `xmin`
- `xmax`
- `ymin`
- `ymax`
- `border_width`
- `fgcolor`
- `bgcolor`
- `active`

### `box(dc, ox, oy, xmin, xmax, ymin, ymax, fgcolor, bgcolor, active)`

iupFlatDrawBox

**Parameters**

- `dc`
- `ox`
- `oy`
- `xmin`
- `xmax`
- `ymin`
- `ymax`
- `fgcolor`
- `bgcolor`
- `active`

### `gradientBox(dc, ox, oy, xmin, xmax, ymin, ymax, radius, color1, color2, vertical, bgcolor, active)`

iupFlatDrawGradientBox through iupdrvDrawFlatRoundBox (GDI+): a rounded-rect path at
pixel edges (the fork's half-pixel offset), filled solid or with a linear gradient.

**Parameters**

- `dc`
- `ox`
- `oy`
- `xmin`
- `xmax`
- `ymin`
- `ymax`
- `radius`
- `color1`
- `color2`
- `vertical`
- `bgcolor`
- `active`

### `roundBorder(dc, ox, oy, xmin, xmax, ymin, ymax, radius, border_width, fgcolor, bgcolor, active)`

iupFlatDrawRoundBorder through iupdrvDrawFlatRoundBorder: the stroke centred half its
width inside the box, its radius reduced by the same half width.

**Parameters**

- `dc`
- `ox`
- `oy`
- `xmin`
- `xmax`
- `ymin`
- `ymax`
- `radius`
- `border_width`
- `fgcolor`
- `bgcolor`
- `active`

### `cornerSheen(dc, ox, oy, x1, y1, x2, y2, radius, color)`

iupdrvDrawFlatCornerSheen (patch 0005): five translucent 1px passes over each corner
arc and a shrinking tail along both sides, so light builds up on the arc.

**Parameters**

- `dc`
- `ox`
- `oy`
- `x1`
- `y1`
- `x2`
- `y2`
- `radius`
- `color`

### `boxAttrib(el, dc, ox, oy, xmin, xmax, ymin, ymax, fillcolor, bgcolor, active)`

iupFlatDrawBoxAttrib: CORNERRADIUS (inherited), GRADIENTCOLOR, GRADIENTDIRECTION.

**Parameters**

- `el`
- `dc`
- `ox`
- `oy`
- `xmin`
- `xmax`
- `ymin`
- `ymax`
- `fillcolor`
- `bgcolor`
- `active`

### `borderAttrib(el, dc, ox, oy, xmin, xmax, ymin, ymax, border_width, color, bgcolor, active)`

iupFlatDrawBorderAttrib: rounded when CORNERRADIUS is set, with BORDERSHEENCOLOR
(read locally, so a frame's sheen does not reach the controls inside it).

**Parameters**

- `el`
- `dc`
- `ox`
- `oy`
- `xmin`
- `xmax`
- `ymin`
- `ymax`
- `border_width`
- `color`
- `bgcolor`
- `active`

### `focusRect(dc, ox, oy, x1, y1, x2, y2, color)`

iupdrvDrawFocusRect: a dotted 1px rectangle.

**Parameters**

- `dc`
- `ox`
- `oy`
- `x1`
- `y1`
- `x2`
- `y2`
- `color`

### `font(el)`

The font a flat control draws text with (DRAWFONT, else FONT).

**Parameters**

- `el`

### `textSize(el, text, font)`

iupDrawGetTextSize: 0x0 for an empty string, else the widest line by the line count.

**Parameters**

- `el`
- `text`
- `font`

### `halign(v)`

iupFlatGetHorizontalAlignment / iupFlatGetVerticalAlignment ("ACENTER" by default)

**Parameters**

- `v`

### `alignment(v, default_h, default_v)`

ALIGNMENT "h:v" as a flat control parses it.

**Parameters**

- `v`
- `default_h`
- `default_v`

### `imagePosition(v)`

iupFlatGetImagePosition

**Parameters**

- `v`

### `textFlags(el, align_name, wrap_name, ellipsis_name)`

iupDrawGetTextFlags: TEXTALIGNMENT (ACENTER by default), wrap, ellipsis.

**Parameters**

- `el`
- `align_name`
- `wrap_name`
- `ellipsis_name`

### `text(dc, ox, oy, x, y, w, h, str, font, flags, fgcolor, bgcolor, active)`

iFlatDrawText: GDI DrawText at (x, y, w, h), top aligned, each line aligned per flags.

**Parameters**

- `dc`
- `ox`
- `oy`
- `x`
- `y`
- `w`
- `h`
- `str`
- `font`
- `flags`
- `fgcolor`
- `bgcolor`
- `active`

### `imageName(el, base, value, press, highlight, active)`

iupFlatGetImageName: the image for the state (PRESS / HIGHLIGHT / INACTIVE variants),
and whether it must be drawn faded.

**Parameters**

- `el`
- `base`
- `value`
- `press`
- `highlight`
- `active`

### `image(dc, ox, oy, name, make_inactive, bgcolor, x, y, w, h)`

iupdrvDrawImage, no zoom when w/h are nil.

**Parameters**

- `dc`
- `ox`
- `oy`
- `name`
- `make_inactive`
- `bgcolor`
- `x`
- `y`
- `w`
- `h`

### `iconSize(el, img_position, spacing, horiz_padding, vert_padding, imagename, title, font, focus_room)`

iupFlatDrawGetIconSize

**Parameters**

- `el`
- `img_position`
- `spacing`
- `horiz_padding`
- `vert_padding`
- `imagename`
- `title`
- `font`
- `focus_room`

### `icon(el, dc, ox, oy, icon_x, icon_y, icon_w, icon_h, img_position, spacing, ha, va, horiz_padding, vert_padding, imagename, make_inactive, title, flags, fgcolor, bgcolor, active, font)`

iupFlatDrawIcon: image and title laid out together inside (icon_x, icon_y, w, h),
clipped to it, with the padding inside the clip.

**Parameters**

- `el`
- `dc`
- `ox`
- `oy`
- `icon_x`
- `icon_y`
- `icon_w`
- `icon_h`
- `img_position`
- `spacing`
- `ha`
- `va`
- `horiz_padding`
- `vert_padding`
- `imagename`
- `make_inactive`
- `title`
- `flags`
- `fgcolor`
- `bgcolor`
- `active`
- `font`

### `isVoid(st)`

A class with no native window (IupGetClassType "void": the boxes, fill, split...): a
control's native parent is above it (iupChildTreeGetNativeParent).

**Parameters**

- `st`

### `nativeParentBg(el)`

iupBaseNativeParentGetBgColorAttrib: BGCOLOR (or BACKGROUND) set on the nearest native
ancestor that has one (iupAttribGetInheritNativeParent reads only their own values; boxes
are not native), else DLGBGCOLOR.

**Parameters**

- `el`

### `parentBackground(el, dc, st)`

iupDrawParentBackground: the whole control in its native parent's colour.

**Parameters**

- `el`
- `dc`
- `st`

### `overScene()`

Whether the theme draws a scene behind the pages (core.ui.Background).

Panels are then
translucent, so a control with no fill of its own must not paint its parent's colour: it
would show as a band on the panel.

### `darkerBg(el)`

iupFlatGetDarkerBgColor: the parent background, darkened as IUP does for SHOWBORDER.

**Parameters**

- `el`


[← API Reference](API-Reference)
