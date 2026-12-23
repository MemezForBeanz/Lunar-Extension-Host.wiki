# classes.Themes.lunar_space

Lunar's reactive background (core.ui.Background): a space scene shared by the dark and light
modes, so switching mode animates it (`mode` eases 0 -> 1): the night sky brightens into
an airy day, the stars fade, the moon waxes from a crescent to full and gives way to the
sun rising into its place; the spiral galaxy pales to a wisp.

The crescent belongs to the
extended sidebar: it slides in once the rail has finished extending (`rail_settled`) and
is gone as it starts to collapse.

Text first: the bodies sit below the pages' header band, behind the sheet's veil (whose
luminance is bounded for its text); the frame strips round the sheet carry labels, so
stars there are capped (`frame`) and the bright bodies never reach them. The audit
(scripts/theme_contrast.lua) measures labels over `SAMPLES`, derived from the layer table
(core.ui.Background.extremes), so they follow the art.

### `nebulaBlobs(n)`

The ellipses of nebula `n` (M.NEBULA): { x, y, rx, ry, degrees, colour, opacity }.

**Parameters**

- `n`

### `background(rail_w)`

The scene.

`rail_w`: the extended sidebar's width (px), where the crescent sits.

**Parameters**

- `rail_w`


[← API Reference](API-Reference)
