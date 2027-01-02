# Options at a glance

Every chart takes a frame, the names of its columns and the shared options of the [chart guide](charts.md): `title`, `subtitle`, `source`, `xlabel`, `ylabel`, `size`, `aspect`, `backend` and `style`. The options below go beyond that. Several work on more than one chart, so this table lists, for each, the charts that accept it. A test keeps the table in step with the function signatures.

## Marks on the plot

| Option | Charts | What it does |
|---|---|---|
| `reference` | `pw.bar`, `pw.change_bars`, `pw.fan`, `pw.forest`, `pw.intervals`, `pw.line`, `pw.ranking`, `pw.strip` | a dotted line at a level, such as a nominal value or zero |
| `spans` | `pw.fan`, `pw.line` | a pale wash behind a range of the horizontal axis |
| `notes` | `pw.fan`, `pw.line` | text at a data position, in ink with a halo |
| `rules` | `pw.fan`, `pw.line` | a dotted vertical line with a label at the top |
| `brackets` | `pw.bar` | a bracket over two bars with a label for the difference |
| `highlight` | `pw.ranking`, `pw.scatter` | the rows to notice: a column of booleans on `pw.scatter`, the categories drawn in the subject colour on `pw.ranking` |
| `subject` | `pw.change_bars`, `pw.line`, `pw.rank_lines` | the one series drawn heavy and in the subject colour |

## Axes and scales

| Option | Charts | What it does |
|---|---|---|
| `ticks` | `pw.acf`, `pw.fan`, `pw.line` | tick positions on the horizontal axis, or `"hours"` for a day |
| `limits` | `pw.fan`, `pw.line` | the limits of the vertical axis, to share them between charts |
| `log` | `pw.line`, `pw.value_curves` | a logarithmic axis |
| `from_zero`, `unit_interval` | `pw.line` | an axis that starts at zero, or is fixed to 0 to 1 |
| `decimals` | `pw.forest`, `pw.heatmap`, `pw.ranking`, `pw.waterfall` | the decimals of the printed values |
| `sort` | `pw.forest`, `pw.ranking` | the order of the rows |
| `lower_is_better` | `pw.change_bars`, `pw.forest`, `pw.significance`, `pw.waterfall` | which direction is good, and so which colour a change takes |

## Series and their marks

| Option | Charts | What it does |
|---|---|---|
| `label_ends` | `pw.line` | names the lines at their right end instead of a legend |
| `legend` | `pw.line` | the one-row legend under the axis |
| `dashed`, `points` | `pw.line` | lines drawn dashed, or as hollow markers only |
| `markers` | `pw.line` | hollow markers on every point |
| `step` | `pw.line` | a staircase, for a distribution function |
| `hollow` | `pw.intervals` | the groups drawn with a hollow marker |
| `texture` | `pw.bar` | each group's own hatch as well as its colour, so groups stay apart in greyscale (matplotlib, with `by`) |

## Distributions and relations

| Option | Charts | What it does |
|---|---|---|
| `clouds`, `boxes` | `pw.strip` | the half-violin and the box of a raincloud |
| `swarm` | `pw.strip` | dots placed beside one another so that none overlaps another |
| `medians` | `pw.density` | a dashed line at the median of each group, written in its label |
| `bandwidth` | `pw.density`, `pw.ridgeline` | the smoothing of the density |
| `expected` | `pw.histogram` | a dashed level for the count each bin would hold under an expectation, such as `"uniform"` |
| `identity` | `pw.scatter` | the diagonal, for a comparison of two measures |
| `ellipse` | `pw.scatter` | the covariance ellipse that holds a share of each group, such as 0.95 |
| `mark_best` | `pw.value_curves` | a marker at the ratio at which each curve is highest |
| `fill_by`, `centre` | `pw.heatmap` | `fill_by` fills the tiles by a category column; `centre` sets the value at the middle of the scale |
