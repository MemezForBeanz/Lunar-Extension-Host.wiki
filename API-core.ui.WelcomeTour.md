# core.ui.WelcomeTour

Multi-page welcome tour dialog shown on first launch.

Walks the user through three pages: a Lunar overview, extensions and org packs,
and help/feedback resources.  Persists completion or dismissal through the
`SettingsManager` keys `welcome_tour_completed` and `welcome_tour_dismissed`.

### `show([opts])`

Show the welcome tour dialog and block until the user completes or dismisses it.

Persists the result to `settings` when provided.
**opts fields:**

* `iup` `userdata` *(required)* — IUP library reference.
* `settings` `table` *(optional)* — `SettingsManager` instance; used to persist
  `welcome_tour_completed` / `welcome_tour_dismissed`.
* `notify_tree_change` `function(dlg)` *(optional)* — called with the dialog handle
  so the host can register it for theme-tree updates.

**Parameters**

- `opts` `table`: Options (see above).

**Returns**

- `string`: `"completed"` when the user clicked Finish, `"dismissed"` otherwise.


[← API Reference](API-Reference)
