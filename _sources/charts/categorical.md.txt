# Categorical data

A categorical variable names a group: the day of the week, the customer class, the method. The questions are the same for every such variable: how does the level differ between groups, how much do the values spread within one, what is the shape of the values, and how many fall in each. This page shows the chart for each question. The data are the simulated daily peak load of one feeder over twenty dry and twenty wet weeks; weekdays peak near 7 kW, Sundays near 5 kW, and the wet season adds about 1 kW.

| Question | Chart | Compare with seaborn |
|---|---|---|
| Where does each group sit, and how do its observations spread? | `pw.strip`, with `swarm=True` for dots that do not overlap | `stripplot`, `swarmplot` |
| What is the shape of the values of each group? | `pw.strip(clouds=True, boxes=True)`, `pw.density`, `pw.ridgeline` | `violinplot`, `boxplot`, `boxenplot` |
| How do the group means differ, with their uncertainty? | `pw.bar(lower=, upper=)` or `pw.intervals`, after `summaries.mean_interval` | `barplot`, `pointplot` |
| How many observations of each group pass a limit? | `pw.bar` on counts | `countplot` |
| Does a second category change the answer? | `by=` on `pw.strip`, `pw.bar`, `pw.line` and `pw.intervals` | `hue`, `dodge` |
| How does the mean move across ordered categories? | `pw.line` with `lower`, `upper` and `by` | `pointplot` |
| How do two values of one group compare, row by row? | `pw.dumbbell` | paired `pointplot` |

A figure has one panel, so where seaborn's `catplot` makes one panel for each value of `col`, pweza draws one figure for each and the document lays them out as subfigures.

## Every observation of each group

`pw.strip` draws each observation as a point, spread sideways so that points do not overprint, with the mean of the group as a bar. Showing every point answers two questions at once, the level and the spread, and shows a group with few observations for what it is. The dotted line is the 8 kW rating of the feeder, which three Thursday peaks pass in the dry season.

```python
pw.strip(
    dry,
    "day",
    "peak",
    reference=8.0,
    xlabel="Day of the week",
    ylabel="Daily peak (kW)",
    size="half",
)
```

```{image} ../_static/guide/categorical-strip.svg
:alt: The daily peak load of a feeder in the dry season for each day of the week as a column of grey points with an orange bar at the mean, weekdays near 7 kW, Saturday near 6 and Sunday near 5, with a dotted line at 8 kW that only three Thursday points pass
:class: pw-figure
```

For the shape of each group rather than its points, `clouds=True` adds a half density and `boxes=True` a box; the [raincloud](distributions.md) shows them.

## Dots that do not overlap

A random scatter can hide points behind one another where the values are dense. `swarm=True` places the dots beside one another instead, nearest the axis of the category first, so that none overlaps another and the width of a swarm shows where the values are dense. The placement is deterministic, so the figure is the same on every run. Here it shows the wet-season peaks against the limit: a count can be read straight off the dots above the dotted line.

```python
wet = peaks[peaks["season"] == "Wet"]
pw.strip(
    wet,
    "day",
    "peak",
    swarm=True,
    reference=8.0,
    xlabel="Day of the week",
    ylabel="Daily peak (kW)",
    size="two_thirds",
)
```

```{image} ../_static/guide/categorical-swarm.svg
:alt: The wet-season daily peak for each day of the week as a swarm of grey points with an orange bar at the mean, none overlapping another, most of Friday's points above a dotted line at 8 kW and none of Saturday's or Sunday's
:class: pw-figure
```

In the wet season 17 of the 20 Friday peaks and 12 of the 20 Thursday peaks pass the limit, and none of the weekend peaks do. `swarm` works with `by`, `boxes` and `clouds`; with `clouds` the swarm sits to the right of the density.

## A second category

`by` draws a second category side by side within each category, in its own colour, with a legend under the axis. With `boxes=True` each group gets its own box of the quartiles, so the level, the spread and every observation of both seasons show together. Clouds are drawn for one group at a time, so `by` and `clouds` cannot be combined.

```python
pw.strip(
    peaks,
    "day",
    "peak",
    by="season",
    boxes=True,
    reference=8.0,
    xlabel="Day of the week",
    ylabel="Daily peak (kW)",
    size="two_thirds",
)
```

```{image} ../_static/guide/categorical-dodged.svg
:alt: For each day of the week a blue group of points and box for the dry season beside an orange group for the wet season, the orange higher and more spread on every day, with a dotted line at 8 kW that the wet season passes on weekdays
:class: pw-figure
```

The wet season is higher and more spread on every day: its standard deviation is about 0.8 kW against 0.5 kW in the dry season, which the boxes show and the means of the next section cannot.

## The mean with its uncertainty

`summaries.mean_interval` reduces the observations to the mean of each group and a bootstrap interval, and the result is the frame that `pw.bar` draws with `lower` and `upper`. Passing two columns gives a row for each pair, and `by` colours the bars by the second. The interval is the central 95 % of the means of 2,000 resamples of the group, so it assumes nothing about the shape of the values.

```python
from pweza.summaries import mean_interval

means = mean_interval(peaks, ["day", "season"], "peak")
pw.bar(
    means,
    "day",
    "mean",
    by="season",
    lower="low",
    upper="high",
    reference=8.0,
    xlabel="Day of the week",
    ylabel="Mean daily peak (kW)",
    size="two_thirds",
)
```

```{image} ../_static/guide/categorical-means.svg
:alt: Paired blue and orange bars for each day of the week, the dry and the wet season, with an interval at the top of each bar, the wet bar about 1 kW above the dry one on every day, and a dotted line at 8 kW
:class: pw-figure
```

The wet season is about 1 kW above the dry season on every day of the week, and the intervals of the two seasons do not overlap on any day, so the difference is not noise. Read the bars as means only: the strip above shows the spread of the days that a mean hides.

## Means joined across ordered categories

When the categories have an order, as the days of the week do, a line through the means shows the pattern across them, and a band the interval. `pw.line` draws it from the same frame: the categories are its horizontal axis, `by` gives one line for each season, `lower` and `upper` the band, and `uniform=True` draws the lines at one weight, since neither season is the subject.

```python
pw.line(
    means,
    "day",
    "mean",
    by="season",
    lower="low",
    upper="high",
    markers=True,
    uniform=True,
    ylabel="Mean daily peak (kW)",
    xlabel="Day of the week",
    size="two_thirds",
)
```

```{image} ../_static/guide/categorical-points.svg
:alt: Two lines of the mean daily peak for each day of the week with a pale band round each, the wet season in orange about 1 kW above the dry season in blue on every day, both flat through Friday and falling on Saturday and Sunday, with a legend under the axis
:class: pw-figure
```

Both seasons are flat from Monday to Friday and fall at the weekend, the wet season by the same amount as the dry season, so the seasons differ in level and not in weekly pattern.

## Counts of a category

A count is a bar of a table you make with pandas. Here it is the number of days on which the peak passed the limit, over both seasons.

```python
over = peaks[peaks["peak"] > 8.0]
counts = over.groupby("day").size().reindex(days, fill_value=0)
pw.bar(
    counts.rename("days").rename_axis("day").reset_index(),
    "day",
    "days",
    xlabel="Day of the week",
    ylabel="Days above the limit",
    size="half",
)
```

```{image} ../_static/guide/categorical-counts.svg
:alt: Seven blue bars of the days above the 8 kW limit for each day of the week, rising from 6 on Monday to 17 on Friday and absent on Saturday and Sunday
:class: pw-figure
```

Friday has 17 of the 56 days above the limit, Thursday 15, and neither weekend day any, so a limit that matters only on weekdays is a weekday problem.
