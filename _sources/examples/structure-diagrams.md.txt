# Structure and process diagrams

Six functions draw the structures that a chart cannot: `pw.tree` a hierarchy that adds up, `pw.cutoff` what is known
before and after a cut in time, `pw.rollout` a series with predictions made from a cut, `pw.network` a trunk with things tapped off it, `pw.chain`
stations with a flow forward and a flow back, and `pw.progression` waypoints along a line of time. They draw in the same colours by
role as the charts: the subject is blue, the known supporting information is light blue and the quantity to notice is
orange. The examples below use forecasting and energy settings, and each function takes its own names and icons, so the
same call draws a different subject.

## A hierarchy that adds up

`pw.tree` draws a hierarchy from the top, with each parent centred over its children. It shows that the load of a
substation is the sum of the loads of its transformers, and the load of a transformer the sum of its customers. A node
with an `icon` is drawn as a disc, ringed for a parent and solid for a leaf, and `levels` names each level at the left.

```python
from pweza.diagrams import Node

houses = [Node(f"House {n}", icon="house") for n in range(1, 5)]
pw.tree(
    Node(
        "Substation",
        (
            Node("Transformer A", tuple(houses[:2]), icon="plug"),
            Node("Transformer B", tuple(houses[2:]), icon="plug"),
        ),
        icon="lightning-charge",
    ),
    levels=("Substation", "Transformer", "Customer"),
    title="Each node sums the nodes below",
    width=6.0,
)
```

```{image} ../_static/guide/diagram-hierarchy.svg
:alt: A tree of icon discs with the levels named at the left, a substation at the top, two transformers below it and four houses at the bottom, each parent centred over its children
:class: pw-figure
```

A tree holds at most eight leaves and four levels, so that the names stay legible at the width of a page; group the
rest into one node. A node without an icon is a block that carries its own name.

## What is known before and after a cut

`pw.cutoff` cuts time at the forecast origin and gives one lane to each kind of input of a model. The history of
the target is seen up to the origin and not after it. A covariate that is observed, such as a temperature, is also
unavailable after the origin. A calendar or a plan is known in advance, so it is available on both sides, and a weather
forecast exists only from the origin, where it is issued. An input that belongs to a dashed panel leaks the future if
a model uses it, so the diagram states which inputs a model may use.

```python
from pweza.diagrams import Track

pw.cutoff(
    [
        Track(
            "$y_{t-W+1:t}$",
            "History: load or sales",
            "graph-up",
            after_note="Unknown at the origin",
        ),
        Track(
            "$u_{t-W+1:t}$",
            "Observed: temperature or price",
            "sliders",
            after_note="Measured after $t$: unavailable",
        ),
        Track(
            "$c_{t-W+1:t+H}$",
            "Known: calendar or plan",
            "calendar3",
            after="known",
        ),
        Track(
            r"$\hat{w}_{t+1:t+H|t}$",
            "Forecast: weather or price",
            "cloud-sun",
            before="none",
            after="predicted",
            after_note="Issued at $t$",
        ),
    ],
    before="Look-back window $W$",
    after="Horizon $H$",
    cut="Origin $t$",
    width=7.0,
)
```

```{image} ../_static/guide/diagram-origin.svg
:alt: Four lanes of inputs on either side of a vertical line at the forecast origin under a look-back window and a horizon, the history and the observed covariate solid before and dashed and pale after, the calendar solid on both sides and the weather forecast dashed after only
:class: pw-figure
```

## A series and its predictions from a cut

`pw.rollout` draws a series followed by predictions of several steps made from a cut, in two ways. The direct strategy fits one model for each
horizon: every span starts at the forecast origin, so the error of one horizon does not enter another.

```python
pw.rollout("direct", steps=3, width=5.0)
```

```{image} ../_static/guide/diagram-direct.svg
:alt: A load series observed up to a clock marking the forecast origin, then three forecasts in blue that follow the outcome, with three spans below that each start at the origin and end at a gear
:class: pw-figure
```

The recursive strategy fits one model and uses it repeatedly: each forecast is fed back as an input for the next
step, so an error at the first step is carried into every later one and the forecast drifts from the outcome, as the shaded gap shows.

```python
pw.rollout("recursive", steps=3, width=5.0)
```

```{image} ../_static/guide/diagram-recursive.svg
:alt: A load series observed up to a clock marking the forecast origin, then three forecasts in blue that drift above the outcome with the gap shaded and labelled error accumulates, and a row of hops below that each start from the previous forecast
:class: pw-figure
```

## A trunk with taps

`pw.network` draws a trunk line fed by a source at its left end, with things tapped off it. The source stands on a pole
(`transformer`) and each tap stands on the ground line, joined to the trunk by a dotted drop. Over the trunk each tap
carries a quantity with its unit and an icon, and `lift` staggers neighbouring quantities so that their text does not
meet. The colour of a quantity says what it is: the subject colour for a load and the highlight colour for the one
to notice. Here a low-voltage feeder is fed by a transformer and serves four houses, one with solar panels and one
with a car to charge.

```python
from pweza.diagrams import Tap

pw.network(
    Tap(
        "LV transformer",
        "transformer",
        "Net load and loading",
        "kW, and kVA as a share of the rating",
        lift=0.5,
    ),
    [
        Tap(
            picture="house",
            quantity="Household demand",
            unit="kW",
            icon="house-fill",
        ),
        Tap(
            picture="solar-house",
            quantity="PV generation",
            unit="kW",
            icon="sun-fill",
            tone="highlight",
            lift=0.3,
        ),
        Tap(
            picture="house",
            quantity="EV charging",
            unit="kW",
            icon="lightning-charge-fill",
            companion="car",
        ),
        Tap(
            picture="house",
            quantity="Voltage at the customer",
            unit="pu, between 0.94 and 1.10",
            align="right",
            lift=0.3,
        ),
    ],
    width=7.0,
)
```

```{image} ../_static/guide/diagram-feeder.svg
:alt: A horizontal line fed by a transformer on a pole at the left, with four houses standing on the ground and dotted drops up to dots on the line, the quantities written over them, household demand, PV generation in orange over a house with solar panels, EV charging beside a car, and the voltage at the customer
:class: pw-figure
```

## A retail supply chain

The same function draws a supply chain, and a station with a `picture` (`crates`, `factory`, `warehouse`, `shop`, `house`,
`solar-house`, `transformer`, `people` or `car`) stands on the ground line instead of in a ring. The
forward arrows then run low between the pictograms with a glyph over each, here a truck, and the lead word is written
on the row of names. Orders move back along the line above, and each order is a quantity in its own unit: units of
material at the factory and units of product beyond it. `pw.compose` stacks a second layout under the chain, so that
the horizons of the decisions share the figure.

```python
from pweza.diagrams.chains import chain_layout
from pweza.diagrams.progressions import progression_layout

pw.compose(
    [
        chain_layout(
            [
                Station("Supplier", picture="crates"),
                Station(
                    "Factory",
                    picture="factory",
                    quantity="Orders of the factory",
                    unit="units of material",
                ),
                Station(
                    "Warehouse",
                    picture="warehouse",
                    quantity="Orders of the warehouse",
                    unit="units of product",
                ),
                Station(
                    "Shop",
                    picture="shop",
                    quantity="Orders of the shops",
                    unit="units of product",
                ),
                Station(
                    "Customers",
                    picture="people",
                    quantity="Purchases of customers",
                    unit="units of product",
                ),
            ],
            lead="lead time",
            goods_icon="truck",
            title="A retail supply chain",
            width=7.0,
        ),
        progression_layout(
            [
                Waypoint("Short term", "Weeks: replenishment", "truck"),
                Waypoint(
                    "Medium term",
                    "Months: materials and production",
                    "gear",
                ),
                Waypoint(
                    "Long term",
                    "Years: assortment and capacity",
                    "building",
                ),
            ],
            width=7.0,
            title="Horizon of the forecast",
        ),
    ]
)
```

```{image} ../_static/guide/diagram-supply-chain.svg
:alt: A supplier, a factory, a warehouse, a shop and customers drawn standing on a ground line with a truck over each forward arrow and a lead time between them, order arrows above ending in a dot and a heading for each order, and under them a line of time with a short, a medium and a long term
:class: pw-figure
```

## Waypoints along a line of time

`pw.progression` draws waypoints along a line of time that ends in an arrow, each a ringed icon with its name and a note.
Here they are the horizons of a forecast of the load of a network, each with the decision it serves. The longer the
horizon, the less the forecast can be checked against the outcome before the decision is taken.

```python
from pweza.diagrams import Waypoint

pw.progression(
    [
        Waypoint(
            "Very short term", "Minutes to an hour: operation", "clock"
        ),
        Waypoint(
            "Short term", "An hour to a week: scheduling", "calendar3"
        ),
        Waypoint(
            "Medium term",
            "A week to a year: maintenance",
            "calendar-week",
        ),
        Waypoint("Long term", "Years: planning", "graph-up"),
    ],
    title="Horizon of the forecast",
    width=7.0,
)
```

```{image} ../_static/guide/diagram-progression.svg
:alt: A line of time ending in an arrow with four ringed icons, a clock for the very short term, a calendar for the short term, a weekly calendar for the medium term and a rising line for the long term, each with the decision it serves written under it
:class: pw-figure
```
