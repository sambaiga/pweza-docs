# Calibration of a forecast

A probabilistic forecast is calibrated when its probabilities match how often events happen. This page checks three
forecasts of the onset of the rains over 300 seasons: the posterior of a model, a seasonal outlook issued once before the
season, and climatology, the distribution of past onsets. The forecasts and the outcomes are simulated for the
documentation.

Each figure is a separate chart, because a figure has one panel.

## The probability integral transform

The probability integral transform (PIT) of a season is the forecast probability of an onset no later than the one that
occurred. For a calibrated forecast the PIT values are uniform. The chart draws the empirical distribution of the PIT
values minus the uniform distribution, so a calibrated forecast stays near zero, inside a band that holds a uniform sample of
the same size at every point with probability 0.95.

```python
pw.pit_ecdf(
    pit,
    "pit",
    by="forecast",
    size="half",
)
```

```{image} ../_static/guide/calibration-pit.svg
:alt: The ECDF of PIT values minus the uniform one for three forecasts, the posterior inside the band and the other two outside it
:class: pw-figure
```

The posterior stays inside the band. Climatology lies below zero along the whole curve, so its PIT values are too high:
the onset came later than it forecast, which is a bias. The seasonal outlook rises above zero on the left and falls
below it on the right, so its PIT values gather at the two ends: the outlook is too narrow, and the onset falls outside
its range more often than it says.

## The same values as a histogram

A histogram of the PIT values of the posterior against the uniform level is the older form of the same check. It shows
the shape of a departure less clearly than the ECDF difference, and it has no band, so it is best used to explain the
check.

```python
pw.histogram(
    posterior,
    "pit",
    bins=10,
    expected="uniform",
    xlabel="Probability integral transform",
    size="half",
)
```

```{image} ../_static/guide/calibration-histogram.svg
:alt: A histogram of ten bins of the posterior PIT values around the dashed uniform level
:class: pw-figure
```

The bars scatter about the dashed level without a pattern, which is what 300 uniform values look like.

## Coverage by days ahead

An 80 % interval should hold the onset in 80 % of the seasons. The chart draws the observed coverage at each lead inside
the range that a calibrated interval takes, which widens where fewer seasons stand behind a point.

```python
pw.coverage(
    coverage,
    "lead",
    "coverage",
    "seasons",
    0.8,
    by="forecast",
    xlabel="Days ahead",
    size="half",
)
```

```{image} ../_static/guide/calibration-coverage.svg
:alt: Observed coverage of an 80 per cent interval by days ahead, the posterior inside the band and the outlook below it
:class: pw-figure
```

The posterior holds its nominal coverage at every lead. The seasonal outlook starts below 0.8 and falls below 0.6
three weeks ahead, because its interval does not widen as the onset becomes harder to forecast.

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
