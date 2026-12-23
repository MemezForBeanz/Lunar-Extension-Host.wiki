# core.lib.async

Cooperative async bridge for the host and every extension.

Wraps lunarmodules/copas so network I/O yields cooperatively instead of
blocking the IUP main loop. copas is single-threaded and cooperative: tasks are
resumed synchronously on the main thread whenever `pump()` (copas.step) is
called from an IUP timer, so it is SAFE to touch IUP widgets from inside a task
-- no cross-thread marshalling is required.

### What this can and cannot make async

copas schedules coroutines around NON-BLOCKING SOCKETS. It makes socket work
(HTTP, TCP connects) yield. It does **nothing** for blocking file I/O: an
`io.open` on an unreachable UNC path stalls the whole scheduler and the UI
along with it, because the OS call never returns control to Lua. That is why
`probeTcp` exists -- reachability is settled over a socket (async, bounded)
*before* any file on the share is touched.

When copas is unavailable (`M.available == false`) `run()` degrades to a plain
synchronous call, preserving the old blocking behaviour rather than failing.

### `available()`

True when the copas scheduler and its HTTP transport are both usable.

### `http()`

copas's non-blocking `socket.http`-compatible transport, or `nil`.

It does not
check the server's host name; extensions should use `ctx:http` (`core.lib.http`).

### `run(fn[, cb])`

Schedule `fn` as a copas task; `cb(ok, ...)` receives the pcall result.

IMPORTANT: `copas.addthread` runs the task body IMMEDIATELY (synchronously, up
to its first socket yield) -- it does NOT wait for the next `pump()`. Transports
decide between the async and blocking paths by inspecting `copas.running`, so
that flag MUST already be true when addthread fires, or the first leg of the
request runs on the blocking path and freezes the UI anyway. It is raised here
and only lowered in `pump()` once every task has drained.

**Parameters**

- `fn` `function`: work to run
- `cb` `function`: completion callback

**Returns**

- `boolean`: true when scheduled asynchronously, false when run inline

### `step([timeout=0])`

Run the scheduler once, waiting up to `timeout` seconds for socket activity.

The headless loop (`core.lib.EventLoop`) uses this so an idle host sleeps in
`select` instead of spinning; the GUI uses `pump` (no wait).

**Parameters**

- `timeout` `number`: seconds

**Returns**

- `boolean`: true while work remains

### `pump()`

Pump the scheduler once, non-blocking.

**Returns**

- `boolean`: true while work remains (keep the pump timer running)

### `sleep(sec)`

Cooperative sleep, for use *inside* a task.

No-op outside the scheduler.

**Parameters**

- `sec`

### `probeTcp(host, port[, timeout=1.5])`

Can we open a TCP connection to `host:port` within `timeout` seconds?

Call this INSIDE a task (see `run`): the connect yields to the pump instead of
blocking. Its purpose is to answer "is this server there at all?" cheaply and
with a bound we control, so callers can skip work that would otherwise hang on
an unreachable host for the OS's own (much longer, unconfigurable) timeout.

**Parameters**

- `host` `string`: hostname or IP
- `port` `number`: TCP port
- `timeout` `number`: seconds

**Returns**

- `boolean`: reachable
- `string|nil`: failure reason when not reachable

### `uncHost(path)`

Extract the host portion of a UNC path (`\\server\share\...` -> `server`).

Returns nil for anything that is not a UNC path.

**Parameters**

- `path`


[← API Reference](API-Reference)
