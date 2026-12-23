# core.lsp.Rpc

JSON-RPC 2.0 on top of a message transport: request ids, replies, timeouts,
cancellation, and the server's own requests and notifications.

Callbacks run inside `handle` (and `tick`, for timeouts), which the client
calls from its pump timer, so they are on the UI thread.

### `core.lsp.rpc.ERRORS(ParseError, InvalidRequest, MethodNotFound, InternalError, RequestCancelled)`

JSON-RPC and LSP error codes used here.

**Parameters**

- `ParseError`
- `InvalidRequest`
- `MethodNotFound`
- `InternalError`
- `RequestCancelled`

### `core.lsp.rpc.DEFAULT_TIMEOUT()`

Seconds before an unanswered request gives up, unless the request says otherwise.

### `core.lsp.rpc:new(opts)`

**Parameters**

- `opts` `table`
  - `opts.send` `function`: `fn(text) -> true | nil, err`: queue one message
  - `opts.clock` `function`: seconds, monotonic enough (default `os.clock`
  is wrong for this, so the client passes a wall clock)
  - `opts.on_error` `function`: `fn(message)` for protocol trouble

### `core.lsp.rpc:notify(method, params)`

Send a notification (no reply expected).

**Parameters**

- `method`
- `params`

**Returns**

- `boolean`: true
- `nil`
- `string`

### `core.lsp.rpc:request(method, params, callback[, opts])`

Send a request.

`callback(result, err)` runs exactly once: with the result, or with `nil` and
an error table `{ code, message }` (a timeout and a cancellation are errors
too, with `err.timeout` or `err.cancelled` set).

**Parameters**

- `method` `string`
- `params`
- `callback` `function`
- `opts` `table`: `timeout` in seconds

**Returns**

- `table`: a handle with `cancel()` and `done()`
- `nil`
- `string`: why it could not be sent

### `core.lsp.rpc:pending()`

Requests still waiting for a reply.

### `core.lsp.rpc:onNotification(method, fn)`

Handle a notification from the server.

`fn(params)`; nil removes it.

**Parameters**

- `method`
- `fn`

### `core.lsp.rpc:onRequest(method, fn)`

Answer a request from the server.

`fn(params)` returns the result, or
`nil, { code, message }`. Unhandled methods are refused with MethodNotFound.

**Parameters**

- `method`
- `fn`

### `core.lsp.rpc:handle(text)`

Take one message body from the transport.

A batch (a JSON array) is accepted, though LSP servers don't send them.

**Parameters**

- `text`

### `core.lsp.rpc:tick()`

Expire requests whose deadline has passed.

Call it from the pump timer.

### `core.lsp.rpc:failAll(reason)`

Fail every waiting request (the connection is gone).

**Parameters**

- `reason` `string`


[← API Reference](API-Reference)
