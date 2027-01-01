# Reliability and width

A probabilistic forecast is judged by whether its probabilities are right and by what its intervals cost. `pw.reliability` draws observed frequency against the stated probability and `pw.coverage_width` draws coverage against the width of the interval. The data are simulated for the documentation.

## Reliability of a probability

For the forecast probability of an onset within a week, the chart draws the observed frequency against each forecast
probability. A calibrated forecast lies on the dotted diagonal.

```python
pw.reliability(
    curves,
    "level",
    "observed",
    by="forecast",
    xlabel="Forecast probability",
    size="half",
)
```

```{image} ../_static/guide/calibration-reliability.svg
:alt: Observed frequency against forecast probability, a recalibrated curve on the diagonal and a raw curve that is flatter
:class: pw-figure
```

The raw probabilities are too extreme: an onset forecast at 0.9 happened 72 % of the time and one forecast at 0.1
happened 28 % of the time. The recalibrated probabilities follow the diagonal.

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
```{image} ../_static/guide/reliability-curves.svg
:alt: Two reliability curves against the dotted diagonal, the raw forecast above it and the recalibrated one on it
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/coverage-width-tradeoff.svg
:alt: Three methods as lines of coverage against width through three nominal levels, each level a dotted horizontal line
:class: pw-figure
```
:::
::::
