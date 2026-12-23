# core.platform.posix

Linux/POSIX backend for `core.platform`.

Use `core.platform`, not this module.

Folders follow the XDG base directory spec. Calls that need the C library go
through LuaJIT FFI and are guarded.

### `read_private_file(path, limit)`

Read a bounded regular file owned by the effective user and mode 0600.

**Parameters**

- `path`
- `limit`

**Returns**

- `string|nil`: Content.
- `string|nil`: Error, or nil if the path is absent.

### `write_private_file(path, content, suffix)`

Atomically replace a service-owned file, creating it with mode 0600.

**Parameters**

- `path` `string`: Absolute destination path.
- `content` `string`: File contents.
- `suffix` `string`: Unique temporary suffix in the same directory.

**Returns**

- `boolean|nil`
- `string|nil`: Error.

### `random_bytes(count)`

Read bytes from the operating system's CSPRNG.

**Parameters**

- `count`

**Returns**

- `string|nil`: Random bytes, or nil on failure.

### `sha256(data)`

Compute a binary SHA-256 digest using the system's OpenSSL.

**Parameters**

- `data`

**Returns**

- `string|nil`: The 32-byte digest, or nil if unavailable.

### `user_config_root()`

`$XDG_CONFIG_HOME`, or `~/.config`.

### `user_cache_root()`

`$XDG_CACHE_HOME`, or `~/.cache`.

### `system_data_root()`

Machine-wide config root (`/etc`).

Org policy lives under it.

### `dns_domain()`

The local domain from /etc/resolv.conf, or nil.

`domain` and `search` are
mutually exclusive and the last one in the file wins (resolv.conf(5)); for
`search` the first listed domain is the local one.

### `parse_resolv_domain(text)`

The local domain named by resolv.conf `text` (see `dns_domain`), or nil.

**Parameters**

- `text` `string`

**Returns**

- `string|nil`

### `register_font(path)`

Process-private font registration through fontconfig (the host links it).

The font is added to this process's fontconfig configuration only, then
Pango is told the configuration changed so widgets can use the family at
once. Fonts the host finds under assets/Themes are registered in C at startup.

**Parameters**

- `path` `string`: font file (`.ttf`, `.otf`, `.ttc`)

**Returns**

- `boolean`
- `string|nil`: why not

### `admin_only_attrs(attrs)`

The `admin_only` rule on `lfs.attributes` output (separate so specs can test it
on any OS): owned by root, not a symlink, and with no group or world write bit.

Group write is refused even for group root: with an extended ACL those bits
are the ACL mask, which can let a named user write.

**Parameters**

- `attrs` `table`: `{ mode, uid, gid, permissions }` from `lfs.attributes`.

**Returns**

- `boolean`
- `string|nil`: Why not.

### `admin_only(dir)`

Is the folder or file `dir` protected so only root can change it?

See
`admin_only_attrs`.

**Parameters**

- `dir` `string`

**Returns**

- `boolean`
- `string|nil`: Why not.

### `replace_file(src, dst)`

Replace `dst` with `src` atomically (rename(2) replaces in one step).

**Parameters**

- `src`
- `dst`

### `open(target)`

Open a file, folder or URL with the desktop's default application.

**Parameters**

- `target`

### `set_mode(path, mode)`

Set a file's permission bits (`mode` as in chmod(2), e.g.

`tonumber("755", 8)`).

**Parameters**

- `path`
- `mode`

### `launch(path)`

Start the program at `path` detached, so it keeps running after this one exits.

**Parameters**

- `path`

### `elevate_argv(argv)`

Run `argv` as root through polkit.

Returns the argv to spawn.

**Parameters**

- `argv`

### `network_login(server)`

Network shares are mounted by the system on Linux (fstab, gio mount, autofs);
Lunar then reads the mounted folder like any other.

**Parameters**

- `server`

### `probe_dir(path)`

Can this folder be listed?

`"ok"`, `"denied"` or `"missing"`.

**Parameters**

- `path`

### `parse_dark(portal, scheme, gtk_theme)`

Decide dark/light from what the desktop reports (separate so specs can test
it): the XDG portal's `org.freedesktop.appearance color-scheme` (1 dark, 2
light, 0 no preference), then GNOME's `color-scheme`, then whether the GTK
theme's name says "dark".

nil when nothing says.

**Parameters**

- `portal` `string`: gdbus output, e.g. "(<uint32 1>,)" or "(<<uint32 1>>,)"
- `scheme` `string`: gsettings output, e.g. "'prefer-dark'"
- `gtk_theme` `string`: gsettings output, e.g. "'Mint-Y-Dark-Red'"

**Returns**

- `boolean|nil`

### `system_dark_probe([opts])`

Ask the desktop whether it is dark, without blocking: a probe that runs the
sources `parse_dark` describes one after another as child processes (argv,
no shell) and is advanced by calling `poll()` from a timer.

The whole probe
has one deadline; a source that hangs (an unresponsive portal) is killed then
and the answer is nil.

**Parameters**

- `opts` `table`: `{ timeout = 2, process = <module>, now = fn }` (specs inject these)

**Returns**

- `table|nil`: probe with `poll() -> done, dark` and `cancel()`; nil without
  the process module

### `system_dark()`

Is the desktop in dark mode?

`system_dark_probe` run to completion, so it
blocks for at most its deadline (startup and the Settings toggle use this;
the "Match system theme" timer polls the probe instead).

**Returns**

- `boolean|nil`

### `BASE_CSS()`

Lunar's base stylesheet for the few native GTK widgets IUP uses (menu bar,
text entries).

Desktop themes pad these for touch-friendly sizes: Mint-Y's
entries are 34px+ tall and its menu bar taller than IUP lays out for, which
made the Settings search field a 62px row and pushed the header under the
menu bar. This brings them to the density the layout is designed for (the
same as Windows); colours stay the desktop theme's for now.

### `apply_native_style([css])`

Install `css` (default `M.BASE_CSS`) for every GTK widget in this process, at
application priority so it beats the desktop theme.

Call after IupOpen and
before the windows are built. No-op (false + why) outside a GTK host.

**Parameters**

- `css` `string`

**Returns**

- `boolean`
- `string|nil`: why not

### `set_app_icon(dir)`

Give every window the Lunar icon: GTK's default icon list, which a window
without its own icon uses for its title bar, the taskbar/panel and Alt+Tab
(`_NET_WM_ICON`).

IUP's `ICON="IUP"` names a Windows resource and is ignored
on GTK, so this is what puts the icon on Linux windows. Call after IupOpen and
before the windows are shown.

**Parameters**

- `dir` `string`: folder holding lunar-<size>.png

**Returns**

- `boolean`
- `string|nil`: why not

### `move_window(iup, dlg, x, y)`

Move a mapped dialog (GtkWindow) without resizing it.

A no-op returning false
on native Wayland, where clients can't place their own windows.

**Parameters**

- `iup`: the IUP binding (unused here)
- `dlg`: IUP dialog handle
- `x` `number`: screen x
- `y` `number`: screen y

**Returns**

- `boolean`

### `clock.now()`

Monotonic seconds since an arbitrary origin (clock_gettime MONOTONIC).

### `clock.reduced_motion()`

GNOME's `enable-animations` setting, inverted.

nil when unknown.
Read through gsettings and cached for a few seconds, since the motion driver
asks before every animation; the GTK backend will replace this.


[← API Reference](API-Reference)
