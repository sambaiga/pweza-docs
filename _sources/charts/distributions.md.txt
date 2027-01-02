# Distributions

A distribution chart shows the shape of an error or a score for each group, not only its mean. Use a density for a
few groups compared in one picture, a ridgeline for many groups ordered by median, a strip when every
observation matters, and a histogram when the counts in the bins are the reading.

## Density on two kinds of day

`pw.density` draws one filled curve for each group, a dashed line at its median, and names each group on its curve with
the median written out. It has no legend and no vertical axis, because the reading is the shape and the gap between the
medians. The kernel density is computed in numpy, with Silverman's bandwidth for each group unless `bandwidth=` is given.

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

```{image} ../_static/gallery/density-letsplot.svg
:alt: Two filled density curves of the peak load of a feeder, weekdays high and weekends low, with dashed median lines
:class: pw-figure
```

A group with fewer than two finite values raises an error that names it; a density of one value has no shape.

## Ridgeline across levels

`pw.ridgeline` stacks one density for each group and orders the groups by median, the highest at the top, with a dashed
line at each median. `band=` shades the region that matters, such as the errors a decision can tolerate, and a column
at the right prints the share of each group inside it.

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

```{image} ../_static/gallery/ridgeline-letsplot.svg
:alt: Stacked density ridges of forecast error by grid level, with the tolerable band shaded and the share inside it printed
:class: pw-figure
```

The areas are comparable between rows because every ridge is scaled by the same factor. A narrow ridge inside the band
with a share near 100 % is a level at which the forecast can be acted on.

## Strip

`pw.strip` draws each observation as a dot scattered sideways with a seeded generator, with the mean marked. Use it for
the errors of a few folds or days, where a density would invent a shape from a handful of points. `reference` draws a
dotted level.

```{image} ../_static/gallery/strip-letsplot.svg
:alt: A strip chart of fold errors by model
:class: pw-figure
```

## Raincloud

`clouds=True` draws a half density to the left of each category and moves the dots to its right, so that the shape of
the distribution and every observation show together; `boxes=True` replaces the bar at the mean with the median, the
quartiles and whiskers that reach the furthest observation within 1.5 interquartile ranges of the box. The clouds share
one height scale, so a category with a wider spread has a flatter and longer cloud. A category needs at least two
observations to have a cloud.

```python
pw.strip(
    errors,
    "horizon",
    "error",
    clouds=True,
    boxes=True,
    xlabel="Horizon",
    ylabel="Absolute error (kW)",
)
```

```{image} ../_static/gallery/raincloud-letsplot.svg
:alt: A raincloud chart of the absolute error at four horizons: a half density, a box with whiskers and a column of dots for each, all wider and higher as the horizon grows
:class: pw-figure
```

The error is skewed at every horizon and its spread grows with the horizon, which a mean bar and a strip of dots alone do
not show as plainly.

## Histogram

`pw.histogram` counts one column in equal bins and draws the counts as pale bars with a gap of the background between
them. `expected="uniform"` draws the count that each bin would hold under a uniform distribution as a dashed line, and
a number draws that count. It is the check of a p-value or a probability integral transform: bars that follow the
dashed line are uniform, a rise at both ends means the intervals are too narrow, and a rise in the middle means they
are too wide. `span` fixes the lowest and highest value so that several histograms share their bins.

```python
pw.histogram(
    pit,
    "pit",
    bins=10,
    span=(0, 1),
    expected="uniform",
    expected_label="Uniform",
    xlabel="Probability integral transform",
)
```

```{image} ../_static/gallery/histogram-letsplot.svg
:alt: A histogram of probability integral transform values in ten bins, higher at both ends than a dashed uniform level, which means intervals that are too narrow
:class: pw-figure
```

A histogram needs at least two values, and missing values are not counted.

## See also

- [Densities, ridgelines and histograms](../examples/distributions.md) draws the density and the ridgeline.
- [Sizes and presets](../examples/sizes-and-presets.md) shows the ridgeline at the size of a slide, on the dark preset.
