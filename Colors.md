Zenolith always has two colors: the **primary color** (left mouse button) and the **secondary
color** (right mouse button). The Colors panel (F8) shows and changes them.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/dotnomi/zenolith/images/colors-panel-dark.png"><img src="https://raw.githubusercontent.com/wiki/dotnomi/zenolith/images/colors-panel-light.png" alt="The Colors panel with color wheel and sliders" width="360"></picture>

## Contents

- [The Colors panel](#the-colors-panel)
- [Picking an exact color](#picking-an-exact-color)
- [Palettes](#palettes)
- [Color profiles](#color-profiles)

## The Colors panel

| Part | What it does |
|---|---|
| Two large swatches | Primary color in front, secondary behind. Click one to open the color dialog; when the panel is expanded with **More**, a click chooses which color the wheel and sliders change. |
| Curved arrow | Swaps the two colors (key **X**) |
| Small black and white swatches | Resets to black and white |
| Color wheel and bars | Pick hue and saturation in the wheel, brightness and transparency in the bars |
| Palette | Click a swatch to use it as primary color, right-click for the secondary color |
| **More** / **Less** | Shows or hides the sliders for RGB, HSV, transparency and the hex value |

## Picking an exact color

Click **More** in the panel, or click a large swatch to open the color dialog. Type values for red,
green and blue (0 to 255), hue, saturation and value, transparency, or a hex code such as
`#FF8800`. In the color dialog, the picker button takes a color from anywhere on the screen, also
outside Zenolith. The [Color Picker tool](Tools#color-picker) (K) takes
colors from the image.

## Palettes

- **Shift+click** a palette swatch to store the primary color there, or use the button below the
  swatches and then click a swatch.
- The palette button offers **Save Current Palette As**, **Reset to Default Palette**, **Open
  Palettes Folder**, and every palette saved in that folder.
- The current palette is kept when you restart Zenolith.

## Color profiles

**Image → Color Profile** converts an image to another color profile (sRGB, Adobe RGB, Display P3,
Rec. 2020, ProPhoto RGB or a profile from a file), or assigns a profile without changing the pixels.
With **Use image color profiles for display** in the [settings](Settings#color-management), images
are shown in the colors of your screen profile.
