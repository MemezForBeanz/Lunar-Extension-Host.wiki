# core.ui.AppearanceSettings

The host's own "Appearance" settings section: palette, light or dark, and motion.

The palette selector stays in sync with the top-bar Theme menu (both come from
`ThemeManager`), and the Dark mode toggle with the moon button: all three follow
whatever theme is on screen. A setting the org profile locks shows greyed out with a note,
and a change is applied only when the write succeeded.

### `SPEEDS(1x (default), 2x (slower))`

Motion speed choices, as shown and as `motion_scale` values.

**Parameters**

- `1x (default)`
- `2x (slower)`

### `speed_index(scale)`

The list position (1-based) of the choice nearest `scale`; 1x when unset.

**Parameters**

- `scale` `number|string|nil`

**Returns**

- `number`

### `transition_choices()`

Tab transition choices: "Theme default", then every kind core.lib.PageTransitions
knows (the built-in ones and those extensions registered), as `{ labels, values }`.

### `renderer_for(value)`

The renderer choice for the `hardware_acceleration` setting: "auto" (hardware first,
WARP if it cannot start) when on or unset, "warp" when off.

LUNAR_RENDERER overrides both.

**Parameters**

- `value` `any`: the setting

**Returns**

- `string`

### `getenv()`

The renderer the environment forces (`LUNAR_RENDERER`), or nil.

The host then ignores
the preference, so the setting can't change anything. Any non-empty value counts, as
it does in the host (lunarimgui.cpp checks only that the variable is non-empty).
`getenv` is for specs.

### `renderer_supported()`

Can the host choose its renderer?

The D3D11 host can; the SDL host has one renderer.

### `apply_renderer(value, apply)`

Request a renderer preference.

A live reset, when needed, finishes at the next frame.

**Parameters**

- `value`
- `apply`

**Returns**

- `boolean`: whether the host accepted the request
- `boolean`: whether the reset is pending

### `register(opts)`

Build the section and register it with the host.

**Parameters**

- `opts` `table`
  - `opts.iup` `table`: the IUP binding
  - `opts.settings` `table`: the `SettingsManager`
  - `opts.host` `table`: the `HostAPI` (for `addSettings`)
  - `opts.theme_manager` `table`: the `ThemeManager` (for its dropdown)
  - `opts.motion` `table`: the `MotionDirector`
  - `opts.system_theme` `table`: the `core.lib.SystemTheme` ("Match system theme")
  - `opts.org_name` `string`: shown on locked settings ("Managed by ...")


[← API Reference](API-Reference)
