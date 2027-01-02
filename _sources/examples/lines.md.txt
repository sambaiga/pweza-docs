# Lines, bands and fans

A line draws a quantity over time or over an ordered axis. `pw.line` draws the series, `pw.fan` the spread of a forecast round its median, `pw.value_curves` the value of a forecast against a cost ratio and `pw.coverage` the coverage of an interval by days ahead. Each figure below is a separate chart, because a figure has one panel, and every example runs as written on simulated data with the shape of a real case.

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

## A day inside the fan and a day outside it

Two days of one forecaster, drawn on one shared vertical scale, show what a fan promises. On the calm day every
observed value lies inside the outermost band. On the disturbed day a cloud passes between 11 and 15 h and the load
falls below the band, which is the event a reader should ask about. Both days are simulated for this page.
`pw.shared_limits` gives the two figures one scale, and `spans` and `notes` mark the cloud.

```python
shared = pw.shared_limits(
    calm[["lower_10", "upper_10", "observed"]].to_numpy().ravel(),
    disturbed[["lower_10", "upper_10", "observed"]].to_numpy().ravel(),
)
pw.fan(
    calm,
    "hour",
    "median",
    bands=bands,
    observed="observed",
    limits=shared,
    ticks=range(0, 25, 6),
    xlabel="Hour of the day",
    ylabel="Net load, kW",
    size="half",
)
```

```{image} ../_static/guide/forecast-calm-day.svg
:alt: A forecast fan with every observed point inside the outer band
:class: pw-figure
```

```python
pw.fan(
    disturbed,
    "hour",
    "median",
    bands=bands,
    observed="observed",
    spans=[(11.0, 15.0)],
    notes=[(11.3, 52.0, "Passing cloud")],
    limits=shared,
    ticks=range(0, 25, 6),
    xlabel="Hour of the day",
    ylabel="Net load, kW",
    size="half",
)
```

```{image} ../_static/guide/forecast-disturbed-day.svg
:alt: The same fan with observed points below the outer band while a shaded window marks a passing cloud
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

## A change between two years

A slope chart is a line of two points for each method. `pw.line` draws it with `markers=True` and names each line at
its end with `label_ends=True`, so the slope of each line and the order of the methods at each end are read at once.
The data are simulated for this page.

```python
pw.line(
    errors,
    "year",
    "nrmse",
    by="method",
    subject="Neural",
    markers=True,
    label_ends=True,
    legend=False,
    ticks=[2023, 2024],
    xlabel="Year",
    ylabel="NRMSE",
    size="half",
)
```

```{image} ../_static/guide/forecast-slope.svg
:alt: Four lines from 2023 to 2024, the neural method falling steeply from 0.27 to 0.19 and the others falling slightly
:class: pw-figure
```

The neural method improves by 0.08 in NRMSE, from the second best to the best, while the others improve by 0.01 to 0.02.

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

## The chance that a battery survives

The posterior chance that a battery still holds 80 % of its capacity, by cycles, with a 90 % band, against the curve of
a warranty model. The dotted line marks the even chance.

```python
pw.line(
    curves,
    "cycles",
    "survival",
    by="curve",
    lower="lower",
    upper="upper",
    subject="Posterior",
    dashed=["Warranty model"],
    unit_interval=True,
    reference=0.5,
    xlabel="Cycles",
    ylabel="Chance of survival",
    size="half",
)
```

```{image} ../_static/guide/survival-curve.svg
:alt: A falling survival curve with a pale band, and a dashed warranty curve that falls earlier
:class: pw-figure
```

The posterior reaches the even chance at about 1,900 cycles and the warranty model at about 1,500, so the warranty
model retires batteries early.

## What the forecast is worth

The value of a replacement rule depends on the operator's cost-loss ratio, the cost of replacing early divided by the
loss from a failure. Relative value is 0 for a rule no better than always or never replacing, and 1 for perfect
knowledge. Each best ratio is marked.

```python
pw.value_curves(
    value,
    "ratio",
    "value",
    by="rule",
    size="half",
)
```

```{image} ../_static/guide/value-curves-ratio.svg
:alt: Relative value against the cost-loss ratio for three replacement rules, each with its best ratio marked
:class: pw-figure
```

The Bayesian rule is worth the most, and its best ratio is higher than that of the wear model, so it serves operators
for whom a failure is cheaper. The fixed interval is worth little at every ratio.

## The best day to plant

The expected loss of planting on each day adds the cost of waiting to the cost of a failed crop weighted by the chance
of failure. The loss falls while the failure risk falls faster than the cost of waiting grows, and rises after that.

```python
pw.line(
    loss,
    "day",
    "loss",
    from_zero=True,
    notes=[(309.0, 2.9, "Best day 318")],
    xlabel="Planting day of the year",
    ylabel="Expected loss",
    size="half",
)
```

```{image} ../_static/guide/loss-curve.svg
:alt: The expected loss of planting by day, with its lowest point at day 318
:class: pw-figure
```

The lowest point is the best day. The loss is flat near it, so a few days either way cost little.

## How far ahead the forecast helps

The Brier skill of the posterior chance of onset is measured against climatology, 0 meaning no better. The seasonal
outlook is the forecast that is issued once before the season.

```python
pw.line(
    skill,
    "lead",
    "skill",
    by="forecast",
    subject="Posterior",
    reference=0.0,
    label_ends=True,
    legend=False,
    xlabel="Days ahead",
    ylabel="Brier skill",
    size="half",
)
```

```{image} ../_static/guide/skill-lines.svg
:alt: Brier skill against days ahead for a posterior forecast and a seasonal outlook, both falling, the posterior higher
:class: pw-figure
```

The posterior beats climatology up to three weeks ahead, and the seasonal outlook only for the first 16 days.

## How many groups

A clustering method needs the number of groups in advance. The silhouette index scores a clustering from -1 to 1, a
higher value meaning groups that are tight and well apart, so the number of groups is read at its highest point.

```python
pw.line(
    selection,
    "groups",
    "silhouette",
    markers=True,
    notes=[(4.4, 0.5, "Best: 4 groups")],
    xlabel="Number of groups",
    ylabel="Silhouette index",
    size="half",
)
```

```{image} ../_static/guide/group-index.svg
:alt: The silhouette index for two to ten groups, highest at four groups and falling after it
:class: pw-figure
```

The index peaks at four groups and falls steadily for more, so four is the number to use.

## What the detector can find

The last question is how large an anomaly must be before a detector finds it. Inject anomalies of known size into
typical profiles and record the share found.

```python
pw.line(
    detection,
    "size",
    "detected",
    by="detector",
    unit_interval=True,
    xlabel="Size of the anomaly, % of the peak",
    ylabel="Share detected",
    size="half",
)
```

```{image} ../_static/guide/detection-curves.svg
:alt: Detection curves of three detectors rising with the size of the anomaly, the distance to the group earliest
:class: pw-figure
```

All three detectors find large anomalies. They differ on small ones: the distance to the group finds half of the
anomalies at 25 % of the peak, where the threshold needs 40 %.

## Coverage by days ahead

An 80 % interval should hold the onset in 80 % of the seasons. The chart draws the observed coverage at each lead inside
the range that a calibrated interval takes, which widens where fewer seasons stand behind a point.

```python
pw.coverage(
    coverage,
    "lead",
    "coverage",
    "seasons",
    0.8,
    by="forecast",
    xlabel="Days ahead",
    size="half",
)
```

```{image} ../_static/guide/calibration-coverage.svg
:alt: Observed coverage of an 80 per cent interval by days ahead, the posterior inside the band and the outlook below it
:class: pw-figure
```

The posterior holds its nominal coverage at every lead. The seasonal outlook starts below 0.8 and falls below 0.6
three weeks ahead, because its interval does not widen as the onset becomes harder to forecast.
