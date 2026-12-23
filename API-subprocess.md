# subprocess

Spawn and manage child processes for Windows.

Wraps the `subprocess.h` single-header library with a Windows-native
kill-on-close Job Object so that every spawned child (and its
descendants) is automatically terminated when the Lunar host exits,
preventing orphaned processes.

### `start(bat_filename, cwd)`

Spawn a batch file via `cmd.exe /C`.

Changes the working directory to `cwd` before spawning, then restores it.
stdout and stderr are merged into a single async-readable stream.
The child is added to a kill-on-close Job Object so it is terminated if
the host process exits for any reason.

**Parameters**

- `bat_filename` `string`: Path to the `.bat` file to execute.
- `cwd` `string`: Working directory for the child process.

**Returns**

- `lightuserdata`: Opaque process handle on success.
- `nil`: `nil` on failure.
- `string`: Error message on failure.

### `poll(handle)`

Check whether a child process has finished (non-blocking).

If the process is still running, returns `nil`. When the process has
exited, joins it and returns its integer exit code.

**Parameters**

- `handle` `lightuserdata`: Handle returned by `start` or `start_argv`.

**Returns**

- `nil`: Process is still running.
- `integer`: Exit code when the process has finished.

### `destroy(handle)`

Free the process handle after the process has finished.

Releases the C-side memory allocated for the process. Call this after
`poll` has returned a non-`nil` exit code. The handle must not be used
after calling `destroy`.

**Parameters**

- `handle` `lightuserdata`: Handle returned by `start` or `start_argv`.

### `terminate(handle)`

Forcibly terminate a running process.

Sends a termination signal to the process. Has no effect if the process
has already exited.

**Parameters**

- `handle` `lightuserdata`: Handle returned by `start` or `start_argv`.

**Returns**

- `boolean`: `true` on success.
- `nil`: `nil` on failure.
- `string`: Error message on failure.

### `read_stdout(handle)`

Read available output from the process's stdout/stderr stream.

Non-blocking. Returns whatever data is currently in the async read
buffer (stdout and stderr are merged). Returns an empty string if no
data is available yet. Call repeatedly while `poll` returns `nil` to
drain the full output.

**Parameters**

- `handle` `lightuserdata`: Handle returned by `start` or `start_argv`.

**Returns**

- `string`: Output data, possibly an empty string.

### `start_argv(argv, cwd)`

Spawn a program directly (no `cmd.exe` shell) from an argument array.

The first element of `argv` is the executable; subsequent elements are
arguments. Each argument is quoted by the subprocess layer so paths and
values containing spaces are handled safely.
The child is added to the kill-on-close Job Object.

**Parameters**

- `argv` `table`: Array of strings `{ executable, arg1, arg2, ... }`.
- `cwd` `string`: Working directory for the child process.

**Returns**

- `lightuserdata`: Opaque process handle on success.
- `nil`: `nil` on failure.
- `string`: Error message on failure.

### `start_detached(command[, cwd])`

Spawn a fire-and-forget process that outlives the host.

Unlike `start` and `start_argv`, the child is **not** placed in the
kill-on-close Job Object, so it continues running after the Lunar host
exits. This is used by the self-update flow: a detached relauncher
installs the update and reopens the application after the host exits.

`command` is passed to `cmd.exe /C`, so it may be any shell command
line (e.g. a path to a generated `.bat` file).

**Parameters**

- `command` `string`: Shell command line to execute.
- `cwd` `string`: Working directory; defaults to the current
                              directory when omitted.

**Returns**

- `boolean`: `true` on success.
- `nil`: `nil` on failure.
- `string`: Error message on failure.


[← API Reference](API-Reference)
