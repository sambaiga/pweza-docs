# Changelog

All notable changes. The format follows [Keep a Changelog](https://keepachangelog.com), and releases follow
[semantic versioning](https://semver.org).

## Unreleased

### Added

- Colour maths in pure numpy: OKLab conversion, WCAG contrast, colour-vision simulation, tints, blends and ramps.
- The role palette with the `book` and `pweza` presets, `Style`, and `use`, `using` and `reset`.
- The grammar engine (lets-plot and plotnine) and the matplotlib engine.
- The `line`, `bar`, `heatmap`, `dumbbell` and `strip` charts, and `pw.save`.
- `pw.table` and `pw.metrics`, the Great Tables theme in palette roles, with the best value of each metric marked.
- `pw.flow`, `pw.stack` and `pw.canvas`, block diagrams drawn at their final size from palette roles, with Bootstrap icons. A diagram is a pure `Layout` that can be drawn on any axes, so other libraries can reuse it.
- `pw.procedure`, `pw.flowchart` and `pw.contrast`, with sketch regions that the caller draws into, and a `gap` option for `pw.flow`.
- `pw.lanes`, `pw.timeline`, `pw.nested` and `pw.gauge`, and the `Shape` component (ellipse, bar, wedge) that draws them.
- Diagram primitives: curved arrows, dimension brackets, leader lines, dashed lines, icon badges, cards, pills, a plot area with data coordinates, vector gradients, `fit_size`, panel `crop`, and a millimetre canvas (`unit="mm"`).
- The logo generator, the stylesheet tokens and these documentation pages.

### Changed

- `Backend`, `SizeName` and `Deficiency` are PEP 695 `type` aliases, frozen dataclasses use `slots=True`, and CI tests Python 3.14.
- Chart arguments are named `horizontal`, `vertical`, `category`, `value` and `group` instead of single letters, and `Titles` holds `horizontal` and `vertical`.
