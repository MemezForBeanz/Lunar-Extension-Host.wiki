# core.lsp.Discover

Find a language server the machine already has.

Lunar does not download servers. A server is found, in this order:

  1. the path the user set in Settings (it must exist, or that is the answer:
     a wrong setting is reported, not silently skipped);
  2. a copy shipped inside Lunar's own folder (`servers/<dir>/`), which is as
     trusted as the rest of the install;
  3. the system `PATH`.

The result always says where it looked, so the UI can tell the user plainly
that nothing was found and what would fix it.

### `onPath(names[, opts])`

Search a `PATH`-style list for the first of `names`.

**Parameters**

- `names` `{string,...}`: executable names, without extension
- `opts` `table`: `path`, `pathext`, `windows`, `exists` (for tests)

**Returns**

- `string|nil`: the full path

### `find(spec, opts)`

Find a server.

**Parameters**

- `spec` `table`
  - `spec.label` `string`: what to call the server, e.g. `"clangd"`
  - `spec.names` `{string,...}`: executable names to look for
  - `spec.configured` `string`: the path from Settings, if the user set one
  - `spec.bundled` `{string,...}`: files to try under Lunar's own folder,
  relative to `spec.app_dir`
  - `spec.app_dir` `string`: Lunar's install folder
  - `spec.install` `string`: how to get the server, appended to the
  not-found message
- `opts` `table`: as for `onPath`

**Returns**

- `string`: the executable
- `string`: where it came from: `"settings"`, `"bundled"` or `"path"`
- `nil`
- `string`: a sentence the UI can show as it is


[← API Reference](API-Reference)
