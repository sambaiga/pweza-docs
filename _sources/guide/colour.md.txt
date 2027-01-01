# Colour and accessibility

The colour layer is pure numpy and has no plotting dependency, so it is usable on its own.

```python
from pweza.colour import contrast_ratio, darken_to_contrast, smallest_distance, simulate

contrast_ratio("#0A6D8C", "#FFFFFF")  # 5.87, above the 4.5 needed for text
darken_to_contrast("#81B4D0", "#FFFFFF", 4.5)  # the same hue, dark enough for text
smallest_distance(list(pw.STANDARD.series))  # 15.0: the four categories stay apart
simulate("#D62728", "deuteranopia")  # how a deuteranope sees red
```

## The rules the palette keeps

- Text roles reach a contrast ratio of 4.5 on the background; mark roles reach 3.
- The four categorical colours stay at least 10 apart in OKLab under normal vision and under protanopia,
  deuteranopia and tritanopia, simulated with the Machado, Oliveira and Fernandes (2009) matrices.
- Ramps run in OKLab, so equal steps look equal.

A test checks each rule for both presets, so a changed colour that breaks one fails the build.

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
