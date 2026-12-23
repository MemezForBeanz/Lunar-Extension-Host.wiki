# core.ui.BackgroundWindow

Keeps Lunar running after its window closes, and brings the window back.

Closing the window hides it and leaves a tray icon, so timers, jobs and extensions carry
on and the next launch is instant: the Lunar shortcut starts a process that finds this
one through `core.lib.Instance`, sends `show` and exits. Quit, from the tray or the
command palette, is the only thing that ends the app.

The background service is a separate process. It is what keeps headless extensions
running with no desktop app at all; see `core.lib.Service`.

### `instanceName()`

The instance name for this settings folder.

### `claim()`

Claim the app, or hand over to the copy already running.

**Returns**

- `table`: the instance, or nil when single-instance is unavailable
- `boolean`: false when another copy took over: exit now

### `install(opts)`

Take over the window's close button and start listening for later launches.

**Parameters**

- `opts` `table`
  - `opts.iup` `table`: the IUP binding
  - `opts.dialog` `userdata`: the main window
  - `opts.settings` `table`: the `SettingsManager`
  - `opts.host` `table`: the `HostAPI`
  - `opts.instance` `table`: what `M.claim` returned
  - `opts.icon` `string`: the tray icon's image name
  - `opts.packaged` `boolean`: an installed copy turns the service on by default
  - `opts.panel` `table`: what `M.registerSettings` returned

**Returns**

- `table`: `show()`, `hide()`, `quit()`, `hidden()`

### `registerSettings(opts)`

The Background section of Settings.

Call it while the window is unmapped, like the host's
other sections, and pass the result to `M.install`.

**Parameters**

- `opts` `table`: `iup`, `settings`, `host`

**Returns**

- `table`: `status` and `section`


[← API Reference](API-Reference)
