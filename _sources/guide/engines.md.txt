# Engines

pweza draws with three libraries and returns each one's own object, never a wrapper, so everything you know
about the library still works on the result.

| Engine | Name | Returns | Notes |
|---|---|---|---|
| lets-plot | `"letsplot"` | a lets-plot plot | the default; interactive in a notebook |
| plotnine | `"plotnine"` | a plotnine `ggplot` | add layers with `+` as usual |
| matplotlib | `"matplotlib"` | a `matplotlib.figure.Figure` | not registered with `pyplot`, so no figures leak |

## One grammar for two engines

lets-plot and plotnine share the names of their layers, scales and themes. A chart is therefore written once
against the shared grammar, and the adapter in `pweza.engines.grammar` absorbs the few differences:

- **Figure size.** lets-plot sizes a figure in pixels at 100 pixels per inch, plotnine in inches. Only matplotlib
  places the axes exactly, so only there is the aspect of the plotting area exact; the grammar engines hold it to
  within about 6 % on lets-plot and 15 % on plotnine, measured from rendered files.
- **Text size.** lets-plot sizes text in pixels, so font sizes are multiplied by 100/72. Text and point layers
  also need a scale factor to look the same on both engines.
- **Bold and alignment.** lets-plot says `face="bold"` and `hjust=0`; plotnine says `weight="bold"` and `ha="left"`.
- **Hidden axis titles.** lets-plot refuses an empty title, so a hidden title is switched off in the theme.

matplotlib is drawn by its own code in each chart, with the same colours and the same layout.

## Choosing an engine

```python
pw.line(frame, "x", "y", backend="plotnine")  # for one call
with pw.using(backend="matplotlib"):  # for a block
    ...
pw.use(backend="plotnine")  # for the session
```

The order of precedence is the argument of the call, then `pw.use`, then the environment variable
`PWEZA_BACKEND`, then lets-plot. An unknown name raises `UnknownChoiceError` listing the valid names.

## Saving

`pw.save(figure, "name.svg")` writes a figure of any engine; the extension picks the format. A lets-plot figure
saved as PNG needs the `export` extra.

```{warning}
`filterwarnings=error` is a good default for tests, but lets-plot 4 emits a `SyntaxWarning` when its own source
is first compiled. Ignore that one message instead of loosening the setting.
```

## Legend keys of a series drawn as markers

A chart with `points=[...]` has lines and markers in one legend. plotnine shows a line alone for a line series and a
hollow marker alone for a marker series, as matplotlib does. lets-plot keeps a blank line type out of its legend, so
there the marker series keeps a short line stub beside its hollow marker; the line series are clean.
