# core.ui.NameDialog

Modal single-line text prompt, drawn entirely with flat controls.

A themed replacement for `iup.GetText` / `iup.scanf` / `iup.GetParam`, all of
which build their own native window and would reintroduce the light-on-dark
problem the theme system exists to remove. Used for naming and renaming tab
groups; general enough for any short "what should this be called" question.

### Why each control is what it is

* Buttons are flat buttons (`ui.Button`), not `iup.button`. A native Win32 button
  paints itself from the system theme and ignores `BGCOLOR`, so it stays light on a
  dark theme and flashes the shell's blue on hover.
* The entry is `iup.text` (`ui.Input`) because IUP has no flat text-entry control,
  but it is given `BORDER="NO"` (which removes the native 3D edge) and wrapped in a
  flat frame that supplies a themed border instead. This is the same arrangement
  `core.ui.FolderDialog` uses for its own prompts.

Every control carries a theme role so `core.classes.ThemeManager` can colour it, and
the finished dialog is handed to `notify_tree_change` before it is shown so the
active theme is applied to the whole tree.

It is shown through `core.ui.ModalMotion` rather than `iup.Popup` directly, so
it dims the page behind it and rises into place like every other modal in the
host, and so confirming reads differently from cancelling.

### `Prompt(p)`

The prompt as a component.

`p.finish(kind, text)` closes it ("confirm" or "cancel").

**Parameters**

- `p`

### `show(opts)`

Show the prompt and block until the user confirms or cancels.

`password = true` masks the entry and preserves surrounding whitespace.

**opts fields:**

* `iup` `userdata` *(required)* — IUP library reference.
* `title` `string` *(optional)* — window caption.
* `label` `string` *(optional)* — text above the input.
* `value` `string` *(optional)* — pre-filled text, selected on open so typing replaces it.
* `ok` `string` *(optional)* — confirm button caption; defaults to `"OK"`.
* `parent` `userdata` *(optional)* — dialog handle for `PARENTDIALOG` centering.
* `notify_tree_change` `function(dlg)` *(optional)* — theme hook for the new dialog.

**Parameters**

- `opts` `table`: Options (see above).

**Returns**

- `string|nil`: The trimmed text, or `nil` when cancelled or left empty.


[← API Reference](API-Reference)
