# core.lib.ProcessJob

Run a tool as a job that streams JSON-lines events (the engine protocol).

The tool writes one JSON object per line to **stdout**. Everything on
**stderr** is diagnostics: passed to `on_stderr` line by line and kept (the
tail) for the final report, never parsed. So a Python warning or a traceback
can't corrupt the protocol.

**Protocol v1.** Every stdout line is an object with `v = 1` and a `type`:

  * `progress` - `{ step, done, total, message }` (all optional but `type`)
  * `log`      - `{ level, message }`
  * `item`     - one unit of work changing state (`{ id, state, ... }`)
  * `result`   - the final outcome: `{ ok = true|false, summary, data }`
  * `error`    - a failure the tool caught: `{ message, code }`

JSON `null` arrives as `cjson.null`, not `nil`. Lines that aren't valid
protocol, or are longer than `max_line` bytes, are counted, reported through
`on_protocol_error` and skipped.

**Success is explicit.** A job is `"ok"` only when the tool exits with code 0
*and* reported a `result` with `ok = true`. Exit code 0 alone could be a tool
that crashed its own way out, or never got to the end.

**Nothing blocks the caller.** stdin is delivered by a native background
thread, and each `pump()` reads a bounded amount from each stream. Drive jobs
with `attach_timer` (one shared timer runs every job) or call `pump()` yourself.

**Callbacks can't break the job.** An error in `on_event`, `on_stderr`,
`on_protocol_error` or `on_exit` is caught, logged and recorded in the result
(`callback_error`); the tool keeps running.

### `PROTOCOL()`

Protocol version this host speaks.

### `start(opts)`

Start a job.

**Parameters**

- `opts` `table`
  - `opts.argv` `table`: Program and arguments (no shell).
  - `opts.cwd` `string`: Working directory for the tool.
  - `opts.env` `table`: Environment overrides (`false` removes a variable).
  Pass credentials here or through `stdin`, never in `argv`.
  - `opts.stdin` `string`: Written to the tool's stdin (then closed) by a
  background thread. Not kept by the job.
  - `opts.on_event` `function`: `fn(event)` for each protocol event.
  - `opts.on_stderr` `function`: `fn(line)` for each stderr line.
  - `opts.on_protocol_error` `function`: `fn(line, reason)`.
  - `opts.on_exit` `function`: `fn(result)` once, when the job is finished
  (see `Job:result`).
  - `opts.max_line` `number`: Longest accepted stdout line, in bytes.
  - `opts.stderr_keep` `number`: Bytes of stderr tail kept (0 keeps none).
  - `opts.read_chunk` `number`: Bytes read per stream per `pump`.
  - `opts.drain_grace` `number`: After the tool exits, finish once no
  output has arrived for this many seconds (a grandchild may hold a stream open).
  - `opts.drain_limit` `number`: Finish this many seconds after exit
  regardless, ending anything still running; the result is marked `truncated`.
  - `opts.timeout` `number`: End the process tree if it runs this many seconds.
  - `opts.background` `boolean`: Start the tool on a thread (Windows), so the caller
  doesn't wait for a slow start; a tool that can't be started then fails the job.
  - `opts.process` `table`: Process module (tests pass a fake); defaults to
  the native `process` module.
  - `opts.now` `function`: Clock in seconds (tests).

**Returns**

- `Job`
- `nil`
- `string`: Why the tool could not be started.

### `Job:pump()`

Read what is available and advance the job.

**Returns**

- `boolean`: `true` while the job is still running or draining.

### `Job:cancel()`

Stop the tool and everything it started.

The job finishes on the next `pump`.

### `Job:done()`

`true` once the job has finished and `on_exit` has run.

**Returns**

- `boolean`

### `Job:result()`

The final outcome, or `nil` while running:
`{ status = "ok"|"failed"|"cancelled", summary, exit_code, result, error,
   stderr_tail, protocol_errors, read_error, truncated, callback_error }`.

**Returns**

- `table|nil`

### `tick()`

Pump every attached job once (the timer's tick; exposed for tests).

A job callback may open a dialog, whose loop ticks again, and may start jobs. So
this walks a copy and only ever takes finished jobs off the live list.

### `active()`

Number of jobs the shared timer is driving.

**Returns**

- `integer`

### `Job:attach()`

Queue this job on the shared scheduler without a timer: something else calls
`M.tick()` (the headless `core.lib.EventLoop` does, while `M.active() > 0`).

Attaching the same job twice has no effect.

**Returns**

- `boolean`: true when newly attached

### `Job:attach_timer(iup[, interval_ms=50])`

Drive this job from the shared timer until it finishes.

Attaching the same job twice has no effect.

**Parameters**

- `iup`: The IUP module.
- `interval_ms` `number`: Tick interval (set by the first attach).


[← API Reference](API-Reference)
