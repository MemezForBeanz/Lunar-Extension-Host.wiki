# core.platform.win32

Windows backend for `core.platform`.

Use `core.platform`, not this module.

Every Win32 call is made through LuaJIT FFI and guarded: if a call or a DLL is
unavailable the function falls back to a safe answer rather than raising.

Strings are UTF-8 on both sides of this module. Calls that take or return a
path use the wide (*W) API and convert with CP_UTF8, and the exe manifest sets
the process code page to UTF-8 so io.open, lfs and IUP read the same strings.

### `move_window(iup, dlg, x, y)`

Move a mapped dialog without resizing, activating or restacking it.

**Parameters**

- `iup`: the IUP binding (unused here)
- `dlg`: IUP dialog handle
- `x` `number`: screen x
- `y` `number`: screen y

**Returns**

- `boolean`

### `secret_get(target)`

Read a secret: the value, or nil plus "not found" / why the store failed.

**Parameters**

- `target`

### `secret_set(target, value)`

Store (or replace) a secret.

**Parameters**

- `target`
- `value`

### `secret_delete(target)`

Delete a secret.

Deleting one that isn't there succeeds.

**Parameters**

- `target`

### `probe_dir(path)`

Can this folder be listed?

`"ok"`, `"denied"`, `"missing"` or `"unreachable"`,
plus the Windows error code. (lfs reports every failure as "No such file",
which can't tell a missing folder from one this account may not read.)

**Parameters**

- `path`

### `network_login(server, user, password, remember, check_path)`

Sign in to `\\server` for this user.

The account is remembered the way
Explorer's "Remember my credentials" does it (a Windows credential named after
the server), so every program, child processes included, can then open
`\\server\...` paths; with `remember = false` it lasts until you sign out.
The sign-in is tested by connecting to `\\server\IPC$` and, when `check_path`
is given, by listing that folder: some servers (Samba with "map to guest")
accept any name and password on IPC$ as a guest, so IPC$ alone proves
nothing. A credential that doesn't work is removed again.

**Parameters**

- `server`
- `user`
- `password`
- `remember`
- `check_path`

**Returns**

- `boolean`: true
- `nil`
- `string`: why, in plain words

### `network_logout(server)`

Forget the sign-in for `\\server` and drop this session's connection to it.

**Parameters**

- `server`

### `user_config_root()`

Roaming per-user settings root (`%APPDATA%`).

### `user_cache_root()`

Local per-user root for caches and bulky data (`%LOCALAPPDATA%`).

### `system_data_root()`

Machine-wide data root, as **Windows** reports it (FOLDERID_ProgramData),
never from the environment: org policy lives under it.

### `dns_domain()`

This machine's DNS domain from Windows (ComputerNameDnsDomain), not the
environment, or nil.

### `joined_domain()`

DNS name of the machine's Active Directory domain, or nil.

NetGetJoinInformation confirms a domain join. Local LSA policy gives its
cached DNS name offline, including when the computer's DNS suffix differs.

**Returns**

- `string|nil`
- `string|nil`: The domain's security identifier (SID), as raw bytes.

### `replace_file(src, dst)`

Replace `dst` with `src` in one step (MoveFileEx REPLACE_EXISTING |
WRITE_THROUGH): on failure the old `dst` is untouched.

**Parameters**

- `src`
- `dst`

### `random_bytes(count)`

Get random bytes from the Windows system CSPRNG.

**Parameters**

- `count`

**Returns**

- `string|nil`

### `sha256(data)`

Compute a binary SHA-256 digest using Windows CNG.

**Parameters**

- `data`

**Returns**

- `string|nil`

### `aes_gcm(key, nonce, data[, tag])`

AES-256-GCM from Windows (CNG).

Seals `data`, or opens it when `tag` is given.

**Parameters**

- `key` `string`: 32 bytes.
- `nonce` `string`: 12 bytes, never reused with the same key.
- `data` `string`
- `tag` `string`: The 16-byte tag from sealing.

**Returns**

- `string|nil`: The result; nil when unavailable, or when the key or data is wrong.
- `string|nil`: The tag, when sealing.

### `register_font(path)`

Make a font file available to this process only (AddFontResourceEx,
FR_PRIVATE); it disappears when the process exits.

**Parameters**

- `path`

**Returns**

- `boolean`
- `string|nil`: Why not.

### `admin_only(dir)`

Is `dir` (a folder or file) protected so only administrators can change it?

True when it is not a link of any kind (symlink, junction or other reparse
point, which could lead somewhere unchecked), it is owned
by Administrators, SYSTEM or TrustedInstaller, and no other account is allowed
to add, delete or rewrite anything in it or change its permissions. Anything
that can't be read or checked counts as not protected.

**Parameters**

- `dir` `string`

**Returns**

- `boolean`
- `string|nil`: Why not.

### `admin_file_owner()`

Ensure newly created files belong to a system principal even when the
elevated process and the desktop belong to the same administrator account.

### `admin_mkdir(path)`

Create a folder with the same inheritable access rules as the MSI.

**Parameters**

- `path`

### `pack_install_lock(path)`

Keep one installer per pack.

The filesystem releases the lock on process exit.

**Parameters**

- `path`

### `read_private_file(path, limit)`

Read a bounded regular file with a private ACL owned by the running user.

**Parameters**

- `path`
- `limit`

**Returns**

- `string|nil`: Content.
- `string|nil`: Error, or nil if the path is absent.

### `write_private_file(path, content, suffix)`

Atomically replace a file using a temporary file with a private user ACL.

**Parameters**

- `path`
- `content`
- `suffix`

**Returns**

- `boolean|nil`
- `string|nil`: Error.

### `system_dark()`

Is Windows in dark mode for apps?

Reads AppsUseLightTheme (Settings >
Personalization > Colors > "Choose your app mode"). nil when Windows doesn't
have the setting (before Windows 10 1809) or it can't be read.

**Returns**

- `boolean|nil`

### `set_app_icon()`

No-op on Windows: the window icon is the exe's ICON resource (`ICON="IUP"`).

**Returns**

- `boolean`: false
- `string`: why

### `apply_native_style()`

Native widget styling is GTK-only; Windows draws its native controls itself.

**Returns**

- `boolean`: false
- `string`: why

### `launch(path)`

Start the program at `path` detached, so it keeps running after this one exits.

**Parameters**

- `path`

### `elevate(argv)`

Run `argv` elevated (a UAC prompt unless the process is already elevated).

Returns a job with `poll()` (the exit code once the program has finished, else
nil), `output()` (always "": an elevated program's output isn't ours) and
`close()`; or nil and why. Declining the prompt gives nil and `"cancelled"`.

**Parameters**

- `argv`

### `msi_installed_features(upgrade_code, features)`

Which of `features` (MSI feature ids) are installed locally for the product
family `upgrade_code` (`"{GUID}"`)?

Returns `{ [feature] = true }`, or nil when
that product isn't installed (or Windows Installer can't be asked).

**Parameters**

- `upgrade_code`
- `features`

### `program_files_dir()`

The folder 64-bit programs install under (`%ProgramW6432%`).

### `clock.precise()`

Whether a high-resolution monotonic clock is available.

### `clock.now()`

Monotonic seconds since an arbitrary origin (QueryPerformanceCounter).

Falls back to whole seconds of wall time; never to os.clock, which is CPU time
and stands still while the app waits.

### `clock.begin_high_resolution()`

Ask for 1 ms timer resolution (timeBeginPeriod); `false` if unsupported.

### `clock.reduced_motion()`

Has the user turned animations off (SPI_GETCLIENTAREAANIMATION)?

**Returns**

- `boolean|nil`: nil when it can't be determined.


[← API Reference](API-Reference)
