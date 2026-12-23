# core.lib.Service

The background service: the headless host, run for this user without a console.

It starts at sign-in and keeps a user's headless extensions running whether or not the
window is open. The desktop app finds it through `endpoint.json`, so a local library
needs no address or token typed in.

    lunar-cli service run         run in this process
    lunar-cli service install     start at sign-in
    lunar-cli service uninstall   stop starting at sign-in
    lunar-cli service start       start it now, detached
    lunar-cli service stop        ask it to stop
    lunar-cli service status      say what it is doing

On Windows the sign-in entry runs `Lunar.exe --service run`, because the app is a
windowed program and LunarCLI would open a console at every sign-in. On Linux it is a
systemd user unit. See docs/headless.md for running one machine-wide.

Everything lives in `<cache dir>/service`: `service.json` (optional settings), `tokens`,
`endpoint.json`, and `state/` for extension databases.

### `dir()`

The folder the service keeps everything in.

### `randomToken()`

Random text for a token, from the OS generator.

**Returns**

- `string`: hex
- `nil`
- `string`: why

### `localToken()`

The token this user's desktop signs in with, created on first use.

**Returns**

- `string`: the token
- `nil`
- `string`: why

### `config()`

Settings the owner may have put in `service.json`, over the defaults.

**Returns**

- `table`: `listen`, `dev`, `extensions`, `pack`, `require`, `stop_grace`

### `headlessOptions(config)`

The options `core.headless` should run with.

**Parameters**

- `config` `table`: from `M.config`

**Returns**

- `table`: headless options

### `endpointFor(listen, tls)`

What `endpoint.json` says: how a desktop reaches the running service.

**Parameters**

- `listen` `string`: `host:port`
- `tls` `boolean`

**Returns**

- `table`

### `endpoint()`

Where to find a running service, or nil when none is running.

**Returns**

- `table`: `url`, `token`
- `nil`

### `running()`

Is a service running for this user?

### `stop()`

Ask the running service to stop.

**Returns**

- `boolean`: true
- `nil`
- `string`: why

### `command()`

The program the sign-in entry and `service start` run, with its arguments.

**Returns**

- `string`: program
- `string`: arguments

### `unitText(program, arguments[, target])`

A systemd unit for this service.

**Parameters**

- `program` `string`
- `arguments` `string`
- `target` `string`: `default.target` for a user unit

**Returns**

- `string`

### `installed()`

Does the service start at sign-in?

### `install()`

Start at sign-in, for this user.

**Returns**

- `boolean`: true
- `nil`
- `string`: why

### `uninstall()`

Stop starting at sign-in.

A running service keeps running.

**Returns**

- `boolean`: true
- `nil`
- `string`: why

### `start()`

Start the service now, detached from this process.

**Returns**

- `boolean`: true
- `nil`
- `string`: why

### `run()`

Run the service in this process until it is told to stop.

**Returns**

- `integer`: exit code


[← API Reference](API-Reference)
