# core.lib.SystemTheme

"Match system theme": follow the operating system's light/dark mode.

While `theme_follow_system` is on, Lunar shows the user's light theme
(`theme_light`) when the system is in light mode and their dark theme
(`theme_dark`) when it is in dark mode, re-checking every few seconds so a
change in Windows' app mode or the desktop's color scheme carries over live.

Choosing a palette while matching (the Settings selector or the Theme menu) sets
the theme for the current mode and its other half for the other mode, so there
is one selector rather than two. Flipping the mode by hand (the moon button or
the Dark mode toggle) turns matching off: the user has overruled the system.
An org profile that locks `theme` also locks this: the profile's theme wins.

The system is asked through `core.platform.system_dark()`: Windows'
AppsUseLightTheme, and on Linux the XDG portal / GNOME color scheme / GTK theme
name. When it can't tell (nil), the current theme stays. Where asking means
running programs (Linux), the timer uses `system_dark_probe` instead, which
never blocks the UI: one probe at a time, advanced on each tick.

An org profile may also lock `theme_light` or `theme_dark` on their own; a
pick for a locked mode is refused, and the selector snaps back.

### `core.lib.systemtheme:new(opts)`

Create the controller.

**Parameters**

- `opts` `table`
  - `opts.settings` `table`: the `SettingsManager`
  - `opts.theme_manager` `table`: the `ThemeManager`
  - `opts.system_dark` `function`: `fn() -> true|false|nil` (`core.platform.system_dark`)
  - `opts.system_dark_probe` `function`: `fn() -> probe|nil`, a non-blocking
  query with `poll() -> done, dark` and `cancel()` (`core.platform.system_dark_probe`)
  - `opts.iup`: the IUP binding, for the polling timer (`start`)
  - `opts.interval_ms` `number`: how often to re-check the system

**Returns**

- `SystemTheme`

### `core.lib.systemtheme:enabled()`

Is matching on (and allowed)?

**Returns**

- `boolean`

### `core.lib.systemtheme:available()`

Can the user turn matching on?

False when an org profile locks the theme.

**Returns**

- `boolean`

### `core.lib.systemtheme:themeFor(dark)`

The theme id to show in a mode.

**Parameters**

- `dark` `boolean`

**Returns**

- `string`

### `core.lib.systemtheme:sync([force])`

Ask the system and apply the matching theme if the mode changed (or `force`).

**Parameters**

- `force` `boolean`: apply even if the mode is the one last seen

**Returns**

- `boolean`: true when a theme was applied

### `core.lib.systemtheme:tick()`

One timer tick: with a non-blocking probe, start one or advance the one in
flight and act on its answer; otherwise `sync()`.

**Returns**

- `boolean`: true when a theme was applied

### `core.lib.systemtheme:setEnabled(on)`

Turn matching on or off (the Settings toggle).

Turning it on applies the
system's mode at once; the current theme becomes the starting choice for
its mode, so turning it on never surprises the user with a theme they never picked.

**Parameters**

- `on` `boolean`

**Returns**

- `boolean`: false when the setting is locked or couldn't be saved

### `core.lib.systemtheme:choose(id)`

A theme the user picked (Settings selector or Theme menu).

While matching,
it becomes the theme for the current mode; otherwise it is simply applied.

**Parameters**

- `id` `string`

**Returns**

- `boolean`: false when the pick was refused (that mode's theme is locked)

### `core.lib.systemtheme:switchMode(id)`

The user flipped the mode by hand.

That overrules the system, so matching stops.

**Parameters**

- `id` `string`: the theme for the mode they asked for

**Returns**

- `boolean`: false when the theme is locked

### `core.lib.systemtheme:start()`

Start re-checking the system every `interval_ms` (needs `opts.iup`).

The
check is skipped entirely while matching is off.

### `core.lib.systemtheme.PROBE_TICK_MS()`

How often a probe in flight is advanced, in milliseconds.

### `core.lib.systemtheme:stop()`

Stop the timer (and any probe in flight).


[← API Reference](API-Reference)
