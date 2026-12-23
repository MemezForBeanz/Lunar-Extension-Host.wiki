# core.platform

The one place Lunar asks the operating system for anything.

Everything outside `core.platform*` should use this module instead of
`os.getenv("APPDATA")`, hardcoded `\\` joins, `.dll` suffixes or Win32 FFI, so
the same code runs on Windows and Linux.

  * `platform.os` - `"windows"`, `"linux"` or `"macos"`
  * `platform.path` - path helper for this OS (see `core.platform.path`)
  * folders - `config_dir()`, `cache_dir()`, `system_dir()`, `exe_dir()`,
    `temp_dir()`, `home_dir()`
  * `platform.clock` - `now()`, `begin_high_resolution()`,
    `end_high_resolution()`, `reduced_motion()`
  * `dns_domain()`, `replace_file(src, dst)`, `open(target)`, `admin_only(dir)`,
    `register_font(path)`, `mkdirs(dir)`, `lib_ext`

  * `move_window(iup, dlg, x, y)` - move a mapped dialog without resizing,
    activating or restacking it

Rendering services (the compositor, redraw batching) live in `core.lib.Compositor`
and the native `compositor` module.

### `os()`

`"windows"`, `"linux"` or `"macos"`.

### `is_windows()`

True on Windows.

### `path()`

Path helper for this OS.

### `sep()`

Path separator.

### `lib_ext()`

File extension of native Lua modules (`"dll"` or `"so"`).

### `clock()`

Monotonic clock and motion preferences (see the backend modules).

### `APP_DIR_NAME()`

Name of Lunar's folders under the per-user and system roots.

### `config_dir()`

Per-user settings folder (`%APPDATA%\Lunar Extension Host`,
`~/.config/lunar`).

Not created here.

**Returns**

- `string`

### `cache_dir()`

Per-user cache folder (`%LOCALAPPDATA%\Lunar Extension Host`, `~/.cache/lunar`).

**Returns**

- `string`

### `system_dir()`

Machine-wide folder administrators control (`%ProgramData%\Lunar Extension
Host`, `/etc/lunar`), or nil when the OS won't say where it is.

**Returns**

- `string|nil`

### `exe_dir()`

Folder holding the running executable (`LUNAR_EXE_DIR` from the C host).

A packaged GUI build that doesn't know it raises an error rather than
returning the working directory; dev builds and the CLI fall back to the cwd.

**Returns**

- `string`

### `mkdirs(dir)`

Create `dir` and any missing parents (like `mkdir -p`).

**Parameters**

- `dir` `string`

**Returns**

- `boolean`: `true` when the folder exists afterwards.
- `string|nil`: The failure, when it doesn't.

### `joined_domain()`

DNS name and SID (raw bytes) of the Windows machine's joined Active Directory domain, or nil.

**Returns**

- `string|nil`
- `string|nil`

### `admin_only()`

`admin_only(dir)`: true when only administrators (root) can change `dir`;
otherwise false and the reason.

Org policy is only trusted from such folders.

### `secret_get()`

Secrets in the OS store (Windows Credential Manager; the desktop keyring
through libsecret on Linux), for this user: `secret_get(target)` returns the
value or nil and "not found" / why; `secret_set(target, value)` and
`secret_delete(target)` return true or nil and why.

There is no plaintext
fallback: without a store these fail. Extensions use `HostAPI:getSecret`.

### `network_login()`

`network_login(server, user, password, remember)`: sign in to a file server
with an account other than the desktop login, so `\\server\...` paths work for
every program (Windows; on Linux the share is mounted instead and this says
so).

`network_logout(server)` forgets it.

### `probe_dir()`

`probe_dir(path)`: `"ok"`, `"denied"`, `"missing"` or `"unreachable"`, for
telling a folder this account may not read from one that isn't there.

### `apply_native_style()`

`apply_native_style([css])`: bring the toolkit's native widgets (GTK menu bar,
text entries) to the density Lunar's layout expects.

Call once after IupOpen,
before building windows. Returns false and why where there is nothing to do.

### `set_app_icon()`

`set_app_icon(dir)`: make lunar-<size>.png in `dir` every window's icon where
the toolkit needs that at runtime (GTK); Windows uses the exe's icon resource.

### `system_dark()`

`system_dark()`: true when the OS is in dark mode, false in light mode, nil
when it can't tell (Windows app mode; the desktop's color scheme on Linux).

### `system_dark_probe()`

`system_dark_probe()`: the same question without blocking, where asking means
running programs (Linux): a probe with `poll() -> done, dark` and `cancel()`.

nil on platforms where `system_dark` is already instant (Windows).

### `move_window()`

`move_window(iup, dlg, x, y)`: move a mapped dialog to screen position
`x, y` without resizing, activating or restacking it.

True when the window
was asked to move; false where the platform can't (native Wayland, no FFI).

### `read_private_file()`

Read a bounded, regular, service-owned private file.

An absent file gives nil.

### `write_private_file()`

Atomically replace a service-owned private file with a same-directory temp file.

### `random_bytes()`

Return bytes from the OS CSPRNG, or nil on failure.

### `sha256()`

Return a binary SHA-256 digest, or nil on failure.

### `set_mode(file, mode)`

`set_mode(file, mode)`: set a file's permission bits (`tonumber("755", 8)`).

POSIX only; Windows has no such bits and reports success without doing anything.

**Parameters**

- `file`
- `mode`

**Returns**

- `boolean`
- `string|nil`: Why not.

### `launch()`

`launch(path)`: start the program at `path` detached, so it keeps running
after Lunar exits.

Unlike `spawn`, nothing ties its lifetime to ours.

### `spawn(argv[, opts])`

Start a program (an argv array, never a shell string) as a background job.

**Parameters**

- `argv` `table`: program and arguments.
- `opts` `table`: `cwd`, `env` (see the native `process` module).

**Returns**

- `table`: job with `poll()` (exit code once finished, else nil; also
  drains the output), `output()` (the tail of stdout and stderr so far) and
  `close()` (ends it if still running).
- `nil`
- `string`: why it couldn't start.

### `elevate(argv)`

Run `argv` with administrator rights (UAC on Windows, polkit's `pkexec` on
Linux).

Returns the same kind of job as `spawn`; declining the prompt gives nil
and `"cancelled"`.

**Parameters**

- `argv` `table`: program and arguments.

### `msi_installed_features(upgrade_code, features)`

`msi_installed_features(upgrade_code, features)`: Windows Installer features of
the product family that are installed locally, `{ [id] = true }`, or nil when
the product isn't installed (always nil off Windows).

**Parameters**

- `upgrade_code`
- `features`

### `program_files_dir()`

The folder 64-bit programs install under on Windows; nil elsewhere.


[← API Reference](API-Reference)
