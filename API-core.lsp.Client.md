# core.lsp.Client

One running language server: start, `initialize`, the open documents, the
requests the UI makes of it, and what happens when it dies.

**States.** `stopped` → `starting` → `running`; a server that exits on its own
goes to `restarting` and is started again after 1 s, 5 s, then 30 s. A fourth
failure in a row leaves it `failed`, and it stays that way until `start` is
called by hand: a server that cannot stay up should not be spawned in a loop.
A server that has run for a minute has earned a fresh set of attempts.

**Nothing here blocks.** `pump` is called from a timer; it moves bytes, expires
requests, sends debounced edits and notices a server that has stopped reading
its input (it is ended and restarted like any other failure).

**Capabilities gate the features.** `supports("hover")` is false until the
server has said it provides hover, so the UI can leave the feature off instead
of sending requests that will be refused.

### `core.lsp.client.STABLE_AFTER()`

Seconds a server must stay up before a later crash counts as its first.

### `core.lsp.client.IDLE_STOP()`

Seconds with every document closed before the server is stopped.

### `core.lsp.client.STALL_AFTER()`

Seconds a server may leave its input unread before it is treated as hung.

### `core.lsp.client.INIT_TIMEOUT()`

Seconds allowed for `initialize`.

Servers index on startup; be generous.

### `core.lsp.client.SHUTDOWN_GRACE()`

Seconds allowed for a polite shutdown before the process is ended.

### `core.lsp.client.FEATURES(hover, completion, definition, symbols, references, semanticTokens)`

What each feature is called in the server's capabilities.

**Parameters**

- `hover`
- `completion`
- `definition`
- `symbols`
- `references`
- `semanticTokens`

### `core.lsp.client:capabilities()`

What this client tells a server it can do.

Kept small and true: every entry
here is something the host actually handles.

### `core.lsp.client:new(opts)`

Create a client.

It does not start until `start` or the first `open`.

**Parameters**

- `opts` `table`
  - `opts.id` `string`: the server's id (`"lua"`, `"c"`, ...)
  - `opts.name` `string`: what to call it in messages
  - `opts.spawn` `function`: `fn{ argv, cwd, env, stdin = true } -> process | nil, err`
  - `opts.command` `function`: `fn(root) -> { argv, cwd, env } | nil, reason`:
  resolved on every start, so a server installed while Lunar runs is found
  - `opts.root` `string`: the workspace folder
  - `opts.settings` `table`: sent as `workspace/didChangeConfiguration` and
  answered to `workspace/configuration`
  - `opts.init_options` `table`: `initializationOptions`
  - `opts.clock` `function`: seconds
  - `opts.on_state` `function`: `fn(state, detail)` on every state change
  - `opts.on_diagnostics` `function`: `fn(uri, diagnostics, version)`
  - `opts.on_log` `function`: `fn(level, message)`; level is `"error"`,
  `"warning"`, `"info"` or `"log"`
  - `opts.on_progress` `function`: `fn(token, value)` for `$/progress`

### `core.lsp.client:supports(feature)`

Is a feature available?

False until the server is running and has said so.

**Parameters**

- `feature` `string`: a key of `Client.FEATURES`

### `core.lsp.client:completionTriggers()`

Characters that should open completion as they are typed.

### `core.lsp.client:start()`

Start the server.

Safe to call in any state; a running server is left alone.

**Returns**

- `boolean`: true once the process is up (initialization continues)
- `nil`
- `string`: why it could not be started

### `core.lsp.client:stop([reason])`

Stop the server: a polite `shutdown` and `exit`, then the process is ended
if it has not gone within the grace period.

Open documents are kept, so a
later `start` reopens them.

**Parameters**

- `reason` `string`: shown as the state's detail

### `core.lsp.client:kill()`

End the server now, with no goodbye.

For unload and application exit.

### `core.lsp.client:isActive()`

Is there anything for `pump` to do?

False for a client at rest.

### `core.lsp.client:pump()`

Move the client forward: read, dispatch, time out, restart, idle-stop.

**Returns**

- `boolean`: `isActive()`

### `core.lsp.client:open(uri, language_id, text)`

Open a document with the server, starting it if need be.

**Parameters**

- `uri`
- `language_id`
- `text`

### `core.lsp.client:change(uri, text)`

Record a document's new text (sent after the debounce).

**Parameters**

- `uri`
- `text`

### `core.lsp.client:close(uri)`

Close a document.

**Parameters**

- `uri`

### `core.lsp.client:retainSnapshot(uri, language, text)`

Retain matching text for a print while allowing an editor to adopt the document.

Several prints can share a request document without closing it under each other.

**Parameters**

- `uri`
- `language`
- `text`

### `core.lsp.client:saved(uri)`

Tell the server a document was saved.

**Parameters**

- `uri`

### `core.lsp.client:semanticTokens(uri, callback)`

Full semantic colours, converted from protocol columns to UTF-8 byte ranges.

**Parameters**

- `uri`
- `callback`

### `core.lsp.client:hover(uri, line, byte_column, callback)`

Hover.

`callback(hover, err)`; `hover` is the server's result or nil.

**Parameters**

- `uri`
- `line`
- `byte_column`
- `callback`

### `core.lsp.client:completion(uri, line, byte_column[, trigger], callback)`

Completion.

`callback(items, err, incomplete)` with a plain array of items.

**Parameters**

- `uri` `string`
- `line` `integer`
- `byte_column` `integer`
- `trigger` `string`: the character that opened completion, if one did
- `callback` `function`

### `core.lsp.client:definition(uri, line, byte_column, callback)`

Go to definition.

`callback(locations, err)`; each location is
`{ uri, range }` whichever form the server answered in.

**Parameters**

- `uri`
- `line`
- `byte_column`
- `callback`

### `core.lsp.client:symbols(uri, callback)`

The symbols of a document.

`callback(symbols, err)`.

**Parameters**

- `uri`
- `callback`


[← API Reference](API-Reference)
