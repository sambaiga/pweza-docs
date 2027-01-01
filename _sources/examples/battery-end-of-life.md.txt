# Battery end of life

A battery operator replaces a unit when its capacity falls below 80 % of new. Replace too early and the remaining life is
wasted; too late and the unit fails in service. This page draws the forecast of the end of life and what it is worth.
The data are simulated for the documentation and have the shape of a fleet study.

Each figure is a separate chart, because a figure has one panel.

## The chance that a battery survives

The posterior chance that a battery still holds 80 % of its capacity, by cycles, with a 90 % band, against the curve of
a warranty model. The dotted line marks the even chance.

```python
pw.line(
    curves,
    "cycles",
    "survival",
    by="curve",
    lower="lower",
    upper="upper",
    subject="Posterior",
    dashed=["Warranty model"],
    unit_interval=True,
    reference=0.5,
    xlabel="Cycles",
    ylabel="Chance of survival",
    size="half",
)
```

```{image} ../_static/guide/case-battery-survival.svg
:alt: A falling survival curve with a pale band, and a dashed warranty curve that falls earlier
:class: pw-figure
```

The posterior reaches the even chance at about 1,900 cycles and the warranty model at about 1,500, so the warranty
model retires batteries early.

## What the forecast is worth

The value of a replacement rule depends on the operator's cost-loss ratio, the cost of replacing early divided by the
loss from a failure. Relative value is 0 for a rule no better than always or never replacing, and 1 for perfect
knowledge. Each best ratio is marked.

```python
pw.value_curves(
    value,
    "ratio",
    "value",
    by="rule",
    size="half",
)
```

```{image} ../_static/guide/case-battery-value.svg
:alt: Relative value against the cost-loss ratio for three replacement rules, each with its best ratio marked
:class: pw-figure
```

The Bayesian rule is worth the most, and its best ratio is higher than that of the wear model, so it serves operators
for whom a failure is cheaper. The fixed interval is worth little at every ratio.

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

```{image} ../_static/guide/case-battery-quotes.svg
:alt: Three quoted lives with intervals that narrow from a flat prior to a prior from the fleet history
:class: pw-figure
```

The medians agree within about 10 %, but the interval narrows as the prior carries more knowledge. The flat prior cannot rule out a
life below the warranty; the fleet prior can.
