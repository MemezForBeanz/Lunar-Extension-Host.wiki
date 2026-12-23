# core.ui.Glass

Lunar's Liquid Glass: a static backdrop and the glass surfaces that sample it.

The backdrop (an oversized crescent along the upper-left perimeter and, in the dark mode,
a baked starfield) is a pre-baked image per mode under assets/glass, made offline by
scripts/gen_glass_assets.py. It is loaded and uploaded once per mode and kept: resizing
the window or switching light/dark never generates or uploads pixels again
(`stats().generations` counts the loads). The GPU stretches it to the window with
"cover" scaling anchored at the top-left corner, so the crescent stays put.

Every surface is a fixed number of draw calls whatever its size or radius:
  floor     the sharp backdrop, one image
  chrome    title strip, rail, status bar, inset transport: the softened backdrop in one
            rounded image, a tint, one rim
  floating  menus, palette, toasts, tooltips, dialogs: a nine-slice shadow, the softened
            backdrop, a tint, one rim
  card      the matte work sheet: an opaque rounded fill and a faint rim
  veil      the work sheet over a reactive background (core.ui.Background): on the GPU, chrome
            glass sampling the live scene (blurred body, a refracting rim, the sheet's
            tint at `glassVeilAlpha`, luminance bounded for its text); otherwise the card
  content / chrome_content / none   children of the above: nothing (the parent's glass
            shows; the runtime skips their own fill of the material colour)

On a hardware device (B.glass_ready(), asked once per frame) chrome and floating glass are
a live shader instead (lunar_glass_d3d11.inc): each surface is one `glass` call that
refracts and blurs what is actually under it this frame, with one specular lobe on its
rim, an inner shade and the same tints; floating glass eases into its opaque text well
over 6 px, a tooltip is frosted glass throughout, and the Media transport shows the
nearest artwork extended under it. The lobe turns up to 20 degrees toward the pointer
near a surface (fixed with reduced motion). The floating shadow stays as below. On WARP,
an SDL host, or with hardware acceleration off, the baked path below is used unchanged.
The floor (the backdrop the glass refracts) and the matte card are the same on both
paths.

Without the backend's glass calls (an older exe) the sample falls back to clipped strips;
with glass off, or no image, surfaces get their solid fills and the same layout.

### `path(dc)`

Which path this frame's glass takes on `dc`: "shader" (a live hardware device) or "baked".

**Parameters**

- `dc`

### `setAssetDir(dir)`

Where the baked images live (assets/glass next to the exe).

**Parameters**

- `dir`

### `ease(state, on)`

Ease `state`'s rim toward hovered (`on`) over 110 ms; returns 0..1.

Instant without
motion; asks for frames only while it moves.

**Parameters**

- `state`
- `on`

### `entrance(state)`

Floating glass opens with a 150 ms fade and a 4 px lift; instant without motion.

`state.opened` is set on the first call; returns the eased progress 0..1.

**Parameters**

- `state`

### `light(dc, state, ax, ay, w, h)`

The light's turn (radians) for a surface at (ax, ay, w, h): toward the pointer while it
is over or within LIGHT.range px of it, eased over RIM_EASE; 0 at rest, without a
`state` and with reduced motion.

**Parameters**

- `dc`
- `state`
- `ax`
- `ay`
- `w`
- `h`

### `wantsPointer(x, y, inside)`

Should the pointer moving to (x, y) redraw?

While it is (or just was) near glass, whose
light follows it; never with reduced motion.

**Parameters**

- `x`
- `y`
- `inside`

### `paint(dc, x, y, w, h, kind, p, radius, el, lip, lift, state, style)`

Paint `kind` at (x, y, w, h) in the dc's local coordinates.

`lip` sets a floating
surface's see-through edge (default the palette's `glassLip`), `lift` (0..1) the eased
hover on the rim's highlight. `state` (a table kept with the surface) eases its light;
`style` (its theme rule) may set `chroma`, `frost` (a tooltip) or `live` (the
transport). Native popups map the backdrop by their own window.

**Parameters**

- `dc`
- `x`
- `y`
- `w`
- `h`
- `kind`
- `p`
- `radius`
- `el`
- `lip`
- `lift`
- `state`
- `style`


[← API Reference](API-Reference)
