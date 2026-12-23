# core.ui.DiffView

Read-only comparison surface in the Code workbench.

The displayed documents contain alignment rows, but language servers receive
only the original text. Adapters translate every gesture and diagnostic at
the boundary so presentation never changes the document's protocol positions.

### `core.ui.diffview:new(opts)`

Create a diff from validated, loaded sides.

Workbench owns file I/O and tabs.

**Parameters**

- `opts`

### `core.ui.diffview:jump(delta)`

Move to a change, wrapping to the other end of the comparison.

**Parameters**

- `delta`

### `core.ui.diffview:setMode(mode)`

Change presentation while keeping the selected source hunk in view.

**Parameters**

- `mode`

### `core.ui.diffview:focus(side, line)`

Reveal a one-based source position, expanding its context when necessary.

**Parameters**

- `side`
- `line`

### `core.ui.diffview:detach()`

Release both protocol documents before the workbench destroys the page.

### `core.ui.diffview:refreshStatus()`

Refresh both language notices after a server state change.

### `core.ui.diffview:definition()`

The workbench's definition command follows the currently focused source.


[← API Reference](API-Reference)
