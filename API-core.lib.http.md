# core.lib.http

HTTP(S) requests that never block the window, for the host and extensions.

Extensions reach this through `ctx:http(request, callback)`; see
`HostAPI:http`. Requests run as tasks on the shared copas scheduler
(`core.lib.async`), so a slow or unreachable server never freezes the UI.

HTTPS checks the server the same way `core.lib.https` does: the certificate
chain against the bundled CA store (or `cafile`), **and** that the certificate
was issued for the host in the URL. `verify = "none"` turns both off (the
connection is still encrypted).

### Request

    {
      url       = "https://api.example.com/v1/items",   -- http:// or https://
      method    = "GET",            -- default GET, or POST when there is a body
      headers   = { accept = "application/json" },
      body      = "raw bytes",      -- or:
      json      = { name = "x" },   -- encoded, with content-type application/json
      timeout   = 30,               -- seconds, per connection step
      verify    = "peer",           -- or "none"
      cafile    = "C:\\certs\\corp-root.pem",
      max_bytes = 32 * 1024 * 1024, -- larger responses fail
    }

### Response

    { status = 200, ok = true, headers = { ["content-type"] = ... },
      body = "...", url = <final URL after redirects> }

plus `res:json()`, which decodes the body (or returns nil and an error).
A non-2xx status is still a response (`ok = false`); only transport failures
(DNS, refused, timeout, TLS, too large) are errors. GET and HEAD follow up to
five redirects; a redirect from https:// to http:// is refused.

### `prepare(req)`

Check and normalize a request table (pure).

**Parameters**

- `req` `table`: see the module doc

**Returns**

- `table`: normalized request
- `nil`
- `string`: what is wrong with it

### `redirect_target(from, location[, same_origin=false])`

Where a redirect goes, or nil and why it isn't followed (pure).

**Parameters**

- `from` `string`: the URL that answered
- `location` `string`: its `Location` header
- `same_origin` `boolean`: refuse redirects to a different origin

**Returns**

- `string`: the absolute target
- `nil`
- `string`: why not

### `Response:json()`

Decode the body as JSON.

**Returns**

- `any`: the decoded value
- `nil`
- `string`: why not

### `connector(p, copas, socket[, params])`

The `create` function copas.http uses to open a connection: a copas socket
that does the TLS handshake (with SNI) and then checks the host name, and that
applies this request's timeout.

Exposed for the specs.

**Parameters**

- `p` `table`: a prepared request
- `copas` `table`: the copas module
- `socket` `table`: LuaSocket
- `params` `table`: TLS parameters (https only)

**Returns**

- `function`

### `clean_error(err)`

An error message without the `file.lua:123:` prefixes Lua errors pick up on
the way out of copas and LuaSec (pure).

**Parameters**

- `err` `any`

**Returns**

- `string`

### `request(req)`

Make a request.

Call it inside a task (`core.lib.async.run`, or through
`HostAPI:http`, which does that for you); outside one it blocks.

**Parameters**

- `req` `table`: see the module doc

**Returns**

- `table`: the response
- `nil`
- `string`: what went wrong


[← API Reference](API-Reference)
