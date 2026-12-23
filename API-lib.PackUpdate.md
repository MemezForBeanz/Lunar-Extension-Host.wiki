# lib.PackUpdate

Discover and stage updates from an organization pack's publisher.

### `validate_manifest(data, installed_id)`

Validate a schema-1 manifest and return only fields this build uses.

**Parameters**

- `data`
- `installed_id`

### `check(source, installed_version, app_version, opts, done)`

Start a check.

`done` receives available, up_to_date, or unavailable.
`installed_version` is nil for a first install. Set `opts.installed_id` if
the publisher must provide a particular pack id.

**Parameters**

- `source`
- `installed_version`
- `app_version`
- `opts`
- `done`


[← API Reference](API-Reference)
