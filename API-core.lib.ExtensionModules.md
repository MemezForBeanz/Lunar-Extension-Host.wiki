# core.lib.ExtensionModules

A private module cache and `require` for one extension.

Folder extensions ship their own modules (`classes.X`, `ui.X`, `libs.X`,
native `.dll`/`.so` modules in the folder or `native/`). If those went through
the global `require`, two extensions that both ship `classes.Util` would share
whichever loaded first, and a reload would keep running the old code from
`package.loaded`. Instead each extension gets:

  * its own `require`, which resolves names inside the extension's folder
    first, at any time (also from callbacks long after loading), and falls back
    to the host's `require` for everything else (`iup`, `cjson`, `core.*`, ...);
  * its own cache of those modules, dropped with the extension on unload.

The extension's chunks run in an environment that reads and writes globals
straight through to `_G`, so global behaviour is unchanged; only `require` (and
`package.loaded` lookups through it) are per extension.

As a safety net, `track_global(fn)` records `package.loaded` keys that appear
while the extension loads; `unload()` removes the ones whose files live inside
the extension's folder (an extension that called the global `require` itself).

### `new(dir)`

Create the module scope for an extension rooted at `dir`.

**Parameters**

- `dir` `string`: The extension's folder.

**Returns**

- `table`: scope with `require`, `env`, `loadfile`, `track_global`, `unload`

### `loadfile(file)`

Compile a Lua file of this extension so that it runs in the extension's environment.

**Parameters**

- `file` `string`

**Returns**

- `function|nil`: chunk
- `string|nil`: error

### `require(name)`

`require` as seen by the extension: its own folder first, then the host's.

**Parameters**

- `name` `string`

**Returns**

- the module value

### `track_global(fn)`

Run `fn(...)` and record the `package.loaded` keys that appear meanwhile.

**Parameters**

- `fn` `function`

**Returns**

- whatever `fn` returns (errors propagate)

### `unload()`

Drop this extension's modules: its private cache, and any `package.loaded`
entry it added whose file lives inside its folder.

Shared host modules that it
happened to load first (`copas`, `date`, ...) stay loaded.

**Returns**

- `table`: names removed from `package.loaded`


[← API Reference](API-Reference)
