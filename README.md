# Barlight

A simple background generator that runs in your browser. Barlight draws glowing gradient bars with soft shadows and film grain, and exports them as PNG images.

It is a single HTML file, with nothing to install and no account. Images are generated in your browser.

## How to use it

1. Press **Randomise**, or hit the spacebar, until you see something you like.
2. Adjust it with the sliders. Double-click a slider to reset it.
3. Pick an aspect ratio and size under **Canvas**.
4. Press **Export PNG**.

Tick **Keep layout** or **Keep palette** to hold on to that part while you randomise the rest. **Back** returns you to the previous version.

## Layouts

- **Linear**: bars standing side by side
- **Radial**: bars fanning out from a centre point
- **Orbit**: a glowing ring with satellites, seen through the bars

## What you can change

| Group | Controls |
| --- | --- |
| Bars | Count, gap, softness, taper, rotation, variation |
| Light | Position, spread, glow, exposure |
| Ring | Radius, thickness, satellites (Orbit only) |
| Depth | Shadows, light direction, edge highlights |
| Colour | Seven palettes, five editable colours, hue, saturation |
| Texture | Grain and vignette |
| Canvas | Aspect ratio, export size, seed |

## Export sizes

Images export at 1600, 2400 or 3200 px on the long edge, in 2:1, 16:9, 3:2, 1:1, 4:5 or 9:16.

## Seeds

Every random result has a seed number, shown below the image. Enter it under **Canvas** to get that result again. Slider changes are not part of the seed, and both **Keep** boxes should be unticked.
