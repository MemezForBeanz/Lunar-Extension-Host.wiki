# core.lib.UpdateDownload

Stage a GitHub MSI in the local cache without blocking the UI.

The helper
streams to disk, validates SHA-256, and never executes the downloaded file.

### `start(opts, done)`

Start a host-owned download job.

`done(path, error)` receives a local MSI
path only after the helper has validated the published hash.

**Parameters**

- `opts` `table`: `{ host, installer, cache_dir }`
- `done` `function`: completion callback

**Returns**

- `table|nil`: job
- `string|nil`: immediate failure reason


[← API Reference](API-Reference)
