# core.classes.TabOrder

Drag-and-drop behaviour for the host's tab strips.

Installed on the main `iup.flattabs` and on every group strip
(`core.classes.TabGroups`), so a group's sub-bar drags exactly like the main
bar. Handles three gestures:

  * **reorder** — drop a tab on the left or right quarter of another tab
  * **group together** — drop a tab on the middle of another tab; both become
    members of a new group, browser-style
  * **move into a group** — drop a tab on the middle of an existing group tab,
    or drag it into that group's sub-bar directly

Hovering a group tab during a drag springs it open after a short delay, so a
tab can be dropped at a specific position inside the group rather than only
appended to it. Right-click offers the same operations as menu items.

### FLAT_BUTTON_CB, not BUTTON_CB

`IupFlatTabs` is a canvas that registers **its own** `BUTTON_CB` in
`iFlatTabsCreateMethod` (`iup_flattabs.c`), and that internal handler is what
implements tab switching, the tab-strip scroll arrows, `SHOWCLOSE` and
`EXTRABUTTONS`. Assigning `button_cb` from Lua replaces it wholesale: click-to-
switch would have to be reimplemented, and the strip's scroll arrows never
appear.

`FLAT_BUTTON_CB` is the callback the control provides for exactly this. The
internal handler invokes it first and then proceeds with its own work unless
the callback returns `IUP_IGNORE`. Hooking there gets drag-and-drop *and* keeps
every native behaviour, including the scroll arrows the strip draws at its ends
once the tabs overflow.

Because the native handler still performs the switch, `TABCHANGE_CB` fires for
ordinary clicks again; `on_switch` remains for the programmatic switches this
module and `TabGroups` perform, which IUP does not report.

### `core.classes.taborder:initialize(opts)`

Create the drag coordinator.

`opts` fields:

  * `iup` — the IUP binding
  * `settings` — `core.classes.SettingsManager` (unused directly; the layout is
    persisted by `TabGroups`, which owns the tree)
  * `on_switch` — called after a programmatic tab change so the host can
    re-scope menus and status-bar elements
  * `prompt` — `fn(title, default) -> string|nil`, used for group naming
  * `motion` — optional `core.ui.TabDragMotion`, which draws what a drag is
    about to do. Purely presentational: every drop decision below is made
    identically with or without it.

**Parameters**

- `opts` `table`: construction options (see above)

### `core.classes.taborder:setPanes(panes, dialog)`

Connect the split workspace, so a tab dragged off the bars snaps into a pane.

**Parameters**

- `panes` `table`: a `core.classes.PaneGrid`
- `dialog` `userdata`: the main dialog, parent of the snap preview

### `core.classes.taborder:setMotion(motion)`

Attach the drag-feedback renderer (`core.ui.TabDragMotion`).

Optional; without it the gestures behave identically but show no feedback.

**Parameters**

- `motion` `TabDragMotion`: the renderer

### `core.classes.taborder:setTransition(transition)`

Attach the tab-page transition (`core.ui.TabTransition`).

Installed on every strip this class manages, so a group's sub-bar animates its
page switches exactly like the main bar.

**Parameters**

- `transition` `TabTransition`: the transition controller

### `core.classes.taborder:setGroups(groups)`

Attach the `core.classes.TabGroups` instance whose tree this manipulates.

**Parameters**

- `groups` `TabGroups`: the group manager

### `core.classes.taborder:setStandIn(strip, stand_in, toolbar, drop_rect)`

Register a toolbar view.

Positions match the root, including hidden tabs.

**Parameters**

- `strip`
- `stand_in`
- `toolbar`
- `drop_rect`

### `core.classes.taborder:fromView(view, fn, ...)`

Forward a toolbar event using that toolbar's geometry for the captured pointer.

**Parameters**

- `view`
- `fn`
- `...`

### `core.classes.taborder:install(strip)`

Install drag, hover and right-click handling on a tab strip.

Safe to call more than once for the same strip. Called by `TabGroups` for the
root strip and for every group strip it creates.

**Parameters**

- `strip` `userdata`: an `iup.flattabs` handle


[← API Reference](API-Reference)
