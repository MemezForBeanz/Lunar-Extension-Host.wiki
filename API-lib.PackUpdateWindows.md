# lib.PackUpdateWindows

Windows transport and detached handoff for organization packs.

### `job_options(plan, timeout, done)`

ProcessJob options that run the bundled transport script on one request.

**Parameters**

- `plan` `table`: the request (`op` = `manifest`, `download`, `verify` or `extract`).
- `timeout` `number`: seconds before the job is stopped.
- `done` `function`: called as `done(data)` or `done(nil, reason, code)`.

**Returns**

- `table`: job options for `ProcessJob.start` or `host:startJob`.
- `nil`
- `string`: why PowerShell could not be located.

### `read_manifest(opts, folder, done)`

Read `pack.json` from a parsed source, size-limited.

**Parameters**

- `opts` `table`: `{ host }`, the host that runs the job.
- `folder` `table`: a source from `PackSource.parse`.
- `done` `function`: called as `done(body)` or `done(nil, reason, code)`.

**Returns**

- the started job, or nil and an error.

### `local_path(path)`

Whether a path is an absolute local drive path with no device names, streams or
trailing dots, so it can be handed to the elevated helper.

**Parameters**

- `path` `string`: the path to check.

**Returns**

- `boolean`

### `discard(staged)`

Delete a staged pack and its private cache folder.

**Parameters**

- `staged` `table`: `{ path }` from `stage`.

### `stage(opts, folder, manifest, done)`

Download a pack into the local update cache, checking its size, SHA-256 and the
version in its profile.json against the manifest.

**Parameters**

- `opts` `table`: `{ host }`.
- `folder` `table`: a source from `PackSource.parse`.
- `manifest` `table`: a manifest from `PackUpdate.validate_manifest`.
- `done` `function`: called as `done(staged)` (`{ path, name }`) or `done(nil, reason, code)`.

**Returns**

- the started job, or nil and an error.

### `connect(opts, folder, user, password, done)`

Sign in to a UNC source's server through `--org-pack-login`.

**Parameters**

- `opts` `table`: `{ host }`.
- `folder` `table`: a UNC source from `PackSource.parse`.
- `user` `string`: account name.
- `password` `string`: password, sent on stdin only.
- `done` `function`: called as `done(ok, summary)`.

**Returns**

- the started job, or nil and an error.

### `launch(result, staged)`

Hand a staged pack to a detached relauncher: it waits for Lunar to exit, runs
`--apply-org-pack` elevated, deletes the staged zip and starts Lunar again.

Refused unless Lunar runs from an administrator-protected folder.

**Parameters**

- `result` `table`: the check result with a first install's `install_origin`.
- `staged` `table`: `{ path }` from `stage`.

**Returns**

- `boolean`: true when the relauncher started.
- `nil`
- `string`: why it could not start.


[← API Reference](API-Reference)
