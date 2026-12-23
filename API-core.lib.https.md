# core.lib.https

HTTPS requests that authenticate the server: certificate chain **and** host name.

LuaSec's own `ssl.https` defaults to `verify = "none"` and, even with
`verify = "peer"`, never checks that the certificate was issued for the host
being contacted, so any certificate signed by a trusted CA would be accepted.
This module performs the same connect sequence as LuaSec's `https.lua`
(connect, wrap, SNI, handshake) and then matches the peer certificate's
subjectAltName DNS/IP entries (or, only when it has none, its common name)
against the requested host.

`request` takes the same table as `socket.http.request`, plus the LuaSec
fields `verify` (`"peer"` default, or `"none"`), `cafile`, `protocol` and
`options`. With `verify = "none"` the connection is encrypted but not
authenticated, and the host name is not checked either.

### `bundled_cafile()`

The CA bundle shipped next to the executable (`certs/cacert.pem`), or nil.

**Returns**

- `string|nil`

### `certificate_matches(cert, host)`

Does the certificate cover `host`?

The host is first classified as an IPv4 address, an IPv6 address or a DNS name
(after removing `[...]` and a trailing dot), and only compared against the
matching kind of certificate entry: an IP never matches a DNS name entry.
Pure function over a LuaSec X.509 object (anything with `extensions()` and
`subject()`), so it can be tested without a network.

**Parameters**

- `cert`: Peer certificate.
- `host` `string`: Host name or IP address from the URL.

**Returns**

- `boolean`

### `request(reqt)`

Perform an HTTPS request with server authentication.

**Parameters**

- `reqt` `table`: A `socket.http.request` table (`url`, `method`, `headers`,
  `source`, `sink`, ...) plus optional `verify`, `cafile`, `protocol`, `options`.

**Returns**

- Same as `socket.http.request`: `1, code, headers, status` or `nil, err`.


[← API Reference](API-Reference)
