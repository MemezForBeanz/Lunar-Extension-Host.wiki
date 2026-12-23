# process

Child processes with separate, non-blocking output streams (POSIX/Linux).

Programs receive an argv array, never a shell command. A bare executable is
resolved against the host's PATH before the child changes directory or env.
The child's cwd and environment do not change the host. stdout and stderr
are separate; read returns "" while open and empty, nil at EOF.

stdin is one-shot (a string, written and closed) or a stream (`stdin = true`)
that stays open for `process:write`. Either way a thread does the writing, so
a child that stops reading grows a backlog instead of blocking the host.

A supervisor acts as a child subreaper. The child owns a separate process
group; the supervisor kills that group and reaps its descendants when the
host closes the lifeline, including after host death. Escaped process-group
members are also killed while they remain descendants of the subreaper.
A daemon reparented elsewhere is beyond the supervisor's reach.

If the supervisor itself is killed from outside, the host ends the child's
group directly, but only after checking (pgid and start time in /proc) that
the group leader is still the process it started. When the leader has
already exited, that can't be verified and the host leaves any remaining
grandchildren alone rather than risk signalling a reused process group.

### `spawn(opts)`

Start a program.

**Parameters**

- `opts` `table`
  - `opts.argv` `table`: `{ executable, arg1, ... }`; bare executables use the host PATH.
  - `opts.cwd` `string`: Child working directory.
  - `opts.env` `table`: String values set, `false` removes, over the host env.
  - `opts.stdin` `string|boolean`: A string is written and closed by a
  background thread. `true` opens a stream for `process:write` that stays open
  until `process:close_stdin`. Without it, stdin is empty (/dev/null).

**Returns**

- `process`: The running process.
- `nil`
- `string`: Error message.

### `read([stream="stdout"[, max=65536]])`

Read available bytes without blocking.

**Parameters**

- `stream` `string`: `"stdout"` or `"stderr"`.
- `max` `integer`: Most bytes to return.

**Returns**

- `string|nil`: Data, `""` while open and empty, `nil` at EOF.

### `write(data)`

Queue bytes for the child's stdin (a process started with `stdin = true`).

Returns at once; a writer thread delivers the bytes in order. A child that has
stopped reading grows a backlog (see `process:pending`), up to 64 MB, after
which writes are refused.

**Parameters**

- `data` `string`

**Returns**

- `boolean`: true once queued
- `nil`
- `string`: `"stdin is not a stream"`, `"stdin is closed"` or
  `"stdin backlog is full"`

### `pending()`

Bytes accepted by `process:write` that the child has not taken yet.

**Returns**

- `integer`: 0 when stdin is not a stream

### `close_stdin()`

Finish a stdin stream: what is queued is still delivered, then the child
sees end of input.

Later writes are refused. Idempotent.

### `poll()`

Has the direct child exited?

**Returns**

- `integer|nil`: Exit code, or `nil` while running. If the supervisor
  dies before reporting the exit, returns 137 (or the requested kill code).

### `kill([code=1])`

End the process and its process group.

**Parameters**

- `code` `integer`: Exit code to report after killing.

**Returns**

- `boolean`

### `pid()`

The direct child's process id.

**Returns**

- `integer`

### `close()`

Release this process and end any remaining descendants.

Idempotent.

### `spawn(opts)`

Start a program.

**Parameters**

- `opts` `table`
  - `opts.argv` `table`: `{ executable, arg1, ... }`; the executable is searched
  on PATH when it has no directory part.
  - `opts.cwd` `string`: Working directory for the child (default: the host's).
  - `opts.env` `table`: Variables to set (string) or remove (`false`) on top
  of the host's environment.
  - `opts.stdin` `string|boolean`: A string is written to the child's stdin,
  which is then closed (from a background thread, so a child that never reads
  can't block the host). `true` opens stdin as a stream that stays open for
  `process:write` until `process:close_stdin`. Without it the child's stdin is
  empty (NUL).
  - `opts.background` `boolean`: Start the program on a thread, so a slow start
  doesn't hold up the caller. A program that could not be started then shows in
  `process:poll` instead of here.

**Returns**

- `process`: The running process.
- `nil`
- `string`: Error message.

### `read([stream="stdout"[, max=65536]])`

Read what is available on a stream, without blocking.

**Parameters**

- `stream` `string`: `"stdout"` or `"stderr"`.
- `max` `integer`: Most bytes to return.

**Returns**

- `string|nil`: The data, `""` when nothing is waiting, or `nil` at end of stream.

### `write(data)`

Queue bytes for the child's stdin (a process started with `stdin = true`).

Returns at once: a writer thread delivers the bytes in order. A child that has
stopped reading can't block the host; its backlog grows instead, up to 64 MB,
after which writes are refused. Watch `process:pending` to notice a stall
sooner.

**Parameters**

- `data` `string`

**Returns**

- `boolean`: true once queued
- `nil`
- `string`: `"stdin is not a stream"`, `"stdin is closed"` or
  `"stdin backlog is full"`

### `pending()`

Bytes accepted by `process:write` that the child has not taken yet.

**Returns**

- `integer`: 0 when stdin is not a stream

### `close_stdin()`

Finish a stdin stream: what is queued is still delivered, then the child
sees end of input.

Later writes are refused. Safe to call more than once.

### `poll()`

Has the process exited?

**Returns**

- `integer|nil`: The exit code, or `nil` while it is running.
- `integer`: -1 when a `background` start failed
- `string`: why

### `kill([code=1])`

End the process and everything it started.

**Parameters**

- `code` `integer`: Exit code to give the killed processes.

**Returns**

- `boolean`

### `pid()`

The process id.

**Returns**

- `integer`

### `close()`

Release the process.

A process still running is ended, with its whole tree
(closing the last handle to a kill-on-close job ends everything in it).
Safe to call more than once; the finaliser calls it too.


[← API Reference](API-Reference)
