# Diagrams

A diagram explains what a chart cannot show: the order of the steps of a project, what is known at the forecast origin,
how a hierarchy adds up. Every diagram draws with matplotlib whichever engine the charts use, in the same colours by
role and the same type as the charts, so a diagram and a chart on one page look like one document. The
[diagram guide](../guide/diagrams.md) explains the layout and drawing layers.

| Page | Functions | You will draw |
|---|---|---|
| [Block diagrams](block-diagrams.md) | `pw.flow`, `pw.flowchart`, `pw.contrast`, `pw.stack`, `pw.procedure` | a workflow, a split of time series data, a gate with a way back, a contract, the records kept at each stage, a funnel of checks |
| [Structure and process diagrams](structure-diagrams.md) | `pw.tree`, `pw.cutoff`, `pw.rollout`, `pw.chain`, `pw.progression` | a hierarchy that adds up, what is known at the forecast origin, direct and recursive forecasting, a low-voltage feeder, a retail supply chain, the horizons of a forecast |
| [Plans, schedules and measures](plans-and-measures.md) | `pw.lanes`, `pw.timeline`, `pw.nested`, `pw.gauge`, `pw.chain` | a route from a practice to a change, work and its evidence over time, sets inside one another, a value against its limit, a flow through stations |

```{toctree}
:maxdepth: 1
:hidden:

block-diagrams
structure-diagrams
plans-and-measures
```
