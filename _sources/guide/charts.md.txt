# The chart contract

Every chart has the same contract: a frame, the names of its columns, and keyword options.

```python
pw.chart(
    frame, x, y, *, title=None, xlabel=None, ylabel=None,
    size="column", aspect=None, backend=None, style=None,
)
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
| `pw.strip` | each observation as a dot, with the mean | `seed`, `reference` |

Every chart, with the question it answers and an example, is on the [chart pages](../charts/index.md); this page holds what they share.

## Rules the charts keep

- **Colour by role.** The subject is blue, the one thing to notice is orange, context is grey.
- **At most four categories.** More raise an error that says to group the rest.
- **Order of first appearance.** Legends, ticks and groups follow the order of the data, never alphabetical.
- **Deterministic.** The strip chart scatters its dots with a seeded generator, so a figure is the same on
  every run.
- **No domain objects.** A chart knows frames and columns, not feeders or forecasts; the gallery uses power-system
  data only as an example.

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

tall = pw.preset("ocean").modified(
    aspects={**DEFAULT_ASPECTS, "line": 1.35}
)
pw.line(frame, "hour", "load", size="half", style=tall)
```

The `journal` preset sets type at 10 pt with an 8 pt legend and a 1.7:1 line plot, for a figure placed at its final
width in a journal. On matplotlib the plotting area has exactly the requested aspect; lets-plot and plotnine place
their own margins, so there it holds to within about 6 % on lets-plot and 15 % on plotnine (measured from rendered files by the tests).

## Titles and alt text

An axis title longer than its axis raises a `UserWarning`: name the quantity and define it in the caption.
`pw.save(figure, "forecast.svg", alt="...")` writes the text into the SVG as its `<title>` and `<desc>`, which
screen readers announce; the caption stays in the page.

## Subtitle and source

Every chart takes `subtitle=`, a line under the title that says what is plotted and in which unit, and `source=`, where the data come from. The source is written under the plot after the word "Source:". Both are left aligned, set in the grey of the style and given their own room, so the plotting area keeps its aspect.

```python
pw.line(
    frame,
    "hour",
    "load",
    title="The evening peak moves later",
    subtitle="Hourly load of one feeder, kW",
    source="Simulated feeder",
)
```

## Shared limits and texture

Figures that are read side by side need one vertical scale. `pw.shared_limits` gives the limits and ticks that hold the values of every figure, and `line` and `fan` take them as `limits=`.

```python
limits = pw.shared_limits(quiet["load"], busy["load"])
pw.line(quiet, "hour", "load", limits=limits)
pw.line(busy, "hour", "load", limits=limits)
```

Colour alone does not separate grouped bars in greyscale or in print. `pw.bar(..., by="model", texture=True)` gives each group its own hatch as well, on the matplotlib engine; the other engines refuse it with an error that says so.
## Preview in greyscale and in colour-vision deficiency

`pweza.preview.preview(figure, "figures/load.png")` writes the figure as a reader in greyscale sees it and as a reader with protanopia, deuteranopia or tritanopia sees it, in files such as `load-greyscale.png`. Look at them before a figure is printed: groups that merge in the greyscale file need a texture (`texture=True` on `pw.bar`), a direct label or another colour. It needs the `export` extra.

## Provenance

`pw.save(figure, "load.svg", provenance={"data": "feeder.csv", "commit": "abc123"})` writes the entries into the file, with the version of pweza and the engine, as a `<metadata>` element of an SVG file or a text chunk of a PNG file. `pweza.provenance.read("load.svg")` gives them back. No time is written, so the same figure saved twice gives the same file.

## The halo of a direct label

A label written at the end of a line is kept legible over the lines by a halo. By default lets-plot draws it as a nearly opaque box in the background colour, which exports to every file type. `pw.use(halo="native")` draws an outline round the letters instead, which is cleaner on a curve but which lets-plot draws only in SVG files and in a notebook; saving such a figure as PNG raises an error that says so. `pw.using(halo="native")` sets it for one block, and `pw.reset()` returns to the box. plotnine and matplotlib always outline the text.

## Figure lint

`pw.save` checks a figure against the rules of the standard before it writes the file and raises a `UserWarning` that
names the file and the rule: text under 7 pt at the printed size, text contrast under 4.5:1 or mark contrast under 3:1
on the background. Every preset passes. Pass `lint=False` to save without the check.

```python
from pweza import lint

lint.check_style("ocean")  # [] when the style passes
lint.check_svg(
    "forecast.svg"
)  # a finding for a missing title or description
```

To check the alternative text of every SVG file of a folder, for example the figures of a site, run
`python -m pweza.lint folder`, which takes one or more folders; it prints each missing text and exits with 1 when any is missing, so it can gate a build.
