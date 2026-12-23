# core.ui.TitleBar

The window caption: the light/dark button, top toolbar tabs and the view controls.

### `core.ui.titlebar:layout(width, reserved, tabs)`

Space for tabs, leaving a caption drag area and the native window buttons.

**Parameters**

- `width`
- `reserved`
- `tabs`

### `core.ui.titlebar:commandWidth(width, reserved, tabs)`

The command field's width: what is left once the tabs (with their "+") have theirs,
counted exactly as `layout` counts, so the field can never take the "+" away.

**Parameters**

- `width`
- `reserved`
- `tabs`

### `core.ui.titlebar:new(opts)`

**Parameters**

- `opts` `table`
  - `opts.iup` `userdata`
  - `opts.root` `userdata`: the main strip
  - `opts.icon` `function`: `(name, size) -> image handle`, an icon that follows the theme
  - `opts.is_hidden` `function`: `(page) -> bool`: pages that keep no tab in the bar
  - `opts.frame` `function`: `(name, svg) -> path`, where animation frames are kept

### `core.ui.titlebar:setReveal(progress)`

Show part of the bar: 1 is all of it, 0 none, for fullscreen.

**Parameters**

- `progress` `number`

### `core.ui.titlebar:revealedHeight()`

How much of the bar shows, in pixels.

### `core.ui.titlebar:groupStrip()`

The top toolbar's mirror of the main tree.

### `core.ui.titlebar:setViewState(bars, terminal)`

Say what the two view buttons will do, and show what is open.

**Parameters**

- `bars` `boolean`: the sidebar and status bar are showing
- `terminal` `boolean`: the terminal is open

### `core.ui.titlebar:modeTip()`

What the mode button says right now.

### `core.ui.titlebar:setMode(dark[, can_change[, why]])`

The theme mode on screen: a moon for dark, a sun for light.

**Parameters**

- `dark` `boolean`
- `can_change` `boolean`: false when the other mode can't be reached
- `why` `string`: what the button says then

### `core.ui.titlebar:fit(width[, force])`

Fit the bar to the window.

Attributes only: the window's own layout pass follows.

**Parameters**

- `width` `number`: client width
- `force` `boolean`

### `core.ui.titlebar:adoptFrame(dialog, theme_mgr)`

Make the bar the window's caption, where the platform can.

Call between Map and Show,
so the first frame is already the final one.

**Parameters**

- `dialog` `userdata`: the mapped main dialog
- `theme_mgr` `table`: `core.classes.ThemeManager`

**Returns**

- `boolean`: the bar is the caption


[← API Reference](API-Reference)
