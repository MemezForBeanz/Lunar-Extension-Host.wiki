# core.lib.NativeStatus

Which optional native pieces loaded, for the startup log and Help > Window
Diagnostics.

Each of these has a fallback, and the callers load them with `pcall(require)`
on purpose so a missing one never stops Lunar. The cost is that a broken
binding fails silently: theming gets slower, icons turn into text, folder scans
drop to pure Lua, and nothing says why. This names what is on and what is off.

### `MODULES({, what)`

The optional native modules, in report order.

`windows` marks the ones that
only exist on Windows, which are "n/a" rather than "off" elsewhere.

**Parameters**

- `{`
- `what`

### `probe(require_fn, is_windows)`

Try to load each module.

**Parameters**

- `require_fn` `function`: `require`, or a stand-in in specs
- `is_windows` `boolean`

**Returns**

- `table`: `{ { name, what, state = "on"|"off"|"n/a", err } }`

### `summary(rows[, theme])`

One log line: what's on, then what's off.

Off entries are the news.

**Parameters**

- `rows` `table`: from `probe`
- `theme` `table`: `ThemeManager:fastPaths()`

**Returns**

- `string`
- `boolean`: true when something that should be there is off

### `lines(rows[, theme])`

Report lines for Help > Window Diagnostics.

**Parameters**

- `rows` `table`: from `probe`
- `theme` `table`: `ThemeManager:fastPaths()`

**Returns**

- `table`: lines


[← API Reference](API-Reference)
