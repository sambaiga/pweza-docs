# Groups and anomalies

A utility that studies the daily load profiles of its customers asks two questions in turn. How many groups of
customers are there? Which customers do not belong to their group? This page draws the evidence for each answer. The
data are simulated for the documentation: 400 households, of which 40 have an unusual daily peak.

Each figure is a separate chart, because a figure has one panel.

## How many groups

A clustering method needs the number of groups in advance. The silhouette index scores a clustering from -1 to 1, a
higher value meaning groups that are tight and well apart, so the number of groups is read at its highest point.

```python
pw.line(
    selection,
    "groups",
    "silhouette",
    markers=True,
    notes=[(4.4, 0.5, "Best: 4 groups")],
    xlabel="Number of groups",
    ylabel="Silhouette index",
    size="half",
)
```

```{image} ../_static/guide/case-group-index.svg
:alt: The silhouette index for two to ten groups, highest at four groups and falling after it
:class: pw-figure
```

The index peaks at four groups and falls steadily for more, so four is the number to use.

## Which households are unusual

Test each household's daily peak against its group and keep the p-values. If every household were typical, the p-values
would be uniform, so the histogram would sit on the dashed level of the expected count. An excess of small p-values
above that level is the evidence of anomalies.

```python
pw.histogram(
    p_values,
    "p_value",
    bins=20,
    expected="uniform",
    xlabel="P-value of the household",
    size="half",
)
```

```{image} ../_static/guide/case-group-pvalues.svg
:alt: A histogram of household p-values, flat at the expected level except for a tall first bin of small values
:class: pw-figure
```

The bars are flat at the expected level except the first, so the excess is confined to small p-values, which is the
signature of a few true anomalies among many typical households.

## How many to flag

Flagging every household with a p-value below 0.05 also flags about 5 % of the typical ones. The Benjamini-Hochberg rule
instead controls the share of false flags among the flagged households.

```python
pw.bar(
    flagged,
    "rule",
    "flagged",
    ylabel="Households flagged",
    size="half",
)
```

```{image} ../_static/guide/case-group-flags.svg
:alt: Two bars of the households flagged, many under the uncorrected threshold and fewer under the Benjamini-Hochberg rule
:class: pw-figure
```

The uncorrected threshold flags 65 households, more than the 40 that are unusual, so at least 25 of the flags are false.
The corrected rule flags 26, and it is the one to act on.

## What the detector can find

The last question is how large an anomaly must be before a detector finds it. Inject anomalies of known size into
typical profiles and record the share found.

```python
pw.line(
    detection,
    "size",
    "detected",
    by="detector",
    unit_interval=True,
    xlabel="Size of the anomaly, % of the peak",
    ylabel="Share detected",
    size="half",
)
```

```{image} ../_static/guide/case-group-detection.svg
:alt: Detection curves of three detectors rising with the size of the anomaly, the distance to the group earliest
:class: pw-figure
```

All three detectors find large anomalies. They differ on small ones: the distance to the group finds half of the
anomalies at 25 % of the peak, where the threshold needs 40 %.
