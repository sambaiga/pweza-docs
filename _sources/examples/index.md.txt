# Examples

The examples reproduce the figures of real forecasting work with pweza: the figures of a study of probabilistic
forecasts, the diagnostics of its backtest, the block diagrams that explain its procedure, three case studies and the slides that present it. Each page states the question a figure
answers, gives the call that draws it and says how to read it. The data are synthetic and have the shape of the real
case, so every example runs as written.

| Example | You will draw |
|---|---|
| [A forecast study in figures](forecast-figures.md) | a fan of one day, its spread, a distribution on two kinds of day, methods against a reference, learned quantile levels |
| [Backtest diagnostics](backtest-diagnostics.md) | the folds, a matrix of scores, best and worst days, scores rescaled across datasets, effects with intervals, reliability, coverage against width |
| [Diagrams](diagrams.md) | a workflow, a split of time series data, a gate with a way back, a contract, the records of a review, a funnel of checks, a recommendation from past cases |
| [Diagrams of forecasting ideas](forecast-concepts.md) | a hierarchy that adds up, what is known at the forecast origin, direct and recursive forecasting, a low-voltage feeder, a retail supply chain |
| [Groups and anomalies](groups-and-anomalies.md) | how many groups, the p-values of a test for anomalies against their expected level, flags with and without correction, detection by anomaly size |
| [Battery end of life](battery-end-of-life.md) | a survival curve with a band, the value of a forecast against the cost-loss ratio, a quoted life under three priors |
| [Planting date from the rains](planting-date.md) | onsets by zone, an expected loss with its best day, skill by days ahead, a seasonal signal |
| [Calibration of a forecast](calibration-of-a-forecast.md) | the PIT values of three forecasts against the uniform distribution, coverage by days ahead, the reliability of a probability |
| [Defence slides](defence-slides.md) | the same charts at the size of a slide, on the light and the dark preset |

```{toctree}
:maxdepth: 1
:hidden:

forecast-figures
backtest-diagnostics
diagrams
forecast-concepts
groups-and-anomalies
battery-end-of-life
planting-date
calibration-of-a-forecast
defence-slides
```
