# core.ui.Fullscreen

Fullscreen for a page: the window covers its monitor and everything around the page
slides away, on the shared motion director (so it follows the motion switch and speed,
and happens at once without motion).

The host does the window and the shell (`HostAPI:setImmersive`); `on_frame(hidden)`
lets the page move its own parts in the same frames, from 0 (all shown) to 1 (all
hidden). The page widget never leaves its dialog, so a native video host keeps its HWND.
Without a host that offers it, the window still goes fullscreen on its own.

### `new(opts)`

A fullscreen switch for one page.

**Parameters**

- `opts` `table`: `iup`, `dialog`, `context` (the host), `page` (the page's widget),
  `on_frame(hidden)`, `on_change(active)`


[← API Reference](API-Reference)
