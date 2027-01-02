# Block diagrams

A diagram explains a procedure or a choice that a chart cannot show: the order of the steps of a project, a rule
that guards a commit, the records a review keeps at each stage. These seven diagrams cover a project workflow, a
time split, a gate, a contract, a screening of records, a funnel of checks and a procedure. Each is drawn
in a few lines of pweza, with the same colours by role, the same type and the same card shapes as the charts, so
a diagram and a chart on one page look like one document.

Every diagram draws with matplotlib whichever engine the charts use, takes the names of
[Bootstrap icons](https://icons.getbootstrap.com/), and keeps to six blocks or fewer, so that the type stays legible at
the width of a page. The highlight colour marks the one step to notice, as it marks the one point in a chart.

## The steps of a project

`pw.flow` draws steps from left to right joined by arrows that may carry a word. Mark with `highlight` the step where
the reader should act: here the evaluation, which decides whether to return to an earlier step.

```python
pw.flow(
    [
        "Frame the problem",
        "Prepare the data",
        "Select a model",
        "Train",
        "Evaluate",
    ],
    icons=[
        "bullseye",
        "database",
        "diagram-3",
        "gear",
        "graph-up-arrow",
    ],
    highlight=4,
    links=["gather", "choose", "fit", "score"],
    title="The steps of a forecasting project",
    subtitle="Evaluation decides whether to return to an earlier step",
    width=6.6,
)
```

```{image} ../_static/guide/diagram-workflow.svg
:alt: Five blocks from framing the problem to evaluating, joined by arrows labelled gather, choose, fit and score, with the evaluation block in orange
:class: pw-figure
```

## Two ways to split a time series

`pw.contrast` sets two layouts side by side under a heading and a verdict each. It suits a comparison that the
reader should settle at a glance, here why a random split is wrong for data in time order: a shuffled split lets the
future leak into training, while a temporal split makes the test set the model's future.

```python
from pweza.diagrams.arrange import flow_layout

pw.contrast(
    flow_layout(["Shuffled rows", "Train and test mixed"], width=3.2),
    flow_layout(["Ordered in time", "Train, then test"], width=3.2),
    headings=("Random split", "Temporal split"),
    verdicts=(
        "The future leaks into training",
        "The test set is the model's future",
    ),
    tones=("highlight", "subject"),
    gap=0.3,
)
```

```{image} ../_static/guide/diagram-split.svg
:alt: Two pairs of blocks side by side, a random split in orange that leaks the future and a temporal split in blue that keeps time order
:class: pw-figure
```

## A gate with a way back

`pw.flowchart` draws a spine of stages going down with a card for each stage on the right. A stage of kind `check`
takes the highlight colour because it is a decision, not data, and `exits` draws the way back when the check fails.

```python
from pweza.diagrams import Stage

pw.flowchart(
    [
        Stage(
            "Commit", "git", "work", "Stage and commit", "git commit -m"
        ),
        Stage(
            "Hooks",
            "shield-check",
            "check",
            "Run the hooks",
            "Format, lint, types",
        ),
        Stage(
            "Sealed",
            "check2-circle",
            "result",
            "Commit recorded",
            "Clean code and a valid message",
        ),
    ],
    exits={1: ("Fix", "the hook failed")},
    branches=True,
    width=6.0,
)
```

```{image} ../_static/guide/diagram-gates.svg
:alt: A flowchart of three stages, commit, hooks and sealed, with a way back from the hooks to a fix when a hook fails
:class: pw-figure
```

## A contract before the analysis

Three blocks are enough for a rule that a reader should remember: data are checked against a schema before any
analysis runs. The word on each arrow names what happens between the blocks.

```python
pw.flow(
    ["Raw frame", "Schema", "Validated frame"],
    icons=["table", "file-earmark-check", "check2-circle"],
    highlight=1,
    links=["validate", "pass"],
    title="A schema is a contract",
    subtitle="Types and bounds are stated before any analysis runs",
    width=6.0,
)
```

```{image} ../_static/guide/diagram-contract.svg
:alt: Three blocks, a raw frame, a schema in orange and a validated frame, joined by arrows labelled validate and pass
:class: pw-figure
```

## Records kept at each stage of a review

`pw.stack` draws layers from top to bottom with arrows that point down, and a word on each arrow is a natural place
for the number of records that the step removes. The last layer takes the highlight colour because it is the result.

```python
pw.stack(
    [
        "Records identified",
        "Duplicates removed",
        "Titles screened",
        "Full texts read",
        "Studies appraised",
    ],
    highlight=4,
    icons=["search", "files", "filter", "file-earmark-text", "award"],
    links=[
        "148 duplicates",
        "1,182 excluded",
        "19 not relevant",
        "34 below the bar",
    ],
    title="From records to studies",
    subtitle="Each step removes the records that fail its criterion",
    width=3.0,
)
```

```{image} ../_static/guide/diagram-screening.svg
:alt: Five layers from records identified to studies appraised, with the number of records removed written on each arrow and the last layer in orange
:class: pw-figure
```

## A funnel of checks

A stack also draws a funnel in which each check narrows the candidates to one. Here six checks choose the number of
groups of a clustering, and the last, a required excess over chance, is the gate that the choice must pass.

```python
pw.stack(
    [
        "Test the data for groups",
        "Build the candidate partitions",
        "Drop groups below the minimum size",
        "Rank the candidates by six indices",
        "Check the stability of the choice",
        "Require an excess over chance",
    ],
    highlight=5,
    icons=[
        "funnel",
        "diagram-3",
        "scissors",
        "list-ol",
        "arrow-repeat",
        "shield-check",
    ],
    title="Choosing the number of groups",
    subtitle="The candidates narrow to one",
    width=3.0,
)
```

```{image} ../_static/guide/diagram-groups.svg
:alt: Six layers from testing the data for groups to requiring an excess over chance, the last in orange
:class: pw-figure
```

## Four steps with a sentence each

`pw.procedure` draws cards in a row, each with an icon, a number, a title and a caption. Use it when each step needs a
sentence of explanation: here a recommendation made from past cases.

```python
from pweza.diagrams import Step

pw.procedure(
    [
        Step(
            "lightning-charge",
            "Describe",
            "The feeder at midday: its load, its voltage and its "
            "tariff.",
        ),
        Step(
            "search",
            "Retrieve",
            "The most similar cases already solved, by demand shape.",
        ),
        Step(
            "sort-down",
            "Rank",
            "The riskiest queries first, by the estimated severity.",
        ),
        Step(
            "check2-circle",
            "Recommend",
            "The action of least expected cost for the case.",
        ),
    ],
    title="Recommending an action from past cases",
)
```

```{image} ../_static/guide/diagram-recommend.svg
:alt: Four cards in a row numbered one to four, describe, retrieve, rank and recommend, each with an icon and a sentence
:class: pw-figure
```

## Which rules flag the same households

`pw.overlap` draws two or three sets as overlapping circles and writes the count of every region in it. A household
flagged by several detection rules is counted once, in the region of exactly the rules that flagged it, so the figure
shows how much the rules agree before any of them is trusted. The circles are equal whatever the counts, so read the
numbers, not the areas. The counts are simulated for this page.

```python
rules = ["Voltage rule", "Load-shape rule", "Statistical rule"]
pw.overlap(
    rules,
    {
        ("Voltage rule",): 18,
        ("Load-shape rule",): 25,
        ("Statistical rule",): 12,
        ("Voltage rule", "Load-shape rule"): 9,
        ("Voltage rule", "Statistical rule"): 4,
        ("Load-shape rule", "Statistical rule"): 6,
        tuple(rules): 3,
    },
    title="Households flagged",
    subtitle="Simulated counts for three detection rules",
    width=4.2,
)
```

```{image} ../_static/guide/diagram-overlap.svg
:alt: Three overlapping circles for the voltage, load-shape and statistical rules, with the number of households flagged by exactly those rules written in each region and the size of each rule beside its name
:class: pw-figure
```

Only 3 of the 77 flagged households are flagged by all three rules, and 43 are flagged by the load-shape rule, so no
single rule covers the others. A region that is left out of `counts` counts zero.

## See also

- [Diagrams](../guide/diagrams.md) lists every diagram function, the canvas and the units.
- [Gallery](../gallery.rst) shows each diagram once with the default content.
