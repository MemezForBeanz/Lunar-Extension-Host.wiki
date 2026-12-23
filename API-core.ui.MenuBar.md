# core.ui.MenuBar

Builds the host application menu bar: File, View, Extensions, Help.

The host contributes minimal items per menu (File → Exit; Help → About) and
exposes each menu handle plus its anchor item so the `HostAPI` can let extensions
append their own entries.

### `build(deps)`

Build the application menu bar.

**deps fields:**

* `iup` `userdata` — IUP library reference.
* `app_title` `string` — Application title shown in the About dialog.
* `app_version` `string` — Application version shown in the About dialog.
* `ext_mgr` `table` — `ExtensionManager` instance (used by "Reload Extensions").
* `set_status` `function(msg)` — host status-bar update callback.
* `build_ext_ctx` `function() -> ctx` — factory for the extension context passed to `reloadAll`.
* `on_reload` `function()` *(optional)* — called after a successful reload. The host
  uses it to re-apply the tab-group layout: a reload appends every extension tab
  back at the root strip, so without this the user's groups would come back empty.
* `on_show_tab_bars` `function()` *(optional)* — expands every group strip.

**Parameters**

- `deps` `table`: Dependency table (see above).

**Returns**

- `userdata`: IUP menu widget to assign to the dialog's `MENU` attribute.
- `table`: Handle table with keys: `ext_menu`, `ext_submenu`, `file_menu`,
  `file_exit`, `view_menu`, `show_tab_bars`, `help_menu`, `help_submenu`, `help_about`.


[← API Reference](API-Reference)
