# core.lib.HttpTokens

Read administrator tokens and manage digests for extension-issued tokens.

### `validateAttributes(attr, uid)`

Check the ownership and permissions of an administrator token file on POSIX.

**Parameters**

- `attr`
- `uid`

### `parse(text)`

Parse administrator token lines into a plaintext token-to-name map.

**Parameters**

- `text`

### `load(path)`

Read and validate the administrator token file.

**Parameters**

- `path`

### `equal(a, b)`

Compare two credentials without returning early on a mismatched byte.

**Parameters**

- `a` `string`: First credential.
- `b` `string`: Second credential.

**Returns**

- `boolean`

### `openIssued(state_dir, admin)`

Open the issued-token store.

A missing file starts an empty store.
An unreadable or invalid file disables issued credentials and is left in place.

**Parameters**

- `state_dir` `string`: Headless state directory.
- `admin` `table`: Administrator token-to-name map.

**Returns**

- `table`: Store.
- `string|nil`: Cause of an unavailable store or warning about a reserved name.

### `Issued:issue(name, issuer)`

Issue or replace a named token.

Returns the plaintext once, after saving its digest.

**Parameters**

- `name` `string`: Token name.
- `issuer` `string`: Extension id.

**Returns**

- `string|nil`: Token.
- `string|nil`: Error.

### `Issued:revoke(name)`

Revoke an issued token immediately after saving.

Returns whether it was removed.

**Parameters**

- `name` `string`: Token name.

**Returns**

- `boolean`

### `Issued:list()`

List issued token metadata in name order.

**Returns**

- `table`: Records with name, issued_at and issuer only.

### `Issued:authenticate(supplied)`

Resolve a supplied bearer credential against every issued digest.

**Parameters**

- `supplied` `string`: Supplied bearer credential.

**Returns**

- `string|nil`: Token name on a match.


[← API Reference](API-Reference)
