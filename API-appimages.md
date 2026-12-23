# appimages

Bitmaps compiled into the executable.

The app needs exactly two bitmaps before any file I/O is meaningful: the
legacy mark and the window icon. Pack logos use the runtime PNG/SVG loaders. Loading them from disk with
`iup.LoadImage` was the only thing pulling the IM imaging library into the
binary -- roughly a megabyte of TIFF/EXIF/JPEG/colour-space machinery plus a
static libstdc++ -- for 3364 pixels. The pixels are now decoded at build time
(see scripts/embed_images.py) and wrapped here with `IupImageRGBA`.

A side benefit: these can no longer go missing or be corrupted by a partial
install, so the embedded mark and window icon always render.

### `load(name)`

Look up a bitmap compiled into the executable.

**Parameters**

- `name` `string`: Image name, e.g. `"lunar_icon_32"`.

**Returns**

- `ihandle`: Ready-to-use IUP image handle on success.
- `nil`: `nil` if no such image, or if IUP rejected the pixels.
- `string`: Error message on failure.

### `names()`

List the names of every bitmap compiled into the executable.

**Returns**

- `{string,...}`: Array of image names, in declaration order.


[← API Reference](API-Reference)
