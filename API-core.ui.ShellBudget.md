# core.ui.ShellBudget

Height budget for the shell's root tabs.

The root tabs get whatever the window's client area leaves after the fixed
bands (shell header, accent strip, status bar) and the gaps between them, so
the status bar stays on screen when the window is maximized. Pure: all
measurements are client-area pixels passed in by the caller.

### `cap(client_h, heights, gap, n_bands)`

The largest height the root tabs may take.

**Parameters**

- `client_h` `number`: the window's client-area height
- `heights` `table`: the measured band heights (a map or an array; missing
  or non-numeric entries count as 0)
- `gap` `number`: the gap between bands
- `n_bands` `number`: how many bands are stacked (gaps = n_bands - 1)

**Returns**

- `number`: the cap, never below 320 so a tiny window keeps usable tabs


[← API Reference](API-Reference)
