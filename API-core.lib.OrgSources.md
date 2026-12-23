# core.lib.OrgSources

Publishers offered for a first organization pack installation.

This file is public, so it names nobody. Each entry of `SEALED` is a pack id and its source,
encrypted with the SID of one Active Directory domain. Every PC joined to that domain has the SID
(a long random number that isn't in DNS or on any public page) and opens its own entry; to everyone
else the entry is noise. It is an address kept out of sight, not a credential: anyone inside the
domain can open it, and the share's own permissions still decide who can read the pack.

`scripts/seal-org-source.ps1` makes an entry, on a PC joined to the domain it is for.

### `seal(sid, id, source)`

Encrypt one entry for the PCs of a domain.

**Parameters**

- `sid` `string`: The domain's SID as raw bytes (`platform.joined_domain()`).
- `id` `string`: The pack's id.
- `source` `string`: Where the pack is published.

**Returns**

- `string|nil`: Hex text for `SEALED`.
- `string|nil`: Why not.

### `lookup(sid[, entries])`

The pack this PC's domain publishes.

**Parameters**

- `sid` `string|nil`: The joined domain's SID as raw bytes.
- `entries` `table`: Sealed entries, the built-in ones by default.

**Returns**

- `string|nil`: Pack id when known.
- `string|nil`: Publisher source when known.

### `isKnownSource(id, source)`

Check whether the source is the one this PC's domain publishes for this pack id.

Asks Windows for the domain itself: the elevated installer must not take the caller's word.

**Parameters**

- `id` `string`: Pack id.
- `source` `string`: Normalized publisher source.

**Returns**

- `boolean`

### `decide(opts)`

Decide whether to check a publisher or offer its pack once a manifest is available.

**Parameters**

- `opts` `table`: Machine installation status (`installed`), trusted `policy`,
  `domain_sid`, `declined` versions keyed by pack id and decimal version,
  optional `manifest` and `requested` for Check for Updates.

**Returns**

- `table|nil`: Action with `kind` ("check" or "offer"), `id` and `source`,
  or nil when no action is due.


[← API Reference](API-Reference)
