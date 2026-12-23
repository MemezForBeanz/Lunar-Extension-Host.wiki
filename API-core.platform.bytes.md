# core.platform.bytes

Bulk byte work: comparing long texts, scanning for non-ASCII bytes and byte arrays that
grow in the middle.

The C library does it where there is an FFI; the Lua versions below
answer the same where there is none.

### `common_ends(a, b)`

How many bytes two strings share at the start, and then at the end (never overlapping).

**Parameters**

- `a`
- `b`

### `find_high(s, i)`

The index of the first byte >= 0x80 at or after index i, or nil (four bytes at a time).

**Parameters**

- `s`
- `i`

### `array(room)`

A zeroed byte array, indexed from 0.

**Parameters**

- `room`

### `fill(array, at, count, value)`

Set `count` bytes from `at`.

**Parameters**

- `array`
- `at`
- `count`
- `value`

### `splice(array, room, len, at, removed, added)`

Replace `removed` of an array's `len` bytes at `at` with `added` zeros.

**Parameters**

- `array`
- `room`
- `len`
- `at`
- `removed`
- `added`

**Returns**

- `cdata`: the array, a larger one when it had no room
- `number`: its room


[← API Reference](API-Reference)
