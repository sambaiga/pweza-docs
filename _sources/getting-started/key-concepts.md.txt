# Key concepts

Six ideas explain how pweza is used. Read them once and every chart works the same way.

## A chart is a function of a frame and column names

```python
figure = pw.line(frame, "hour", "load", by="series")
```

```{image} ../_static/guide/concept-contract.svg
:alt: Three lines of net load over a day, one for each series, drawn in the palette's colours with a legend below the axis
:class: pw-figure
```

A chart takes a pandas frame and the names of its columns, never arrays or domain objects, and returns the engine's own
figure. Every chart accepts `title`, `xlabel`, `ylabel`, `size`, `aspect`, `backend` and `style`. A name that is not a
column raises `MissingColumnError`, which lists the columns the frame has.

## An engine draws it

Three engines draw the same chart: lets-plot (the default), plotnine and matplotlib. Choose one for a chart with
`backend=`, for a block with `pw.using`, or for the session with `pw.use` or the variable `PWEZA_BACKEND`. The result is
that engine's own figure, so you can add to it with that engine's own calls. See [Engines](../guide/engines.md).

## A style names colours by role

A style holds a palette whose colours are named by what they mean: the **subject** (the thing the figure is about, blue),
the **highlight** (the one thing to notice, orange), the **support** and the greys for context. Charts ask for a role,
never for a hue, so changing the style changes every figure at once. The presets are `ocean` (the default), `night` (a
dark background), `pweza` and `journal`. See [Style and palette](../guide/style.md).

## A size names the page

`size` is a name (`"column"`, `"half"`, `"slide"`, `"phone"`) or a fraction of the text width. The plotting area keeps its
shape and the type is set for the printed size, so one call serves a page, a slide and a phone. See
[The chart contract](../guide/charts.md#sizes-aspect-and-type).

## One figure has one panel

A result with several measures is several figures, laid out side by side by the document, so that each can be cited,
reordered and reused. There is no facet or grid option.

## The data work is separate from the drawing

Reductions of a table of results (the best and worst day, a score rescaled within each dataset, a matrix with a Mean
column) are pure functions in `pweza.summaries`, so they can be tested without drawing. See
[Backtests](../charts/backtests.md).

## Next

- [Charts](../charts/index.md) lists every chart by the question it answers.
- [Examples](../examples/index.md) lists every function by the kind of chart it draws.
