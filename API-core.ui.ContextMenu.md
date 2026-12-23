# core.ui.ContextMenu

Declarative wrapper around IUP popup menus for the right-click actions pattern.

Extensions describe a menu as a flat list of entry specs and pop it at the cursor;
the class owns the IUP handles and rebuilds them whenever the spec changes.

An **entry spec** is a table in one of two forms (array order = menu order):

  * `{ title = "Label\tCtrl+X", action = fn }` — a clickable item.  The
    optional `active = false` field disables the item.
  * `{ separator = true }` — a horizontal divider.

Action accelerators (after `\t`) are display-only hints; actual keyboard
shortcuts must be registered separately (e.g. via `ctx:addShortcut`).

### `core.ui.contextmenu:initialize(iup[, items])`

Create a new ContextMenu.

**Parameters**

- `iup` `userdata`: The IUP library reference (passed in by the host).
- `items` `table`: Initial entry-spec array; may be `nil` and set later via `setItems`.

**Returns**

- `ContextMenu`: New instance.

### `core.ui.contextmenu:setItems(items)`

Replace the menu contents.

Safe to call repeatedly; the previous IUP menu handle is destroyed first.

**Parameters**

- `items` `table`: Array of entry-spec tables (see module description).

**Returns**

- `ContextMenu`: `self` for chaining.

### `core.ui.contextmenu:handle()`

Return the underlying IUP menu handle.

Rarely needed directly; prefer `popup` for showing the menu.

**Returns**

- `userdata`: IUP menu handle, or `nil` if no items have been set.

### `core.ui.contextmenu:popup([x=iup.MOUSEPOS[, y=iup.MOUSEPOS]])`

Pop the menu up at an absolute screen position.

When no coordinates are supplied the menu appears at the mouse cursor.

**Parameters**

- `x` `number`: Absolute screen X position.
- `y` `number`: Absolute screen Y position.

### `core.ui.contextmenu:destroy()`

Destroy the underlying IUP menu handle and free its resources.

The instance is unusable after this call.


[← API Reference](API-Reference)
