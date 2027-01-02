# Plans, schedules and measures

Five functions draw what a plan, a schedule and a measurement need: `pw.lanes` routes a present practice to a changed one, `pw.timeline` places work and its evidence over time, `pw.nested` shows sets inside one another, `pw.gauge` reads one value against its limit and `pw.chain` follows a flow through stations with a demand flowing back. They use the same colours by role as the other diagrams, and each takes its own names and icons.

## Lanes from a practice to a change

`pw.lanes` takes one `Lane` for each practice: its title and icon, what happens today, what the work changes it to, and who takes the decision. A lane whose `role` is `"highlight"` is the one to notice. `conditions` writes what must be in place in a strip below.

```python
from pweza.diagrams import Lane

pw.lanes(
    [
        Lane(
            "Upgrades",
            "tools",
            "Sized on the peak of the last winter.",
            "Sized on a probabilistic forecast of the peak.",
            "Network planner",
        ),
        Lane(
            "Tariffs",
            "cash-coin",
            "One rate through the day.",
            "Rates that follow the forecast peaks.",
            "Regulator",
            "highlight",
        ),
    ],
    headings=(
        "Today",
        "What the forecast changes",
        "Who takes the decision",
    ),
    conditions_title="What must be in place",
    conditions=[
        "Smart meter coverage",
        "Regulator approval",
        "Data sharing agreement",
    ],
    title="From a peak rule to a forecast",
)
```

```{image} ../_static/guide/diagram-lanes.svg
:alt: Two lanes from today's practice to a change, network upgrades in blue and tariffs in orange, each with an icon, the practice today, an arrow to what the forecast changes and the actor who decides, and under them a strip of three conditions
:class: pw-figure
```

## Work and its evidence over time

`pw.timeline` draws a `Bar` for each piece of work over shaded spans, and a `Milestone` on a line below for each point at which evidence exists that did not before. A bar's `tail` is a lighter continuation at lower intensity, such as the upkeep of a data set after it is built. `spans` and `per_span` set the shaded periods, here three years of four quarters.

```python
from pweza.diagrams import Bar, Milestone

pw.timeline(
    [
        Bar("Meter data", 0, 4, (4, 12)),
        Bar("Forecast models", 3, 10),
        Bar("Pilot feeders", 8, 12),
    ],
    [
        Milestone(3.5, "Clean meter history"),
        Milestone(7.0, "Models validated"),
        Milestone(11.0, "Pilot report"),
    ],
    spans=3,
    per_span=4,
    title="A three-year programme",
)
```

```{image} ../_static/guide/diagram-timeline.svg
:alt: Three bars over three shaded years, meter data in orange for the first year with a pale tail to the end, forecast models and pilot feeders in blue, and on a line below three orange milestones named clean meter history, models validated and pilot report
:class: pw-figure
```

## Sets inside one another

`pw.nested` draws each level as a circle inside the one before it, so that a method is shown as a special case of a field. `overlap` adds a set that crosses the outermost circle, given as its name and a short note.

```python
pw.nested(
    ["Forecasting", "Probabilistic forecasting", "Quantile regression"],
    overlap=("Decision making", "Acts on the forecast"),
    width=5.0,
)
```

```{image} ../_static/guide/diagram-nested.svg
:alt: Three circles inside one another named forecasting, probabilistic forecasting and quantile regression, and an orange ellipse named decision making that crosses the outer circle
:class: pw-figure
```

For sets that share members, `pw.overlap` writes the count of every region; the [block diagrams](block-diagrams.md) show it.

## One value against its limit

`pw.gauge` draws a half-circle dial over a `span`. The needle points at the `value`, the orange tick marks the `limit` and the pale wedge marks the `band` in which the value is expected. The value here is simulated.

```python
pw.gauge(
    82.0,
    limit=100.0,
    span=(0.0, 120.0),
    band=(60.0, 90.0),
    label="82 % of the rating",
    title="Loading of a transformer",
    subtitle="Simulated value at the evening peak",
)
```

```{image} ../_static/guide/diagram-gauge.svg
:alt: A half-circle dial from zero to 120 with a pale wedge from 60 to 90, a needle at 82 and an orange tick at the limit of 100, labelled 82 % of the rating
:class: pw-figure
```

## A flow forward and a demand back

`pw.chain` takes a `Station` for each step. A station with a `quantity` places a demand that flows back along the top, so a stage is seen to order from the one before it. The stations here are rings with icons; a station with a `picture` stands on the ground line instead, as in the [retail supply chain](structure-diagrams.md). `goods_icon` draws a glyph over each forward arrow and `lead` writes a word under it.

```python
from pweza.diagrams import Station

pw.chain(
    [
        Station("Plant", icon="lightning-charge"),
        Station(
            "Grid",
            icon="diagram-3",
            quantity="Dispatch of the grid",
            unit="MW",
        ),
        Station(
            "Feeder",
            icon="plug",
            quantity="Load of the feeder",
            unit="kW",
        ),
        Station(
            "Customers",
            icon="house",
            quantity="Demand of customers",
            unit="kW",
        ),
    ],
    goods="energy",
    orders="demand",
    lead="delay",
    goods_icon="lightning-charge",
    title="From generation to demand",
)
```

```{image} ../_static/guide/diagram-chain.svg
:alt: Four ringed icons on a ground line, a plant, a grid, a feeder and customers, with arrows forward carrying a lightning glyph and the word delay, and above them blue dots with a demand arrow that runs back from the customers to the grid, each headed by its quantity and unit
:class: pw-figure
```
