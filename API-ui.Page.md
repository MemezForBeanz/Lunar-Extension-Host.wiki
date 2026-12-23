# ui.Page

Declarative tool workspace.

No extension logic or per-frame work lives here.

### `self:measure(w)`

Would the header's buttons leave the state line less than it needs to read?

Uses
the natural widths of the last layout (ImGui host); elsewhere the header is kept.

**Parameters**

- `w`

### `self:openDock(on, how)`

Open or close the output dock.

An open asked for by the user (or by a call
without `how`) holds even in a short pane; `how == "auto"` (a failure arriving)
lets the dock give way to the work when the pane is short.

**Parameters**

- `on`
- `how`


[← API Reference](API-Reference)
