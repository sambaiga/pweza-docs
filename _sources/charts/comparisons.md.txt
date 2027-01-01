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

```{image} ../_static/guide/forecast-bars.svg
:alt: Grouped bars of coverage-width efficiency for four heads on two datasets, each with an error bar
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
pw.dumbbell(best, "method", "worst", "best", xlabel="Daily Winkler score", size="half")
```

```{image} ../_static/guide/study-dumbbell.svg
:alt: Four methods as dumbbells from their worst to their best day, the most consistent method first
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

```{image} ../_static/guide/study-forest.svg
:alt: Five methods as estimates with intervals against a dotted zero line, blue where better, orange where worse, grey where unclear
:class: pw-figure
```

Rows run best first. Pass `lower_is_better=False` for a score that should be large, `sort=False` to keep the order
of the frame and `decimals=` for the printed digits.

## Which methods differ

`pw.significance` turns a table of pairwise tests into a matrix that is read by colour first and by number second. A
tile is blue where the row method is significantly better than the column method, orange where it is significantly
worse and light grey where the pair cannot be told apart; the adjusted p-value is printed on the tile and the
diagonal is empty. `effect` is the row method's score minus the column method's.

```python
pw.significance(pairs, "method", "other", "p", "effect", size="half")
```

```{image} ../_static/guide/forecast-significance.svg
:alt: A four by four matrix of methods with blue, orange and grey tiles and adjusted p-values printed on them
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
pw.heatmap(coverage, "hour", "model", "coverage", scale="coverage", centre=0.9)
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

```{image} ../_static/guide/study-matrix.svg
:alt: A heatmap of the coverage of four methods on eight test folds with a Mean column, orange below 0.9 and blue above
:class: pw-figure
```

## The basic charts on every engine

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
