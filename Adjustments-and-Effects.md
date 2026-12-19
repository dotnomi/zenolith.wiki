**Adjustments** correct colors and brightness, **effects** change the look of the image. Both work
on the current layer, and only inside the selection if there is one.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/dotnomi/zenolith/images/effects-dark.png"><img src="https://raw.githubusercontent.com/wiki/dotnomi/zenolith/images/effects-light.png" alt="Hue / Saturation dialog with the result previewed live on the canvas"></picture>

## Contents

- [How it works](#how-it-works)
- [Adjustments](#adjustments)
- [Effects](#effects)

## How it works

- Choose an entry in the **Adjustments** or **Effects** menu. Entries with **…** open a dialog.
- The result is **previewed live on the canvas** while you move the sliders.
- The arrow next to each value resets it. **OK** applies the change, **Cancel** discards it.
- **Effects → Repeat** (Ctrl+F) applies the last effect again with the same settings.
- Every adjustment and effect is one step in the [history](History-and-Recovery) and can be undone.

## Adjustments

| Adjustment | Shortcut | What it does |
|---|---|---|
| Auto-Level | Ctrl+Shift+L | Stretches the tones to the full range in one step |
| Black and White | Ctrl+Shift+G | Removes all color |
| Brightness / Contrast | Ctrl+Shift+T | Makes the image lighter or darker and changes its contrast |
| Curves | Ctrl+Shift+M | Reshapes brightness or single color channels with a curve |
| Exposure | | Corrects over- or underexposed photos |
| Highlights / Shadows | | Recovers detail in bright and dark areas |
| Hue / Saturation | Ctrl+Shift+U | Shifts colors, makes them stronger or weaker |
| Invert Alpha | Ctrl+Alt+I | Swaps transparent and opaque areas |
| Invert Colors | Ctrl+Shift+I | Creates a negative |
| Levels | Ctrl+L | Sets black point, white point and gamma, per channel if you like |
| Posterize | Ctrl+Shift+P | Reduces the number of tones per channel |
| Sepia | Ctrl+Shift+E | Gives the image a brown, old-photo tone |
| Temperature / Tint | | Makes colors warmer or cooler and corrects a green or magenta cast |

## Effects

| Menu | Effects |
|---|---|
| **Artistic** | Ink Sketch, Linocut, Mosaic, Oil Painting, Pencil Sketch, Pointillism, Stained Glass |
| **Blurs** | Bokeh, Box Blur, Fragment, Gaussian Blur, Median, Motion Blur, Radial Blur, Surface Blur, Unfocus, Zoom Blur |
| **Color** | Ordered Dithering, Quantize / Dither |
| **Distort** | Bulge, Crystallize, Dents, Frosted Glass, Morphology, Pixelate, Polar Inversion, Spherize, Tile Reflection, Twist, Waves |
| **Noise** | Add Noise, Reduce Noise |
| **Object** | Drop Shadow |
| **Photo** | Glow, Red Eye Removal, Sharpen, Soften Portrait, Straighten, Vignette |
| **Render** | Clouds, Julia Fractal, Mandelbrot Fractal, Turbulence |
| **Stylize** | Edge Detect, Emboss, Engrave, Halftone, Outline |

Some tips:

- **Gaussian Blur** is the usual soft blur; **Surface Blur** smooths areas but keeps edges sharp.
- **Drop Shadow** works on the transparent edges of a layer, for example cut-out objects or text.
- **Straighten** rotates a crooked photo by the angle you set.
- The **Render** effects draw new content (clouds, fractals, turbulence) over the layer.
