# Backtest diagnostics

A study of probabilistic forecasters ends with the same handful of diagnostics: how the backtest was built, whether a
method's coverage holds on every fold, which method is steadiest, how methods compare across datasets that differ in
scale, which differences are real, whether the probabilities are calibrated, and what the intervals cost in width.
This page draws each of them from synthetic scores of four methods: quantile regression, a learned grid, conformal
intervals and FPQR.

Each figure is a separate chart, because a figure has one panel. Lay them side by side in the document.

## The design of the backtest

Eight folds of an expanding window: a long training window, a validation window and a test window of 30 days that moves
forward.

```python
pw.folds(windows, "fold", "part", "start", "end", size="half")
```

```{image} ../_static/guide/study-folds.svg
:alt: Eight folds of an expanding backtest, each a grey training bar followed by a light validation and a blue test segment
:class: pw-figure
```

The test windows do not overlap and each lies after its training window, so no test day was seen in training.

## Coverage on every fold

The coverage of a 90 % interval on each test fold, with the mean closing each row. The rows are ordered by the distance
of their mean from the nominal level, so the method that holds 0.9 best is at the top. Blue is above nominal and orange
below.

```python
matrix = with_mean(coverage, "method", "fold", "coverage", target=0.9)
pw.heatmap(
    matrix,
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

Quantile regression falls short of 0.9 on every fold, so its shortfall is systematic rather than a bad fold.

## The steadiest method

The worst and the best day of each method on the Winkler score, a lower score being better. The shorter the line, the
steadier the method; the methods run from the most to the least consistent.

```python
pw.dumbbell(
    extremes(daily, "method", "winkler"),
    "method",
    "worst",
    "best",
    xlabel="Daily Winkler score",
    size="half",
)
```

```{image} ../_static/guide/study-dumbbell.svg
:alt: Four methods as dumbbells from their worst to their best day, the most consistent method first
:class: pw-figure
```

## Scores across datasets

Mean scores of different feeders differ in scale, so each feeder is rescaled to 0 for its worst method and 1 for its best
before the methods are compared across feeders. FPQR is the subject colour.

```python
summary = summary.assign(
    rescaled=rescale(summary, "dataset", "winkler")
)
pw.bar(
    summary,
    "dataset",
    "rescaled",
    by="method",
    colours=colours,
    ylabel="Rescaled score, 1 is best",
    size="two_thirds",
)
```

```{image} ../_static/guide/study-rescaled.svg
:alt: Grouped bars of the rescaled Winkler score of four methods on three feeders, the best method at one on each
:class: pw-figure
```

## Which differences are real

The change in the Winkler score against quantile regression, with a bootstrap interval. The grey bar behind a row is
twice the spread between random seeds: an interval inside it is not an effect.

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

## Calibration and the cost of width

Reliability of the nominal quantile levels before and after recalibration, and the coverage that each method buys with
its width.

```python
pw.reliability(
    curves,
    "level",
    "observed",
    by="forecast",
    xlabel="Nominal quantile level",
    size="half",
)
pw.coverage_width(
    intervals,
    "width",
    "coverage",
    "level",
    "method",
    xlabel="Normalised width",
    size="half",
)
```

::::{grid} 1 1 2 2
:gutter: 2
:::{grid-item}
```{image} ../_static/guide/study-reliability.svg
:alt: Two reliability curves against the dotted diagonal, the raw forecast above it and the recalibrated one on it
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/study-tradeoff.svg
:alt: Three methods as lines of coverage against width through three nominal levels, each level a dotted horizontal line
:class: pw-figure
```
:::
::::

## Moving from the earlier experiment code

Two experiment repositories each kept a copy of these diagnostics as matplotlib functions that drew on an axes. The
table maps each to pweza. A chart now returns a whole figure on any engine; the data work that sat inside a function is
a reduction in `pweza.summaries` that can be tested on its own.

| Earlier function | In pweza |
|---|---|
| `significance_matrix` | `pw.significance` |
| `fold_heatmap` | `with_mean(...)` then `pw.heatmap(..., scale="coverage", centre=...)` |
| `reliability_panel` | `pw.reliability` |
| `fold_timeline` | `pw.folds` |
| `best_worst_dumbbell` | `extremes(...)` then `pw.dumbbell(..., "worst", "best")` |
| `normalised_comparison` | `rescale(...)` then `pw.bar` |
| `effect_forest` | `pw.forest` |
| `coverage_width` | `pw.coverage_width` |
| `_annotate` (the value written on a cell) | built into `pw.heatmap`, which picks ink or white for each tile |

Differences worth knowing: the forest prints its estimates and names the two sides of the reference; the reliability
chart names each curve at its end instead of a legend; the dumbbell reads a frame with one row for each method rather than
a frame of days; and one panel for each metric is several calls, not an option.
