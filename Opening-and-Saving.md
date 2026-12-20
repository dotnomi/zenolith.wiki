## Contents

- [File formats](#file-formats)
- [Opening images](#opening-images)
- [Creating a new image](#creating-a-new-image)
- [Saving](#saving)
- [Copy and paste](#copy-and-paste)
- [Printing and scanning](#printing-and-scanning)

## File formats

| Format | Extensions | Layers | Save options |
|---|---|---|---|
| Paint.NET image | `.pdn` | yes | none |
| PNG | `.png` | no | bit depth, interlaced |
| JPEG | `.jpg`, `.jpeg` | no | quality, chroma subsampling |
| WebP | `.webp` | no | quality, lossless, preset, effort |
| GIF | `.gif` | no | transparency threshold, dithering |
| TIFF | `.tif`, `.tiff` | no | bit depth |
| BMP | `.bmp` | no | bit depth |
| TGA | `.tga` | no | bit depth, RLE compression |
| DirectDraw Surface | `.dds` | no | compression format, error metric, mip maps, cube maps |
| HEIC | `.heic`, `.heif`, `.hif` | no | quality |
| AVIF | `.avif` | no | quality, lossless, lossless alpha, encoder preset, chroma subsampling |
| JPEG XL | `.jxl` | no | quality, lossless, effort |
| JPEG XR | `.jxr`, `.wdp`, `.wmp`, `.hdp` | no | quality, bit depth |

HEIC and AVIF photos from phones open turned the right way up. AVIF works everywhere. HEIC uses the
patented HEVC codec, which the AppImage does not include: install the HEVC plugin of libheif with
your package manager (`libheif-plugin-libde265` on Ubuntu, `libheif-freeworld` from RPM Fusion on
Fedora) and the AppImage finds it on its own. Saving HEIC also needs the encoder
(`libheif-plugin-x265`); without it, HEIC is only offered for opening.

With fewer colors than the image has (for example 8-bit), you choose the dithering and how
transparent pixels are handled. Images with another color profile can be converted to sRGB when
saving.

Color profiles and photo metadata (EXIF, XMP) are kept when you open and save an image. Only `.pdn`
keeps layers: saving in another format flattens them into one. Zenolith tells you before it does,
and you can undo it in the history.

## Opening images

- **File → Open** (Ctrl+O) opens one or more images, each in its own [tab](The-Interface#toolbar-and-image-tabs).
- **File → Open Recent** lists the images you opened last.
- **Drag and drop** image files onto the window. If an image is already open, Zenolith asks whether
  to open the files or **add them as layers** to the current image.
- **Layers → Import from File** adds an image as a new layer.
- Opening an image from the file manager while Zenolith is running opens it in the running window.

## Creating a new image

**File → New** (Ctrl+N) asks for the size in pixels or as a print size (resolution, inches or
centimeters).

## Saving

| Command | Shortcut | What it does |
|---|---|---|
| Save | Ctrl+S | Saves to the same file. A new image asks for a name first. |
| Save As | Ctrl+Shift+S | Saves under a new name or in another format |
| Save All | Ctrl+Alt+S | Saves every open image with unsaved changes |

**Save As** uses the file dialog of your desktop. Pick the format in the dialog; Zenolith adds the
right extension. For formats with options, a dialog shows them with a live preview and the expected
file size.

## Copy and paste

| Command | Shortcut |
|---|---|
| Copy | Ctrl+C |
| Copy Merged (all visible layers) | Ctrl+Shift+C |
| Cut | Ctrl+X |
| Paste | Ctrl+V |
| Paste into New Layer | Ctrl+Shift+V |
| Paste into New Image | Ctrl+Alt+V |

Pasted pixels can be moved, rotated and scaled right away, like a [selection](Selections#moving-and-transforming).

## Printing and scanning

- **File → Print** (Ctrl+P) prints the image with the printers set up in your system.
- **File → From Scanner or Camera** reads an image from a scanner (SANE).
