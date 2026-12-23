# core.ui.CodeWorkbench

The host's code surfaces: the Code tab, the Problems tab, the problem count in
the status bar, and the `lunar://code/...` addresses that reach them.

Neither tab exists until it is needed. The first `lunar://code/open?path=...`
(a file link in a tool's output, Open File in the command bar, a definition)
creates the Code tab; it is an ordinary tab from then on, so it splits, groups
and drags like any other. A file always opens **there**, never in place of the
page the user was on: following a definition from a tool leaves the tool as it was.

Files open read-only. Edit turns editing on for a file that can be written,
and only then do Save and completion apply.

### `Workbench.MAX_FILE()`

The largest file the Code tab will load.

### `Workbench.HISTORY()`

How many places Back remembers.

### `Workbench.normalizePath(path, windows)`

An absolute path in this platform's spelling, or nil and why not.

**Parameters**

- `path`
- `windows`

### `Workbench.splitPath(path)`

A file's name and the folder it is in.

**Parameters**

- `path`

### `Workbench.index(value)`

Read a `line` or `column` route parameter: one-based in an address, zero-based inside.

**Parameters**

- `value`

### `Workbench.address(path[, line[, column]])`

The address that opens a file at a place.

**Parameters**

- `path` `string`
- `line` `number`: zero-based
- `column` `number`: zero-based

### `Workbench.install(opts)`

Wire the code surfaces into the host.

Called once by `main.lua`.

**Parameters**

- `opts` `table`
  - `opts.iup` `userdata`
  - `opts.host` `core.classes.HostAPI`
  - `opts.dialog` `userdata`: the main dialog
  - `opts.tabs` `userdata`: the main tab strip
  - `opts.groups` `function`: `fn() -> core.classes.TabGroups`
  - `opts.panes` `core.classes.PaneGrid`
  - `opts.commands` `core.classes.CommandRegistry`
  - `opts.palette` `core.ui.CommandPalette`
  - `opts.theme_widget` `function`: `fn(widget)`: theme a new widget tree
  - `opts.settings` `table`: `core.classes.SettingsManager`

**Returns**

- `CodeWorkbench`

### `Workbench:openDiff(spec)`

Validate and load a comparison before creating any widgets.

Failure leaves
the current page intact; every successful open gets its own Code subtab.

**Parameters**

- `spec`

### `Workbench:open(path[, at])`

Open a file in the Code tab and show it.

**Parameters**

- `path` `string`: absolute path (or a `file:` URI)
- `at` `table`: `line`, `column` (zero-based, bytes), `end_line`,
  `end_column`; or `character` with `encoding` for a protocol position

**Returns**

- `boolean`: true
- `nil`
- `string`: why not, for the user

### `Workbench:toggleEdit()`

Turn editing on or off for the file in front.

### `Workbench:save(doc)`

Save the file in front (or `doc`).

**Parameters**

- `doc`

**Returns**

- `boolean`

### `Workbench:back()`

Go back to where the caret was before the last jump.

### `Workbench:forward()`

Undo a `back`.

### `Workbench:showProblems()`

Show the Problems tab, creating it the first time.

### `Workbench:chooseFile()`

Ask for a file and open it.

### `Workbench:restartServers()`

Restart every language server that has a file open.

### `Workbench:refreshSettings()`

Add (or rebuild) the Language servers section in Settings: one row per
registered server, saying whether it was found and letting the user point at
one.

Call after extensions have loaded.


[← API Reference](API-Reference)
