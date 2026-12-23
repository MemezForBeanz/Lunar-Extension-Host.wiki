# core.lib.machine

Per-machine identity resolver for run records and backend attribution.

Produces a small, stable identity block describing the host that produced
a build run: `{ hostname, user, ipv4, machine_id }`. The backend and local
history use this to attribute runs to a specific machine/operator without
any login, password, or token -- it is descriptive metadata, not
authentication.

Design rules:

* No new dependencies: hostname and user come from environment variables;
  IPv4 is resolved via the vendored luasocket (`socket.dns`); `machine_id`
  is a UUID generated once and persisted via SettingsManager so it is
  stable across restarts on the same install.
* Never raises: every lookup is guarded so a missing socket module, a DNS
  failure, or an absent settings manager degrades to a `nil` field rather
  than breaking a build or the UI.
* Resolved once and cached: identity does not change during a process.

### `identify([settings_mgr])`

Resolve and return the machine identity record.

The result is cached after the first call; subsequent calls return the
same table without any further resolution.

**Parameters**

- `settings_mgr` `table`: a SettingsManager instance with `get`, `set`,
  and `save` methods. When provided, `machine_id` is persisted and remains
  stable across restarts. When omitted a transient UUID is generated.

**Returns**

- `table`: identity record with fields: `hostname` (string|nil),
  `user` (string|nil), `ipv4` (string|nil), `machine_id` (string).

### `new_id()`

Generate a new random RFC-4122-style v4 UUID string.

Pure Lua; useful when a one-off identifier is needed outside the
machine identity context.

**Returns**

- `string`: UUID string in the form `xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx`.


[← API Reference](API-Reference)
