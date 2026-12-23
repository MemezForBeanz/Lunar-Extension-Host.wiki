# core.ui.UpdateCheck

Discover published GitHub releases, offer an update, and stage it before exit.

Checks run on the cooperative network scheduler. Downloads run as host-owned
jobs and must pass SHA-256 verification before the installer is launched.

### `core.ui.updatecheck:new(opts)`

Construct with IUP, host, status_bar, app_title, app_version, installed,
platform and launch.

Tests may inject request, download, open_release and exit.

**Parameters**

- `opts`

### `core.ui.updatecheck:install()`

Attach the update icon and periodic background check.

### `core.ui.updatecheck:check()`

Discover updates inside the host's network scheduler.

### `core.ui.updatecheck:startup()`

Check for updates, offering first installation of a known pack on startup.

### `core.ui.updatecheck:checkNow()`

A check requested from the status icon or Check for Updates command.


[← API Reference](API-Reference)
