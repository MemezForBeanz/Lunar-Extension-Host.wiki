# lib.utf16

The byte length and UTF-16 unit count of the character that starts at byte index i
(1-based, i <= #s).

### `is_ascii(s)`

True when the string has no byte >= 0x80 (a position in it is the same in both units).

**Parameters**

- `s`

### `to_units(s, b)`

UTF-16 units in the first b bytes of s.

A b inside a character counts only the whole
characters before it.

**Parameters**

- `s`
- `b`

### `units(s)`

UTF-16 units in the whole string.

**Parameters**

- `s`

### `to_bytes(s, u)`

The byte offset after the first u units of s, clamped to 0 and #s.

A u that falls
between the two units of a surrogate pair gives the byte offset of the pair's start
(the caret and selection can sit at a pair's edges only).

**Parameters**

- `s`
- `u`

### `snap(s, b)`

The nearest character boundary at or before byte offset b.

**Parameters**

- `s`
- `b`

### `prev(s, b)`

The character boundary before byte offset b (b is a boundary).

**Parameters**

- `s`
- `b`

### `next(s, b)`

The character boundary after byte offset b (b is a boundary).

**Parameters**

- `s`
- `b`


[← API Reference](API-Reference)
