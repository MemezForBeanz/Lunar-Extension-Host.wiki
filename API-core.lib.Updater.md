# core.lib.Updater

Published GitHub release discovery and the Windows install relauncher.

Metadata comes from the latest published release; installer and checksum URLs
are pinned to its validated version, so a release published during a download
cannot change the selected payload. All requests use verified HTTPS.

### `parse_version(s)`

Parse a strict dotted version (`"1.9.8"`): 1-4 numeric parts, nothing else.

**Parameters**

- `s` `string`

**Returns**

- `table|nil`: the numeric parts

### `compare(a, b)`

Compare two strict versions: -1, 0 or 1, or nil if either is invalid.

**Parameters**

- `a`
- `b`

### `safe_path(p)`

Is `p` an absolute Windows path (drive or UNC) safe to put in the relauncher?

**Parameters**

- `p` `string`

**Returns**

- `boolean`

### `checksum(text, filename)`

Read an exact asset's SHA-256 from the release's SHA256SUMS file.

Refuse conflicting entries rather than choosing one arbitrarily.

**Parameters**

- `text`
- `filename`

### `check(opts)`

Check GitHub's latest published stable release.

`request` is injectable for
offline tests; the normal transport is the host's cooperative HTTPS client.

**Parameters**

- `opts` `table`: `{ app_version, installed, platform, request }`

**Returns**

- `table`: `{ status, latest, app_update, extensions, release_url, installer, error }`

### `relauncher_script(opts)`

Text of the .bat that waits for this process to exit, installs `msi`
elevated, and relaunches `exe`.

The host can't install over itself while running, and anything started with
subprocess.start dies with it (kill-on-close job), so this runs detached.
The app is relaunched whether or not the install succeeded, so a cancelled
UAC prompt or a failed install still leaves the user with a working app.

**Parameters**

- `opts` `table`: `{ msi = path, exe = path, pid = number }`

**Returns**

- `string`: the script (CRLF line endings)
- `nil`
- `string`: why it was refused


[← API Reference](API-Reference)
