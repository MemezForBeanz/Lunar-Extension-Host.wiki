# lib.PackSource

Locations supported by organization pack publishers.

### `parse(value)`

Parse a pack source: a UNC folder (`\\server\share\path`) or an HTTPS URL.

**Parameters**

- `value` `string`: the source as written in profile.json or typed by the user.

**Returns**

- `table`: `{ location, separator, server }` (`server` only for UNC), normalized
  without a trailing separator.
- `nil`: when the value is not a supported, well-formed source.


[← API Reference](API-Reference)
