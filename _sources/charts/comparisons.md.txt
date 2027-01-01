# Comparisons

A comparison says which method is better and whether the gap is more than noise. Read the page from the top: the
bar charts show the size of a difference, the forest and the significance matrix say whether it can be trusted, and
the heatmap shows how a score varies over two categories.

## Bars, grouped and with an interval

`pw.bar` draws one bar for each category, grouped by `by`. `lower` and `upper` add an error bar to every bar in ink,
and `reference` draws a dotted level such as a target.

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

```{image} ../_static/gallery/bar-letsplot.svg
:alt: Grouped bars of the error of three models on two feeders, falling from persistence to the neural model
:class: pw-figure
```

Give the interval a reason to be read as a range: the spread over the folds of a backtest, not a standard error of a
single run. At most four groups are coloured; more raise an error that says to group the rest.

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

## Best and worst day

`pw.dumbbell` joins two values for each row. For the consistency of a method, take its worst and best day with
[`extremes`](backtests.md#reducing-scores-to-a-figure) and draw the move from the worst to the best: the shorter the
line, the steadier the method.

```python
# one row for each method: best, worst, ordered by the gap between them
best = extremes(daily, "method", "winkler")
pw.dumbbell(
    best,
    "method",
    "worst",
    "best",
    xlabel="Daily Winkler score",
    size="half",
)
```

```{image} ../_static/gallery/dumbbell-letsplot.svg
:alt: Four feeders as dumbbells from the CRPS of persistence to the CRPS of the method
:class: pw-figure
```

## Effects with their intervals

`pw.forest` draws an estimate and its interval for each row against a dotted reference. The estimates are printed in a
column at the right and the two sides of the reference are named above the rows. An interval clear of the reference on
the better side is blue, on the worse side orange, and one that crosses it is grey. `noise=` adds a grey bar behind a row,
for example twice the spread between random seeds: an interval inside the bar is not an effect.

```python
pw.forest(
    effects,
    "method",
    "change",
    "low",
    "high",
    noise="noise",
    xlabel="Change in Winkler score, %",
    size="half",
)
```

```{image} ../_static/gallery/forest-letsplot.svg
:alt: Five methods as estimates with intervals against a dotted zero line, blue where better, orange where worse, grey where unclear
:class: pw-figure
```

Rows run best first. Pass `lower_is_better=False` for a score that should be large, `sort=False` to keep the order
of the frame and `decimals=` for the printed digits.

For a quantity that is not a change, such as a quoted life or a rate, pass `change=False`. Every interval is then blue,
the sides are not named and the estimates are printed without a sign. `reference=` becomes an ordinary dotted level such
as a warranty, and `None` draws no line. The [line examples](../examples/lines.md) draws the life quoted
under three priors this way.

## Which methods differ

`pw.significance` turns a table of pairwise tests into a matrix that is read by colour first and by number second. A
tile is blue where the row method is significantly better than the column method, orange where it is significantly
worse and light grey where the pair cannot be told apart; the adjusted p-value is printed on the tile and the
diagonal is empty. `effect` is the row method's score minus the column method's.

```python
pw.significance(pairs, "method", "other", "p", "effect", size="half")
```

```{image} ../_static/gallery/significance-letsplot.svg
:alt: A four by four matrix of models with blue, orange and grey tiles and adjusted p-values printed on them
:class: pw-figure
```

Name the three colours in the caption. A missing p-value is printed as `n/a` and the tile stays grey.

## Heatmaps and their scales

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
pw.heatmap(
    coverage, "hour", "model", "coverage", scale="coverage", centre=0.9
)
```

A matrix of scores over folds, closed by a Mean column and ordered by the distance of each row from a target, is built
by [`with_mean`](backtests.md#reducing-scores-to-a-figure):

```python
pw.heatmap(
    with_mean(coverage, "method", "fold", "coverage", target=0.9),
    "fold",
    "method",
    "coverage",
    scale="coverage",
    centre=0.9,
    xlabel="Test fold",
    ylabel="",
    size="two_thirds",
)
```

```{image} ../_static/gallery/heatmap-letsplot.svg
:alt: A heatmap of the skill over persistence of three models at four forecast horizons
:class: pw-figure
```

## Correlation of errors

The errors of forecasts made together are rarely independent, and the correlation between them decides how wide the forecast of their sum must be. `correlations` turns a table of errors into one row for each pair, and `pw.heatmap` with `scale="diverging"` colours the tiles on a scale centred on zero, so a correlation of +0.6 and one of -0.6 are equally strong. Two matrices drawn on the same scale, one for each regime, are compared tile by tile.

```python
from pweza.summaries import correlations

pw.heatmap(
    correlations(errors, ["north", "market", "school", "farm"]),
    "column",
    "row",
    "correlation",
    scale="diverging",
)
```

```{image} ../_static/gallery/heatmap-correlation-winter-letsplot.svg
:alt: A matrix of the correlation between the errors of four feeders in winter, strongly positive off the diagonal and slightly negative for the farm
:class: pw-figure
```

```{image} ../_static/gallery/heatmap-correlation-summer-letsplot.svg
:alt: The same matrix in summer, with the correlations near zero
:class: pw-figure
```

The errors are simulated for 300 days with a shared correlation of 0.7 in winter and 0.15 in summer. The winter errors of the feeders rise and fall together, so the error of their sum is much wider than the errors taken one by one suggest.

## Agreement between two measures

`pw.scatter` draws one hollow marker for each row. With `identity=True` it draws the dotted diagonal on which the two
columns agree and gives both axes the same limits, so the plotting area is square and the distance of a marker from the
diagonal is its error. `by` colours the markers by group and names each group once, above its highest marker, so the
chart has no legend. A `highlight` column of booleans draws the rows to notice filled in the highlight colour, and no
group then takes that colour.

```python
pw.scatter(
    days,
    "observed",
    "forecast",
    by="day_type",
    highlight="large_error",
    identity=True,
    xlabel="Observed peak load (kW)",
    ylabel="Forecast peak load (kW)",
)
```

```{image} ../_static/gallery/scatter-letsplot.svg
:alt: Forecast against observed peak load of weekdays and weekends as hollow markers along a dotted diagonal, with the days of largest error filled in orange
:class: pw-figure
```

A row with a missing value is left out, and a frame with no complete row raises an error.

## Value against the cost-loss ratio

`pw.value_curves` draws the relative value of each forecast against the cost-loss ratio of the user: the cost of
acting on a warning divided by the loss that the warning prevents. A user whose ratio is near the chance of the event
gains little from a forecast and a user far from it gains more, so the value of a forecast is a curve and not a
number. The dotted line at zero is the value of the climatology; a curve below it is worse than no forecast. The best
ratio of each curve is one point in the highlight colour, each curve is named at its right end, and the ratio axis is
logarithmic unless `log=False`.

```python
pw.value_curves(
    value,
    "ratio",
    "value",
    by="model",
    xlabel="Cost-loss ratio",
)
```

```{image} ../_static/gallery/value-curves-letsplot.svg
:alt: Three curves of relative value against the cost-loss ratio on a logarithmic axis, the neural model highest, each with its best ratio marked in orange
:class: pw-figure
```

The value is one for a perfect forecast. A ratio at or below zero on a logarithmic axis raises an error.

## A limit on a scatter

`limit=` draws a dashed circle of that radius about the origin and draws the points beyond it in the highlight colour, with the share beyond it written on the limit. It suits two quantities that must stay within a joint limit, such as the active and reactive power of a transformer, whose apparent power is the distance from the origin. A circle needs equal scales, so the plotting area is square. `limit` cannot be combined with `highlight`, because the limit decides which points are highlighted.

```python
pw.scatter(
    power,
    "active",
    "reactive",
    limit=130.0,
    xlabel="Active power (kW)",
    ylabel="Reactive power (kvar)",
)
```

```{image} ../_static/gallery/scatter-limit-letsplot.svg
:alt: Active against reactive power of a simulated transformer, with a dashed circle of radius 130 and the points beyond it in orange
:class: pw-figure
```

The half-hours are simulated, and about 5 % of them lie beyond the limit.

## A covariance ellipse on a scatter

`ellipse=` draws, for each group, the outline that holds that share of a bivariate normal distribution with the mean and the covariance of the group. The outline shows two things the markers hide when they overlap: how wide the cloud is on each axis and whether the two quantities move together. A tilted, narrow ellipse means the errors of two feeders are correlated, so a forecast of their sum is wider than two independent errors would give; a round one means they are not. A group with fewer than three points, or with all its points on a line, has no ellipse.

```python
pw.scatter(
    errors,
    "feeder_a",
    "feeder_b",
    by="season",
    ellipse=0.95,
    xlabel="Error of feeder A (kW)",
    ylabel="Error of feeder B (kW)",
)
```

```{image} ../_static/gallery/scatter-ellipse-letsplot.svg
:alt: Errors of two feeders in two seasons, each with a 95 per cent ellipse, narrow and tilted in winter and rounder in summer
:class: pw-figure
```

The errors are simulated: 150 days in each season, with a correlation of 0.7 in winter and 0.1 in summer.

## A surface over two settings

`pw.contour` draws a score over a complete grid of two settings as bands of one hue, the palest for the lowest values, and `mark="min"` or `mark="max"` rings the best point in the highlight colour. It answers where the valley is and how flat it is: a wide pale region means the score is forgiving, a narrow one means the settings must be tuned. The frame holds one row for each grid point, and a frame with a missing or a repeated grid point is refused.

```python
pw.contour(
    surface,
    "forecast",
    "reference",
    "score",
    levels=6,
    mark="min",
    mark_label="Lowest score",
)
```

```{image} ../_static/gallery/contour-letsplot.svg
:alt: Bands of a simulated score over two dispersions, palest at the lowest score, which is marked with a ring near one on both axes
:class: pw-figure
```

The surface is simulated, and its lowest point lies where the two dispersions are about 1 and 1.1. lets-plot and matplotlib fill the bands; plotnine has no contour layer, so it draws the bands as tiles of the grid.

## Rank lines

`pw.rank_lines` draws the rank of each item in each condition as a line, so that a change of order can be followed from one condition to the next. Lines that cross are items that change places. The subject is the heavy line in the subject colour, the other items are grey, and each item is named at the right end of its line. `pweza.summaries.rank_by_condition` turns scores into ranks, 1 for the best.

```python
from pweza.summaries import rank_by_condition

ranks = rank_by_condition(scores, "window", "model", "mae")
pw.rank_lines(ranks, "window", "model", "rank", subject="CatBoost")
```

```{image} ../_static/gallery/rank-lines-letsplot.svg
:alt: Lines of the rank of eight models under two test windows and two backtests, with CatBoost heavy and blue, second in both test windows and first in both backtests
:class: pw-figure
```

The scores are simulated. A single split would have ranked the subject second; the two backtests rank it first, which is the reason to report more than one window. Every item needs a rank in every condition, and with more than eight items the axis names only the first rank and every fifth.

See the [gallery](../gallery.rst) for each chart on each engine.
