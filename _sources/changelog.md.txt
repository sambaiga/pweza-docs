# Changelog

All notable changes. The format follows [Keep a Changelog](https://keepachangelog.com), and releases follow
[semantic versioning](https://semver.org).

## Unreleased

### Changed

- `pw.line(label_ends=True)` on a text horizontal axis raises `UnsupportedFeatureError` with a way out (`legend=True`), where it had failed with a `TypeError`.
- `pw.chain` with ring stations, a lead word and a glyph: the word no longer sits over the glyph on the arrow. `Canvas.gradient` takes `zorder`, so a gradient can be drawn on a card.
- The diagrams section has a page for plans, schedules and measures (`pw.lanes`, `pw.timeline`, `pw.nested`, `pw.gauge`, `pw.chain`), and the diagram guide a card built from the canvas helpers.
- The gallery page is generated from the charts that are drawn, so it lists every chart on every engine; it had listed 81 of 99 figures and missed the correlation pair, the ellipse scatter, the intervals, the ranking and the waterfall.
- The diverging scale of a heatmap has a deeper shade of the subject at its low end and the coverage scale a lighter wash at its high end on a light background, so the sign of a tile survives a greyscale print; a number on a tile of middle lightness is drawn in black or white when neither brand colour reaches a contrast of 4.5.
- The five concept diagrams have general names: `pw.horizons` is `pw.progression` (waypoints along a line, `Waypoint`), `pw.information` is `pw.cutoff` (tracks known before and after a cut, `Track`), `pw.strategy` is `pw.rollout` (`steps=`), and the stations of `pw.chain` are `Station` with a `quantity`. The states of a track are `known`, `predicted`, `unknown` and `none`. The modules are `progressions`, `cutoffs`, `tracks`, `rollouts` and `illustrations`.
- The figures and helper modules of the documentation examples have neutral names (`bar-rescaled`, `survival-curve`, `onset-strip` instead of `study-*` and `case-*`).
- The examples are organised by the kind of chart and the function that draws it: lines, bars, densities, matrices and scatters, reliability, block diagrams, diagrams of forecasting ideas, and sizes and presets. The pages named after a study, a case or a defence are merged into them, with every figure kept.

### Fixed

- The legend of a lets-plot figure in the `night` style had a white background that hid its text; it now takes the background of the style (all engines).
- The documentation pages no longer carry the logo: the navigation bar shows the name as text and the landing page opens on its tagline. The favicon and the README keep the mark.
- The legend of `pw.line` wraps to a second row when the series names are too long for one row at the figure width, so a long name is no longer clipped at half width (`legend_rows` in `pweza.charts.preparation`; all three engines).

### Removed

- The `print` extra (scienceplots) is removed because no code used it; the `journal` preset is the print style.

### Added

- `swarm=True` on `pw.strip`: dots placed beside one another so that none overlaps another, deterministic, with `by`, `boxes` and `clouds` (`pweza.charts.swarm.swarm_offsets`).
- A pointplot example on the Categorical data page: `pw.line` with `by`, `lower` and `upper` over ordered categories draws means joined across them with a band, so no new function is needed.
- `by=` on `pw.strip`: a second category dodged side by side within each category, in its own colour with a legend, with dots, means or boxes, on all three engines. Not with `clouds`.
- A Utilities guide page (densities, ticks, colour arithmetic, sizes, settings, alt text), a section on the layout functions and the drawing functions in the diagram guide, and a test that every public name of `pweza` and `pweza.diagrams` appears in the documentation.
- `summaries.mean_interval`: the mean of each group with a bootstrap interval, ready for `pw.bar` or `pw.intervals`; and a Categorical data page that answers the questions of a categorical variable with `pw.strip`, `pw.bar` and `pw.intervals`.
- `rules=[(x, label)]` on `pw.line` and `pw.fan`: a dotted vertical line with its label centred at the top of the plot, for a chosen value or the date of a change. The number-of-groups example uses it.
- `pw.overlap` draws two or three sets as overlapping circles with the count of every region written in it, and `Shape` has an `opacity` so that shapes that overlap show one another.
- `fill_by=` and `colours=` on `pw.heatmap` fill each tile by a named category with a legend and print the value on it, for a grid of tests that shows the winner of each (a winner grid).
- Two presets: `lagoon` (`pw.LAGOON`, `LAGOON_STYLE`), a deep teal with a deepened orange and a light cyan in serif type at body size and a 1.4:1 line plot, for print; and `web` (`WEB_STYLE`), the ocean colours in Inter with 9 pt labels and golden-ratio panels, for a page or a post. Both pass the contrast, colour-vision, greyscale and heatmap checks of the family.
- `pw.ranking` (a ranking as thin bars on a pale track, with the values in a column and one category highlighted) and `pw.waterfall` (the steps between two levels as floating bars, one row for each step). A slope chart needs no new function: the examples draw it with `pw.line`.
- `pw.intervals`: an estimate and its interval for each category, with the groups of a category side by side, a hollow marker for chosen groups and an optional dotted reference; the colour names the group, unlike `pw.forest`, where it names the side of a reference.
- `step="post"` or `"pre"` on `pw.line` draws the points as a staircase (a distribution or quantile function), and a band between two columns follows the steps; `log=True` draws the vertical axis on a logarithmic scale with a tick at every power of ten. `pw.summaries.cumulative` gives the empirical distribution or survival function of a column for each sample, and `pweza.axes.log_limits` the limits of a logarithmic axis. Examples: the tail of an error and quantile functions as staircases with their gap.
- Two examples of `pw.fan` on one shared scale, a calm day that stays inside the outer band and a disturbed day on which a passing cloud takes the load out of it, with `spans` and `notes` marking the cloud.
- `pw.network` (`Tap`, `network_layout`) draws a trunk line fed by a source on a pole, with pictograms tapped off it by dotted drops and a quantity, an icon and a unit over each; it replaces the chain version of the low-voltage feeder example.
- Pictograms (`crates`, `factory`, `warehouse`, `shop`, `house`, `solar-house`, `transformer`, `people`, `car`) drawn flat on a ground line: `Station(picture=...)` in `pw.chain` stands on the ground with low arrows, a glyph (`goods_icon="truck"`) over each and the lead word on the row of names, as in the original supply-chain figure.
- `pw.compose` and `stack_layouts` stack layouts into one figure, the title of each later part becoming its heading; the supply-chain example shares its figure with the horizon strip.
- `ellipse=` on `pw.scatter` draws the covariance ellipse of each group that holds the chosen share (`pweza.charts.ellipses.covariance_ellipse`), widening the axes to hold it.
- `pweza.summaries.correlations` reduces a table of errors to the correlation of every pair of columns for `pw.heatmap` with a diverging scale.
- Snapshot tests of the specification of four charts and the layout of the tree, chain, lanes of inputs, strategies and horizons diagrams, updated with `PWEZA_UPDATE_SNAPSHOTS=1`.
- `pweza.repel.repel` moves the text labels of a matplotlib figure apart with adjustText, behind the `labels` extra.
- The `pweza` command: `presets`, `gallery` (one specimen chart for each preset) and `check` (the figure lint for a folder).
- `pw.horizons` draws forecast horizons along a line of time, each with an icon, a name and the decision it serves.
- A size gate, `scripts/check_size.py`: no module over 1000 lines and no function over 150, run by `make check`, the pre-push hook and CI; `make check` now also runs the docstring gate.
- `pw.information` now draws one lane for each kind of input, with the look-back window, the horizon and the origin; an input is seen, forecast, unseen or absent on each side of the origin.
- `pw.tree` draws nodes with an `icon` as discs and names the levels with `levels=`; `pw.strategy` draws a series with its forecasts, the spans of the direct strategy and the hops and accumulating error of the recursive one.
- `pw.chain` draws a chain of sites with goods moving forward and orders, each a demand to forecast, moving back; the feeder and supply chain examples use it instead of `pw.flow`.
- `pw.tree`, `pw.information` and `pw.strategy` draw a hierarchy, the information known at a forecast origin and the direct and recursive strategies; a docs page of forecasting ideas adds a low-voltage feeder and a retail supply chain drawn with `pw.flow`.
- `pw.contour` draws a score over a complete grid of two settings as bands of one hue with the best point ringed; plotnine draws the bands as tiles because it has no contour layer.
- `limit=` on `pw.scatter` draws a dashed limit circle about the origin, highlights the points beyond it and writes their share on the limit, for a joint limit such as the apparent power of a transformer.
- `pw.rank_lines` draws the rank of each item in each condition as a line, the subject heavy and the others grey, with the items named at the right; `pweza.summaries.rank_by_condition` computes the ranks from scores.
- `pw.acf` draws the autocorrelation of a series as stems with a band of no correlation, a shaded window and filled markers on the retained lags, and `pweza.summaries.autocorrelation` computes it; both are in the gallery and on the time-series page.
- `pw.use(halo="native")` and `pw.using(halo="native")` draw the direct labels of lets-plot figures with a native outline round the letters, for SVG files and notebooks; the default stays the label box that exports everywhere, and saving a native halo as PNG raises an `UnsupportedFeatureError` that names the fix.
- `pw.shared_limits` and `limits=` on `pw.line` and `pw.fan`, so that figures read side by side share one vertical scale; `texture=True` on `pw.bar` gives each group its own hatch as well as its colour (matplotlib engine).
- `pweza.preview.preview` writes a figure as it looks in greyscale and with protanopia, deuteranopia or tritanopia (`simulate_image` in `pweza.colour`), and `pw.save(..., provenance=...)` writes the pweza version, the engine and the author's entries into a PNG or SVG file (`pweza.provenance.read` gives them back).
- `subtitle=` and `source=` on every chart: a grey line under the title and a left-aligned Source line under the plot, each with its own room so the plotting area keeps its aspect, on the three engines.
- Every documentation figure is written with its text alternative, taken from the page that shows it, and the docs workflow runs `python -m pweza.lint` over the built figures so that a figure without one fails the build.
- `change=False` on `pw.forest` for quantities that are not changes (a quoted life, a rate): one colour, no side names, unsigned estimates, and a reference that is a plain dotted level or `None`. `reference=None` with changes or a noise bar raises a `ValueError`.

- Figure lint (`pweza.lint`): `pw.save` warns when a figure breaks a rule of the standard (text under 7 pt, text contrast under 4.5:1, mark contrast under 3:1), with `lint=False` to skip it; `check_style`, `check_figure` and `check_svg` return the findings, and `python -m pweza.lint folder` checks that every SVG file has a title and a description. The check found the palette figures of the guide drawn at 5.95 pt, now 7 pt.
- Examples page "Calibration of a forecast": the ECDF of PIT values minus the uniform one for three forecasts, the same values as a histogram, coverage by days ahead and the reliability of a probability, on simulated forecasts of the onset of the rains.
- Three case pages in the examples: groups and anomalies, battery end of life and a planting date from the rains. They use `pw.histogram`, `pw.scatter`, `pw.value_curves`, `pw.line` with a band, `pw.bar` with intervals and `pw.strip`, on simulated data that each page says so.

- Three charts: `pw.histogram` (counts in equal bins with a dashed expected level, such as the uniform level for a p-value or a probability integral transform), `pw.scatter` (hollow markers by group, a highlighted subset and a diagonal of agreement) and `pw.value_curves` (relative value against the cost-loss ratio, with the best ratio of each curve marked). All draw on the three engines and are in the gallery.

- Examples page "Diagrams from courses, reviews and studies": seven block diagrams (a project workflow, a time split, a gate with a way back, a data contract, the records of a review, a funnel of checks and a recommendation from past cases) rebuilt with `pw.flow`, `pw.contrast`, `pw.flowchart`, `pw.stack` and `pw.procedure`.

- The shared diagnostics of the experiment repositories as general charts: `pw.forest` (estimates with intervals, a printed column, the two sides of the reference and an optional noise bar), `pw.reliability`, `pw.folds` (the windows of every fold on a time axis) and `pw.coverage_width`. Their data work is in `pweza.summaries`: `extremes`, `rescale` and `with_mean`, each tested against the loops they replace.
- The documentation follows the order of the twiga documentation: Get started (with Key concepts), Guide, Charts (by the question a chart answers), Examples (a forecast study, backtest diagnostics and defence slides) and Reference. The gallery shows the fan, ridgeline, forest, reliability and folds on every engine.
- `pw.ridgeline`: one density ridge for each group, ordered by median with a dashed median line, an optional `band=` for the region that matters and a column printing the share of each group inside it.
- `spans=` and `notes=` on `pw.line` and `pw.fan` shade a window of the horizontal axis in a pale wash of the highlight colour and write halo text at data positions; `reference=` draws dotted levels and is also on `pw.bar` and `pw.strip`. `ticks="hours"` gives the ticks of one day.
- A validated dark palette and the `night` preset (`pw.NIGHT`, `pw.preset("night")`): subject and highlight re-stepped into the dark lightness band, a danger colour apart from every category, pale ink, and washes for bands and fills. `Palette.wash` mixes towards the background, `Palette.dark` says whether it is dark, `Palette.readable` lightens text on a dark surface, and `colour.lighten_to_contrast` is the counterpart of `darken_to_contrast`.
- `pw.significance`: a matrix of pairwise tests where a tile is blue when the row method is significantly better, orange when significantly worse and light grey when the pair cannot be told apart, with the adjusted p-value printed on it; the diagonal is empty.
- `lower=` and `upper=` on `pw.bar` for error bars, drawn in ink on every bar of a group.
- `pw.fan`: a forecast as a heavy median inside nested bands that deepen towards the median, with observed values as hollow markers and rulers that write the width of the spread at chosen positions.
- `pw.density`: a filled density curve for each group with a dashed median line and the group named on its curve, and the numpy kernel density in `pweza.densities`.
- `uniform=` and `markers=` on `pw.line`, for many lines that carry one meaning and for lines of a few points; `Grammar.end_label` takes `align` (left, centre or right).
- A guide page of forecast figures (`docs/guide/forecast-figures.md`): the fan, the spread width, a density on two kinds of day, methods against a reference, learned quantile levels and a value for each slot.
- `ticks=` on `pw.line` for the horizontal axis (`range(0, 25, 6)` for the hours of a day), and whole-number ticks by default for whole-number data. `integer_ticks` and `horizontal_ticks` in `pweza.axes`.
- `pw.change_bars` leaves the axis out by default and names the reference above the zero line (`axis=True` draws the axis), keeps room only on the side that has a bar, and prints whole percent from 1% up.
- Presets are named `ocean` (default), `pweza` and `journal`; the constants are `OCEAN`, `OCEAN_STYLE` and `JOURNAL_STYLE`.
- `pw.change_bars`: one horizontal bar for each model from zero (the reference) for its change, best first, the subject in the subject colour, a worse-than-reference bar in the highlight colour, and the value printed at the bar end with a true minus sign.
- `pw.coverage` (observed coverage against a binomial band computed from each point's count) and `pw.pit_ecdf` (the ECDF of PIT values minus the uniform one, inside a simultaneous band), with their computation in `pweza.calibration`. In the matplotlib line chart a series without a band no longer draws an empty band.
- `label_ends=True` on `pw.line`: direct labels at the ends of the lines in readable ink with a halo, moved apart so none overlap, with room on the right; `legend=False` drops the legend row. On lets-plot the halo is a borderless background box, because lets-plot 4.11 fails to export its own halo option to PNG.
- Colour scales of the palette (`palette.scale`: `sequential`, `diverging`, `worst_best`, `coverage`), `palette.significance` for a significance matrix, `colour.sample`, and `scale=` and `centre=` on `pw.heatmap`. A scale with a centre is symmetric about it.
- Import layers enforced by import-linter (`make layers`, CI and the pre-push hook), and a contributing guide that states the layers, where new code goes and how tests mirror the package.
- Colour maths in pure numpy: OKLab conversion, WCAG contrast, colour-vision simulation, tints, blends and ramps.
- The role palette with the `standard` and `pweza` presets, `Style`, and `use`, `using` and `reset`.
- The grammar engine (lets-plot and plotnine) and the matplotlib engine.
- The `line`, `bar`, `heatmap`, `dumbbell` and `strip` charts, and `pw.save`.
- `pw.table` and `pw.metrics`, the Great Tables theme in palette roles, with the best value of each metric marked.
- `pw.flow`, `pw.stack` and `pw.canvas`, block diagrams drawn at their final size from palette roles, with Bootstrap icons. A diagram is a pure `Layout` that can be drawn on any axes, so other libraries can reuse it.
- `pw.procedure`, `pw.flowchart` and `pw.contrast`, with sketch regions that the caller draws into, and a `gap` option for `pw.flow`.
- `pw.lanes`, `pw.timeline`, `pw.nested` and `pw.gauge`, and the `Shape` component (ellipse, bar, wedge) that draws them.
- Sizes `two_thirds` and `third`, a size given as a fraction of the text width, and an `aspect` argument on every chart. The figure grows around a plotting area of a fixed shape (`pweza.sizes.panel`), so a legend or a title never squashes the plot; the aspect by kind of chart is set in the style (`Style.aspects`), 2:1 for a line chart.
- The standard type scale: `Style.label_size` 8 pt, `note_size` 7 pt and `title_size` 9.5 pt, enlarged by `Style.scaled` for a slide or a phone, and the `thesis` preset.
- The line chart follows the standard rules: `subject`, `dashed`, `points`, `reference`, `from_zero` and `unit_interval`, round axis limits (`pweza.axes.nice_limits`, ported from the fpqr axis rule), a 2:1 plot area, one legend row whose keys show colour, dash and weight; `pw.save(..., alt=...)` writes alt text into an SVG; a long axis title raises a warning.
- The typefaces of both presets ship with pweza (Libre Franklin, Jost, Inter, Poppins), a `heading_font` for titles, line weights `subject_width`, `second_width` and `context_width`, the six-colour `palette.clusters`, `palette.colouring` and `palette.readable`.
- Diagram primitives: curved arrows, dimension brackets, leader lines, dashed lines, icon badges, cards, pills, a plot area with data coordinates, vector gradients, `fit_size`, panel `crop`, and a millimetre canvas (`unit="mm"`).
- The logo generator, the stylesheet tokens and these documentation pages.

### Changed

- New logo: a letter p whose bowl is the octopus head, drawn as flat geometry with one orange eye. The set gains a stacked lockup, one-colour marks and a dark icon, and `icon-light.svg` is removed.

### Fixed

- No figure of the documentation is embedded on two pages: the chart pages show the gallery figure of their chart and the Examples pages keep the worked figures. Five charts joined the gallery (`line-annotated`, `density`, `significance`, `coverage-width`, `bar-rescaled`) and a test fails when a figure repeats. Every figure is shown at its designed size, so type is the same size on every page, the gallery is drawn at the worked-figure size without titles that clip, and code blocks are set at 72 columns so none is cut off by the code box.
- Code blocks of the documentation are set at 88 characters, the width of the page, so none scrolls sideways; a test keeps them that way.
- `pw.folds` on lets-plot no longer draws a dark border round the legend keys, and writes a tick every year as the year so the dates are not turned on their side.
- `pw.density` names a group with fewer than two values, `pw.change_bars` refuses a frame with no value, `pw.fan` refuses a ruler outside the data, and `pw.significance` prints `n/a` for an undecided p-value instead of `nan`.
- Row names left of the axis no longer run past the edge of a narrow figure: the left margin of `change_bars`, `dumbbell`, `heatmap` and `significance` grows with the longest name.
- The danger colour now comes from the brand file again, which holds `#A31515` since the kinyonga change; pweza no longer overrides it.

- The danger colour is `#A31515` instead of `#DC2626`: the red sat 9 units from the highlight orange in OKLab and 6 under deuteranopia, so a violated limit could be read as the highlight. It is now 19 and 17 apart.
- lets-plot figures now use the bundled typefaces: an SVG carries the glyphs it draws as `@font-face` rules and a PNG or PDF is drawn with a fontconfig file that lists the bundled folder. Before, a machine without the fonts installed drew the title and axis titles in a generic sans-serif while matplotlib and plotnine used Jost and Libre Franklin. matplotlib also no longer draws tick marks, as in the other two engines.

- The `pweza` preset passes the greyscale rule: its support colour moved from `#2BA4A4` to `#78D0D0` because it had the same lightness as the highlight (61) and the two could not be told apart in black and white. Inter ships its SemiBold weight, so semibold labels in that preset are no longer synthesised from the regular face.
- On lets-plot and plotnine the legend key of every series showed a circle, because the marker layer is mapped to the same column. A line series now shows a line only; a marker series shows the marker (alone on plotnine, with a short line stub on lets-plot).
- A missing column in `heatmap` or `dumbbell` raised `KeyError` and now raises `MissingColumnError`; a style that sets only some `aspects` keeps the family default for the others (`Style.aspect_of`).

### Changed

- `pweza.diagrams.builders` (531 lines) is split by family into `sequences`, `comparisons`, `measures` and `rendering`; `pw.flow`, `pw.timeline` and the other builders are imported as before. The table test no longer fails when the random table id spells "nan".
- `tests/unit/test_dataviz_standards.py` holds both palettes to the data-visualisation checks (lightness band, chroma floor, mark contrast, distance between categories, danger kept apart, monotone scales, neutral diverging midpoint), and the colour guide lists the numbers and the three stated exceptions.

- Every guide page shows its features: line options, sizes and aspects, the four heatmap scales, the palette roles and ramps, the palette under colour-vision deficiency, the presets side by side and the tables, drawn when the documentation is built (`docs/_guide_figures.py`). The legend key of a marker series is a small marker on a hairline on lets-plot and a small marker on plotnine.

- The default preset is named `standard` (`pw.STANDARD`, `STANDARD_STYLE`, `pw.preset("standard")`) instead of `book`, and the documentation no longer refers to books.

- `tests/unit/test_mirror.py` fails when a new module has no test module at its mirrored path; the modules that predate the rule are listed and the list may only shrink.
- The plot-area aspect is now tested on every engine by measuring rendered files: matplotlib within 2 %, lets-plot within 6 %, plotnine within 15 % (it reached 13 % with a legend and a title). The guides state these figures instead of "a few per cent".

- The gallery shows direct end labels and a diverging heatmap on every engine.

- The number on a heatmap tile is ink or white by contrast with the tile's own colour (it was by the half of the value range), and is set at `label_size`.
- Charts set axis titles and ticks at `label_size` and legends at `note_size`; `base_size` now sets the text of diagrams and tables. The `half` size is 0.49 of the text block, 3.09 in wide.
- `Backend`, `SizeName` and `Deficiency` are PEP 695 `type` aliases, frozen dataclasses use `slots=True`, and CI tests Python 3.14.
- `palette.series` is now the four categories of the standard preset in their order (subject, highlight, ink, support); the fourth was the dark highlight.
- Chart arguments are named `horizontal`, `vertical`, `category`, `value` and `group` instead of single letters, and `Titles` holds `horizontal` and `vertical`.
