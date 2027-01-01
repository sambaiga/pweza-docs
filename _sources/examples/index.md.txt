# Examples

The examples reproduce the figures of real forecasting work with pweza: the figures of a study of probabilistic
forecasts, the diagnostics of its backtest, the block diagrams that explain its procedure and the slides that present it. Each page states the question a figure
answers, gives the call that draws it and says how to read it. The data are synthetic and have the shape of the real
case, so every example runs as written.

| Example | You will draw |
|---|---|
| [A forecast study in figures](forecast-figures.md) | a fan of one day, its spread, a distribution on two kinds of day, methods against a reference, learned quantile levels |
| [Backtest diagnostics](backtest-diagnostics.md) | the folds, a matrix of scores, best and worst days, scores rescaled across datasets, effects with intervals, reliability, coverage against width |
| [Diagrams](diagrams.md) | a workflow, a split of time series data, a gate with a way back, a contract, the records of a review, a funnel of checks, a recommendation from past cases |
| [Defence slides](defence-slides.md) | the same charts at the size of a slide, on the light and the dark preset |

```{toctree}
:maxdepth: 1
:hidden:

forecast-figures
backtest-diagnostics
diagrams
defence-slides
```
