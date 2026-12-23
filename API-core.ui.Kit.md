# core.ui.Kit

Small shared pieces every tool page is built from: Carbon icons that follow the
theme, buttons that carry them, status lines, empty states, and showing or hiding part
of a page safely.

A page built from these reads as one product whichever extension drew it: the same
glyph means the same state, and an empty pane says what it is for in the same place.

### `rowFrame(iup, widget)`

The edge a row list sits in: the look of a bordered list, and room for its rounded corners.

**Parameters**

- `iup`
- `widget`

### `STATUS(ok, role)`

What each status looks like: its Carbon glyph and colour role.

**Parameters**

- `ok`
- `role`

### `ORIGINAL_ICONS()`

`M.icon` draws a picture in its own colours with the role "original".

### `setIconDir(dir)`

Say where the Carbon icon set lives.

The host calls this once at startup.

**Parameters**

- `dir`

### `icon(iup, name[, size=16[, role="neutral"]])`

An image handle for a Carbon icon in a theme role, or nil without an icon system.

**Parameters**

- `iup` `userdata`
- `name` `string`: icon file name, no extension
- `size` `number`
- `role` `string`: a `VectorIcon.roleColor` role
  ("original": an SVG or PNG path's own colours, such as a product's mark)

### `bindIcon(iup, widget, name[, opts])`

Put a themed icon on a widget and keep it the right colour across theme switches.

**Parameters**

- `iup` `userdata`
- `widget`
- `name` `string`
- `opts` `table`: `size`, `role`, `attribute` (default IMAGE)

### `unbindIcon(iup, widget[, attribute])`

Take a widget's themed icon away, so theme switches leave it alone.

**Parameters**

- `iup` `userdata`
- `widget`
- `attribute` `string`: default IMAGE

### `releaseIcon(iup, widget, attribute)`

Give a widget's icon to another owner (an animated state icon), which paints it from now on:
with two owners the one that repainted last after a theme change won, in no fixed order.

**Parameters**

- `iup` `userdata`
- `widget`
- `attribute` `string`

### `inset(iup, widget, side)`

Hand a widget a little air on one side, so panes either side of a divider don't sit on it.

**Parameters**

- `iup` `userdata`
- `widget`
- `side` `string`: "left" or "right"

**Returns**

- `ihandle`: the wrapped widget

### `notificationFill([palette])`

The fill behind an inline notification in the current theme: Carbon's low-contrast rule
(a layer one step above the page) in Carbon, the raised layer elsewhere.

**Parameters**

- `palette` `table`: default: the active theme's

**Returns**

- `string|nil`: "r g b"

### `notification(iup, opts)`

An inline notification: status glyph and sentence, one recovery action, Dismiss.

**Parameters**

- `iup` `table`: the iup binding the widgets are built with
- `opts` `table`: `kind`, `title`, `action` (`{ title, action }`)

### `button(iup, opts)`

A button with a leading Carbon icon.

**Parameters**

- `iup` `userdata`
- `opts` `table`: `title`, `icon`, `role` (default actionbutton), `action`, `tip`,
  `icon_role` (default: text-coloured on a primary, neutral otherwise)

**Returns**

- flatbutton

### `copyButton(iup, opts)`

Copy callbacks return false on failure; the button keeps a fixed icon box.

**Parameters**

- `iup`
- `opts`

### `disclosure(iup, opts)`

A disclosure button with the shared 90-degree chevron state.

**Parameters**

- `iup`
- `opts`

### `iconize(iup, map)`

Put Carbon icons on a set of existing buttons.

**Parameters**

- `iup` `userdata`
- `map` `table`: `{ { button, icon_name[, role] }, ... }`; nil buttons are skipped

### `statusLine(iup[, kind[, text]])`

A line of text led by a status glyph.

**Parameters**

- `iup` `userdata`
- `kind` `string`: a key of `M.STATUS`
- `text` `string`

**Returns**

- flatlabel

### `setStatus(iup, line, kind, text)`

Change what a status line says.

**Parameters**

- `iup`
- `line`
- `kind`
- `text`

### `show(iup, widget, visible, anchor)`

Show or hide part of a page, safely, whichever tab is in front.

A widget with VISIBLE stored on it stops inheriting from its tab, so one made visible
while its tab is behind shows through the tab in front, and stays there. So the attribute
is only ever written while the page is in front, then cleared to rejoin the tab's
own showing and hiding. A hide stays stored: it has to survive the tab being reselected.
Clearing the attribute on a box clears it all the way down, so the hidden parts inside a
box being shown are hidden again here.

**Parameters**

- `iup` `userdata`
- `widget`
- `visible` `boolean`
- `anchor`: any always-visible native control on the same page

### `requirements(iup[, opts])`

One line that says whether a page is ready to use.

A page with prerequisites used to spend a card on them, a row each, whether or not
anything was wrong. This is one line: ready, or the first blocker with the action that
clears it. `Details` lists every item with its action, so nothing is hidden.

**Parameters**

- `iup` `userdata`
- `opts` `table`: `ready` (text when all is well), `anchor` (see `M.show`)

**Returns**

- `table`: `{ widget, anchor, blocker, set = function(items[, ready]) }`. `blocker` is the
  first item in the way, if any; `ready` replaces the text for when all is well; `anchor` is
  a native control that is always on the page. Each item: `label`, `ok`, `problem` (what is
  wrong), `action_title`, `action`, `optional` (never blocks; listed in Details).

### `strip.set(items, ready)`

Replace the list of requirements.

**Parameters**

- `items`
- `ready`

### `emptyPane(iup, opts)`

A pane that says what it is for until it has something to show.

**Parameters**

- `iup` `userdata`
- `opts` `table`: `content` (the real widget), `icon`, `title`, `hint`, and `action`
  (`{ title, run }`), the one thing to do next, as the page's primary button

**Returns**

- `ihandle`: the pane
- `function`: `set_empty(boolean)`
- `ihandle`: the hint label, for text that changes with state


[← API Reference](API-Reference)
