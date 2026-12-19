A selection limits tools, adjustments and effects to part of the image. Its edge is shown as a
moving dashed line.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/dotnomi/zenolith/images/selection-dark.png"><img src="https://raw.githubusercontent.com/wiki/dotnomi/zenolith/images/selection-light.png" alt="An elliptical selection around the sun"></picture>

## Contents

- [Selection tools](#selection-tools)
- [Combining selections](#combining-selections)
- [Fixed size and aspect ratio](#fixed-size-and-aspect-ratio)
- [Moving and transforming](#moving-and-transforming)
- [Selection commands](#selection-commands)

## Selection tools

Press **S** to switch between them.

| Tool | Use |
|---|---|
| Rectangle Select | Drag a rectangle. Hold Shift for a square. |
| Ellipse Select | Drag an ellipse. Hold Shift for a circle. |
| Lasso Select | Draw a free shape; it closes itself when you let go. |
| Magic Wand | Click to select an area of similar color. **Tolerance** sets how similar; **Flood mode** selects only touching pixels or all matching pixels in the image; **Sampling** looks at the current layer or the whole image. |

## Combining selections

The **Selection mode** in the tool options decides what a new selection does with the existing one.
Keys override it for a single selection:

| Mode | Key | Result |
|---|---|---|
| Replace | | The new selection replaces the old one |
| Union | Ctrl | Adds to the selection |
| Exclude | right mouse button | Removes from the selection |
| Intersect | Alt | Keeps only the overlap |
| Invert (XOR) | Ctrl + right mouse button | Selects what is in one but not both |

## Fixed size and aspect ratio

For Rectangle and Ellipse Select, the tool options offer **Any Size**, **Fixed Ratio** and **Fixed
Size** with width and height.

## Moving and transforming

| Tool | Key | Moves |
|---|---|---|
| Move Selected Pixels | M | The pixels inside the selection |
| Move Selection | M (press again) | Only the selection outline |

- **Drag** inside to move.
- **Drag a handle** to scale. Hold Shift at a corner to keep the aspect ratio.
- **Drag just outside a corner**, or drag with the right mouse button, to rotate. Hold Shift for
  45° steps.
- Moving and scaling always land on whole pixels.
- **Interpolation** (nearest neighbor, bilinear, bicubic) sets how scaled and rotated pixels are
  calculated. Press **Enter** or click **Finish** to apply.

## Selection commands

| Command | Shortcut |
|---|---|
| Select All | Ctrl+A |
| Deselect All | Ctrl+D |
| Invert Selection | Ctrl+I |
| Erase Selection (make transparent) | Del |
| Fill Selection with the primary color | Backspace |
| Crop to Selection | Ctrl+Shift+X |
| Zoom to Selection | Ctrl+Shift+B |
