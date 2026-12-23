# core.ui.FeedbackDialog

Feedback dialog that lets the user edit, send, copy, or save a pre-filled draft.

The draft template includes the app version, current Lunar address, and loaded extension list.
Sending submits to the configured backend via an optional `opts.submit` callback; the dialog never
sends anything automatically.

### `show([opts])`

Show the feedback dialog and block until the user closes it.

The draft is pre-filled with app info, the current route, and loaded extensions.
**opts fields:**

* `iup` `userdata` *(required)* — IUP library reference.
* `app` `table` *(optional)* — table with `title` and `version` strings for the draft header.
* `host` `table` *(optional)* — host object; `host:listLoadedExtensions()` populates
  the extension list and `host:currentRoute()` populates the current address.
* `route` `string` *(optional)* — explicit current address override (takes precedence over
  `host:currentRoute()`).
* `submit` `function(text, done)` *(optional)* — sends the draft to the backend and calls
  `done(result, err)` when it finishes (later, without blocking the window, or at once).
  When `nil` the Send button is disabled. `result` may be a table with a `feedback_id` field.
* `set_status` `function(msg)` *(optional)* — host status-bar callback for send/copy/save events.
* `parent` `userdata` *(optional)* — IUP dialog handle for `PARENTDIALOG`.
* `notify_tree_change` `function(dlg)` *(optional)* — called with the dialog handle for
  theme-tree registration.

**Parameters**

- `opts` `table`: Options (see above).


[← API Reference](API-Reference)
