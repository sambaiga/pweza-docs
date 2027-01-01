# Densities, ridgelines and histograms

A distribution chart shows how values spread. `pw.density` compares two groups, `pw.ridgeline` stacks the density of many groups with the share inside a band, `pw.histogram` counts values against an expected level, `pw.strip` draws every observation and `pw.pit_ecdf` compares the probability integral transform with the uniform distribution. The data are simulated for the documentation.

## The distribution on two kinds of day

`pw.density` draws one filled curve for each group, a dashed line at its median, and names each group on its curve
with the median written out. It has no legend and no vertical axis, because the reading is the shape and the gap
between the medians.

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

```{image} ../_static/guide/forecast-density.svg
:alt: Two filled density curves of net load at 14:00, clear days low and cloudy days high, with dashed median lines
:class: pw-figure
```

## The error across levels of the grid

`pw.ridgeline` stacks one density for each group and orders them by median, the highest at the top, with a dashed
line at each median. `band=` shades the region that matters, such as the errors a decision can tolerate, and a column
at the right prints the share of each group inside it. Rows with no value are named in the error, not smoothed.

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

```{image} ../_static/guide/forecast-ridgeline.svg
:alt: Four stacked density ridges of forecast error, wide for households and narrow for substations, with the tolerable band shaded and the share inside it printed
:class: pw-figure
```

## Which households are unusual

Test each household's daily peak against its group and keep the p-values. If every household were typical, the p-values
would be uniform, so the histogram would sit on the dashed level of the expected count. An excess of small p-values
above that level is the evidence of anomalies.

```python
pw.histogram(
    p_values,
    "p_value",
    bins=20,
    expected="uniform",
    xlabel="P-value of the household",
    size="half",
)
```

```{image} ../_static/guide/case-group-pvalues.svg
:alt: A histogram of household p-values, flat at the expected level except for a tall first bin of small values
:class: pw-figure
```

The bars are flat at the expected level except the first, so the excess is confined to small p-values, which is the
signature of a few true anomalies among many typical households.

## When the rains begin

The day of the year on which the rains began in 30 seasons, in three zones. Each dot is a season and the bar is the
mean.

```python
pw.strip(
    onsets,
    "zone",
    "onset",
    ylabel="Onset, day of year",
    size="half",
)
```

```{image} ../_static/guide/case-rains-onset.svg
:alt: Dots of the onset day of 30 seasons in three zones with a mean bar, later from the coast to the highlands
:class: pw-figure
```

The onset is later inland and spans more than five weeks from the earliest to the latest season in every zone, so no single calendar date suits every season.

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
