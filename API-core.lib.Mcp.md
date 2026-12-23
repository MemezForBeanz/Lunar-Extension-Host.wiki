# core.lib.Mcp

Read-first MCP registry and JSON-RPC protocol, independent of transports.

### `can_write(caller)`

May `caller` see and call write tools?

`write` is `true` (everyone: specs and
embedders) or a set of caller names (`--mcp-write NAME,...`: token names, or "stdio").

**Parameters**

- `caller`


[← API Reference](API-Reference)
