# core.lib.FeedbackClient

HTTP client for submitting structured feedback to the configured backend.

Sends a JSON-encoded payload to `{base_url}/feedback` via a POST request,
through `core.lib.http` (HTTPS checks the certificate chain and host name).
Call `submit` inside a task (`ctx:runAsync`) so it doesn't block the window.

### `submit(base_url, payload[, opts])`

Submit a feedback payload to the backend.

Encodes `payload` as JSON, POSTs it to `{base_url}/feedback`, and
returns the decoded JSON response body. Returns `true` when the server
responds with a 2xx status and an empty body.

**Parameters**

- `base_url` `string`: backend root URL, e.g. `"https://lunar-db.example.com"`.
  Must start with `http://` or `https://`.
- `payload` `table`: arbitrary table to serialize as the request body.
- `opts` `table`: options table.
  - `opts.timeout` `number`: HTTP request timeout in seconds.
  - `opts.user_agent` `string`: `User-Agent` header value.
  - `opts.tls_verify` `string`: `"peer"` (check chain and host name)
  or `"none"` (encrypt only). https only.
  - `opts.ca_file` `string`: PEM trust file; defaults to the bundled
  `certs/cacert.pem`.
  - `opts.transport` `table`: a `socket.http`-style transport `{ http, ltn12 }`
  used instead of `core.lib.http` (the specs' seam).

**Returns**

- `boolean|table`: `true` (empty 2xx response) or decoded JSON object.
- `nil`: on any error.
- `string`: error message.


[← API Reference](API-Reference)
