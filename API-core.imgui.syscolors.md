# core.imgui.syscolors

The system colours of the emulated native controls.

IUP's native controls are Windows' own, so a part no IUP attribute reaches (a native
scroll bar, a combo box's 3D edges and button, a frame's groove) is drawn in the
system colours: light grey whatever the app's theme, which is how a dark theme ends
up with light bars. This host draws those parts itself, from this table instead of
constants, so they can follow the theme.

The default is Windows' light look, measured on the IUP build (pixel parity is kept
for the classic theme and for code that applies no theme). On every theme apply,
core.classes.ThemeManager derives the table from the theme's palette (`fromPalette`);
the classic theme restores the defaults.

### `LIGHT(scroll_track, scroll_edge, scroll_thumb, scroll_thumb_end, scroll_disabled, face, shadow, dkshadow, light, highlight, text, window, sel, seltext, grayed, border, frame)`

Windows' light system colours, as drawn on the IUP build.

The scroll bar entries are
the Windows 11 bar at rest (widgets/winscrollbar.lua).

**Parameters**

- `scroll_track`
- `scroll_edge`
- `scroll_thumb`
- `scroll_thumb_end`
- `scroll_disabled`: 3D control parts (COLOR_BTNFACE, BTNSHADOW, 3DDKSHADOW, 3DLIGHT, BTNHIGHLIGHT)
- `face`
- `shadow`
- `dkshadow`
- `light`
- `highlight`
- `text`: COLOR_BTNTEXT, COLOR_WINDOWTEXT
- `window`: a field's background
- `sel`
- `seltext`: COLOR_HIGHLIGHT, COLOR_HIGHLIGHTTEXT
- `grayed`: COLOR_GRAYTEXT
- `border`: a drop-down list's frame
- `frame`: IupFrame's groove

### `current()`

The colours in use now.

Read at draw time (the table is replaced on a theme switch).

### `fromPalette(palette)`

Derive the system colours from a theme palette (core.classes.Theme), or restore
Windows' when `palette` is nil (the classic theme).

Works for light and dark themes:
every part takes the palette's surface, border and text roles, so a light theme's
controls match its own greys rather than Windows'.

**Parameters**

- `palette`


[← API Reference](API-Reference)
