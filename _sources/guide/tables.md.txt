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
