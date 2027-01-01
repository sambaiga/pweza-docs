# Distributions

A distribution chart shows the shape of an error or a score for each group, not only its mean. Use a density for a
few groups compared in one picture, a ridgeline for many groups ordered by median, and a strip when every
observation matters.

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

## See also

- [A forecast study in figures](../examples/forecast-figures.md) uses the density and the ridgeline on one study.
- [Defence slides](../examples/defence-slides.md) shows the ridgeline at the size of a slide, on the dark preset.
