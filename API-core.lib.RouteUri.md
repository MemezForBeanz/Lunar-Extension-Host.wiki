# core.lib.RouteUri

Serializer and parser for `lunar://` route URIs.

Route URIs are the mechanism by which extensions and the host address
each other's registered handlers. The scheme is `lunar`; the authority is
`host`, `plugin` or `code`; the path identifies the target and, optionally, an
action sub-path. Query parameters carry arbitrary
string-valued arguments.

**URI form**: `lunar://{host|plugin|code}/{target}[/{action}][?key=value&...]`

`code` addresses the host's code surfaces: `lunar://code/open?path=...&line=...`
opens a file in the Code tab, `lunar://code/problems` shows the Problems tab.

All path segments and parameter names are restricted to letters, digits,
`.`, `_`, and `-`. Parameter values are percent-encoded using standard
RFC-3986 encoding; control characters are rejected in both segments and
decoded parameter values.

### `serialize(route)`

Serialize a route descriptor to a `lunar://` URI string.

**Parameters**

- `route` `table`: route descriptor.
  - `route.kind` `string`: `"host"` or `"plugin"`.
  - `route.target` `string`: target name (letters, digits, `.`, `_`, `-`).
  - `route.action` `string`: optional action sub-path segment.
  - `route.params` `table`: key-value query parameters (values coerced to string).

**Returns**

- `string`: the serialized `lunar://` URI.
- `nil`: on validation error.
- `string`: error message.

### `parse(uri)`

Parse a `lunar://` URI string into a route descriptor table.

Validates the scheme, authority, path segments, and percent-encoding.
Decoded path segments and parameter names must satisfy the same
character restrictions enforced by `serialize`.

**Parameters**

- `uri` `string`: a `lunar://` URI string.

**Returns**

- `table`: route descriptor: `{ kind, target, action, params }`.
  `action` is `nil` when the URI has no action segment.
  `params` is always a table (empty when no query string is present).
- `nil`: on parse or validation error.
- `string`: error message.


[← API Reference](API-Reference)
