# winredraw

Batch window repaints by suspending and resuming drawing.

Wraps the Win32 `LockWindowUpdate` / `RedrawWindow` pair so that a theme
switch can update every widget attribute without triggering a per-widget
repaint. The host dialog (top-level window) is always targeted, so a
single `lock`/`unlock` call covers all child controls inside it.

### `lock(ihandle)`

Suspend painting for the top-level window containing an IUP handle.

Resolves `ihandle` to its parent dialog's HWND and calls
`LockWindowUpdate`. All drawing for the window and its children is
deferred until `unlock` is called. Only one window can be locked
system-wide at a time.

**Parameters**

- `ihandle` `ihandle`: Any IUP widget inside the dialog to lock.

**Returns**

- `boolean`: `true` if painting was suspended; `false` if the
                          HWND could not be resolved.

### `unlock(ihandle)`

Release the window-update lock and force a full repaint.

Calls `LockWindowUpdate(NULL)` to release whatever lock is currently
held, then calls `RedrawWindow` on the resolved HWND with
`RDW_INVALIDATE | RDW_ERASE | RDW_ALLCHILDREN | RDW_UPDATENOW` so all
batched attribute changes become visible at once.

**Parameters**

- `ihandle` `ihandle`: Any IUP widget inside the locked dialog.

**Returns**

- `boolean`: Always `true`.


[← API Reference](API-Reference)
