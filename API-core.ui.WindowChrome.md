# core.ui.WindowChrome

The window frame and native menus follow the theme.

A dark app under a white title bar and white popup menus reads as two products.
Windows paints both outside anything IUP's flat controls reach, so this asks DWM to
colour the caption (Windows 11; Windows 10 gets the dark frame only) and uxtheme to
theme popup menus. On any other platform, or a build without these calls, every
function here does nothing and the window keeps its system frame.

### `colorref(colour)`

Turn a theme colour into a Win32 COLORREF (0x00BBGGRR).

**Parameters**

- `colour` `string|table`: `"#rrggbb"`, or IUP's `"r g b"`

**Returns**

- `number|nil`

### `applyFrame(iup, dialog, theme)`

Colour one mapped dialog's frame.

**Parameters**

- `iup` `userdata`
- `dialog` `userdata`: a mapped dialog
- `theme` `table`: the active theme (`isDark()`, `palette()`)

### `follow(iup, dialog, theme_mgr)`

Follow the theme on the main window and on popup menus.

**Parameters**

- `iup` `userdata`
- `dialog` `userdata`: the mapped main dialog
- `theme_mgr` `table`: core.classes.ThemeManager

### `adopt(iup, dialog)`

Colour a dialog that opens after the main window (a modal, say) to match.

**Parameters**

- `iup` `userdata`
- `dialog` `userdata`: a mapped dialog


[← API Reference](API-Reference)
