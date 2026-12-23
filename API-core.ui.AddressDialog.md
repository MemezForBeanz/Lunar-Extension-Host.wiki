# core.ui.AddressDialog

Modal dialog for opening a `lunar://` addressable view or plugin action.

Presents a text input pre-filled with an optional default value, a status label
for error feedback, and Open/Cancel buttons.  The dialog dispatches the entered
address through `host:dispatchRoute` and closes only on success; errors are
surfaced in the status label so the user can correct the address without reopening.

### `show(opts)`

Show the address dialog and block until the user opens or cancels.

**opts fields:**

* `iup` `userdata` *(required)* — IUP library reference.
* `host` `table` *(required)* — host object with a `dispatchRoute(uri)` method.
* `value` `string` *(optional)* — pre-filled text in the input box.
* `parent` `userdata` *(optional)* — IUP dialog handle for `PARENTDIALOG` centering.
* `notify_tree_change` `function(dlg)` *(optional)* — called with the new dialog
  handle so the host can register it for theme-tree updates.

**Parameters**

- `opts` `table`: Options (see above).


[← API Reference](API-Reference)
