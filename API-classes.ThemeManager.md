# classes.ThemeManager

Applies the active theme to the live IUP widget tree and switches themes at runtime.

Records each widget's original attributes the first time it is themed, so a
later switch can restore them before applying the next theme's rules.

### `fastPaths()`

Which theme fast paths are in use (see `_probeNative`).

**Returns**

- `table`: `{ themeapply = bool, ffi = bool, error = string|nil }`

### `registerTheme(theme_class)`

Add a theme supplied at runtime (an extension, via `ctx:registerTheme`).

Appended to the Theme menu and the Settings dropdown. Themes are applied after
extensions load, so a saved choice of an extension's theme still resolves.

**Parameters**

- `theme_class`: A subclass of `core.classes.Themes.Theme`.

**Returns**

- `string`: The theme id.
- `nil`
- `string`: Why it was refused.

### `unregisterTheme(id)`

Remove a runtime theme (its extension unloaded).

If it is the active theme the
app falls back to the default for this session; the user's saved choice is
kept, so it returns when the extension does.

**Parameters**

- `id` `string`

### `themeById(id)`

The registered theme with this id, or nil.

**Parameters**

- `id` `string`

**Returns**

- `table|nil`

### `setChooser(fn)`

Route the user's theme picks (the Settings selector and the Theme menu)
through `fn(id)` instead of applying them directly.

"Match system theme"
(`core.lib.SystemTheme`) uses this to remember a pick per light/dark mode.

**Parameters**

- `fn` `function|nil`

### `palettes()`

The themes as palettes, in theme order: each light and dark pair is one entry.

**Returns**

- `table`: list of `{ id, label, light = theme id, dark = theme id }`; a palette
  with only one mode leaves the other nil

### `paletteOf(id)`

The palette a theme belongs to, or nil.

**Parameters**

- `id` `string`: theme id

**Returns**

- `table|nil`

### `counterpart(id)`

The other mode of a theme, or nil when its palette has only one.

**Parameters**

- `id` `string`: theme id

**Returns**

- `string|nil`: theme id

### `setModeChooser(fn)`

Route the light/dark toggle through `fn(id)`, as `setChooser` does for picks.

**Parameters**

- `fn` `function|nil`

### `toggleMode()`

Show the other mode of the current palette.

**Returns**

- `boolean`: false when there is no other mode, or the switch was refused

### `setTransition(fn)`

Wrap every later theme change: `fn(paint, from, to)` must call `paint()` exactly once,
before it returns (`from`, `to`: the Theme objects).

`core.ui.ThemeTransition` covers the
repaint and fades it in.

**Parameters**

- `fn` `function|nil`

### `setMotionDirector(director)`

Bind the shared `core.classes.MotionDirector`, so motion follows the theme.

A theme is a design language, and movement is half of one. Binding the director
here means a theme's `motion()` overrides are installed by the same call that
paints its colors -- there is no window in which the app looks like one theme
and moves like another, and no wiring in `main.lua` to keep in step.

Optional: without a director, `motion()` is simply never consulted.

**Parameters**

- `director` `MotionDirector`: the shared director


[← API Reference](API-Reference)
