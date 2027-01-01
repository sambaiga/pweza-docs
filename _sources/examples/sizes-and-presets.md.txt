# Sizes and presets

A slide is read from a distance, so a figure for a slide is the same chart at a larger size with larger type, and often
on a dark background. The chart does not change: `size="slide"` sets a width of 10 inches and scales the type to match,
and `style="night"` draws on the dark preset. The plotting area keeps its shape, so a figure moves between a page and a
slide without a redesign.

## The forecast of a day

The fan of one day at slide size, on the light preset.

```python
pw.fan(
    day,
    "hour",
    "median",
    bands=bands,
    ticks="hours",
    xlabel="Hour of the day",
    ylabel="Net load, kW",
    size="slide",
)
```

```{image} ../_static/guide/slide-forecast.svg
:alt: A forecast fan of one day on a slide-sized figure with three nested blue bands
:class: pw-figure
```

## The error at each level of the grid

The ridgeline of the forecast error at four levels of the low-voltage grid, on the dark preset. The shaded band is the
error a control decision can tolerate, and the column at the right is the share of each level inside it: the forecast can
be acted on at the substation and not at the household.

```python
pw.ridgeline(
    errors,
    "error",
    "level",
    band=(-0.5, 0.5),
    xlabel="Forecast error, kW",
    size="slide",
    style="night",
)
```

```{image} ../_static/guide/slide-ridgeline.svg
:alt: Four stacked density ridges of forecast error on a dark background with the tolerable band shaded and the share inside it printed
:class: pw-figure
```

## Methods against a reference

The change in a score against the reference, best first, with the subject in blue. The honest finding, a method that is
worse than the reference, is orange.

```python
pw.change_bars(
    heads,
    "model",
    "change",
    subject="FPQR (98%)",
    reference="quantile regression",
    size="slide",
    style="night",
)
```

```{image} ../_static/guide/slide-change.svg
:alt: Horizontal bars of the change in score against a reference for four methods on a dark background, the subject in blue
:class: pw-figure
```

## Checking a figure for a slide

- Choose the size and the preset, not pixel values: `size="slide"` and `style="night"`.
- Save with `pw.save(figure, "slide.png")` for a raster slide or `.svg` for a vector one. `save` takes `dpi=`.
- For a version that must also work on a phone screen use `size="phone"`, which sets a width of 3.9 inches with type
  scaled up by 15 %.
- The night palette is validated for colour-vision deficiency on its own background; see
  [Colour and accessibility](../guide/colour.md#the-night-palette).
