# Matrices, scatters and folds

A matrix shows a value for each pair of categories and a scatter shows two quantities against each other. `pw.heatmap` draws the matrix, `pw.scatter` the points with an optional line or limit and `pw.folds` the windows of every fold of a backtest on a time axis. The data are simulated for the documentation.

## The design of the backtest

Eight folds of an expanding window: a long training window, a validation window and a test window of 30 days that moves
forward.

```python
pw.folds(windows, "fold", "part", "start", "end", size="half")
```

```{image} ../_static/guide/folds-backtest.svg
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

```{image} ../_static/guide/heatmap-coverage.svg
:alt: A heatmap of the coverage of four methods on eight test folds with a Mean column, orange below 0.9 and blue above
:class: pw-figure
```

Quantile regression falls short of 0.9 on every fold, so its shortfall is systematic rather than a bad fold.

## Which method wins in each setting

When the question is which of two methods is significantly better, a colour scale carries less than a category. With
`fill_by`, `pw.heatmap` fills each tile by a named category and prints the adjusted p-value on it, so a grid of
tests reads as a map of winners. The colours are given by name, and a tile of a non-significant test stays grey. The
data are simulated for this page.

```python
pw.heatmap(
    tests,
    "score",
    "feeder",
    "p",
    fill_by="winner",
    colours={
        "Repaired better": subject,
        "Baseline better": highlight,
        "Neither": grey,
    },
    size="half",
)
```

```{image} ../_static/guide/backtest-winners.svg
:alt: A grid of six feeders by four scores in which seven tiles are blue for the repaired method, two orange for the baseline and the rest grey
:class: pw-figure
```

The repaired method is significantly better in 7 of the 24 tests and the baseline in 2, and neither method wins the
other 15, so the repair helps often and rarely hurts.

## A signal from the ocean

The ocean dipole index of each season against the delay of the onset. Seasons whose onset was late by over eight days
are marked.

```python
pw.scatter(
    seasons,
    "dipole",
    "delay",
    highlight="late",
    xlabel="Dipole index",
    ylabel="Delay of the onset, days",
    size="half",
)
```

```{image} ../_static/guide/dipole-scatter.svg
:alt: Delay of the onset against the dipole index, falling, with the seasons of a late onset filled in orange
:class: pw-figure
```

A negative index goes with a late onset, and five of the six late seasons have a negative index, so the index warns of
a late season before it starts.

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
