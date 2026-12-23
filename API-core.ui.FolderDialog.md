# core.ui.FolderDialog

Themed, in-app folder picker built entirely from IUP flat controls.

Replaces `iup.filedlg{ DIALOGTYPE = "DIR" }` for folder selection. The native
Win32 folder browser is drawn by the shell and cannot be themed from Lua, so
under any Lunar dark theme it opens as a bright white window. IUP 3.32 has no global that swaps the native dialog for an internal
one -- `IupNewFileDlgOpen` only substitutes a *newer native* Vista+ dialog --
so the only way to honor the active theme is to build the picker from the same
flat controls the rest of the app uses. Every widget here carries a THEMEROLE,
so `ThemeManager:themeWidget(dlg)` (invoked through `notify_tree_change`)
paints it like any other Lunar surface.

### Layout

    +--------------------------------------------------------------+
    | [<] [>] [^] [refresh]   Folder [ path.......... ] [new] [pin] |
    +----------------+---------------------------------------------+
    | PLACES         | [search] [ filter....................... ]  |
    |   Home         | +-----------------------------------------+ |
    |   Documents    | | (icon) subfolder                        | |
    | FAVOURITES     | | (icon) subfolder                        | |
    |   * pinned     | +-----------------------------------------+ |
    | DRIVES         |                                             |
    |   C:\  D:\     |                                             |
    +----------------+---------------------------------------------+
    | status                          [Select Folder]   [Cancel]   |
    +--------------------------------------------------------------+

The sidebar is PERSISTENT rather than a mode the main list switches into: you
can see your pinned folders and drives without losing sight of where you
currently are, which is how every mainstream picker behaves. Both panes are
`iup.flatlist`s, so the whole dialog is themed flat controls end to end.

### Icons

Rendered from the Carbon SVGs in `assets/Icons` through `core.ui.VectorIcon`.
Icons are strictly decorative: `VectorIcon.available` is `false` whenever the
LuaJIT FFI / NanoSVG bridge is missing, so every button also carries a text
title and every row is identified by its label. Nothing here is load-bearing.

### `show(opts)`

Show a modal folder picker and block until the user selects or cancels.

**opts fields:**

* `iup` `userdata` *(required)* — IUP library reference.
* `title` `string` *(optional)* — dialog caption. Defaults to `"Select Folder"`.
* `value` `string` *(optional)* — folder to open at. Falls back to the current
  working directory when missing or non-existent.
* `icon_dir` `string` *(optional)* — directory holding the Carbon `.svg` icons.
  Icons are skipped entirely when absent or when `VectorIcon.available` is false.
* `settings` `table` *(optional)* — `core.classes.SettingsManager`; persists
  `folder_favourites` and `folder_recents`. Places are in-memory only without it.
* `parent` `userdata` *(optional)* — IUP dialog handle for `PARENTDIALOG`.
* `notify_tree_change` `function(dlg)` *(optional)* — called with the dialog handle
  so the host can theme the new widget subtree.

**Parameters**

- `opts` `table`: Options (see above).

**Returns**

- `string|nil`: the selected absolute folder path, or `nil` if cancelled.


[← API Reference](API-Reference)
