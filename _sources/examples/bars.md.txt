# Bars, dumbbells and effects

Bars compare a value across categories. `pw.bar` draws the value of each category with an optional interval, `pw.change_bars` the change of each method against one reference, `pw.dumbbell` two values for each row, `pw.forest` estimates with intervals and `pw.significance` the pairs of methods that differ. The data are simulated for the documentation and each figure is a separate chart.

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

```{image} ../_static/guide/dumbbell-extremes.svg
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

```{image} ../_static/guide/bar-rescaled.svg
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

```{image} ../_static/guide/forest-effects.svg
:alt: Five methods as estimates with intervals against a dotted zero line, blue where better, orange where worse, grey where unclear
:class: pw-figure
```

## The life quoted under three priors

The life quoted to a customer is the posterior median with a 90 % interval, and it depends on the prior. The dotted line is
the warranty of 1,500 cycles.

```python
pw.forest(
    quoted,
    "prior",
    "life",
    "low",
    "high",
    change=False,
    reference=1500.0,
    sort=False,
    decimals=0,
    xlabel="Quoted life, cycles",
    size="half",
)
```

```{image} ../_static/guide/forest-quoted-life.svg
:alt: Three quoted lives with intervals that narrow from a flat prior to a prior from the fleet history
:class: pw-figure
```

The medians agree within about 10 %, but the interval narrows as the prior carries more knowledge. The flat prior cannot rule out a
life below the warranty; the fleet prior can.

## Two methods within each category

`pw.intervals` draws an estimate and its interval for each category and puts the groups of a category one under the
other, so that two methods are compared feeder by feeder. The subject method is filled and the baseline is hollow and
grey, which survives a greyscale print. The dotted line is the nominal coverage. The data are simulated for this page.

```python
pw.intervals(
    coverage,
    "feeder",
    "coverage",
    "low",
    "high",
    by="method",
    hollow=["quantile regression"],
    colours=[subject, grey],
    reference=0.9,
    xlabel="Coverage of the 90 % interval",
    size="half",
)
```

```{image} ../_static/guide/forecast-coverage-intervals.svg
:alt: Coverage of a 90 percent interval on five feeders for two methods, filled blue dots near the dotted 0.9 line and hollow grey dots well to its left
:class: pw-figure
```

Quantile regression covers between 77 % and 83 % of the days on the five feeders, 7 to 13 points short of the nominal
level, while the repaired method stays within 3 points of it on all five.

## A ranking against the full scale

`pw.ranking` draws each value as a thin bar on a pale track that runs the length of the axis, so that a bar is read
against the full scale as well as against its neighbours, and it prints the values in a column. The largest is on top,
and `highlight` keeps the category the figure is about in the subject colour and the others in the supporting light
blue. The data are simulated for this page.

```python
pw.ranking(
    importance,
    "feature",
    "importance",
    highlight=["Lagged load"],
    xlabel="Importance, %",
    size="half",
)
```

```{image} ../_static/guide/forecast-ranking.svg
:alt: Seven inputs ranked by importance as thin bars on pale tracks, the lagged load at the top in blue and the rest in light blue, with the values in a column
:class: pw-figure
```

The lagged load accounts for 31.5 % of the error reduction, more than the next input by 9 points.

## Where a difference comes from

A waterfall draws the steps that take one level to another. The two levels, given in `totals`, stand on zero, and each
change floats from the level reached so far, in the subject colour when it lowers the error and in the highlight
colour when it raises it. The data are simulated for this page.

```python
pw.waterfall(
    steps,
    "step",
    "nrmse",
    totals=["Persistence", "Tuned model"],
    decimals=2,
    xlabel="NRMSE",
    size="half",
)
```

```{image} ../_static/guide/forecast-waterfall.svg
:alt: Floating bars from a persistence error of 0.36 down to a tuned error of 0.21, with one small rise in orange
:class: pw-figure
```

Lagged load removes 0.09 of the 0.15 that the model gains, and the quantile loss adds 0.02, a cost of the interval that
the point forecast does not pay.

## How many to flag

Flagging every household with a p-value below 0.05 also flags about 5 % of the typical ones. The Benjamini-Hochberg rule
instead controls the share of false flags among the flagged households.

```python
pw.bar(
    flagged,
    "rule",
    "flagged",
    ylabel="Households flagged",
    size="half",
)
```

```{image} ../_static/guide/flag-counts.svg
:alt: Two bars of the households flagged, many under the uncorrected threshold and fewer under the Benjamini-Hochberg rule
:class: pw-figure
```

The uncorrected threshold flags 65 households, more than the 40 that are unusual, so at least 25 of the flags are false.
The corrected rule flags 26, and it is the one to act on.

## Brackets between bars

`brackets` joins two bars with a line and a label, and stacks the brackets that overlap, so that the comparisons a reader
should make are written on the figure. The label is the text you give it, such as a p-value from the test you ran; the
chart does not run a test. The bars stand for the mean over the folds, the bar ends for their range, and the
values and the p-values are simulated for this page.

```python
pw.bar(
    scores,
    "model",
    "nrmse",
    lower="lower",
    upper="upper",
    brackets=[
        ("Boosting", "Neural", "p = 0.03"),
        ("Seasonal naive", "Neural", "p < 0.001"),
        ("Persistence", "Neural", "p < 0.001"),
    ],
    ylabel="NRMSE, %",
)
```

```{image} ../_static/guide/forecast-brackets.svg
:alt: Four bars of NRMSE, from persistence at 12 percent down to the neural model at 6 percent, with three brackets from the neural model to each of the other three, labelled with p-values
:class: pw-figure
```

The neural model's error is lower than that of each other method, and the bracket to the boosting model shows the
smallest difference, with the largest p-value. For many pairs a matrix is clearer: see [`pw.significance`](../charts/comparisons.md).
