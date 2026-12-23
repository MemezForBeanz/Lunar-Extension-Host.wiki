# lib.LunarShell

Lunar's prompt commands.

No widgets, shell expansion, or process creation here.

### `Shell.parse(text, partial)`

Quotes group arguments; backslashes in Windows paths stay literal.

**Parameters**

- `text`
- `partial`

### `Shell:execute(text)`

Return an action or an argv tail.

The executable is never supplied by input.

**Parameters**

- `text`

### `Shell:complete(text, caret, paths)`

Complete at the caret; `paths(prefix)` supplies file candidates without I/O here.

**Parameters**

- `text`
- `caret`
- `paths`

### `Shell.reference(text)`

File references use one-based display positions, including Windows drive paths.

**Parameters**

- `text`


[← API Reference](API-Reference)
