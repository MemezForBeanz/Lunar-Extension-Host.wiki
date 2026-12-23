# core.classes.Theme

Active-theme palette registry.

`ThemeManager` publishes the active palette here (or `nil` for the Classic /
no-override theme); the host's reusable widgets (`CheckList`,
`ReorderableList`) read semantic colors from it so the rows they create and
repaint dynamically are themed without any per-extension code.

Palette keys (all `"R G B"` strings): `bg`, `surface`, `text`, `textMuted`,
`accent`, `error`, and the list-oriented aliases `listBg`, `listText`,
`listSelText`.

### `set(palette)`

Publish the active palette or `nil` to revert to Classic (no override).

Called by `ThemeManager` after every theme switch. Widgets that call
`M.color()` will immediately read the new palette on their next repaint.

**Parameters**

- `palette` `table|nil`: Table of `"R G B"` color strings, or `nil` for Classic.

### `get()`

Return the currently active palette, or `nil` when Classic is active.

**Returns**

- `table|nil`: The active palette table, or `nil`.

### `color(key, fallback)`

Return the active palette's color for `key`, or `fallback` when no theme is
active (Classic) or the key is unset.

Fallback values are the widgets' original literals, so Classic renders exactly
as it did before any theme was applied.

**Parameters**

- `key` `string`: Palette color key (e.g. `"bg"`, `"accent"`, `"listSelText"`).
- `fallback`: Value to return when no palette is active or the key is absent.

**Returns**

- `string`: The `"R G B"` color string, or `fallback`.


[← API Reference](API-Reference)
