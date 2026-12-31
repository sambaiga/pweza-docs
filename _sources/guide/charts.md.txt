# Charts

Every chart has the same contract: a frame, the names of its columns, and keyword options.

```python
pw.chart(frame, x, y, *, title=None, xlabel=None, ylabel=None, size="column", backend=None, style=None)
```

- `xlabel` and `ylabel` default to the capitalised column name; pass `""` to hide a title.
- Category names are capitalised in legends and on ticks, except names whose case is deliberate (`t-SNE`).
- `size` is a name from `"column"`, `"half"`, `"slide"` and `"phone"`.
- A column that is not in the frame raises `MissingColumnError`, which lists the columns the frame has.

| Chart | Draws | Extra options |
|---|---|---|
| `pw.line` | a series, one line per `by`, with a band | `by`, `lower`, `upper`, `colours` |
| `pw.bar` | one bar per category, grouped by `by` | `by`, `colours` |
| `pw.heatmap` | a value for each pair of categories | `decimals` |
| `pw.dumbbell` | two values per row joined by a line | `left`, `right` |
| `pw.strip` | each observation as a dot, with the mean | `seed` |

## Rules the charts keep

- **Colour by role.** The subject is blue, the one thing to notice is orange, context is grey.
- **At most four categories.** More raise an error that says to group the rest.
- **Order of first appearance.** Legends, ticks and groups follow the order of the data, never alphabetical.
- **Deterministic.** The strip chart scatters its dots with a seeded generator, so a figure is the same on
  every run.
- **No domain objects.** A chart knows frames and columns, not feeders or forecasts; the gallery uses power-system
  data only as an example.

## Heatmap numbers

Each number is drawn in ink on the paler half of the value range and in white on the darker half, so it
reads on every tile.

See the [gallery](../gallery.rst) for each chart on each engine.
