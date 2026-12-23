# core.lsp.Transport

Language Server Protocol base transport: `Content-Length` framed messages
over a child process's stdin and stdout.

Nothing here blocks. `pump` takes whatever the server has written so far and
hands on each complete message; `send` queues bytes on the process's stdin
stream (a writer thread delivers them, see the native `process` module). A
server that stops reading shows up as a growing `backlog`, not a frozen window.

The transport knows nothing about JSON: a message is the body's bytes.

### `core.lsp.transport.MAX_HEADER()`

A header block longer than this is not a header block.

### `core.lsp.transport.MAX_BODY()`

The largest body accepted.

A server announcing more is treated as broken.

### `core.lsp.transport.PUMP_BUDGET()`

Most bytes taken from the server in one `pump`, so a flood is spread over
several ticks instead of stalling one.

### `core.lsp.transport:new(opts)`

Wrap a running process.

**Parameters**

- `opts` `table`
  - `opts.process`: a `process` handle started with `stdin = true`
  - `opts.on_message` `function`: `fn(body)` for each complete message
  - `opts.on_stderr` `function`: `fn(text)` for what the server logs
  - `opts.on_close` `function`: `fn(reason, exit_code)`, once, when the
  server exits, closes its output, or breaks the framing

### `core.lsp.transport:isOpen()`

Is the connection still usable?

### `core.lsp.transport:send(body)`

Frame and queue one message.

**Parameters**

- `body` `string`

**Returns**

- `boolean`: true
- `nil`
- `string`: why it could not be queued

### `core.lsp.transport:backlog()`

Bytes queued for the server that it has not read yet.

### `core.lsp.transport:close()`

End the connection and the server process.

`on_close` is not called: the
caller asked for it.

### `core.lsp.transport:pump()`

Take what the server has written and dispatch each complete message.

Call it from a timer. @treturn boolean false once the connection has ended


[← API Reference](API-Reference)
