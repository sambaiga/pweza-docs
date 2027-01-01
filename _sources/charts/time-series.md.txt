# Time series

Two charts draw a quantity over time: `pw.line` for one or several series, and `pw.fan` for a probabilistic forecast
whose spread is the message. Both take `spans=` to shade a window, `notes=` to write text on the figure and
`reference=` to draw a dotted level, and both read `ticks="hours"` as the ticks of one day.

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

## The fan chart

`pw.fan` draws a forecast as a heavy median inside nested bands that deepen towards the median, with the observed
values as hollow markers. It has no legend: the bands are named by the caption and the width of the spread is read on
rulers at positions chosen with `widths_at`.

```python
pw.fan(
    day,
    "hour",
    "median",
    bands=[
        ("lower_10", "upper_10"),
        ("lower_25", "upper_25"),
        ("lower_40", "upper_40"),
    ],
    observed="observed",
    widths_at=[3.0, 13.0],
    unit="kW",
    ticks="hours",
    xlabel="Hour of the day",
    ylabel="Net load, kW",
)
```

```{image} ../_static/gallery/fan-letsplot.svg
:alt: A forecast fan of net load over a day, with three nested bands, a heavy median and hollow observed markers
:class: pw-figure
```

`bands` lists the lower and upper column of each band from the widest to the narrowest. A `widths_at` position
outside the range of the data raises an error instead of being drawn on the nearest row.

## A window, a note and a level

`spans` shades a range of the horizontal axis behind the data, in a pale wash of the highlight colour, for a window or
a regime such as the hours of a peak. `notes` writes text at data positions, in ink with a halo. `reference` draws a
dotted level, and is also a keyword of `pw.bar` and `pw.strip`.

```python
pw.fan(
    day,
    "hour",
    "median",
    bands=bands[:2],
    spans=[(17.0, 23.0)],
    notes=[(17.3, 58.0, "Evening peak")],
    reference=0.0,
    ticks="hours",
    xlabel="Hour of the day",
    ylabel="Net load, kW",
    size="half",
)
```

```{image} ../_static/gallery/line-annotated-letsplot.svg
:alt: Observed and forecast net load over a day, with the evening hours shaded in pale orange and the words Evening peak written beside the peak
:class: pw-figure
```

A span whose end comes before its start is refused. Keep the note text short: it is a label, and the caption carries
the sentence.

## Many lines of one meaning

Nine lines that carry one meaning, such as nine learned quantile levels, are drawn at one light weight with
`uniform=True`, in one colour, with the levels they started from as dotted references. See
[the worked example](../examples/forecast-figures.md#many-levels-on-one-axis).

## See also

- [A forecast study in figures](../examples/forecast-figures.md) draws a day, its spread and the methods that produced it.
- [The chart contract](../guide/charts.md) explains sizes, aspect and type.
