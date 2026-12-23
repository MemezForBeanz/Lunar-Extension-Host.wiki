# core.lib.OrgProfile

Organization profiles: which company a Lunar install belongs to, and what that
company configures (its tool group, logo, endpoints, default and locked settings).

Lunar looks the same for every org: a profile doesn't rename or recolour the
app. The org shows up as a tab group holding its pack's tools (`tool_group`,
e.g. "Acme Tools") with a theme-tinted SVG icon, an SVG/PNG logo in the status
bar (optionally selected by theme id or light/dark appearance), and its settings
(which may pick a default theme the pack ships).

A profile is **data only**: a folder holding `profile.json` plus its assets. It
never contains code. Profiles are installed by an administrator (an org's
MSI/deb, or a copy step) into a protected location:

  * Windows: `%ProgramData%\Lunar Extension Host\profiles\<id>\profile.json`
  * Linux:   `/etc/lunar/profiles/<id>/profile.json`

`LUNAR_PROFILE_DIR` adds one more root for development. A user can set that
variable, so profiles found there are **untrusted**: they apply their defaults
but their `locked` list is ignored.

**Selection**, first match wins:

  1. An explicit assignment: `policy.json` (`{ "profile": "<id>" }`) beside the
     trusted `profiles` folder.
  2. The machine's DNS domain matching exactly one profile's `match.domains`
     (exact name or a subdomain of it).
  3. Otherwise the neutral profile (`nil`): plain Lunar, no org settings.

Detection only *chooses configuration*. It authenticates nothing, and since
extensions run unrestricted code it is not a security boundary either; the
protected install location is what keeps a user from replacing an org's policy.
So the trusted root is checked, not assumed: the system folder, `profiles`,
`policy.json`, and everything inside each pack (walked, links refused) must be
changeable by administrators only (`core.platform.admin_only`). On a default
Windows install ordinary users can create folders under `%ProgramData%`, so the
installer must create `Lunar Extension Host` with admin-only access; anything
that fails the check is ignored and reported in the diagnostics.

### `SCHEMA()`

Profile schema version this build understands.

### `validate(data, dir[, opts])`

Check a decoded `profile.json` table and build the profile record.

**Parameters**

- `data` `table`: Decoded JSON.
- `dir` `string`: The pack folder (used to resolve and confine assets).
- `opts` `table`: `{ trusted = bool, fs = table, dir_name = string }`.

**Returns**

- `table`: The profile: `{ id, name, version, update, trusted, dir, domains,
  tool_group, brand = { icon, icon_color, logo }, adopt_theme, settings, locked, retired, legacy_config_dir }`.
  `tool_group` is the tab group the pack's extensions open in (the file's
  `tool_group`, else the profile name).
  `locked` is a set (`key -> true`), empty when the profile is untrusted.
  `retired` maps a setting key to a set of values older builds saved as
  defaults (`retired_defaults` in the file; see `SettingsManager:applyProfile`).
  `legacy_config_dir` is the org's pre-Lunar config folder name, if any.
- `nil`
- `string`: Why the profile was rejected.

### `logoFor(brand, theme_id, is_dark)`

Resolve a logo without ever crossing from a dark theme into a light-only entry.

**Parameters**

- `brand`
- `theme_id`
- `is_dark`

### `load(dir[, opts])`

Load and validate the profile in one pack folder.

**Parameters**

- `dir` `string`: Pack folder (its name must equal the profile id).
- `opts` `table`: `{ trusted = bool, fs = table, dir_name = string }`.

**Returns**

- `table`: The profile (see `validate`).
- `nil`
- `string`: Error.

### `system_dns_domain()`

This machine's DNS domain as the OS reports it, or nil.

**Returns**

- `string|nil`

### `roots([opts])`

The folders profiles are installed into, most trusted first.

**Parameters**

- `opts` `table`: `{ env = function, system_dir = string }` (tests
  override both; by default the system folder comes from `core.platform`:
  `%ProgramData%\Lunar Extension Host` or `/etc/lunar`).

**Returns**

- `table`: List of `{ dir = string, trusted = bool }`.

### `resolve([opts])`

Find the profile this install should use.

**Parameters**

- `opts` `table`: `{ env = function, fs = table, roots = table, domain = string,
  dev_select = string }`. `domain` overrides the system DNS domain (tests,
  diagnostics). `dev_select` picks a profile by id, trusted or not, ahead of
  everything else; main.lua passes it only in a development build.
  `user_select` is the pack the user chose (see step 3 below).
  `"*"` selects all valid packs in `LUNAR_PROFILE_DIR`, sorted by id, as an
  untrusted aggregate with `profiles`, merged defaults and no org identity.

**Returns**

- `table`: The selected profile.
- `nil`: When the install should run neutral.
- `table`: Diagnostics: `{ reason = string, errors = { string, ... },
  warnings = { string, ... }, available = { id, ... }, machine_installed = bool,
  policy = table|nil }`. `reason` is one of
  `"assigned"`, `"domain"`, `"user-selected"`, `"none"`, `"ambiguous"` or
  `"assigned-missing"`.


[← API Reference](API-Reference)
