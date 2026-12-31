# Installation

pweza needs Python 3.12 or newer. The base package depends on numpy only, so you install the drawing
libraries you use as extras.

```bash
pip install "pweza[letsplot]"     # lets-plot, the default engine
pip install "pweza[plotnine]"     # plotnine
pip install "pweza[matplotlib]"   # matplotlib
pip install "pweza[all]"          # every engine and the optional helpers
```

| Extra | Adds | Needed for |
|---|---|---|
| `letsplot`, `plotnine`, `matplotlib` | the engine and pandas | drawing with that engine |
| `tables` | Great Tables | tables in the family style |
| `export` | pillow and cairosvg | saving a lets-plot figure as PNG |
| `print` | scienceplots | journal print styles |
| `labels` | adjustText | labels that do not overlap |

```{note}
A chart asked to use an engine that is not installed raises `EngineNotInstalledError`, whose message gives
the exact `pip install` command.
```

## From source

```bash
git clone https://github.com/sambaiga/pweza
cd pweza
uv sync
make check
```
