# core.lib.validate

Thin, defensive wrapper around the `tableshape` schema library.

Provides a single, safe place to validate the shape of data that crosses
a trust boundary: JSON decoded from disk (settings, presets, run index)
or received from the network (backend responses). Validating at the
boundary produces early, descriptive errors instead of mysterious failures
deep in the UI or run store.

**Defensive loading**: if tableshape cannot be loaded this module
degrades to permissive no-ops (`available == false`) so validation
never becomes a hard dependency that breaks a context. Callers can
check `validate.available` when they need to know whether checks are real.

### `available()`

`true` when tableshape is loaded and validation is actually enforced.

### `types()`

The tableshape `types` table, or `nil` when unavailable.

Use this to build shape descriptors, e.g.
`validate.types.shape{ name = validate.types.string }`.

### `check(shape, value)`

Validate a value against a tableshape shape descriptor.

When validation is unavailable (tableshape missing) or no shape is
supplied, the call passes permissively so the caller's normal path is
never blocked.

**Parameters**

- `shape`: a tableshape shape object (from `validate.types`), or `nil` to skip.
- `value`: the value to validate.

**Returns**

- `boolean`: `true` on success.
- `boolean`: `false` on failure.
- `string`: human-readable error message describing the mismatch.

### `assert_valid(shape, value[, label="validation failed"])`

Validate a value and raise a Lua error if it does not conform.

Intended for internal invariants where a violation is a programming bug.
For untrusted input use `check` and handle the error rather than raising.

**Parameters**

- `shape`: a tableshape shape object (from `validate.types`), or `nil` to skip.
- `value`: the value to validate.
- `label` `string`: prefix for the error message.

**Returns**

- the original `value` unchanged (for use in assignments).


[← API Reference](API-Reference)
