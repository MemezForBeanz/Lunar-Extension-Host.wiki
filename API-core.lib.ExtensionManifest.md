# core.lib.ExtensionManifest

Extension manifest loader, validator, and merger.

Handles the lifecycle of an extension's `manifest.json` from raw JSON
on disk through to a normalized, validated Lua table used by the host
at runtime.

**Schema versions**: `1` and `2`. Version 2 adds `platforms`. A manifest that
restricts its platforms must say `schema_version: 2`, so a host too old to
understand the restriction rejects the plugin instead of silently loading it.

**Manifest fields** (all optional in the JSON; defaults are derived
from the `defaults` argument):

| Field           | Type         | Notes                                     |
|-----------------|--------------|-------------------------------------------|
| `schema_version`| number       | 1 or 2 (`SCHEMA_VERSION` is the newest)   |
| `id`            | string       | Lowercase, digits, `.`, `_`, `-`          |
| `name`          | string       | Human-readable display name               |
| `version`       | string       | Semver or any non-empty string            |
| `description`   | string       | Optional free-text description            |
| `group`         | string       | Default tab group; `/` nests (`"A/B"`)    |
| `capabilities`  | string array | Declared capability tokens                |
| `provides`      | object       | Sub-arrays: `tabs`, `routes`, `commands`, `settings`, `status`, `language_servers` |
| `platforms`     | string array | Schema 2 only. `windows`, `linux`, `macos`; omitted = all |
| `host_api`      | integer      | Schema 2 only. Oldest host API the extension needs (default 1) |
| `modes`         | string array | Schema 2 only. `gui`, `headless`; omitted = `gui` only. Needs host_api 3 |

### `SCHEMA_VERSION()`

Newest manifest schema this host reads.

### `HOST_API()`

Version of the extension API (`ctx`) this host provides.

Raise it when an
extension-visible API is added, so extensions that need it can say so.

### `PLATFORMS(windows, linux, macos)`

Platform names a manifest may list.

**Parameters**

- `windows`
- `linux`
- `macos`

### `MODES(gui, headless)`

Host modes a manifest may list: the desktop app, or the headless host
(`core.headless`).

An extension that never says `headless` is never loaded there.

**Parameters**

- `gui`
- `headless`

### `hasCapability(manifest, name)`

Capabilities remain extensible strings.

These host services require an
explicit declaration (correctness checks, not a sandbox).

**Parameters**

- `manifest`
- `name`

### `defaultId([value])`

Derive a valid manifest `id` from an arbitrary string.

Lowercases the input, replaces runs of invalid characters with `-`,
strips leading/trailing hyphens, and prepends `"ext-"` if the result
does not start with a letter or digit. Falls back to `"extension"`
when the input is empty or nil.

**Parameters**

- `value` `string`: input string (e.g. an extension or directory name).

**Returns**

- `string`: normalized id matching `^[a-z0-9][a-z0-9._%-]*$`.

### `defaultManifest([defaults])`

Build a default manifest table when no `manifest.json` is present.

Used when an extension directory lacks a manifest file or the file
cannot be read. All fields are set to safe defaults derived from
`defaults`.

**Parameters**

- `defaults` `table`: seed values; recognized keys: `id`, `name`,
  `version`, `description`, `path`, `source`.

**Returns**

- `table`: manifest table with `manifest_source = "implicit"`.

### `validate(manifest[, defaults])`

Validate and normalize a decoded manifest table.

Checks the schema version, normalizes string fields, validates the `id`
character pattern, and normalizes `capabilities` and `provides` arrays.

**Parameters**

- `manifest` `table`: decoded manifest object (e.g. from `cjson.decode`).
- `defaults` `table`: fallback values for missing required fields;
  same keys as `defaultManifest`.

**Returns**

- `table`: normalized manifest table with `manifest_source = "file"`.
- `nil`: on validation error.
- `string`: error message.

### `supports(manifest, os_name)`

Can this extension run on `os_name`?

**Parameters**

- `manifest` `table`: A validated manifest.
- `os_name` `string`: `"windows"`, `"linux"` or `"macos"` (`core.platform.os`).

**Returns**

- `boolean`

### `supportsMode(manifest, mode)`

Can this extension run in host mode `mode`?

**Parameters**

- `manifest` `table`: A validated manifest.
- `mode` `string`: `"gui"` or `"headless"`.

**Returns**

- `boolean`

### `load(path[, defaults])`

Load and validate a manifest from a JSON file on disk.

Returns a default manifest (via `defaultManifest`) when `path` is nil,
empty, or the file cannot be opened.

**Parameters**

- `path` `string`: absolute or relative path to `manifest.json`.
- `defaults` `table`: fallback values forwarded to `validate` /
  `defaultManifest`; same keys as `defaultManifest`.

**Returns**

- `table`: normalized manifest table.
- `nil`: when JSON decoding or schema validation fails.
- `string`: error message.

### `mergeRuntime([manifest[, ext[, defaults]]])`

Merge file-based manifest fields with runtime-declared extension metadata.

Applies overrides from `ext` (id, name, version) onto a shallow copy of
`manifest`, then back-fills any missing fields on `ext` from the merged
result. Also sets `ext.manifest` to the merged table.

Called by the host after loading an extension so that runtime-declared
metadata takes precedence over `manifest.json` values.

**Parameters**

- `manifest` `table`: base manifest table, e.g. from `load`.
- `ext` `table`: extension object; `id`, `name`, `version`, and
  `manifest` fields may be mutated in place.
- `defaults` `table`: forwarded to `defaultManifest` when `manifest` is nil.

**Returns**

- `table`: the merged manifest table (a shallow copy of `manifest`).


[← API Reference](API-Reference)
