# Examples

The examples are organised by the kind of chart and by the function that draws it. Each page states the question a
figure answers, gives the call that draws it and says how to read it. The data are simulated for the documentation and
have the shape of real forecasting cases, so every example runs as written.

| Example | Functions | You will draw |
|---|---|---|
| [Lines, bands and fans](lines.md) | `pw.line`, `pw.fan`, `pw.value_curves`, `pw.coverage` | the forecast of a day and its spread, many quantile levels on one axis, survival, value against a cost ratio, expected loss, skill by days ahead, coverage by days ahead |
| [Bars, dumbbells and effects](bars.md) | `pw.bar`, `pw.change_bars`, `pw.dumbbell`, `pw.forest`, `pw.significance` | methods against a reference, pairs of methods that differ, best and worst days, scores rescaled across datasets, effects with intervals |
| [Densities, ridgelines and histograms](distributions.md) | `pw.density`, `pw.ridgeline`, `pw.histogram`, `pw.strip`, `pw.pit_ecdf` | a distribution on two kinds of day, the error across levels, p-values against their expected level, onsets by zone, PIT values |
| [Matrices, scatters and folds](matrices-and-scatters.md) | `pw.heatmap`, `pw.scatter`, `pw.folds` | the folds of a backtest, coverage on every fold, a signal against an index |
| [Reliability and width](reliability.md) | `pw.reliability`, `pw.coverage_width` | observed frequency against the stated probability, coverage against the width of an interval |
| [Block diagrams](diagrams.md) | `pw.flow`, `pw.flowchart`, `pw.contrast`, `pw.stack`, `pw.procedure` | a workflow, a split of time series data, a gate with a way back, a contract, the records kept at each stage, a funnel of checks |
| [Diagrams of forecasting ideas](forecast-concepts.md) | `pw.tree`, `pw.information`, `pw.strategy`, `pw.chain`, `pw.horizons` | a hierarchy that adds up, what is known at the forecast origin, direct and recursive forecasting, a low-voltage feeder, a retail supply chain, the horizons of a forecast |
| [Sizes and presets](sizes-and-presets.md) | `pw.save`, `size=`, `style=` | the same charts at the size of a slide, on the light and the dark preset |

```{toctree}
:maxdepth: 1
:hidden:

lines
bars
distributions
matrices-and-scatters
reliability
diagrams
forecast-concepts
sizes-and-presets
```
