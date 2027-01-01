# Backtests

A backtest is a set of folds, each with a training window and a test window, and a score for every method on every
fold and day. This page draws the design of the backtest and reduces its scores to the frame a chart needs.

## The folds

`pw.folds` draws every fold as a horizontal bar on a time axis, one coloured segment for each window. The first window
is grey, the last the subject colour and those between take the supporting colours, so the test windows stand out and
any overlap of a test window with training data would be seen at once.

```python
pw.folds(windows, "fold", "part", "start", "end", size="half")
```

```{image} ../_static/gallery/folds-letsplot.svg
:alt: Eight folds of an expanding backtest, each a grey training bar followed by a light validation and a blue test segment
:class: pw-figure
```

The frame has one row for each window of each fold. Time ticks are every quarter for a short span, every half year for a
longer one and every year beyond that. A window that ends before it starts raises an error.

## Reducing scores to a figure

`pweza.summaries` holds four reductions of a table of results. They are pure functions of a frame, so the result can be
checked on its own before it is drawn.

| Function | Returns | Feeds |
|---|---|---|
| `extremes(frame, group, value)` | the best and worst value of each group, the most consistent first | `pw.dumbbell` |
| `rescale(frame, within, value, lower_is_better=True)` | each value rescaled inside its group, 1 the best and 0 the worst | `pw.bar` |
| `with_mean(frame, row, column, value, target=None)` | a long matrix with a closing Mean column, rows ordered by distance from a target | `pw.heatmap` |
| `correlations(frame, columns, method="pearson")` | the correlation of every pair of columns, one row for each tile | `pw.heatmap` with `scale="diverging"` |

Scores of different datasets differ in scale, so `rescale` maps each dataset to 0 to 1 before methods are compared
across them. A dataset on which every method ties, and a missing score, give `NaN` rather than a made-up value.

```python
summary = summary.assign(
    rescaled=rescale(summary, "dataset", "winkler")
)
pw.bar(
    summary,
    "dataset",
    "rescaled",
    by="method",
    ylabel="Rescaled score, 1 is best",
    size="two_thirds",
)
```

```{image} ../_static/gallery/bar-rescaled-letsplot.svg
:alt: Grouped bars of the rescaled Winkler score of three methods on three feeders, the best method at one on each and the worst at zero
:class: pw-figure
```

## See also

- [Matrices, scatters and folds](../examples/matrices-and-scatters.md) and [Reliability and width](../examples/reliability.md) draw the
  pages of this section on simulated backtests, and the first maps the functions of the earlier experiment code to pweza.
