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

Two presets ship: `"book"` (the colours of the books, read from the kinyonga brand file) and `"pweza"` (the
colours of this library's logo).

```python
pw.preset("book").palette.subject  # '#0369A1'
pw.PWEZA.highlight  # '#DC7B31'
```

## Categories

`palette.series` holds four categorical colours: subject, highlight, support and the dark highlight. A figure
draws at most four categories; `palette.categories(5)` raises an error that tells you to group the rest.

## Ramps

```python
palette.sequential(7)  # pale to the subject colour, for ordered values
palette.diverging(7)  # subject, background, highlight, for values around a centre
palette.role_tint("subject", 0.85)  # a fill under a mark
```

## Setting and changing the style

```python
pw.use("pweza")  # a preset
pw.use(pw.preset("book").modified(base_size=12))  # a copy with one field changed
with pw.using("pweza"):  # a block
    ...
pw.reset()  # back to the book style
```

State lives in `contextvars`, so a thread or an async task that sets a style does not change another's.

## Where the book colours come from

`pweza/brand/tokens.py` is generated from the kinyonga `brand.yml` by `scripts/sync_brand.py`, and a test fails
when the committed file differs from the brand file. The colours therefore never drift from the books, and
pweza has no run-time link to kinyonga.
