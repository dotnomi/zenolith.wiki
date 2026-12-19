Open the settings with the **gear** in the title bar. Changes take effect immediately.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/dotnomi/zenolith/images/settings-0-dark.png"><img src="https://raw.githubusercontent.com/wiki/dotnomi/zenolith/images/settings-0-light.png" alt="Settings, User Interface page"></picture>

## Contents

- [User Interface](#user-interface)
- [Canvas](#canvas)
- [Tools](#tools)
- [Pen & Tablet](#pen--tablet)
- [Graphics](#graphics)
- [Color Management](#color-management)
- [Diagnostics](#diagnostics)

## User Interface

| Setting | Meaning |
|---|---|
| Animations | Smooth transitions for panels and menus |
| Translucent windows | Panels turn slightly see-through when the pointer leaves them |
| Scroll beyond the edge of the image | Lets you scroll the image past the window edge |
| Automatically scroll when drawing at the edge | Moves the view while you draw near the window edge |
| Automatically select the next visible layer after hiding a layer | Keeps you from drawing on a hidden layer |
| Color scheme | System, Light or Dark. *System* follows your desktop. |
| Accent color | The color of your desktop, or one of nine presets |
| Language | English or German; takes effect after a restart |
| System Integration | Only for the AppImage: **Register with System** adds a menu entry, "Open With" for images, `.pdn` as default and thumbnails in the file manager. Only your user profile is changed. |

## Canvas

| Setting | Meaning |
|---|---|
| Draw a shadow around the canvas | A soft shadow at the image edge |
| Use a custom color for the canvas border | The color of the area around the image |
| Show transparent areas as | **Checkerboard** (with adjustable brightness) or **A single color** of your choice, for example a green screen |

## Tools

Sets which tool is active when Zenolith starts, and the default options of every tool: brush, shape,
line, selection, text and so on. **Load from Toolbar** takes the options you are using right now,
**Reset** restores the defaults.

## Pen & Tablet

**Use pen pressure** lets the brush size of Paintbrush, Eraser, Clone Stamp and Recolor follow the
pressure of a pen or drawing tablet. The page shows which pens were detected. Turn it off if your
tablet causes problems.

## Graphics

Shows how Zenolith renders: currently on the processor (CPU), with the number of threads used.
Hardware acceleration is not available yet.

## Color Management

**Use image color profiles for display** converts images from their color profile to the profile of
your screen (assigned in the system settings under *Color*). The image itself stays unchanged. The
page also shows the profile of the current image and of your screen.

## Diagnostics

Information about your Zenolith version, system and graphics. **Copy to Clipboard** copies it in
English for [bug reports](https://github.com/dotnomi/zenolith/issues); **Open Log Folder** shows the
log files.
