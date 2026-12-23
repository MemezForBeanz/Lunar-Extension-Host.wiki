# core.classes.ExtensionManager

Discovers, loads, tracks, and reloads plugin extensions.

Extensions come from an ordered list of **roots**: the built-in plugins
folder, then the selected org pack's `extensions/` folder (main.lua decides
which roots are allowed; a release build only uses protected ones). Before any
of an extension's code runs, its manifest must pass validation, name a
platform this host runs on (`platforms`), need no newer host API than this one
(`host_api`), and use an id no earlier root has already loaded.

Each extension receives the host's `HostAPI` instance as its `ctx`. The
`HostAPI` records exactly what each extension created (tabs, menu items, timers,
settings) and tears it all down on unload via `host:removeOwned(ext)`.

Plugin forms:

  * `<dir>/<name>.lua` — single-file plugin
  * `<dir>/<name>/init.lua` — folder plugin (may ship its own modules in
    subdirectories, required as `"classes.X"`, `"ui.X"`, `"libs.X"`, and native
    C modules in the plugin root or a `native/` subdir)

Each extension gets its own `require` and module cache (`core.lib.ExtensionModules`):
its modules resolve from its own folder whenever it requires them, never collide
with another extension's modules of the same name, and are dropped on unload, so
a reload runs the current code.

### `core.classes.extensionmanager:initialize(roots)`

Create a new ExtensionManager.

**Parameters**

- `roots` `string|table`: One plugins folder, or a list of roots
  `{ dir = string, source = string, create = boolean, trusted_org = boolean }`
  in load order. Only the host sets `trusted_org` for verified pack roots. A root
  with `create = true` is created if missing (the built-in folder); other
  missing roots are skipped.

### `core.classes.extensionmanager:loadAll(ctx)`

Load all plugins found in the plugins directory.

Iterates the directory, reads each manifest, compiles and registers each plugin,
and calls its `register(ctx)` entry point. The `"(No extensions loaded)"`
placeholder in the Extensions menu is created or destroyed here because Win32
menu items do not honor the `VISIBLE` attribute and must be added/removed instead.

**Parameters**

- `ctx` `HostAPI`: The host API context passed to every extension's `register`.

**Returns**

- `number`: Count of extensions successfully loaded.

### `core.classes.extensionmanager:shutdownAll()`

Shut down all loaded extensions and remove everything they added to the host.

Calls each extension's `shutdown()` method, then invokes `ctx:removeOwned(ext)`
to clean up tabs, menu items, timers, and settings. Resets the lazy File/Help
menu separators and restores the "(No extensions loaded)" placeholder.

### `core.classes.extensionmanager:reloadAll(ctx)`

Shut down all loaded extensions then reload them with a fresh context.

Equivalent to `shutdownAll()` followed by `loadAll(ctx)`.

**Parameters**

- `ctx` `HostAPI`: The host API context passed to every extension after reload.

**Returns**

- `number`: Count of extensions successfully loaded after reload.


[← API Reference](API-Reference)
