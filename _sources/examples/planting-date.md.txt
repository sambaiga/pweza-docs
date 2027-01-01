# Planting date from the rains

A farmer plants when the rains begin. Plant early and the seedlings may die in a dry spell; wait and the season's yield
shrinks. This page draws the evidence for choosing the day. The data are simulated for the documentation and have the
shape of a regional study.

Each figure is a separate chart, because a figure has one panel.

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

## The best day to plant

The expected loss of planting on each day adds the cost of waiting to the cost of a failed crop weighted by the chance
of failure. The loss falls while the failure risk falls faster than the cost of waiting grows, and rises after that.

```python
pw.line(
    loss,
    "day",
    "loss",
    from_zero=True,
    notes=[(309.0, 2.9, "Best day 318")],
    xlabel="Planting day of the year",
    ylabel="Expected loss",
    size="half",
)
```

```{image} ../_static/guide/case-rains-loss.svg
:alt: The expected loss of planting by day, with its lowest point at day 318
:class: pw-figure
```

The lowest point is the best day. The loss is flat near it, so a few days either way cost little.

## How far ahead the forecast helps

The Brier skill of the posterior chance of onset is measured against climatology, 0 meaning no better. The seasonal
outlook is the forecast that is issued once before the season.

```python
pw.line(
    skill,
    "lead",
    "skill",
    by="forecast",
    subject="Posterior",
    reference=0.0,
    label_ends=True,
    legend=False,
    xlabel="Days ahead",
    ylabel="Brier skill",
    size="half",
)
```

```{image} ../_static/guide/case-rains-skill.svg
:alt: Brier skill against days ahead for a posterior forecast and a seasonal outlook, both falling, the posterior higher
:class: pw-figure
```

The posterior beats climatology up to three weeks ahead, and the seasonal outlook only for the first 16 days.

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

```{image} ../_static/guide/case-rains-dipole.svg
:alt: Delay of the onset against the dipole index, falling, with the seasons of a late onset filled in orange
:class: pw-figure
```

A negative index goes with a late onset, and five of the six late seasons have a negative index, so the index warns of
a late season before it starts.
