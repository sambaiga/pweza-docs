# Diagrams of forecasting ideas

Some ideas in forecasting are easier to see than to state: that a forecast at every level of a hierarchy should
agree with its parts, that a forecast may use only what is known at the moment it is made, and that a forecast
several steps ahead can be produced in two different ways. Each idea below is one diagram drawn with pweza, in the
same colours by role as the charts. The subject is blue, the known supporting information is light blue and the
quantity that is forecast is orange. Two further diagrams draw the two settings that the forecasts of these pages
come from, a low-voltage feeder and a retail supply chain, as chains of sites with their demands.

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

## What is known at the origin

`pw.information` cuts time at the forecast origin and gives one lane to each kind of input of a model. The history of
the target is seen up to the origin and not after it. A covariate that is observed, such as a temperature, is also
unavailable after the origin. A calendar or a plan is known in advance, so it is available on both sides, and a weather
forecast exists only from the origin, where it is issued. An input that belongs to a dashed panel leaks the future if
a model uses it, so the diagram states which inputs a model may use.

```python
from pweza.diagrams import Input

pw.information(
    [
        Input(
            "$y_{t-W+1:t}$",
            "History: load or sales",
            "graph-up",
            after_note="Unknown at the origin",
        ),
        Input(
            "$u_{t-W+1:t}$",
            "Observed: temperature or price",
            "sliders",
            after_note="Measured after $t$: unavailable",
        ),
        Input(
            "$c_{t-W+1:t+H}$",
            "Known: calendar or plan",
            "calendar3",
            after="seen",
        ),
        Input(
            r"$\hat{w}_{t+1:t+H|t}$",
            "Forecast: weather or price",
            "cloud-sun",
            before="none",
            after="forecast",
            after_note="Issued at $t$",
        ),
    ],
    width=7.0,
)
```

```{image} ../_static/guide/diagram-origin.svg
:alt: Four lanes of inputs on either side of a vertical line at the forecast origin under a look-back window and a horizon, the history and the observed covariate solid before and dashed and pale after, the calendar solid on both sides and the weather forecast dashed after only
:class: pw-figure
```

## Direct and recursive forecasting

`pw.strategy` draws how a forecast several steps ahead is produced. The direct strategy fits one model for each
horizon: every span starts at the forecast origin, so the error of one horizon does not enter another.

```python
pw.strategy("direct", horizons=3, width=5.0)
```

```{image} ../_static/guide/diagram-direct.svg
:alt: A load series observed up to a clock marking the forecast origin, then three forecasts in blue that follow the outcome, with three spans below that each start at the origin and end at a gear
:class: pw-figure
```

The recursive strategy fits one model and uses it repeatedly: each forecast is fed back as an input for the next
step, so an error at the first step is carried into every later one and the forecast drifts from the outcome, as the shaded gap shows.

```python
pw.strategy("recursive", horizons=3, width=5.0)
```

```{image} ../_static/guide/diagram-recursive.svg
:alt: A load series observed up to a clock marking the forecast origin, then three forecasts in blue that drift above the outcome with the gap shaded and labelled error accumulates, and a row of hops below that each start from the previous forecast
:class: pw-figure
```

## A low-voltage feeder

`pw.chain` draws a chain of sites on a ground line. Power moves forward along the chain, and the demand moves back
against it: each dot marks a load that is to be forecast, at the substation, at the feeder and at the houses, and each
is the sum of the load downstream of it. The unit of each load is written under its name.

```python
from pweza.diagrams import Site

pw.chain(
    [
        Site(
            "Substation",
            "lightning-charge",
            "Load of the substation",
            "kW",
        ),
        Site("Feeder", "plug", "Load of the feeder", "kW"),
        Site("Houses", "house", "Load of the houses", "kW"),
    ],
    goods="power",
    orders="demand",
    title="A low-voltage feeder",
    width=5.5,
)
```

```{image} ../_static/guide/diagram-feeder.svg
:alt: Three icons on a ground line, a substation, a feeder and houses, with a forward arrow labelled power below and a backward arrow labelled demand above, joining a dot and a heading for the load at each
:class: pw-figure
```

## A retail supply chain

The same function draws a supply chain. Goods move from the supplier to the shoppers with a lead time between the
sites, and orders move back. Each order is a demand that a forecast has to anticipate, in its own unit: units of
material at the factory and units of product beyond it. The demand at each site is what the site upstream of it has
to plan for.

```python
pw.chain(
    [
        Site("Supplier", "box-seam"),
        Site(
            "Factory",
            "building-gear",
            "Orders of the factory",
            "units of material",
        ),
        Site(
            "Depot", "boxes", "Orders of the depot", "units of product"
        ),
        Site("Shop", "shop", "Orders of the shops", "units of product"),
        Site(
            "Shoppers",
            "people",
            "Purchases of shoppers",
            "units of product",
        ),
    ],
    lead="lead time",
    title="A retail supply chain",
    width=6.8,
)
```

```{image} ../_static/guide/diagram-supply-chain.svg
:alt: Five icons on a ground line from a supplier to shoppers with goods arrows labelled lead time below and order arrows above, each order with a dot, a heading and a unit
:class: pw-figure
```

## The horizon of a forecast

The horizon sets the decision a forecast serves. `pw.horizons` draws the horizons along a line of time that ends in an
arrow, each a ringed icon with its name and its use: replenishment over weeks, materials and production over months,
and the assortment and the capacity over years. The longer the horizon, the less the forecast can be checked against
the outcome before the decision is taken.

```python
from pweza.diagrams import Term

pw.horizons(
    [
        Term("Short term", "Weeks: replenishment", "truck"),
        Term("Medium term", "Months: materials and production", "gear"),
        Term("Long term", "Years: assortment and capacity", "building"),
    ],
    title="Horizon of the forecast",
    width=6.5,
)
```

```{image} ../_static/guide/diagram-horizons.svg
:alt: A line of time ending in an arrow with three ringed icons, a truck for the short term in weeks, a gear for the medium term in months and a building for the long term in years, each with its use written under it
:class: pw-figure
```
