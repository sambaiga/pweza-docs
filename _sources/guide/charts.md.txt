# Charts

Every chart has the same contract: a frame, the names of its columns, and keyword options.

```python
pw.chart(frame, x, y, *, title=None, xlabel=None, ylabel=None, size="column", backend=None, style=None)
```

- `xlabel` and `ylabel` default to the capitalised column name; pass `""` to hide a title.
- Category names are capitalised in legends and on ticks, except names whose case is deliberate (`t-SNE`).
- `size` is a name from `"column"`, `"half"`, `"slide"` and `"phone"`.
- A column that is not in the frame raises `MissingColumnError`, which lists the columns the frame has.

| Chart | Draws | Extra options |
|---|---|---|
| `pw.line` | a series, one line per `by`, with a band | `by`, `subject`, `dashed`, `points`, `reference`, `lower`, `upper`, `from_zero`, `unit_interval` |
| `pw.bar` | one bar per category, grouped by `by` | `by`, `colours` |
| `pw.heatmap` | a value for each pair of categories | `decimals` |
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

`pw.line` keeps the book's rules for a line plot, so a figure needs no per-chart styling:

- **One subject.** The series named by `subject` (the first when omitted) is the heavy line in the subject colour;
  the others are lighter. A second series of the same role is drawn dashed (`dashed=["persistence"]`), never as a
  lighter blue line.
- **Observations are small hollow markers** (`points=["observed"]`), not a line.
- **A dotted reference** (`reference=0.9` or a list) marks a nominal level, zero or a record mean.
- **Round limits.** The vertical axis runs between round numbers with about four ticks and always holds the data
  and the band; `from_zero=True` suits an error or a width and `unit_interval=True` a rate. The rule is
  `pweza.axes.nice_limits`.
- **A plot area of about 2:1** on every size except `"phone"`.
- **One legend row below the axis** whose keys show the colour, dash and weight of each series.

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

## Titles and alt text

An axis title longer than its axis raises a `UserWarning`: name the quantity and define it in the caption.
`pw.save(figure, "forecast.svg", alt="...")` writes the text into the SVG as its `<title>` and `<desc>`, which
screen readers announce; the caption stays in the page.

## Heatmap numbers

Each number is drawn in ink on the paler half of the value range and in white on the darker half, so it
reads on every tile.

See the [gallery](../gallery.rst) for each chart on each engine.
