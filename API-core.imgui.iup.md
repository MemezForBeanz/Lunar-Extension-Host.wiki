# core.imgui.iup

The `iup` table of the ImGui host: IUP's Lua API over a virtual widget tree.

Code written for iuplua (the host's own UI and every extension) runs against this
table unchanged: the same constructors, functions, constants, key codes and
callback conventions. Instead of creating native controls, each constructor builds
an element (`core.imgui.Element`), and `core.imgui.Runtime` lays the tree out and
draws it with Dear ImGui every frame.

### `_status(m)`

Build a status string from flags (used by the runtime when firing BUTTON_CB/MOTION_CB).

**Parameters**

- `m`

### `SetAttributes(h, list)`

`iup.SetAttributes(h, "A=1, B=two")`

**Parameters**

- `h`
- `list`

### `GetAllDialogs(max_n)`

Names of the named dialogs (iuplua returns the table and its length).

**Parameters**

- `max_n`

### `GetAllNames(max_n)`

Names of every named element (iuplua returns the table and its length).

**Parameters**

- `max_n`

### `GetDialogChild(h, name)`

Find a child by NAME anywhere under the dialog of `h`.

**Parameters**

- `h`
- `name`

### `_textWidth(h, text)`

Is this value a handle of this host?

iupdrvFontGetStringWidth: the width of one line of text in the element's font.

**Parameters**

- `h`
- `text`


[← API Reference](API-Reference)
