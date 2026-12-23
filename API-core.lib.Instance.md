# core.lib.Instance

One running copy per user, and a way for a second launch to talk to it.

The first process takes a name. A later launch finds the name taken, sends one line
to the holder and exits, so the Lunar shortcut brings a hidden window back instead of
starting a second app. The desktop app and the background service each hold their own
name, so either can run without the other.

Windows uses a mutex and a named pipe; POSIX uses a socket in the user's runtime
folder, whose successful bind is the claim. Both are polled from a timer: nothing
here starts a thread, so messages arrive on the UI or event loop like any other work.

Names include a hash of the settings folder, so a test run or a second profile with
its own folder is a separate app.

### `key(text)`

A stable, filename-safe key for a scope such as a settings folder (FNV-1a).

**Parameters**

- `text` `string`

**Returns**

- `string`: eight hex digits

### `lines(text)`

Split what a connection delivered into lines, dropping blanks and overlong ones.

**Parameters**

- `text` `string`

**Returns**

- `table`: lines

### `acquire(name)`

Try to become the running copy.

**Parameters**

- `name` `string`: letters, digits and dashes: `"app-" .. M.key(folder)`

**Returns**

- `table`: an instance with `poll()` and `release()`
- `boolean`: false when another copy holds the name
- `nil`
- `string`: why it could not tell; the caller should carry on alone

### `send(name, line)`

Send one line to the running copy.

**Parameters**

- `name` `string`
- `line` `string`

**Returns**

- `boolean`: true
- `nil`
- `string`: why

### `poll()`

Lines that arrived since the last call.

Never blocks.

**Returns**

- `table`: lines

### `release()`

Give the name up.


[← API Reference](API-Reference)
