# Calibration

A probabilistic forecast is calibrated when its probabilities match how often events happen. Four charts test this,
each against the range that chance alone allows, and a fifth shows what the intervals cost in width.

## Coverage and the probability integral transform

`pw.coverage` and `pw.pit_ecdf` show whether a probabilistic forecast is calibrated, each against the range that
chance alone allows.

```{image} ../_static/guide/coverage-by-hour.svg
:alt: Observed coverage by hour for two models against a band around the nominal level
:class: pw-figure
```

`pw.coverage(frame, "hour", "coverage", "count", 0.9, by="model")` draws the observed coverage of an interval
with nominal level 0.9 for each hour, a dotted line at the nominal level and a band of plus and minus 1.96
standard deviations, `sqrt(0.9 * 0.1 / n)`, computed from the number of outcomes behind each hour. A point that rests
on few outcomes has a wide band, so an hour with few outcomes is not read as miscalibrated on noise.

```{image} ../_static/guide/pit-ecdf.svg
:alt: The ECDF of PIT values minus the uniform distribution for three forecasts, inside a simultaneous band
:class: pw-figure
```

`pw.pit_ecdf(values, "pit", by="forecast")` draws the empirical distribution of the probability integral transform
minus the uniform one. The band holds a uniform sample of the same size inside it at every point at once with
probability `level` (0.95), found by simulation with a fixed seed, so a curve that leaves it is not uniform. A curve
below zero on the left and above it on the right, as for the too wide forecast, means values bunch in the middle, so
the forecast distribution is too wide; the opposite shape means it is too narrow.

## Reliability

`pw.reliability` draws the observed frequency against the forecast probability, or against the nominal quantile level,
with the diagonal of perfect calibration. The plot is square and both axes run from 0 to 1. A curve on the dotted
diagonal is calibrated; a curve above it forecasts too low a probability, one below it too high. Each curve is named at
its end, so there is no legend.

```python
pw.reliability(
    curves,
    "level",
    "observed",
    by="forecast",
    xlabel="Nominal quantile level",
    size="half",
)
```

```{image} ../_static/gallery/reliability-letsplot.svg
:alt: Two reliability curves against the dotted diagonal, the raw forecast above it and the recalibrated one on it
:class: pw-figure
```

The frame is one row for each bin of forecast probabilities, or one row for each nominal level with its observed
frequency. A value outside 0 to 1 raises an error.

## Coverage against width

`pw.coverage_width` draws each method's coverage against its interval width at every nominal level, with each nominal
level as a dotted line named at the right edge. A method that holds its level sits on the line, and among those the
narrower one is better; a method above the line buys coverage with width, and one below it is too narrow. Coverage and
width are diagnostics: neither decides a comparison alone.

```python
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

```{image} ../_static/gallery/coverage-width-letsplot.svg
:alt: Two interval methods as lines of coverage against width through three nominal levels, each level a dotted horizontal line
:class: pw-figure
```

The vertical axis never passes full coverage.
