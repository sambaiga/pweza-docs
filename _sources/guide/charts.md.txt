# Charts

Every chart has the same contract: a frame, the names of its columns, and keyword options.

```python
pw.chart(frame, x, y, *, title=None, xlabel=None, ylabel=None, size="column", aspect=None, backend=None, style=None)
```

- `xlabel` and `ylabel` default to the capitalised column name; pass `""` to hide a title.
- Category names are capitalised in legends and on ticks, except names whose case is deliberate (`t-SNE`).
- `size` is a name from `"column"`, `"two_thirds"`, `"half"`, `"third"`, `"slide"` and `"phone"`, or a fraction of the text width such as `0.4`. See [Sizes, aspect and type](#sizes-aspect-and-type).
- A column that is not in the frame raises `MissingColumnError`, which lists the columns the frame has.

| Chart | Draws | Extra options |
|---|---|---|
| `pw.line` | a series, one line per `by`, with a band | `by`, `subject`, `dashed`, `points`, `reference`, `lower`, `upper`, `from_zero`, `unit_interval`, `label_ends`, `legend` |
| `pw.bar` | one bar per category, grouped by `by` | `by`, `colours` |
| `pw.heatmap` | a value for each pair of categories | `decimals`, `scale`, `centre` |
| `pw.dumbbell` | two values per row joined by a line | `left`, `right` |
| `pw.strip` | each observation as a dot, with the mean | `seed` |

## Rules the charts keep

- **Colour by role.** The subject is blue, the one thing to notice is orange, context is grey.
- **At most four categories.** More raise an error that says to group the rest.
- **Order of first appearance.** Legends, ticks and groups follow the order of the data, never alphabetical.
- **Deterministic.** The strip chart scatters its dots with a seeded generator, so a figure is the same on
  every run.
- **No domain objects.** A chart knows frames and columns, not feeders or forecasts; the gallery uses power-system
  data only as an example.

## The line chart

`pw.line` keeps the standard rules for a line plot, so a figure needs no per-chart styling. Each option below is shown on the same feeder day.

::::{grid} 1 1 2 2
:gutter: 2
:::{grid-item}
```{image} ../_static/guide/line-subject.svg
:alt: A forecast drawn as one heavy blue line with two lighter lines
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/line-dashed-points.svg
:alt: The forecast as a heavy line, persistence dashed and observations as hollow markers
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/line-interval.svg
:alt: The forecast with a shaded interval around it
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/line-reference.svg
:alt: The forecast with a dotted reference level
:class: pw-figure
```
:::
::::

- **One subject.** The series named by `subject` (the first when omitted) is the heavy line in the subject colour; the others are lighter. Above: `subject="forecast"`.
- **Dashes and markers.** A second series of the same role is `dashed=["persistence"]`; observations are small hollow markers, `points=["observed"]`.
- **A band** from `lower=` and `upper=`, and a dotted `reference=` level.

The rules the line chart keeps:

- **One subject.** The series named by `subject` (the first when omitted) is the heavy line in the subject colour;
  the others are lighter. A second series of the same role is drawn dashed (`dashed=["persistence"]`), never as a
  lighter blue line.
- **Observations are small hollow markers** (`points=["observed"]`), not a line.
- **A dotted reference** (`reference=0.9` or a list) marks a nominal level, zero or a record mean.
- **Round limits.** The vertical axis runs between round numbers with about four ticks and always holds the data
  and the band; `from_zero=True` suits an error or a width and `unit_interval=True` a rate. The rule is
  `pweza.axes.nice_limits`.
- **A plot area of 2:1** at every size.
- **One legend row below the axis** whose keys show the colour, dash and weight of each series.
- **Direct labels** (`label_ends=True`, with `by`): each line is named at its last point, in ink that reads on the
  white background (a light or orange colour is darkened to 4.5:1) with a halo of the background, so a label stays
  legible where it meets a line. Labels that would touch are moved apart about their mean, the axis widens on the
  right to hold the longest name, and the vertical limits widen if a label had to move outside them. The ocean preset
  keeps the legend row as well; pass `legend=False` when the labels name the lines and the row would repeat them.

Direct labels name each line at its end, so the legend row can be dropped:

```{image} ../_static/gallery/line-labelled-letsplot.svg
:alt: Two lines named at their right ends
:class: pw-figure
```

All the options combine:

```python
pw.line(
    day,
    "hour",
    "load",
    by="series",
    subject="forecast",
    points=["observed"],
    dashed=["persistence"],
    reference=55.0,
    lower="lower",
    upper="upper",
)
```

## Sizes, aspect and type

A size fixes the width of the figure and the scale of its type. The shape of the plot is chosen separately, as the
width over the height of the plotting area, so that a chart keeps the same shape of plot at every size and the
figure grows around it by the room that ticks, axis titles, a legend row and a title need.

Three sizes and two aspects of the same chart, drawn with matplotlib:

::::{grid} 1 1 2 2
:gutter: 2
:::{grid-item}
```{image} ../_static/guide/size-half.svg
:alt: A line chart at half the text width
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/size-phone.svg
:alt: A line chart at phone width
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/aspect-tall.svg
:alt: A line chart with a taller plotting area
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/aspect-wide.svg
:alt: A line chart with a wider plotting area
:class: pw-figure
```
:::
::::

| Size | Width | Type |
|---|---|---|
| `"column"` | 6.30 in, the text block | as printed |
| `"two_thirds"`, `"half"`, `"third"` | 0.66, 0.49 and 0.32 of the text block | as printed |
| `"slide"` | 10 in | 1.59 times, the same size relative to the figure |
| `"phone"` | 3.9 in, 390 px | 1.15 times, for a screen read at arm's length |

The ocean preset sets axis titles and ticks at 8 pt, legends and notes at 7 pt and titles at 9.5 pt
(`Style.label_size`, `note_size`, `title_size`). Every size is set at the printed page, so a half-width panel keeps
the type of a full-width one and the figure is not scaled again in the document.

The aspect of the plotting area comes from the style, by kind of chart, after print figures, the journal
and the Bayes posts: a line chart is 2:1, so that a trend reads at a shallow slope and a half-width panel is not
tall; a bar chart 1.6:1; a strip 1.8:1. A matrix takes its shape from its cells (1.7:1 each) and a dumbbell its
height from its rows (0.3 in each). Change it for one chart with `aspect=`, or for a style:

```python
from pweza.style import DEFAULT_ASPECTS

tall = pw.preset("ocean").modified(aspects={**DEFAULT_ASPECTS, "line": 1.35})
pw.line(frame, "hour", "load", size="half", style=tall)
```

The `journal` preset sets type at 10 pt with an 8 pt legend and a 1.7:1 line plot, for a figure placed at its final
width in a journal. On matplotlib the plotting area has exactly the requested aspect; lets-plot and plotnine place
their own margins, so there it holds to within about 6 % on lets-plot and 15 % on plotnine (measured from rendered files by the tests).

## Titles and alt text

An axis title longer than its axis raises a `UserWarning`: name the quantity and define it in the caption.
`pw.save(figure, "forecast.svg", alt="...")` writes the text into the SVG as its `<title>` and `<desc>`, which
screen readers announce; the caption stays in the page.

## Heatmap scales and numbers

`scale` names the colour scale, and each scale is built from the palette's roles (`palette.scale(name)`):

| Scale | Use it for | Runs from |
|---|---|---|
| `"sequential"` (default) | a magnitude: an error, a count | a pale tint of the subject to the subject |
| `"diverging"` | a signed quantity, such as a change from a baseline | subject, white at 0, highlight |
| `"worst_best"` | a score where one end is better | pale highlight, white, pale subject, subject |
| `"coverage"` | coverage below, at and above its nominal level | danger, white, subject |

The four scales on small synthetic scores:

::::{grid} 1 1 2 2
:gutter: 2
:::{grid-item}
```{image} ../_static/guide/scale-sequential.svg
:alt: A sequential heatmap of skill
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/scale-diverging.svg
:alt: A diverging heatmap of a change in skill
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/scale-coverage.svg
:alt: A coverage heatmap centred on the nominal level
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/scale-worst-best.svg
:alt: A worst-to-best heatmap of skill
:class: pw-figure
```
:::
::::

A scale with a centre is symmetric about it, so equal distances above and below read as equally strong: a diverging
scale is centred on 0, and `centre=0.9` centres a coverage scale on the nominal level. `worst_best` is not told
apart by lightness alone, so print the values (`decimals` is on by default).

Each number is drawn in ink or white, whichever has the higher contrast with its own tile, computed from the colour
the reader sees there rather than from the position in the value range. The numbers use the style's `label_size`.

```python
pw.heatmap(change, "horizon", "model", "change", scale="diverging")
pw.heatmap(coverage, "hour", "model", "coverage", scale="coverage", centre=0.9)
```

## Change against a reference

`pw.change_bars(frame, "model", "change", subject="Proposed", reference="persistence")` compares many models with
one reference on one measure. Each row is a horizontal bar from zero, which is the reference, for its change as a
fraction (`-0.25` is a quarter lower); rows run best first, the subject is blue and a little thicker, a bar on the
worse side of zero is orange, and the rest are grey. The value is printed at the bar end with a true minus sign, in whole percent from 1% up, so the axis is left out
(pass `axis=True` to draw it) and the name of the reference sits above the zero line. The honest finding, a model
that is no better than the reference, stands out in orange. Pass `lower_is_better=False` for a score where a rise is the good side.

```{image} ../_static/guide/change-bars.svg
:alt: Horizontal bars of the change in error against a reference for six models, the proposed one in blue
:class: pw-figure
```

## Calibration charts

`pw.coverage` and `pw.pit_ecdf` show whether a probabilistic forecast is calibrated, each against the range that
chance alone allows.

```{image} ../_static/guide/coverage-by-hour.svg
:alt: Observed coverage by hour for two models against a band around the nominal level
:class: pw-figure
```

`pw.coverage(frame, "hour", "coverage", "count", 0.9, by="model")` draws the observed coverage of an interval
with nominal level 0.9 for each hour, a dotted line at the nominal level and a band of plus and minus 1.96
standard deviations, `sqrt(0.9 * 0.1 / n)`, computed from the number of outcomes behind each hour. A point that rests
on few outcomes has a wide band, so an hour with few outcomes is not read as miscalibrated on noise.

```{image} ../_static/guide/pit-ecdf.svg
:alt: The ECDF of PIT values minus the uniform distribution for three forecasts, inside a simultaneous band
:class: pw-figure
```

`pw.pit_ecdf(values, "pit", by="forecast")` draws the empirical distribution of the probability integral transform
minus the uniform one. The band holds a uniform sample of the same size inside it at every point at once with
probability `level` (0.95), found by simulation with a fixed seed, so a curve that leaves it is not uniform. A curve
below zero on the left and above it on the right, as for the too wide forecast, means values bunch in the middle, so
the forecast distribution is too wide; the opposite shape means it is too narrow.

## Other charts

::::{grid} 1 1 2 2
:gutter: 2
:::{grid-item}
```{image} ../_static/gallery/bar-letsplot.svg
:alt: A grouped bar chart of error by model
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/gallery/dumbbell-letsplot.svg
:alt: A dumbbell chart of CRPS before and after a method
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/gallery/strip-letsplot.svg
:alt: A strip chart of fold errors by model
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/gallery/heatmap-letsplot.svg
:alt: A heatmap of skill over persistence by model and horizon
:class: pw-figure
```
:::
::::

See the [gallery](../gallery.rst) for each chart on each engine.
