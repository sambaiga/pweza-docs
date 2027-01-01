# Colour and accessibility

The colour layer is pure numpy and has no plotting dependency, so it is usable on its own.

```python
from pweza.colour import (
    contrast_ratio,
    darken_to_contrast,
    smallest_distance,
    simulate,
)

contrast_ratio(
    "#0A6D8C", "#FFFFFF"
)  # 5.87, above the 4.5 needed for text
darken_to_contrast(
    "#81B4D0", "#FFFFFF", 4.5
)  # the same hue, dark enough for text
smallest_distance(
    list(pw.OCEAN.series)
)  # 15.0: the four categories stay apart
simulate("#D62728", "deuteranopia")  # how a deuteranope sees red
```

## The rules the palette keeps

- Text roles reach a contrast ratio of 4.5 on the background; mark roles reach 3.
- The four categorical colours stay at least 10 apart in OKLab under normal vision and under protanopia,
  deuteranopia and tritanopia, simulated with the Machado, Oliveira and Fernandes (2009) matrices.
- Ramps run in OKLab, so equal steps look equal.

A test checks each rule for both presets, so a changed colour that breaks one fails the build.

The four categories of the ocean preset as a viewer with each deficiency sees them; the steps in lightness keep them apart even where the hue is lost:

```{image} ../_static/guide/palette-vision.svg
:alt: The four categorical colours under normal vision, protanopia, deuteranopia and tritanopia
:class: pw-figure
```

## Functions

| Function | Answers |
|---|---|
| `contrast_ratio`, `luminance`, `lightness` | how readable is this on that? |
| `darken_to_contrast` | the nearest dark enough shade of a colour |
| `simulate`, `colour_distance`, `smallest_distance` | do these stay apart for every viewer? |
| `tint`, `shade`, `blend`, `ramp`, `sequential`, `diverging` | build related colours |

## Colour scales

`palette.scale(name)` returns the anchor colours of a scale, and `pw.heatmap(scale=...)` uses it. A scale is chosen by
what the numbers mean:

| Scale | Anchors | Use it for |
|---|---|---|
| `sequential` | a pale tint of the subject, then the subject | a magnitude, such as an error or a count |
| `diverging` | subject, background, highlight | a signed quantity about a centre, such as a change |
| `worst_best` | pale highlight, background, pale subject, subject | a score where one end is better |
| `coverage` | danger, background, subject | a coverage below, at and above its nominal level |

A scale is symmetric about its `centre` (0 for `diverging`), so equal distances from the centre get equal colour
strength. `colour.sample` mixes the anchors in OKLab, and the number on each tile takes the ink with the higher
contrast ratio against that tile. `palette.significance` gives the pale tint and the grey used for a significance
matrix.

## Standards the palette is held to

The palettes are tested against the checks of the data-visualisation method, with the numbers measured in OKLab
(distances are OKLab x 100) on a white surface:

| Check | Limit | `ocean` | `pweza` |
|---|---|---|---|
| Lightness of subject and highlight (OKLCH L) | 0.43 to 0.78 | 0.50, 0.65 | 0.50, 0.68 |
| Chroma of subject and highlight | at least 0.10 | 0.12, 0.18 | 0.09 (brand teal), 0.15 |
| Contrast of a mark on white | at least 3:1 | 5.9, 3.5 | 5.9, 3.0 |
| Distance between neighbouring categories | at least 15 | 19.9 or more | 18.9 or more |
| Colour-vision deficiency, every pair | at least 10 | 19.9 | 18.9 |
| Danger against each category | at least 15, and 8 under deficiency | 19 and 17 | 23 and 20 |
| Text roles on white | at least 4.5:1 | yes | yes |

Three things are stated rather than hidden. `ink` and `support` are roles, not hues: ink is the neutral reference
and support a pale secondary fill (contrast 2.2:1 and 1.8:1 on white), so wherever either carries identity the
chart names it directly or prints its values. The `pweza` brand teal has chroma 0.094, just under the floor, and is
kept because it is the logo colour. The danger colour is `#A31515`, not the brand red `#DC2626`, because the brand
red sat 9 units from the highlight orange and collapsed onto it under deuteranopia.

### The night palette

`pw.preset("night")` draws on a dark surface (`#0F172A`). It is not the light palette turned upside down: the subject
and the highlight are re-stepped into the lightness band of a dark surface, ink is pale, and bands and fills are
washes towards the surface (`palette.wash`), so a band recedes behind the marks in either mode. The checks, run with
the data-viz validator in dark mode:

| Check | Limit | `night` |
|---|---|---|
| Lightness of subject and highlight (OKLCH L) | 0.48 to 0.70 | 0.67, 0.67 |
| Chroma of subject and highlight | at least 0.10 | 0.13, 0.16 |
| Contrast of a mark on the surface | at least 3:1 | 6.2, 5.7 |
| Distance between subject and highlight | at least 15, and 8 under deficiency | 28.9 and 23.0 |
| Danger against each category | at least 15, and 8 under deficiency | 15.5 and 12.8 |
| Text roles on the surface | at least 4.5:1 | yes |

Text in a series colour is lightened, not darkened, to reach its contrast (`palette.readable` follows the
surface), and `palette.dark` tells a chart which way to go.
