# lib.PackUpdateHelper

Bundled worker entry points.

Only --apply-org-pack is started with RunAs.

### `apply(payload)`

Install or update an organization pack, running elevated (`--apply-org-pack`).

Rebuilds every destination from the OS and the validated pack id; the payload
names the staged archive, manifest, publisher source and install origin.

**Parameters**

- `payload` `string`: base64 JSON `{ manifest, archive, bootstrap, source, install_origin }`.

**Returns**

- `boolean`: true when the pack was installed.
- `nil`
- `string`: why it was refused or failed.

### `login()`

Sign in to a pack's UNC server (`--org-pack-login`) and save the credential.

Reads `{ source, user, password }` as JSON on stdin and prints one ProcessJob
result line.

**Returns**

- `number`: process exit code: 0 when signed in, 1 otherwise.


[← API Reference](API-Reference)
