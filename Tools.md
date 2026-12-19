Pick a tool in the Tools panel (F5), from the list at the left end of the tool options, or with its
key. Pressing a key again switches between tools that share it. The options of the current tool are
in the bar below the toolbar, and the status bar shows a short hint.

## Contents

- [Overview](#overview)
- [Common options](#common-options)
- [Painting tools](#painting-tools)
- [Fill and gradient](#fill-and-gradient)
- [Text, lines and shapes](#text-lines-and-shapes)
- [Color Picker](#color-picker)
- [View tools](#view-tools)

## Overview

| Tool | Key | What it does |
|---|---|---|
| Rectangle Select, Ellipse Select, Lasso Select, Magic Wand | S | Select parts of the image, see [Selections](Selections) |
| Move Selected Pixels, Move Selection | M | Move, rotate and scale, see [Selections](Selections#moving-and-transforming) |
| Zoom | Z | Zoom in and out |
| Pan | H | Move the view |
| Paint Bucket | F | Fill an area of similar color |
| Gradient | G | Draw a color or transparency gradient |
| Paintbrush | B | Paint soft or hard strokes |
| Eraser | E | Make pixels transparent |
| Pencil | P | Draw single, hard pixels |
| Color Picker | K | Take a color from the image |
| Clone Stamp | L | Copy one area of the image onto another |
| Recolor | R | Replace one color with another while painting |
| Text | T | Write text |
| Line/Curve, Shapes | O | Draw lines, curves, arrows and shapes |

## Common options

| Option | Meaning |
|---|---|
| Size | Brush or line width in pixels |
| Hardness | How sharp the edge of the brush is |
| Spacing | Distance between the dabs of a stroke, in % of the size |
| Fill | A solid color or one of 53 patterns (hatches, dots, checker boards, …) in the primary and secondary color |
| Pen pressure | With a drawing tablet, the brush size follows the pressure |
| Antialiasing | Smooth edges, or hard pixel edges when off |
| Blend mode | **Normal** blends with the pixels below, **Overwrite** replaces them; any [layer blend mode](Layers#layer-properties-and-blend-modes) can be used too |
| Tolerance | How similar a color has to be to count as the same (Magic Wand, Paint Bucket, Recolor) |

Most tools paint with the **primary color** on the left mouse button and the **secondary color** on
the right one.

## Painting tools

- **Paintbrush:** soft strokes with size, hardness, spacing and fill.
- **Pencil:** always one pixel wide and without antialiasing, for pixel art.
- **Eraser:** like the paintbrush, but makes pixels transparent.
- **Clone Stamp:** **Ctrl+click** sets the source, then paint to copy from there.
- **Recolor:** replaces colors similar to the sampled one with the primary color (right button: with
  the secondary color). *Sampling* takes the color once at the start of the stroke, or always uses the
  secondary color.

## Fill and gradient

- **Paint Bucket:** fills the area of similar color you click. **Flood mode** fills only touching
  pixels or every matching pixel in the image. Inside a selection, only the selection is filled.
- **Gradient:** drag from start to end. There are seven types: linear, linear reflected, diamond,
  radial, conical, and spirals clockwise and counter-clockwise. **Repeat** continues the gradient as
  sawtooth or triangle. In **transparency mode** the gradient fades the layer out instead of painting
  colors. Shift snaps the angle; drag the end points to adjust; right-click a point to swap the colors.

## Text, lines and shapes

These tools stay editable until you press **Enter** or click **Finish**.

- **Text:** click and type. Choose font, size, bold, italic, underline, strikethrough, alignment and
  how sharp the text is drawn. Drag the handle to move the text.
- **Line/Curve:** drag a line, then drag its points to bend it. *Curve type* is straight, spline or
  Bézier. Start and end can be flat, round or an arrow; the line can be dashed or dotted.
- **Shapes:** 29 shapes, from rectangles and ellipses to stars, arrows, hearts and speech bubbles.
  Draw them as outline, filled, or both. Shift keeps equal sides, Alt draws from the center.

## Color Picker

Left click sets the primary color, right click the secondary color. **Sampling** reads a single pixel
or the average of a larger area, from the current layer or the whole image. **After click** can switch
back to the previous tool or to the Pencil.

## View tools

- **Zoom:** left click zooms in, right click zooms out, dragging a rectangle zooms to that area.
- **Pan:** drag to move the view. Holding the **space bar** pans with any tool.
