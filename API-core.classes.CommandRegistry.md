# core.classes.CommandRegistry

What the command bar can do: every command, from the host and from extensions.

This class holds the data and the matching; `core.ui.CommandPalette` draws it.
It touches no widgets, so all of it runs under the busted suite.

### Three ways to fill the list

  * **Commands** (`register`): a title and a function. `HostAPI:addCommand` is the
    extension route, and everything an extension adds is removed with it.
  * **Menu items**: `HostAPI:addMenuItem` registers each one here too, so an
    extension that has never heard of the command bar is already in it.
  * **Providers** (`addProvider`): a function that answers a query with items, for
    lists that change (open tabs, themes) or that are too long to register one by
    one. A provider with a `prefix` owns that prefix: `task build` goes only to the
    tasks provider, which is how Tasks plugs in.

### What an item is

    { id = "host.settings", title = "Open Settings", category = "Host",
      keywords = "preferences options", detail = "Ctrl+,",
      when = function() return true end, run = function() ... end }

`title` and `run` are required. `category` shows in front of the title, `keywords`
are searched but not shown, and `when` hides the item while it returns false.

### `core.classes.commandregistry:score(query, text)`

Score `query` against `text`: nil when it does not match, higher when it is better.

A match is the query's characters appearing in order, ignoring case. Runs of
consecutive characters and matches at the start of a word score more, so "cfu"
finds "Check for Updates" and an exact prefix beats a scattered hit.

**Parameters**

- `query` `string`
- `text` `string`

**Returns**

- `number|nil`

### `core.classes.commandregistry:isAddress(text)`

Is `text` a lunar address rather than a search?

**Parameters**

- `text` `string`

**Returns**

- `boolean`

### `core.classes.commandregistry:initialize([opts])`

Create an empty registry.

**Parameters**

- `opts` `table`
  - `opts.open_address` `function`: `fn(uri)`: opens a lunar address; returns
  `true`, or `nil, message`
  - `opts.settings` `function`: `core.classes.SettingsManager`, for the recent list

### `core.classes.commandregistry:register(spec[, owner])`

Add a command, replacing any with the same `id`.

**Parameters**

- `spec` `table`: see the class description; `id` defaults to `category.title`
- `owner`: who to remove it with (see `removeOwned`)

**Returns**

- `table|nil`: the stored item, or nil when `title` or `run` is missing

### `core.classes.commandregistry:addProvider(spec, owner)`

Add a provider.

**Parameters**

- `spec` `table`
  - `spec.id` `string`
  - `spec.items` `function`: `fn(query) -> { item, ... }`
  - `spec.prefix` `string`: when set, typing this prefix sends the rest of the
  text to this provider alone (`"task "`), and nothing else answers
  - `spec.title` `string`: what the bar shows while the prefix is active
- `owner`: who to remove it with

**Returns**

- `table|nil`: the stored provider

### `core.classes.commandregistry:removeOwned(owner)`

Remove everything `owner` added (an extension unloading).

**Parameters**

- `owner`

### `core.classes.commandregistry:commands()`

The registered commands, in order.

### `core.classes.commandregistry:query(text)`

Answer what is in the bar.

Empty text lists the recent commands, then everything else in registration order.
A lunar address offers to open that address. A provider's prefix hands the rest of
the text to that provider. Anything else is a fuzzy search of every command and
every provider without a prefix.

**Parameters**

- `text` `string`

**Returns**

- `{table,...}`: items, best first
- `table`: the prefix provider answering, when there is one

### `core.classes.commandregistry:run(item)`

Run an item and remember it for the top of the empty list.

**Parameters**

- `item` `table`

**Returns**

- `boolean`: ok
- `string`: message from a failing command


[← API Reference](API-Reference)
