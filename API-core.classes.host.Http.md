# core.classes.host.Http

HTTP routes owned by registered extensions.

### `addRoute(self, method, path, handler, opts, owner)`

Register an HTTP route for an extension that declares the required capabilities.

**Parameters**

- `self`
- `method`
- `path`
- `handler`
- `opts`
- `owner`

### `issueToken(self, name, owner)`

Issue or replace a token for an authorized owner.

**Parameters**

- `self`
- `name`
- `owner`

### `revokeToken(self, name, owner)`

Revoke an issued token for an authorized owner.

**Parameters**

- `self`
- `name`
- `owner`

### `listTokens(self, owner)`

List issued token metadata for an authorized owner.

**Parameters**

- `self`
- `owner`

### `fileResponse(self, root, relative, opts, owner)`

Build a file response for an extension with HTTP capability.

**Parameters**

- `self`
- `root`
- `relative`
- `opts`
- `owner`

### `removeRoute(self, handle, owner)`

Remove a route owned by the extension.

**Parameters**

- `self`
- `handle`
- `owner`

### `removeOwned(self, owner)`

Remove every route registered by the extension.

**Parameters**

- `self`
- `owner`


[← API Reference](API-Reference)
