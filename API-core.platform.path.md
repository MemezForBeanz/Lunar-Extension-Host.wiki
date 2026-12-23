# core.platform.path

Path helpers for one operating system's rules.

`core.platform` exposes the instance for the running OS as `platform.path`.
`path.new{ windows = bool }` builds either flavour, so both rule sets can be
tested on any machine.

Windows rules: `\` is the separator but `/` is accepted on input; names
compare case-insensitively; `C:\`, `\\server\share` and `\\?\` prefixes are
roots. POSIX rules: `/` only; case-sensitive.

### `new(opts)`

Build a path helper.

**Parameters**

- `opts` `table`: `{ windows = boolean }`.

**Returns**

- `table`: A helper with `sep`, `join`, `normalize`, `dirname`,
  `basename`, `is_absolute`, `same` and `split_ext`.

### `Path:is_absolute(p)`

Is `p` absolute (names one fixed place)?

On Windows, `C:foo` (drive-relative) and `\foo` (current drive's root) are
not absolute.

**Parameters**

- `p` `string`

**Returns**

- `boolean`

### `Path:normalize(p)`

Clean a path: native separators, no repeated separators, no `.` segments,
`..` resolved where it can be (kept when there is nothing to resolve it
against, e.g.

`..\x` or `C:..\x`). The root is never touched.

Extended-length paths (`\\?\...`) are returned unchanged: Windows itself does
no `.`/`..` processing on them, so neither do we.

**Parameters**

- `p` `string`

**Returns**

- `string`

### `Path:join(...)`

Join segments, then normalize.

An absolute segment restarts the path. On
Windows, a drive-relative segment (`D:x`) restarts it unless it names the
same drive, and a rooted segment (`\x`) keeps the current drive.

**Parameters**

- `...` `string`: Segments; nil and "" are skipped.

**Returns**

- `string`

### `Path:dirname(p)`

The folder part of `p` (`"."` when there is none).

**Parameters**

- `p` `string`

**Returns**

- `string`

### `Path:basename(p)`

The last component of `p`.

**Parameters**

- `p` `string`

**Returns**

- `string`

### `Path:split_ext(p)`

Split `p` into the part before its extension and the extension (with dot).

**Parameters**

- `p` `string`

**Returns**

- `string`
- `string`: Extension such as `".lua"`, or `""`.

### `Path:same(a, b)`

Do two paths name the same location (after normalizing; case-insensitive
on Windows)?

**Parameters**

- `a` `string`
- `b` `string`

**Returns**

- `boolean`


[← API Reference](API-Reference)
