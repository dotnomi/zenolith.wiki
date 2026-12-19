An image can have any number of layers stacked on top of each other. Tools and effects always work on
the **current layer**, highlighted in the Layers panel (F7).

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/dotnomi/zenolith/images/layers-dark.png"><img src="https://raw.githubusercontent.com/wiki/dotnomi/zenolith/images/layers-light.png" alt="Layers panel with three layers"></picture>

## Contents

- [The Layers panel](#the-layers-panel)
- [Layer commands](#layer-commands)
- [Layer properties and blend modes](#layer-properties-and-blend-modes)
- [Rotate and zoom a layer](#rotate-and-zoom-a-layer)

## The Layers panel

- Click a layer to make it the current layer.
- Click the **eye** to hide or show a layer.
- Double-click a layer to open its [properties](#layer-properties-and-blend-modes).
- The buttons at the bottom add, delete, duplicate and merge layers, move them up or down, and open
  the properties.

## Layer commands

All in the **Layers** menu:

| Command | Shortcut |
|---|---|
| Add New Layer | Ctrl+Shift+N |
| Delete Layer | Ctrl+Shift+Del |
| Duplicate Layer | Ctrl+Shift+D |
| Merge Layer Down | Ctrl+M |
| Toggle Layer Visibility | Ctrl+, |
| Import from File | |
| Flip Horizontal, Flip Vertical, Rotate 180° | |
| Rotate / Zoom | Ctrl+Shift+Z |
| Layer Properties | F4 |
| Go to Top Layer / Layer Above / Layer Below / Bottom Layer | Ctrl+Alt+PgUp, Alt+PgUp, Alt+PgDown, Ctrl+Alt+PgDown |
| Move Layer to Top / Up / Down / to Bottom | Ctrl+Alt+Shift+PgUp, Alt+Shift+PgUp, Alt+Shift+PgDown, Ctrl+Alt+Shift+PgDown |

**Image → Flatten** (Ctrl+Shift+F) merges all layers into one.

## Layer properties and blend modes

**Layer Properties** (F4) sets the name, visibility, opacity and blend mode of a layer. Changes show
on the canvas right away; **Cancel** undoes them.

The blend mode decides how a layer mixes with the layers below it:

| Blend mode | Effect |
|---|---|
| Normal | Covers the layers below |
| Multiply | Darkens; white disappears |
| Additive | Adds the colors; brightens |
| Color Burn | Darkens with more contrast |
| Color Dodge | Brightens with more contrast |
| Reflect | Strong highlights from bright areas |
| Glow | Like Reflect, from the layers below |
| Overlay | Brightens light areas, darkens dark areas |
| Difference | Subtracts the darker from the lighter color |
| Negation | Like Difference, softer |
| Lighten | Keeps the lighter color |
| Darken | Keeps the darker color |
| Screen | Brightens; black disappears |
| Xor | Mixes the color bits; for special effects |

## Rotate and zoom a layer

**Layers → Rotate / Zoom** (Ctrl+Shift+Z) rotates, pans and scales the current layer freely, with a
live preview. Drag in the dialog to tilt the layer.
