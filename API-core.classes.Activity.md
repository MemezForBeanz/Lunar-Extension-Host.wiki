# core.classes.Activity

Everything Lunar is doing in the background, for this session only.

Tools come and go from view as the user changes tab, and the work they started
carries on. This is the one record of that work. It holds the data and the wording;
`core.ui.StatusBar` and `core.ui.ActivityPanel` draw it, and it touches no widgets,
so all of it runs under the busted suite.

An entry starts with `Activity:start` (extensions use `HostAPI:activity`) and is
driven through the handle that returns:

    local work = ctx:activity({ title = "Build Queue", cancel = stop }, M)
    work:progress(3, 12, "Building RomBuilder")
    work:finish(false, "2 of 12 failed")

`cancel` is what makes an entry cancellable. Leave it out for work that can't be
stopped safely part way, such as a firmware flash, and no Cancel is offered.

Nothing here is saved. History across restarts is deliberately out of scope.

### `Activity.static.LIMIT()`

How many entries a session keeps.

Running entries are never dropped.

### `Activity.static.RESULT_SECONDS()`

How long a result stays in the status bar, in seconds.

### `Handle:progress([done[, total[, message]]])`

Report how far along the work is.

Anything left out keeps its last value.

**Parameters**

- `done` `number`
- `total` `number`: a total of 100 reads as a percentage
- `message` `string`

### `Handle:finish(ok[, summary])`

End the work.

Later calls do nothing.

**Parameters**

- `ok`: `true`, `false`, or `"cancelled"` for work the user stopped
- `summary` `string`: one line on how it ended

### `Handle:cancel()`

Ask for the work to stop, as the panel's Cancel does.

**Returns**

- `boolean`: asked

### `Handle:id()`

The entry's id.

### `Handle:isRunning()`

`true` while the work is running.

### `core.classes.activity:initialize([opts])`

**Parameters**

- `opts` `table`
  - `opts.now` `function`: `fn() -> seconds`
  - `opts.limit` `number`

### `core.classes.activity:subscribe(fn)`

Hear about changes.

**Parameters**

- `fn` `function`: `fn(event, item)`, where `event` is `"ended"` just after work
  ends and `"changed"` for anything that changes what is shown

### `core.classes.activity:start(spec)`

Record new work.

**Parameters**

- `spec` `table`: `title`; optional `tool` (the extension's name), `owner`, `tab`
  (the id of the tab that shows it), `cancel` (`fn()`) and `manual`, which marks an
  entry the caller opened itself, so a job it starts joins it (see `openManual`)

**Returns**

- `table`: a handle

### `core.classes.activity:cancel(id)`

Ask an entry's work to stop.

The entry stays running until the tool reports that it has ended. If asking throws,
the entry goes back to being cancellable and says why.

**Parameters**

- `id` `number`

**Returns**

- `boolean`: asked
- `string`: why not

### `core.classes.activity:get(id)`

An entry by id.

**Parameters**

- `id`

### `core.classes.activity:list()`

Every entry, newest first.

**Returns**

- `{table,...}`

### `core.classes.activity:running()`

Running entries, oldest first, so the one in the status bar holds its place.

**Returns**

- `{table,...}`

### `core.classes.activity:openManual(owner)`

The owner's running entry that it opened itself, if any.

A job started during one
reports into it instead of adding a second entry for the same work.

**Parameters**

- `owner`

**Returns**

- `table`: the entry's handle

### `core.classes.activity:unviewed()`

How many failures the user hasn't seen.

### `core.classes.activity:markViewed([which])`

Mark failures as seen.

**Parameters**

- `which` `number|function`: an entry's id, or `fn(item) -> boolean`; all
  of them when left out

### `core.classes.activity:removeOwned(owner)`

End and disown an unloading owner's entries.

Nothing is toasted for these, and
their closures are dropped so a finished entry doesn't pin the extension.

**Parameters**

- `owner`

### `Activity.static.elapsed(seconds)`

The time since `seconds` ago, as a row shows it: `12s`, `3m 05s`, `1h 02m`.

**Parameters**

- `seconds` `number`

**Returns**

- `string`

### `Activity.static.label(item)`

An entry's title with its progress: `Build Queue 3 of 12`, `Flash 40%`.

**Parameters**

- `item` `table`

**Returns**

- `string`

### `Activity.static.fraction(item)`

How far along an entry is, 0 to 1, or nil when it hasn't said.

**Parameters**

- `item` `table`

**Returns**

- `number|nil`

### `core.classes.activity:status([now])`

What the status bar should show now.

**Parameters**

- `now` `number`

**Returns**

- `table|nil`: `{ state, text, tip }`, where `state` is `running`, `ok`, `failed`,
  `cancelled` or `attention`; nil when there is nothing to say

### `core.classes.activity:needsTick([now])`

`true` while the status will change on its own, so something has to look again.

**Parameters**

- `now` `number`

**Returns**

- `boolean`


[← API Reference](API-Reference)
