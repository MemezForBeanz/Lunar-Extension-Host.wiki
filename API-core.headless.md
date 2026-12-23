# core.headless

Headless Lunar: the extension host without a window.

Loads the same extensions the desktop app does (the built-in folder, then the
selected org pack's `extensions/`), but only those whose manifest lists the
`headless` mode, and runs them on a `core.lib.EventLoop` instead of IUP. It is
what runs on a server: an extension adds timers, jobs, HTTP calls and, later,
HTTP routes, and the loop drives them until the process is told to stop.

    lunar-cli --headless [--pack ID] [--dev] [--extensions DIR]...
                         [--until-idle] [--for SECONDS] [--log-level LEVEL]
                         [--require ID]... [--stop-grace SECONDS]

`--pack ID` must name an installed, trusted org pack, unless `--dev` is given;
`--dev` also accepts `--extensions DIR` (an extra extension folder, for
developing an extension without installing it). Without `--pack` the profile
is chosen the way the desktop app chooses it.

`--require ID` makes startup fail unless extension `ID` loaded: a service that
exists to run one extension should not sit there running nothing.

Stopping: the C launcher turns SIGTERM / SIGINT (Ctrl+C, a console close on
Windows) into `LUNAR_STOP_REQUESTED()`; the loop checks it every turn. Then
`ctx:isStopping()` turns true, timers are disarmed and running jobs get
`--stop-grace` seconds (default 60) to finish; then every extension's
`shutdown()` runs and its timers and remaining jobs are cleaned up.

### `boot(opts)`

Build the host: settings, event loop, HostAPI, extensions loaded and ready.

**Parameters**

- `opts` `table`: parsed options (plus, for tests, `profile`, `roots`, `loop`)

**Returns**

- `table`: `{ host, extensions, loop, profile, log }`
- `nil`
- `string`: error

### `run(app, opts)`

Run the host until stopped.

Returns why the loop ended.

**Parameters**

- `app` `table`: the table `boot` returned
- `opts` `table`: parsed options

**Returns**

- `string`: `"stopped"`, `"idle"` or `"deadline"`


[← API Reference](API-Reference)
