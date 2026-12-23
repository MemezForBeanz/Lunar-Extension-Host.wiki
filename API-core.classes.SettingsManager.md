# core.classes.SettingsManager

Manages persistent application settings in `settings.json` under the per-user config folder (`%APPDATA%\Lunar Extension Host`, `~/.config/lunar`).

A value comes from the first of these layers that has one:

  1. **Locked** by the org profile (`applyProfile`). `set` refuses these keys.
  2. **User**: anything the user (or an extension) set, and everything loaded
     from `settings.json`. Only this layer is saved.
  3. **Org defaults** from the profile.
  4. **Built-in defaults** (`DEFAULTS` below).

Keys outside `DEFAULTS` are kept, so extension settings survive a restart.
One-time migrations carry legacy `onboarding_*` flags over to `welcome_tour_*`,
and the org profile may retire defaults older builds saved (see applyProfile).

### `core.classes.settingsmanager:initialize([opts])`

Create a new SettingsManager and initialize storage paths.

Locates (or creates) the per-user config directory and seeds the in-memory
store with default values. Call `load()` to overlay saved values from disk.

When the config folder doesn't exist yet and `opts.legacy_dir_name` names a
sibling folder that does (the org's pre-Lunar build; see the profile's
`legacy_config_dir`), that folder is **copied** to the new location. Copied,
not moved, so the old build on the same machine keeps its settings. If the copy
fails, this session keeps using the old folder (`migration_complete` is false)
and the next launch tries again.

**Parameters**

- `opts` `table`: `{ legacy_dir_name = string }`.

### `core.classes.settingsmanager:getConfigDir()`

Return the per-user config directory (`%APPDATA%\Lunar Extension Host`, `~/.config/lunar`).

Stable across runs and independent of the process working directory. Useful for
storing extension-specific data alongside the main settings file.

**Returns**

- `string`: Absolute path to the config directory.

### `core.classes.settingsmanager:load()`

Load saved settings from `settings.json` into the user layer.

Every key in the file is kept (extension settings included). Applies one-time
legacy migrations and re-saves when one was performed.

### `core.classes.settingsmanager:save()`

Write the user layer to `settings.json`.

Writes a temporary file and swaps it in with a single replace, so a crash or a
full disk can't leave a truncated or missing settings file; on failure the old
file is untouched. Returns false if the write failed.

**Returns**

- `boolean`: Whether the settings were written.

### `core.classes.settingsmanager:get(key)`

Get the value of a setting by key.

Locked org value, else the user's value, else the org default, else the
built-in default. Returns `nil` for an unknown key that was never set.

**Parameters**

- `key` `string`: Setting key (e.g. `"theme"`).

**Returns**

- The current value of the setting (type depends on the key).

### `core.classes.settingsmanager:set(key, value)`

Set the value of a setting by key (in-memory only).

Call `save()` afterward to persist the change to disk. A key locked by the org
profile is refused.

**Parameters**

- `key` `string`: Setting key.
- `value`: New value for the setting.

**Returns**

- `boolean`: `true` when the value was set.
- `boolean`: `false` when the key is locked.
- `string`: `"locked"`.

### `core.classes.settingsmanager:applyProfile([profile])`

Apply an org profile (see `core.lib.OrgProfile`), or `nil` to run neutral.

Its `settings` become org defaults and its `locked` keys override the user.
When the settings file predates Lunar, user values the profile lists in
`retired` (defaults older builds saved, not choices the user made) are dropped
and the file is saved, so the org default applies. That happens once, the first
time a retiring profile is applied and the save succeeds; until then the file
keeps `pending_retirement`, so a launch without the pack doesn't lose it.

**Parameters**

- `profile` `table`: A profile from `OrgProfile.resolve`.

### `core.classes.settingsmanager:adoptProfileTheme(profile)`

Adopt an opted-in pack default once per theme value; later user picks survive.

A failed save restores the user layer and marker so the next run can retry.

**Parameters**

- `profile`

### `core.classes.settingsmanager:getProfile()`

The applied org profile, or `nil` when running neutral.

**Returns**

- `table|nil`

### `core.classes.settingsmanager:isLocked(key)`

Whether the org profile locks `key`, so the UI can show it as managed.

**Parameters**

- `key` `string`: Setting key.

**Returns**

- `boolean`


[← API Reference](API-Reference)
