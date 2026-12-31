# Contributing

```bash
git clone https://github.com/sambaiga/pweza && cd pweza
uv sync
make check        # ruff, ty, deptry and the tests with coverage
```

## Standards

- One focus per module, stated in its docstring; imports point down the layers and never up.
- Names say what a thing is. No leading underscore on constants, functions or modules.
- Google docstrings on every public name, with an `Examples:` section where it helps; the examples run as tests.
- A test for every function: known answers, edge cases and the documented errors.
- A chart enters pweza when two projects need it and it names no domain object.

## Pull requests

Work on a branch, use conventional commit titles, and open a pull request; main is changed only through them.
Build the documentation with `uv run sphinx-build -b html docs docs/_build/html -W`.
