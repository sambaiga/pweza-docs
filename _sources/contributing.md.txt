# Contributing

```bash
git clone https://github.com/sambaiga/pweza && cd pweza
uv sync
make check        # lint, types, import layers, tests
```

## How the code is organised

The layout follows twiga and kobe: the package at the repository root with `py.typed`, `tests/` mirroring it,
`scripts/` for development helpers, and every command run with `uv run`.

| Layer (lowest first) | Modules | Job |
|---|---|---|
| Colour maths | `colour/` | Pure numpy: conversions, contrast, colour-vision simulation, ramps. Imports nothing from pweza. |
| Palette and type | `palette`, `typefaces`, `brand/` | Colours by role, bundled fonts, tokens generated from the brand file. |
| Style | `style` | The palette, fonts, type scale, line weights and aspects that a figure reads. |
| Sizes and text | `sizes`, `labels`, `axes` | Named sizes and the plotting-area panel, sentence case and title length, round axis limits. All pure. |
| Settings | `settings` | The current style and engine, set with `use` and `using`. |
| Engines | `engines/` | The grammar adapter (lets-plot and plotnine) and the matplotlib engine. |
| Export | `export` | `save` with alt text. |
| Drawing | `charts/`, `tables/`, `diagrams/` | What a user calls. A diagram is pure `Layout` data drawn by `draw_layout`. |

Imports point down this table and never up. `make layers` (import-linter, contracts in `pyproject.toml`) fails when a
lower layer imports a higher one and when the colour maths imports anything but numpy; CI and the pre-push hook run it.
Declarations (`choices`, `errors`) have no logic and can be imported from anywhere.

Where new code goes:

1. Search first (`rg`), in pweza and in the repository that needs it. Extend the module that already has the focus.
2. A new module only when no focus fits. Name it for its one job (`axes`, `sizes`, `procedures`), never `utils` or
   `helpers`, and never as a lazily exported function (`flow`, `canvas`), which would shadow it.
3. A new chart is a module in `charts/` with a spec dataclass, `draw_grammar` and `draw_matplotlib`; a new diagram is a
   pure layout function in `diagrams/` and a lazy export.
4. About 400 lines is the size to watch; split by responsibility, not by line count.

## Standards

- One focus per module, stated in its docstring; imports point down the layers and never up.
- Names say what a thing is. No leading underscore on constants, functions or modules, and no single-letter names
  except the symbol of a formula that the docstring defines.
- Google docstrings on every public name, with `Args:`, `Returns:` and `Raises:`, and an `Examples:` section where it
  helps; the examples run as tests. Nested helpers need them too (`scripts/check_docstrings.py`, 90 per cent).
- A test for every function: known answers, edge cases and the documented errors. A fix has a regression test that
  fails on the old code.
- `tests/unit/` mirrors the package: `pweza/sizes.py` is tested in `tests/unit/test_sizes.py`,
  `pweza/charts/line.py` in `tests/unit/charts/`, `pweza/engines/pyplot.py` in `tests/unit/engines/`.
  `tests/unit/test_mirror.py` fails when a new module has no `test_<name>.py` at its mirrored path. Modules that
  predate the rule are listed in `WITHOUT_MIRROR`; the list may only shrink, so a test that is moved to its mirror
  path must also be removed from it.
- A module has at most 1000 lines and a function at most 150 (`scripts/check_size.py`).
- Snapshots (`tests/snapshots/`) hold the specification of a chart and the layout of a diagram. When a change to one
  is intended, run `PWEZA_UPDATE_SNAPSHOTS=1 uv run pytest tests/unit/test_snapshots.py` and review the JSON
  difference in the pull request.
- A chart enters pweza when two projects need it and it names no domain object.
- No domain words in the library: feeders and forecasts belong to the gallery's data, not to a chart.

## Pull requests

Work on a branch, use conventional commit titles, and open a pull request; main is changed only through them.
Stage explicit paths. Commits carry no co-author trailer for an assistant.
Build the documentation with `uv run sphinx-build -b html docs docs/_build/html -W`.
After a change, review it before asking for a merge: read the diff for the neighbours of every bug found, check the
docs and the changelog, and run `make check`.
