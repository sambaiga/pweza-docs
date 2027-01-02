# Quickstart

A chart takes a pandas frame and the names of its columns, and returns the engine's own figure.

```python
import numpy as np
import pandas as pd
import pweza as pw

hours = np.arange(24)
load = 52 + 18 * np.sin((hours - 6) / 24 * 2 * np.pi)
frame = pd.DataFrame(
    {
        "hour": hours,
        "load": load,
        "lower": load - 7,
        "upper": load + 7,
    }
)

figure = pw.line(
    frame,
    "hour",
    "load",
    lower="lower",
    upper="upper",
    title="Forecast and 90 % interval",
)
pw.save(figure, "forecast.svg")
```

```{image} ../_static/guide/quickstart-forecast.svg
:alt: A smooth curve of net load over 24 hours in blue with a pale band around it marking the 90 % interval
:class: pw-figure
```

## Choose the engine

The default engine is lets-plot. Choose another for one chart, for a block, or for the whole session.

```python
pw.line(frame, "hour", "load", backend="matplotlib")  # one chart

with pw.using(backend="plotnine"):  # a block
    pw.line(frame, "hour", "load")

pw.use(backend="plotnine")  # the session
```

The environment variable `PWEZA_BACKEND` sets the engine before any code runs, which suits a notebook or a
build script. A call to `pw.use` overrides it.

## Choose the style

```python
pw.use("pweza")  # a preset, by name
pw.use(
    pw.preset("ocean").modified(label_size=9)
)  # a preset with one change
```

## Name the size, not the pixels

`size` is one of `"column"` (a text column), `"two_thirds"`, `"half"` (two panels side by side), `"third"`,
`"slide"` or `"phone"` (readable at 390 pixels), or a fraction of the text width such as `0.4`. The plotting area keeps
its shape at every size and the type is set at the printed size, so the same chart fits every page it is used on.
Pass `aspect=` to change the shape of one chart.

## Next

- [Engines](../guide/engines.md) explains what is shared and what differs.
- [Style and palette](../guide/style.md) explains the colour roles.
- The [gallery](../gallery.rst) shows every chart on every engine.
