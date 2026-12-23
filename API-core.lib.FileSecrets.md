# core.lib.FileSecrets

Read-only, file-based secret store for the headless host on Linux servers,
where there is no desktop keyring.

An administrator provisions secrets as files; the service only reads them:

    <dir>/                      root, not group/world writable (e.g. 0755)
      <extension id>/           root:<service group>, 0750
        <secret name>           root:<service group>, 0640, the value

Every component must be a real directory or file (no symlinks), owned by root,
with no group or world write bit (the `admin_only` rule), and a secret file
must not be world-readable. Anything else is refused with the reason, never
read: a secret the service account could replace is not a secret it can trust.
One trailing newline is stripped (so `echo token > file` works).

`secret_set` / `secret_delete` refuse: the service never writes its own
credentials. The returned table has the `core.platform` secret API, so
`HostAPI` uses it in place of the keyring (`opts.secret_store`).

### `new(dir[, deps])`

Create a store rooted at `dir`.

**Parameters**

- `dir` `string`: the secrets folder
- `deps` `table`: for tests: `{ attrs = fn(path), link_mode = fn(path), read = fn(path) }`

**Returns**

- `table`: `{ secret_get, secret_set, secret_delete, dir }`

### `store.secret_get(target)`

Look up `target` ("Lunar Extension Host/<id>/<name>").

**Parameters**

- `target`


[← API Reference](API-Reference)
