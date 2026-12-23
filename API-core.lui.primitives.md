# core.lui.primitives

The primitives: one entry per host widget kind, declared as data.

A primitive is a table:

    {
      name = "Button", class = "flatbutton",      -- the iup class it creates
      groups = { P.common, P.control, {...} },    -- props -> attributes (core.lui.props)
      controlAlign = true,    -- accepts align/valign for its caption
      extra = { items = check },                  -- props handled outside the groups
      content = "TITLE",      -- string children become this attribute (leaf controls)
      leaf = true,            -- element children are an error
      live = { VALUE = true },-- compare with the widget, not the last write (controlled)
      late = { VALUE = true },-- written after the children/items exist
      events = { onClick = { "flat_action", function(self, ...) return event end } },
      derive = function(props, out) end,          -- extra attribute rules
      mount = function(D, props, hrec) return handle, instance end, -- custom creation
      update = function(D, fiber, props, old) end,                  -- custom updates
    }

**Events.** Every handler receives one table, the same shape everywhere:
`{ type = "click"|"change"|"key"|"focus"|"blur"|"activate"|"close"|"show"|"draw"|
"mouse"|"motion"|"resize", target = widget, ... }` plus, where they apply, `value`,
`text`, `previous`, `key`, `x`, `y`, `button`, `pressed`, `width`, `height`. An
adapter returning nil drops the callback (it was not that event). A handler may
return `ui.CLOSE`, `ui.IGNORE` or `ui.CONTINUE`; nothing means the default.

`ui.host("flatseek")` builds a primitive for any iup class with the common props and
the `iup = { ... }` namespace.

### `ZBox()`

Children stacked on one another; `selected` (1-based) is the one shown.

### `Spacer()`

Takes the free space along its box (or a fixed `size`).

### `Frame()`

A frame with a themed border.

`title` is its caption.

### `Scroll()`

A scroll box around one child.

### `Tabs()`

Tabs: each child is a page, titled by its own `tabTitle`.

`selected` is the 1-based
page shown; `onChange{ value = index, previous = index }`.

### `Text()`

Text drawn by IUP itself (`flatlabel`): the string children are the text.

### `Label()`

A native label: text, or an `image`.

### `Image()`

An image: `image` is a handle name.

### `Toggle()`

A check box or switch (`flattoggle`).

`checked` makes it controlled;
`onChange{ value = checked }`.

### `Input()`

A text entry (`text`).

`value` makes it controlled: VALUE is written only when it
differs from what the widget holds, so typing keeps the caret where it is.

### `List()`

A list IUP draws (`flatlist`).

`items` is a list of strings, `selected` the 1-based
selected item; `onChange{ value = index, text }`, `onActivate{ value = index, text }`
(double-click).

### `Canvas()`

A drawing surface (`canvas`).

`onDraw{}` paints (call iup.Draw* on `e.target`);
`onMouse{ button = 1|2|3, pressed, x, y }`, `onMotion{ x, y }`, `onResize{ width, height }`.

### `Dialog()`

A dialog around one child.

Mount it with `ui.mount` and show the root's widget.
`onKey{ key }`, `onClose{}`, `onShow{ value = state }`.

### `Dropdown()`

A themed dropdown (`core.ui.FlatDropdown`).

`items`, `selected` (1-based),
`placeholder`, `width`, `grow` (boolean), `font`, `role`, `columns`, `lines`;
`onChange{ value = index, text = label }` when the user picks.


[← API Reference](API-Reference)
