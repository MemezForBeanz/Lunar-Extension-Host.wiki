# core.ui.ThemeReactor

Shared theme-reactivity registry for paint-time widgets.

A single `ThemeManager` `onApply` subscription repaints every registered
widget instance on a theme switch, and exposes the active theme palette for
paint-time color resolution.

Extracted from the retired canvas-based GradientKit. Currently used by
`core.ui.VectorIcon` to recolor role-bound SVG icons on each theme switch.

**Instance contract**: a registered object `inst` may define
`inst:_onThemeApply()`, which is called once per theme switch after the active
palette has been refreshed.  Read `M.palette()` inside it.  The registry is
**weak-keyed**: destroyed or garbage-collected instances drop out automatically
with no explicit deregistration needed.

**Binding** is idempotent: `M.bindThemeManager(tm)` installs exactly one
`onApply` hook even when called from several modules or multiple times with the
same manager.

### `palette()`

Return the palette from the last applied theme.

A plain table of `"R G B"` string tokens, keyed by palette key name.
Read this at paint time; never cache it across a theme switch.

**Returns**

- `table`: Active palette table (empty before the first theme is applied).

### `pal_get([pal], key, fallback)`

Read a color token from a palette with a fallback (parity with the retired GradientKit).

**Parameters**

- `pal` `table`: Palette table; defaults to the active palette when `nil`.
- `key` `string`: Palette key name.
- `fallback`: Value returned when the key is absent or empty.

**Returns**

- The palette value, or `fallback`.

### `themeManager()`

Return the currently bound `ThemeManager` instance.

**Returns**

- `table|nil`: The `ThemeManager`, or `nil` if none has been bound.

### `register(inst)`

Register a live widget instance in the weak-keyed registry.

The instance's `_onThemeApply()` method (if defined) will be called on each
future theme switch.  Destroyed instances drop out of the registry automatically.

**Parameters**

- `inst`: Object to register.  `nil` is accepted and silently ignored.

**Returns**

- `inst` (pass-through for convenience).

### `themePassDone()`

A theme pass has finished.

Widgets that keep a look of their own, against what a
pass writes or their parents hand down, put it back in `_afterThemePass()`.

### `claim(widget, attrs)`

Claim attributes of a widget for its component: the ThemeManager neither writes them
nor records them as the widget's original look.

`attrs` is a set (`{ BGCOLOR = true }`);
nil releases the widget.

**Parameters**

- `widget`
- `attrs`

### `claimed(widget)`

The attributes claimed on a widget, or nil.

**Parameters**

- `widget`

### `bindThemeManager(tm)`

Install the single `onApply` hook on `tm` (idempotent).

Captures the active palette and repaints every registered instance on each
theme switch.  Safe to call from multiple modules or multiple times.

**Parameters**

- `tm` `table`: `ThemeManager` instance.


[← API Reference](API-Reference)
