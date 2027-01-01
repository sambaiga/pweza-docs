# A forecast study in figures

The figures that a forecasting study needs, each drawn in a few lines from synthetic data with the shape of the real
case: the forecast of one day and the spread round it, the width of that spread at two hours, the distribution of the
load on two kinds of day, a comparison of methods with the reference, the quantile levels a model chose and how far
they moved from the fixed ones. Every figure uses the same colours by role, the same line weights and the same type,
on any of the three engines.

## The forecast of a day

`pw.fan` draws the median as the heavy line and each band as a tint of the subject colour that deepens towards the
median. The observed load is a row of small hollow markers in the highlight colour, so a reader sees at once where
the day left the fan. A fan has no legend: name the bands in the caption.

```python
bands = [
    ("lower_10", "upper_10"),
    ("lower_25", "upper_25"),
    ("lower_40", "upper_40"),
]
pw.fan(
    day,
    "hour",
    "median",
    bands=bands,
    observed="observed",
    ticks=range(0, 25, 6),
    xlabel="Hour of the day",
    ylabel="Net load, kW",
    size="half",
)
```

```{image} ../_static/guide/forecast-fan.svg
:alt: A net-load forecast of one day as a heavy median inside three nested blue bands, with observed loads as orange markers
:class: pw-figure
```

## A window and a note

`spans` shades a range of the horizontal axis behind the data, in a pale wash of the highlight colour, for a window or
a regime such as the hours of a peak; `notes` writes text at data positions in ink with a halo; `reference` draws a dotted
level. All three work on `pw.line` and `pw.fan`, and `reference` also on `pw.bar` and `pw.strip`. `ticks="hours"` gives
the ticks of one day at 0, 6, 12, 18 and 24.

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

```{image} ../_static/guide/forecast-window.svg
:alt: A forecast fan with the evening hours shaded in pale orange and the words Evening peak written beside the peak
:class: pw-figure
```

## The width of the spread

`widths_at` draws a ruler across the outermost band at chosen hours and writes its width, so that a spread that is
narrow at night and wide at midday is read as a number and not estimated by eye.

```python
pw.fan(
    day,
    "hour",
    "median",
    bands=bands[:1],
    widths_at=[6, 14],
    unit="kW",
    ticks=range(0, 25, 6),
    xlabel="Hour of the day",
    ylabel="Net load, kW",
    size="half",
)
```

```{image} ../_static/guide/forecast-widths.svg
:alt: A forecast band with two vertical rulers labelled with the width of the band at 6 and at 14 hours
:class: pw-figure
```

## The distribution on two kinds of day

`pw.density` draws one filled curve for each group, a dashed line at its median, and names each group on its curve
with the median written out. It has no legend and no vertical axis, because the reading is the shape and the gap
between the medians.

```python
pw.density(
    samples,
    "load",
    by="sky",
    unit="kW",
    xlabel="Net load at 14:00, kW",
    size="half",
)
```

```{image} ../_static/guide/forecast-density.svg
:alt: Two filled density curves of net load at 14:00, clear days low and cloudy days high, with dashed median lines
:class: pw-figure
```

## The error across levels of the grid

`pw.ridgeline` stacks one density for each group and orders them by median, the highest at the top, with a dashed
line at each median. `band=` shades the region that matters, such as the errors a decision can tolerate, and a column
at the right prints the share of each group inside it. Rows with no value are named in the error, not smoothed.

```python
pw.ridgeline(
    errors,
    "error",
    "level",
    band=(-0.5, 0.5),
    xlabel="Forecast error, kW",
    size="half",
)
```

```{image} ../_static/guide/forecast-ridgeline.svg
:alt: Four stacked density ridges of forecast error, wide for households and narrow for substations, with the tolerable band shaded and the share inside it printed
:class: pw-figure
```

## Methods against a reference

`pw.change_bars` compares methods with one reference on one measure. The name of the reference sits above the zero
line and the coverage is part of the row label, so a method that wins on the score but not on coverage is seen.

```python
pw.change_bars(
    heads,
    "model",
    "change",
    subject="FPQR (98%)",
    reference="quantile regression",
    title="Winkler score",
    size="half",
)
```

```{image} ../_static/guide/forecast-heads.svg
:alt: Horizontal bars of the change in Winkler score against quantile regression for four methods, the first in blue
:class: pw-figure
```

## Many levels on one axis

Nine lines that carry one meaning are drawn at one light weight with `uniform=True`, in one colour, and the fixed
levels they started from are dotted reference lines behind them.

```python
pw.line(
    levels,
    "hour",
    "level",
    by="slot",
    uniform=True,
    colours=[subject] * 9,
    reference=[slot / 10 for slot in range(1, 10)],
    legend=False,
    unit_interval=True,
    ticks=range(0, 25, 6),
    xlabel="Hour of the day",
    ylabel="Quantile level",
    size="half",
)
```

```{image} ../_static/guide/forecast-levels.svg
:alt: Nine blue lines of learned quantile levels over a day, each near its dotted fixed level
:class: pw-figure
```

## A value for each slot

A line of a few points takes `markers=True`, whole-number ticks follow from whole-number data, and `label_ends=True`
names the lines on the figure. The dotted line at one is the reference.

```python
pw.line(
    ratios,
    "slot",
    "ratio",
    by="dataset",
    subject="Dataset A",
    markers=True,
    reference=1.0,
    from_zero=True,
    label_ends=True,
    legend=False,
    xlabel="Quantile slot",
    ylabel="Dispersion ratio",
    size="half",
)
```

```{image} ../_static/guide/forecast-dispersion.svg
:alt: Two lines with markers of the dispersion ratio at nine quantile slots, named at their ends
:class: pw-figure
```

## Which methods differ

`pw.significance` turns a table of pairwise tests into a matrix that is read by colour first and by number second. A
tile is blue where the row method is significantly better than the column method, orange where it is significantly
worse, and light grey where the pair cannot be told apart; the adjusted p-value is printed on the tile and the diagonal
is empty. `effect` is the row method's score minus the column method's, and `lower_is_better=False` reverses the
reading for a skill or a coverage. Name the three colours in the caption.

```python
pw.significance(pairs, "method", "other", "p", "effect", size="half")
```

```{image} ../_static/guide/forecast-significance.svg
:alt: A four by four matrix of methods with blue, orange and grey tiles and adjusted p-values printed on them
:class: pw-figure
```

## Bars with an interval

`lower` and `upper` add an error bar to every bar, drawn in ink so that it reads on any bar colour. Give the bar a
reason to be read as a range: the interval over the folds of a backtest, not a standard error of a single run.

```python
pw.bar(
    heads,
    "dataset",
    "cwe",
    by="head",
    lower="lower",
    upper="upper",
    ylabel="Coverage-width efficiency",
    size="half",
)
```

```{image} ../_static/guide/forecast-bars.svg
:alt: Grouped bars of coverage-width efficiency for four heads on two datasets, each with an error bar
:class: pw-figure
```

One panel for each metric is not a chart option: a figure has one panel, so draw one figure for each metric and lay
them side by side in the document.
