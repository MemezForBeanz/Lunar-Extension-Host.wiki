# core.ui.StatusBar

The bottom status bar: background work, a status line, extension status elements and the
update indicator.

Extensions reach it through `HostAPI` (`setStatus`, `setUpdateState`,
`addStatusElement`, `activity`); the host builds it once.

The widget tree is a `core.lui` component driven by one store: each method below
writes the store and flushes, so a call takes effect before it returns, as it did when
the methods wrote attributes by hand. Three things stay imperative, through refs:
the status fade (an animated colour the theme also owns), the Settings button's
pressed colour (the theme pass writes the same attribute), and the two icon spinners
(`core.ui.StatusIcon` widgets embedded with `ui.Native`).

### `core.ui.statusbar.UPDATE_STATES(current, tip)`

Update indicator states: the pre-rasterized Carbon icon and its tooltip.

**Parameters**

- `current`
- `tip`

### `core.ui.statusbar.ACTIVITY_WIDTH()`

How wide the activity slot's text is.

Fixed, so that progress ticking over doesn't
lay the whole window out again.

### `core.ui.statusbar:parse_rgb(value)`

Parse an IUP `"R G B"` colour into three numbers (nil if it isn't one).

**Parameters**

- `value`

### `core.ui.statusbar:new(opts)`

**Parameters**

- `opts` `table`
  - `opts.iup` `table`
  - `opts.icon_dir` `string`: the rasterized Carbon icons (assets/Icons)

### `core.ui.statusbar:widget()`

The bar itself.

### `core.ui.statusbar:setSettingsShown(shown)`

The gear steps aside while the sidebar shows its own Settings row.

**Parameters**

- `shown`

### `core.ui.statusbar:setSettingsActive(selected[, colors])`

Show the gear pressed while Settings is the page on screen.

Written straight to the widget on every call: the theme pass restyles the same
attribute, so it is not state this bar can diff against.

**Parameters**

- `selected` `boolean`
- `colors` `table`: the `statusbar_button`-style `{ bg, pressed }`

### `core.ui.statusbar:onActivity(fn)`

Set what a click on the activity slot does.

**Parameters**

- `fn`

### `core.ui.statusbar:activityAnchor()`

Where the activity panel opens from: the bar's left end, which nothing pushes along.

### `core.ui.statusbar:extBox()`

The box extension status elements go in (HostAPI's `status_box`).

### `core.ui.statusbar:updateIcon()`

The update indicator (a `core.ui.StateIcon`).

### `core.ui.statusbar:setMotion(director)`

Animate status changes through this director (it is built after the bar).

**Parameters**

- `director`

### `core.ui.statusbar:setActivity([view])`

Show what `core.classes.Activity` says is going on.

**Parameters**

- `view` `table`: `{ state, text, tip }`; nil empties the slot

### `core.ui.statusbar:setStatus(msg[, state])`

Show a status message.

The new text fades in rather than replacing the old one: the bar is
peripheral, and a hard swap there draws the eye more than the information
usually deserves (motion role `status_change`, so a theme can retime it). IUP
has no per-widget opacity, so the fade runs the text colour from the bar's
background up to its resting colour, both read from the live widget so it
follows the theme.

**Parameters**

- `msg` `string`
- `state` `string`: the status icon's state (default "queued")

### `core.ui.statusbar:setUpdateState(state[, tooltip])`

Show an update state (`StatusBar.UPDATE_STATES`; unknown means current).

**Parameters**

- `state` `string`
- `tooltip` `string`: replaces the state's own

### `core.ui.statusbar:startUpdateSpin()`

Spin the update indicator while a check runs.

### `core.ui.statusbar:setReveal(progress)`

Occupy a fraction of the bar's height without changing any content state.

**Parameters**

- `progress`

### `core.ui.statusbar:revealedHeight()`

How tall the bar is right now, for whatever shares the window's height with it.

A
hidden bar's RASTERSIZE can't say: "x0" means no size set, not no height.

**Returns**

- `number|nil`: pixels, or nil before the first `setReveal`


[← API Reference](API-Reference)
