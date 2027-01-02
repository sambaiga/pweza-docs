# Style and palette

A `Style` holds everything a chart reads: a `Palette`, the font, the sizes and whether axes draw a grid. A
palette names colours by the **role** they play, so a figure says what it means.

## Roles

| Role | Meaning | Use |
|---|---|---|
| `ink` | text, axes | all text and the darkest marks |
| `subject` | the measured or forecast quantity | the main series |
| `highlight` | the one thing to notice | a single mark per figure |
| `support` | a second series that stays secondary | the third category |
| `band` | an interval or an area | fills under and around lines |
| `grey`, `grey_dark` | context and muted text | unused categories, source notes |
| `danger` | a violated limit | nothing else |

```{image} ../_static/guide/palette-roles.svg
:alt: The role colours of the ocean preset as labelled swatches
:class: pw-figure
```

Six presets ship: `"ocean"`, the default, with the colours of the figures read from the kinyonga brand file; `"night"`, the same figures on a dark surface; `"pweza"`, with the colours of this library's logo; `"journal"`, the ocean colours with serif type sized for a printed journal page; `"lagoon"`, a deep teal with a deepened orange and a light cyan in the same serif type, for print; and `"web"`, the ocean colours in Inter with slightly larger type and golden-ratio panels, for a web page or a post.

```python
pw.preset("ocean").palette.subject  # '#0369A1'
pw.PWEZA.highlight  # '#DC7B31'
```

## Categories

`palette.series` holds the four categorical colours of the ocean preset: subject, highlight, ink and support. A figure
draws at most four unordered categories; `palette.categories(5)` raises an error that tells you to group the rest.
`palette.clusters` adds rust and a deep blue for up to six groups that must be told apart; the sixth needs a direct
label.

`palette.colouring(names, focus=None, ordered=False)` assigns the colours and refuses seven or more unordered groups,
with the alternatives in the message: a labelled axis, small multiples, a focus group in the subject colour with
the rest grey (`focus=`), or a light-to-dark ramp for ordered groups (`ordered=True`).

## Text on a colour

Orange and light blue are too light to be text on white. `palette.readable(colour)` returns the colour when it
already reads (4.5:1) and a darker shade of the same hue when it does not, so a label beside an orange line is dark
orange, and a label beside a blue line stays blue.

## Type and line weights

The `ocean` preset sets body text and labels in Libre Franklin and titles in Jost; the `pweza` preset uses Inter and
Poppins. All four ship with pweza in their regular and semibold weights (SIL Open Font License; Inter 4.1 from its
official release), so a figure looks the same on a machine without them and bold labels use a real semibold face.
The four categories of each light preset keep a 12-point step in greyscale lightness and a colour-vision distance above 10
(a test pins it), so a chart survives a black-and-white print.
Type follows the ocean preset at the printed size: axis titles and ticks at `label_size` (8 pt), legends and notes at
`note_size` (7 pt), titles at `title_size` (9.5 pt). `base_size` sets the text of diagrams and tables. The `journal`
preset sets 10 pt, an 8 pt legend, serif type and a 1.7:1 line plot, and `lagoon` the same type with a 1.4:1 line plot. The `web` preset sets 9 pt, a 7.5 pt legend and a 1.618:1 panel for every kind of chart. A figure for a slide or a phone gets larger type
from `Style.scaled`, which the size applies for you (see [Sizes, aspect and type](charts.md#sizes-aspect-and-type)).
Lines follow the ocean preset: `subject_width` (1.7 pt) for the one subject line of a panel, `second_width` (0.85 pt, drawn
dashed) for a second series, and `context_width` (0.5 pt) for references and axes.

## Ramps

```{image} ../_static/guide/palette-ramps.svg
:alt: A sequential and a diverging ramp built in OKLab
:class: pw-figure
```

```python
palette.sequential(7)  # pale to the subject colour, for ordered values
palette.diverging(
    7
)  # subject, background, highlight, for values around a centre
palette.role_tint("subject", 0.85)  # a fill under a mark
```

## Setting and changing the style

The same chart in each preset:

::::{grid} 1 1 2 2
:gutter: 2
:::{grid-item}
```{image} ../_static/guide/preset-ocean.svg
:alt: A line chart in the ocean preset
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/preset-night.svg
:alt: A line chart in the night preset on a dark surface
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/preset-pweza.svg
:alt: A line chart in the pweza preset
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/preset-journal.svg
:alt: A line chart in the journal preset
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/preset-lagoon.svg
:alt: A line chart in the lagoon preset, in deep teal and orange with serif type
:class: pw-figure
```
:::
:::{grid-item}
```{image} ../_static/guide/preset-web.svg
:alt: A line chart in the web preset, in the ocean colours with Inter type and a wider plot
:class: pw-figure
```
:::
::::

```python
pw.use("pweza")  # a preset
pw.use(
    pw.preset("ocean").modified(label_size=9)
)  # a copy with one field changed
with pw.using("pweza"):  # a block
    ...
pw.reset()  # back to the ocean style
```

State lives in `contextvars`, so a thread or an async task that sets a style does not change another's.

## Where the ocean colours come from

`pweza/brand/tokens.py` is generated from the kinyonga `brand.yml` by `scripts/sync_brand.py`, and a test fails
when the committed file differs from the brand file. The colours therefore never drift from the brand file, and
pweza has no run-time link to kinyonga.
