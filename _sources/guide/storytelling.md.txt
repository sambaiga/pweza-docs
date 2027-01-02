# Tell a story with a chart

A figure that informs a decision states its message, shows the evidence for it and leaves out everything else. Knaflic
(2015) gives six lessons for this in chapter 8 of *Storytelling with Data* (Wiley): understand the context, choose an
appropriate display, eliminate clutter, draw attention where you want the audience to focus, think like a designer and
tell a story. This page takes each lesson and names the pweza option that applies it, on one simulated series: the weekly
error of four day-ahead forecasters of a feeder that was reconfigured in week 30.

## Understand the context

Before drawing, write the audience, the decision and the message in one sentence. Here the reader is the operator who
decides whether to retrain the forecaster after a change to the network, and the message is that retraining restores
the error the forecaster had before the change. The message becomes the `title`, and the evidence becomes the
`subtitle`.

## Choose an appropriate display

An error followed over weeks is a line chart, and a comparison of final values is a ranking; the
[examples](../examples/lines.md) name the chart for each question. A single number is best written as text, not drawn.

## Eliminate clutter

The same chart with every default left as it is has four lines of equal weight, a legend to decode, no title and no
hint of where to look.

```python
pw.line(
    errors,
    "week",
    "nrmse",
    by="method",
    xlabel="Week",
    ylabel="NRMSE, %",
    size="half",
)
```

```{image} ../_static/guide/story-cluttered.svg
:alt: Four lines of weekly error that all jump in week 30, drawn at the same weight with a legend and no title
:class: pw-figure
```

## Draw attention where you want the audience to focus

`subject` gives one line the heavy weight and the subject colour and lets the others recede, `label_ends` names each
line where it ends so that the legend can go, `spans` shades the weeks in which the change happened and `notes` writes
on the figure what the reader would otherwise ask. Colour keeps its meaning: blue is the subject of the figure and
orange the one other series worth noticing.

## Think like a designer

`from_zero` keeps the axis honest for a quantity whose size is the message. `size` fits the figure to the page it is
used on, and a preset such as `night` or `web` fits it to the medium. The type, the rules and the colours come from
the style, so that a reader recognises a pweza figure without a legend for the design.

## Tell a story

The title states the message, the subtitle says what is plotted, and the figure shows it.

```python
pw.line(
    errors,
    "week",
    "nrmse",
    by="method",
    subject="Retrained model",
    label_ends=True,
    legend=False,
    spans=[(30, 36)],
    notes=[(30.5, 4.2, "Feeder reconfigured")],
    from_zero=True,
    title="Retraining brought the error back to its level "
    "before the change",
    subtitle="Weekly NRMSE of four day-ahead forecasters "
    "of one simulated feeder",
    xlabel="Week",
    ylabel="NRMSE, %",
)
```

```{image} ../_static/guide/story-focused.svg
:alt: The weekly error of four forecasters, with the retrained model drawn in heavy blue returning to about 6 percent after week 36, while the fixed model stays near 9 percent
:class: pw-figure
```

A chart that follows the message with its evidence, such as the ranking of the methods after retraining, is the next
figure of the same story; [`pw.ranking`](../examples/bars.md) draws it with the same colours.

## Reference

Knaflic, C. N. (2015). *Storytelling with Data: A Data Visualization Guide for Business Professionals*. Wiley.
The six lessons are those of chapter 8, "Pulling it all together".
