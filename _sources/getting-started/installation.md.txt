# Installation

pweza needs Python 3.12 or newer. The base package depends on numpy only, so you install the drawing
libraries you use as extras.

```bash
pip install "pweza[letsplot]"     # lets-plot, the default engine
pip install "pweza[plotnine]"     # plotnine
pip install "pweza[matplotlib]"   # matplotlib
pip install "pweza[all]"          # every engine and the helpers
```

| Extra | Adds | Needed for |
|---|---|---|
| `letsplot`, `plotnine`, `matplotlib` | the engine and pandas | drawing with that engine |
| `tables` | Great Tables | tables in the family style |
| `export` | pillow and cairosvg | saving a lets-plot figure as PNG |
| `labels` | adjustText | `pweza.repel.repel`, which moves the labels of a matplotlib figure apart |

```{note}
A chart asked to use an engine that is not installed raises `EngineNotInstalledError`, whose message gives
the exact `pip install` command.
```

## The command line

Installing the package adds a `pweza` command with three subcommands.

```bash
pweza presets                   # the style presets
pweza gallery figures           # one specimen chart for each preset
pweza gallery figures --style night --backend matplotlib
pweza check figures             # SVG files without alternative text
```

`gallery` draws a simulated load in every preset so that the presets can be compared side by side, and `check` is the
figure lint for a folder: it exits with status 1 when a file has no alternative text, so it can gate a build.

## From source

```bash
git clone https://github.com/sambaiga/pweza
cd pweza
uv sync
make check
```
