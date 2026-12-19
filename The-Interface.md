<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/dotnomi/zenolith/images/main-window-dark.png"><img src="https://raw.githubusercontent.com/wiki/dotnomi/zenolith/images/main-window-light.png" alt="The Zenolith main window"></picture>

## Contents

- [Title bar](#title-bar)
- [Toolbar and image tabs](#toolbar-and-image-tabs)
- [Tool options](#tool-options)
- [Panels](#panels)
- [Canvas and zoom](#canvas-and-zoom)
- [Rulers and pixel grid](#rulers-and-pixel-grid)
- [Status bar](#status-bar)

## Title bar

The top row holds the menus (**File**, **Edit**, **View**, **Image**, **Layers**, **Adjustments**,
**Effects**), the name of the current image and, on the right:

| Button | What it does |
|---|---|
| Four panel buttons | Show or hide the Tools, History, Layers and Colors panels (F5 to F8) |
| Reset | Puts all panels back into their corners |
| Gear | Opens the [settings](Settings) |
| Question mark | Help, *What's New* and *About Zenolith* |

An image name with a dot (•) has unsaved changes.

## Toolbar and image tabs

Below the menus are buttons for the most common commands: new, open, save, cut, copy, paste, crop
to selection, deselect, undo, redo, pixel grid and rulers.

Every open image gets a tab with a small preview to the right of the toolbar. Click a tab to switch
images, click its × to close it. If there are more tabs than fit, arrows at the edge scroll them.

## Tool options

The bar below the toolbar shows the options of the current [tool](Tools): brush size, hardness,
fill, blend mode, selection mode and so on. The button on the far left shows the current tool and
opens a list of all tools. If the options do not fit, arrows at the edge scroll the bar when you
point at them.

## Panels

| Panel | Shortcut | Purpose |
|---|---|---|
| Tools | F5 | All [tools](Tools) |
| History | F6 | Every step you made, see [History and recovery](History-and-Recovery) |
| Layers | F7 | The [layers](Layers) of the image |
| Colors | F8 | Primary and secondary [color](Colors) and the palette |

Panels stay docked in their corner and follow when you resize the window. The **pin** next to the ×
detaches a panel, so you can move it anywhere. Hiding and showing it again, or the **Reset** button
in the title bar, docks it again. With *Translucent windows* turned on in the settings, panels turn
slightly see-through when the pointer leaves them, so you can see the image underneath.

## Canvas and zoom

| To | Do this |
|---|---|
| Zoom in or out | Ctrl++ and Ctrl+-, the zoom field and slider in the status bar, or the Zoom tool (Z) |
| Fit the image into the window | Ctrl+B |
| Zoom to the selection | Ctrl+Shift+B |
| Show at 100 % | Ctrl+0 |
| Move the view | Pan tool (H), or the scroll bars |
| Full screen | F11 |

Transparent areas are shown as a checkerboard that lines up with the pixels of the image. In the
[settings](Settings#canvas) you can change its brightness or show transparency in a single color
instead, like a green screen.

## Rulers and pixel grid

**View → Rulers** (Ctrl+Alt+R) shows rulers at the top and left. **View → Pixels / Inches /
Centimeters** sets their unit. **View → Pixel Grid** (Ctrl+') draws a line around every pixel when you
zoom in far enough.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/dotnomi/zenolith/images/rulers-dark.png"><img src="https://raw.githubusercontent.com/wiki/dotnomi/zenolith/images/rulers-light.png" alt="Main window with rulers"></picture>

## Status bar

From left to right: a hint for the current tool, the size of the selection, the position of the
pointer in the image, the unit for sizes, and the zoom.
