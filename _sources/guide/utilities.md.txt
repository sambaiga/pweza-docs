# Utilities

The charts are built from small functions that work on their own: a density estimate, round ticks, colour arithmetic, named sizes, alt text for a file, and the settings in force. Use them to build a chart that pweza does not draw, in the same look as the ones it does. Every value quoted below is asserted by a test.

## Density estimates

`pweza.densities` is the estimator behind `pw.density`, `pw.ridgeline` and the clouds of `pw.strip`. `silverman_bandwidth` is the rule-of-thumb width of the Gaussian kernel, `density_grid` a grid that covers the sample and a few bandwidths beyond it, and `gaussian_density` the estimate on that grid. The estimate integrates to one.

```python
import numpy as np
from pweza import densities

peaks = np.array([4.8, 5.1, 5.3, 5.9, 6.2, 6.4, 7.0, 7.4, 8.1])
width = densities.silverman_bandwidth(peaks)  # 0.64 kW
grid = densities.density_grid(peaks)
curve = densities.gaussian_density(peaks, grid)
np.trapezoid(curve, grid)  # 1.00
```

## Ticks and limits

`pweza.axes` chooses the ticks that every chart uses. `round_step` returns the smallest round step (1, 2, 2.5, 5 or 10 times a power of ten) that gives at most a number of intervals, `integer_ticks` whole numbers for counts and years, `horizontal_ticks` the ticks of a numeric axis, `log_limits` whole powers of ten round the data, `resolve_ticks` the ticks a chart was asked for (`"hours"` gives 0, 6, 12, 18 and 24) and `tick_text` their text without a thousands separator, so that a year reads 2024.

```python
from pweza import axes

axes.round_step(37.0)  # 10.0
axes.integer_ticks(0, 10, 5)  # (0.0, 2.0, 4.0, 6.0, 8.0, 10.0)
axes.log_limits([0.02, 3.0])  # 0.01 to 10, ticks at each power
axes.resolve_ticks("hours")  # (0.0, 6.0, 12.0, 18.0, 24.0)
axes.tick_text([2024, 2025])  # ["2024", "2025"]
```

## Colour arithmetic

`pweza.palette` holds the conversions that the palette checks use. `check_hex` validates and upper-cases a colour, `hex_to_rgb` and `rgb_to_hex` convert between `#RRGGBB` and channels in 0 to 1, and `lighten_to_contrast` lightens a colour, keeping its hue, until it reaches a contrast ratio on a dark background, which is how a colour is made readable on a dark surface.

```python
from pweza import palette

palette.check_hex("#0369a1")  # "#0369A1"
palette.rgb_to_hex(palette.hex_to_rgb("#0369A1"))  # "#0369A1"
palette.lighten_to_contrast("#0369A1", "#0F172A", 4.5)  # "#3186C0"
```

## Sizes

`pweza.sizes.figure_size` returns the width and height in inches of a named size, and `type_scale` the factor by which that size enlarges the type, so that a slide reads at a distance.

```python
from pweza import sizes

sizes.figure_size("column")  # (6.3, 3.89)
sizes.figure_size("slide")  # (10.0, 5.0)
sizes.type_scale("slide")  # 1.59
```

## The settings in force

`pw.current_style()` returns the `Style` in force, a `Palette` of the colours named by role and the type, and `pw.current_backend()` the engine. `pweza.settings.current_halo()` says how lets-plot keeps direct labels legible over lines, `"box"` by default. `pw.use(...)` changes them for a session, and `pw.figure_size` is the size function re-exported at the top level.

```python
import pweza as pw

style = pw.current_style()
style.palette.subject  # the colour of the subject
pw.current_backend()  # "letsplot" unless changed
```

## Alt text

`pweza.export.add_alt_text(path, alt)` writes an alt text into an SVG file as its title and description, which screen readers announce. `pw.save(figure, path, alt=...)` calls it, so use it directly only on a file that another tool wrote.
