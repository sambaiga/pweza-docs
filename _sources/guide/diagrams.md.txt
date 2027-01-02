# Diagrams

Diagrams are drawn with matplotlib at their final size, in inches, so a label of 8 pt is 8 pt on the page and
type is never rescaled. They carry the palette roles of the figures. Install matplotlib with
`pip install 'pweza[matplotlib]'`; `import pweza` does not load it, so the functions load on first use.

```python
import pweza as pw

pw.flow(
    ["Meter data", "Features", "Model", "Forecast"],
    icons=["speedometer2", "sliders", "diagram-3", "graph-up-arrow"],
    highlight=2,
    links=["clean", "fit", "score"],
    title="Pipeline",
)
pw.stack(["Application", "Library", "Engine"], title="Layers")
```

| Function | Draws |
|---|---|
| `pw.flow` | up to six blocks from left to right, joined by arrows |
| `pw.stack` | up to six layers from top to bottom, joined by arrows that point down |
| `pw.procedure` | up to six cards in a row, each with an icon, a number, an optional sketch, a title and a caption |
| `pw.flowchart` | stages down a spine, each with a card, and optional exits, branches and dashed groups |
| `pw.contrast` | two layouts side by side, each with a heading and a verdict |
| `pw.lanes` | lanes that route from today's practice to a changed one, with who acts and a strip of conditions |
| `pw.timeline` | bars over shaded spans, with milestones on a line below |
| `pw.nested` | sets as circles inside one another, with an optional overlapping set |
| `pw.overlap` | two or three sets as overlapping circles, with the count of every region written in it |
| `pw.gauge` | a half-circle dial with a limit, a marked range and a needle |
| `pw.canvas` | a blank canvas in inches, for a diagram of your own |

## Icons

Any icon of [Bootstrap Icons](https://icons.getbootstrap.com/) can sit at the left of a block: pass its name in
`icons`, or `icon="gear"` to `Canvas.block`. The font ships with pweza (MIT licence). A misspelt name raises a
`KeyError` that suggests close names, and `pweza.diagrams.icon_names()` lists them all.

## Reusing a diagram in another library

A diagram is built in three parts that other libraries can use separately:

1. **Layout** (`pweza.diagrams.flow_layout`, `stack_layout`, or a `Layout` you build) is plain data: blocks and
   arrows in inches, with no drawing library involved.
2. **Drawing** (`pweza.diagrams.draw_layout`) draws any layout on an axes you own, in any `Style`.
3. **Builders** (`pw.flow`, `pw.stack`) do both, on a new figure or, with `axes=`, inside one you already have.

```python
fig, axes = plt.subplots(figsize=(8, 3))
axes.set_xlim(0, 8)
axes.set_ylim(0, 3)  # data units are inches
pw.flow(["Data", "Model"], width=3.0, axes=axes, origin=(4.5, 0.5))
```

A library with its own look passes its own `Style` (a `Palette` of its colours and a font) and gets pweza's
diagrams in its branding, so one set of components serves every project.

## Units

A canvas is measured in inches by default. Reports and slides author their diagrams in millimetres, so
`pw.canvas(158, 62, unit="mm")` makes an axes whose data units are millimetres and draws the same shapes, sized by
the same rules. `pweza.diagrams.millimetres_to_inches` and `inches_to_millimetres` convert lengths. The builders take
`scale=25.4` when you give them a millimetre axes of your own.

## Drawing your own

`pw.canvas` returns a `Canvas` whose `block`, `arrow`, `chip`, `header` and `place` methods draw shapes by inch
coordinates; `place` draws a computed layout at an offset, so several diagrams share one canvas.

```python
sheet = pw.canvas(6.3, 2.0)
sheet.header("Forecast and decision", "Two stages, one result")
sheet.block((0.2, 0.4, 2.0, 0.9), "Quantile forecast")
sheet.block((3.0, 0.4, 2.0, 0.9), "Dispatch decision", role="highlight")
sheet.arrow([(2.2, 0.85), (3.0, 0.85)], label="quantiles")
sheet.chip((5.1, 1.35), 1)
```

The canvas has one method for each shape:

| Method | Draws |
|---|---|
| `block` | a pale block with an accent bar, a wrapped label and an optional icon |
| `card`, `pill` | a plain panel behind other shapes; a rounded outline with a short label |
| `badge` | a Bootstrap icon in a round badge, solid or ringed |
| `arrow`, `curved_arrow` | a straight arrow that bends at right angles; a single curved arrow |
| `bracket`, `leader`, `line` | a dimension line with two heads; a line from a label to a mark; a solid or dashed line |
| `chip` | a numbered disc that ties a mark to a key |
| `gradient` | a vertical or horizontal gradient made of thin vector bands |
| `plot_area` | a small plot with its own data coordinates, for the sketch inside a card |
| `crop` | one panel of the figure, at the scale it was authored at |

### A card built from the helpers

The helpers compose: a card holds a badge, a pill and a gradient, a bracket measures the gradient, a leader joins it to a block and a curved arrow returns from the decision to the interval. A card is drawn at order 1, so raise `zorder` on a gradient that sits on it.

```python
sheet = pw.canvas(6.3, 2.4)
sheet.header("Reading a forecast card", "Each shape is one method")
sheet.card((0.2, 0.15, 3.4, 1.55), role="subject")
sheet.badge((0.65, 1.3), "graph-up-arrow")
sheet.pill((1.05, 1.15, 1.3, 0.3), "P10 to P90")
sheet.gradient(
    (0.5, 0.65, 2.8, 0.2),
    "#E0EEF5",
    "#0369A1",
    vertical=False,
    zorder=2,
)
sheet.bracket((0.5, 0.4), (3.3, 0.4))
sheet.block(
    (4.2, 0.35, 1.9, 0.75), "Dispatch the battery", role="highlight"
)
sheet.leader((3.3, 0.75), (4.2, 0.75))
sheet.curved_arrow((5.1, 1.2), (2.5, 1.3), bend=0.3, role="highlight")
```

```{image} ../_static/guide/diagram-canvas.svg
:alt: A pale blue card with a round badge holding a rising line, an outlined pill reading P10 to P90, a gradient bar from pale to dark blue and a measuring bracket under it, a thin leader from the bar to an orange block reading dispatch the battery, and a curved orange arrow from the block back to the pill
:class: pw-figure
```

## Layouts and the drawing functions

Each diagram function has a pure layout function that returns a `Layout` of inch positions and draws nothing: `flowchart_layout`, `contrast_layout`, `cutoff_layout`, `rollout_layout`, `tree_layout`, `network_layout`, `procedure_layout`, `lanes_layout`, `timeline_layout`, `nested_layout`, `overlap_layout`, `gauge_layout` and `stack_layouts`, beside `flow_layout`, `stack_layout`, `chain_layout` and `progression_layout`. A layout is a value: test it, snapshot it, or place it with `compose` or `Canvas.place`. `draw_layout` draws one on an axes of your own, and the parts of a layout are the components `Block`, `Link`, `Label`, `Badge`, `Card`, `Group`, `Region`, `Rule` and `Shape`.

```python
import matplotlib.pyplot as plt
from pweza.diagrams import draw_badge, draw_layout, flow_layout

layout = flow_layout(["Meter", "Model", "Forecast"], width=5.0)
figure, axes = plt.subplots(figsize=(layout.width, layout.height))
axes.set_xlim(0, layout.width)
axes.set_ylim(0, layout.height)
axes.axis("off")
style = pw.current_style()
draw_layout(axes, style, layout)
draw_badge(
    axes, style, (0.4, 0.9), "lightning-charge", role="highlight"
)
```

The functions that the canvas methods call are public too, and each takes the axes and the style first: `draw_badge`, `draw_card`, `draw_pill`, `draw_gradient`, `draw_bracket`, `draw_leader`, `draw_curved_arrow`, `draw_line` and `draw_icon`, which writes a Bootstrap icon at a point in a colour. Use them to add a mark to an axes that a chart drew.

## Sketches and panels

`plot_area` returns a `PlotArea`: `frame` draws the two axis lines and their titles, `line` and `points` draw in
data coordinates, and `title` writes a panel tag with a grey note. A figure of several panels is drawn once, and
`crop((left, right, bottom, top))` keeps one panel at its authored scale and removes the labels of the others and
the `(a)` tags, so the document can lay the panels out as subfigures with their own captions. `zoom` enlarges the
drawing while the text keeps its size. The canvas is changed in place, so draw it again for the next panel.

`pweza.diagrams.fit_size(text, width, style)` returns the font size at which a text fills a given width, for
titles on a cover or a slide.

## Rules the diagrams keep

- **Colour by meaning.** Blocks are subject blue, the one step to notice is highlight orange, support and grey
  recede. Fills are pale tints, and each block carries one strong accent bar.
- **Straight arrows.** An arrow has horizontal and vertical segments only and turns at right angles; a diagonal
  raises an error.
- **Text stays in its block.** Labels wrap to the block's width, and a test measures the drawn text against the
  block's edges.
- **At most six steps.** More raise an error that says to group the rest.
- **Vector gradients.** A gradient is a stack of thin bands, so SVG and PDF stay vector and the axes limits are
  never changed.
- **Not registered with pyplot.** Each function returns a `Figure` that you pass to `pw.save`.
