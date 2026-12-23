# core.imgui.widgets.flattoggle

IupFlatToggle on the ImGui host: a port of iup_flattoggle.c with Lunar's patches
(0001 rounded corners and CHECKRADIUS, 0007 SWITCH).

The C keeps padding, spacing, border width, check size and check spacing in its control
data with these defaults (iFlatToggleCreateMethod): SPACING 2, BORDERWIDTH 1, CHECKSIZE 16
(24 on a high-DPI screen), CHECKSPACING 5, ALIGNMENT ACENTER:ACENTER. Here they are read
from the attributes with the same defaults.

### `circle(dc, ox, oy, xc, yc, radius, fill, line_width, fgcolor, bgcolor, active)`

iupFlatDrawDrawCircle: iupdrvDrawArc over (xc-r, yc-r)..(xc+r, yc+r)

**Parameters**

- `dc`
- `ox`
- `oy`
- `xc`
- `yc`
- `radius`
- `fill`
- `line_width`
- `fgcolor`
- `bgcolor`
- `active`

### `checkMark(dc, ox, oy, xmin, xmax, ymin, ymax, color, bgcolor, active)`

iupFlatDrawCheckMark: an open two-segment polyline, 2 px wide (Polyline in the driver)

**Parameters**

- `dc`
- `ox`
- `oy`
- `xmin`
- `xmax`
- `ymin`
- `ymax`
- `color`
- `bgcolor`
- `active`

### `map(e, st)`

iFlatToggleMapMethod: the first toggle mapped in a radio is its value

**Parameters**

- `e`
- `st`


[← API Reference](API-Reference)
