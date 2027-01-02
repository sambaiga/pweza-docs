# Tables

Tables use [Great Tables](https://posit-dev.github.io/great-tables/) and carry the same palette roles as the
figures. Install them with `pip install 'pweza[tables]'`; `import pweza` never loads Great Tables, so the
functions load on first use.

```python
import pweza as pw

pw.table(frame, title="Skill by horizon", stub="horizon")
pw.metrics(
    runs,
    lower_is_better=["mae", "crps"],
    higher_is_better=["skill"],
    stub="model",
)
```

```{eval-rst}
.. raw:: html
   :file: ../_static/guide/table.html

.. raw:: html
   :file: ../_static/guide/metrics.html
```

The first table is `pw.table` with a footnote; the second is `pw.metrics`, which marks the best value of each column.

| Function | Shows |
|---|---|
| `pw.table` | any frame, with floats to three decimals, thousands separators on integers, capitalised labels |
| `pw.metrics` | a model comparison with the best value of each metric marked |
| `pweza.tables.themed` | the house look for a `GT` object you built yourself |

## Rules the tables keep

- **One look.** The header band is the subject colour with white text, stripes are a tint of it, rules and text
  come from the palette, and the font is the style's font. A different preset changes every table with it.
- **Three decimals.** Floating-point columns show three places unless `decimals` says otherwise.
- **Best values are marked, ties included.** `pw.metrics` fills the best cell in a light tint of the highlight
  colour with dark highlight text, which keeps WCAG contrast of 4.5. A missing value never wins.
- **Footnotes sit on the label they qualify.** Pass `notes={"mae": "mean absolute error"}`.
- **Missing values are blank**, not `nan`.

Call `pweza.tables.themed` last when you build a table by hand, after `tab_header`, `cols_label` and
`tab_source_note`.

## A benchmark with the best values marked

`pw.metrics` takes `spanners` to group the scores, `labels` to give units, and `percentages` to show a fraction as a
percentage. Only the scores named in `lower_is_better` or `higher_is_better` are marked, so a score whose best value
is a target, such as coverage, stays unmarked.

```python
pw.metrics(
    scores,
    lower_is_better=["nrmse", "mae", "crps", "winkler"],
    stub="model",
    spanners={
        "Point": ["nrmse", "mae"],
        "Probabilistic": ["crps", "winkler", "coverage"],
    },
    percentages=["coverage"],
    labels={"nrmse": "NRMSE, %", "mae": "MAE, kW"},
    decimals=2,
    title="Day-ahead forecasts of one feeder",
    source="Simulated scores of four forecasters.",
)
```

```{eval-rst}
.. raw:: html
   :file: ../_static/guide/table-benchmark.html
```

## Skill by horizon

`pw.table` takes the same `spanners` and `percentages`. Here each model is a group and each column a score, so the
eye reads a row across the horizons and a group across the models.

```python
pw.table(
    skill,
    stub="horizon",
    spanners={
        "Gradient boosting": ["boosting_nrmse", "boosting_crps"],
        "Neural quantile": ["neural_nrmse", "neural_crps"],
    },
    percentages=[
        "boosting_nrmse",
        "boosting_crps",
        "neural_nrmse",
        "neural_crps",
    ],
    title="Error removed against persistence",
)
```

```{eval-rst}
.. raw:: html
   :file: ../_static/guide/table-horizon.html
```

## A dark preset

A table follows the preset like a figure does. `style="night"` gives the same table on the dark background, with the
highlight colour lifted so that the marked values keep their contrast.

```{eval-rst}
.. raw:: html
   :file: ../_static/guide/table-benchmark-night.html
```
