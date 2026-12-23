# core.ui.Diagnostics

Help > Window Diagnostics: the numbers that decide the layout, the org pack
and extension picture, and why tab transitions did or didn't animate.

Window layout bugs (the bottom of the UI clipped on some displays only) survived
several plausible fixes, and each guess cost a rebuild. This reports what the
shell says is usable, what the window got and what the content asked for;
whichever pair disagrees names the culprit. The org and extension sections
answer "why isn't my pack's tool showing" the same way.

`window_report` is pure: `core.main` gathers the values and shows the text.

### `window_report(d)`

Build the report text.

**Parameters**

- `d` `table`
  - `d.fullsize` `string`: raw screen size, from IUP's FULLSIZE
  - `d.screensize` `string`: work area, from IUP's SCREENSIZE
  - `d.work` `table`: `{ w, h }` computed usable area
  - `d.monitor` `table`: the current monitor's work rect (`left`, `top`, `right`, `bottom`)
  - `d.taskbar` `table`: `{ available, autohide, edge, thickness }`
  - `d.profile` `table`: the selected org profile
  - `d.org_info` `table`: `OrgProfile.resolve`'s info (`reason`, `available`, `errors`, `warnings`)
  - `d.dev_build` `boolean`
  - `d.roots` `table`: extension roots (`source`, `dir`)
  - `d.loaded` `table`: loaded extensions (`source`, `name`/`id`)
  - `d.skipped` `table`: skipped extensions (`source`, `name`/`id`, `reason`)
  - `d.window` `table`: `{ RASTERSIZE, CLIENTSIZE, MAXIMIZED, MAXSIZE, MINSIZE }`
  - `d.layout` `table`: `{ tabs_raster, statusbar_raster, statusbar_expand, shell_cap, shell_bands }`
  - `d.transition` `table|string`: the tab transition's report, or why it is unavailable
  - `d.native` `table`: report lines from `core.lib.NativeStatus.lines`

**Returns**

- `string`


[← API Reference](API-Reference)
