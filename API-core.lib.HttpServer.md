# core.lib.HttpServer

Small, connection-closing HTTP/1.1 server driven by the host's Copas loop.

Requests use origin-form targets and Content-Length framing (absent means no
body). Headers are limited to 100 fields, 8 KiB per line and 32 KiB overall;
duplicates, transfer encodings and Expect are rejected. read_timeout bounds
the entire request read. Repeated query keys use the last value. req.path
remains encoded; named parameters and query fields are percent-decoded.
req.remote is the socket peer IP, with no port.
Routes are explicit: HEAD/OPTIONS are not synthesized. stop() also closes
active clients, but cannot cancel arbitrary work already running in handlers.

### `fileResponse(root, relative, opts)`

Authorize in the extension first; root and relative name come from its catalog.

Returns an opaque, reusable response. Files are opened on the native worker.

**Parameters**

- `root`
- `relative`
- `opts`

### `new(opts)`

Construct a server.

No socket is opened until start().
Fails closed: it listens on 127.0.0.1 unless `host` says otherwise, and needs
`tokens` unless `allow_anonymous = true` (then every route is public).

**Parameters**

- `opts` `table`: host, port, tokens, issued_tokens, allow_anonymous, max_body, read_timeout, tls and log

**Returns**

- `table`: server

### `Server:route(method, pattern, handler, opts)`

Register a literal path with whole-segment :name parameters; first match wins.

**Parameters**

- `method`
- `pattern`
- `handler`
- `opts`

**Returns**

- `table`: opaque handle for unroute()

### `Server:unroute(handle)`

Remove a registered route; returns whether it belonged to this server.

**Parameters**

- `handle`

### `Server:start()`

Bind and register with Copas without running its loop.

Port 0 exposes the bound port.

**Returns**

- true on success, or nil and an error

### `Server:stop()`

Close the listener and active clients.

Safe to call repeatedly.

### `Server:pendingFiles()`

Whether a native file transfer is still running.


[← API Reference](API-Reference)
