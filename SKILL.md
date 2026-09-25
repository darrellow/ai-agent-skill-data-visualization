---
name: ai-agent-skill-data-visualization
description: Design, implement, and review charts for trends, distributions, comparisons, relationships, and spatial patterns with readable scales and accessible outputs.
---

# Data visualization

Write the question the chart should answer and identify who will read it, at what size, and in which medium. Confirm the observation unit, measures and units, time coverage, and any aggregation or sampling before choosing a chart.

## Match the encoding to the question

| Question | Starting design | Decision to check |
| --- | --- | --- |
| How does a measure change over time? | Line chart with a time axis | Preserve temporal spacing. Show missing periods as gaps when continuity is unknown. Use a step for values that change only at specified instants. |
| How do categories compare? | Aligned dots or bars | Start length-encoded bars at zero. Sort for the comparison or retain a meaningful natural order. For target comparisons with intervals, use the [estimate-and-interval guide](references/compare-estimates-and-intervals.md). |
| How does a distribution vary? | Histogram, empirical cumulative curve, or box plot | Use shared bins or quantile definitions across groups. Choose counts to compare volume and proportions to compare shape. |
| Are two quantities related? | Scatter plot | Use transparency or bins for dense data. Check for groups and outliers before fitting a trend. Label units on both axes. |
| How is a whole divided? | Stacked bars or a part-to-whole table | Verify the categories form a complete partition. Use a common baseline or separate panels when readers must compare individual components closely. |
| Where does a measure vary? | Map when location is central to the question | Prefer a rate for area shading when absolute counts mostly reflect population. Show missing coverage and state the denominator. |

## Build and inspect

Use position on a shared scale for precise comparisons. Choose sequential color for ordered magnitudes, diverging color for deviations around a meaningful midpoint, and distinct labels or shapes for categories. Keep color meanings consistent across views. Document transforms, truncation, bin widths, or smoothing when they change interpretation.

Render at the delivery dimensions. Check for clipped labels, overlapping marks, distorted units, and legends that force repeated cross-reference. Compare selected marks with source rows or independently computed aggregates. Add a concise caption and text alternative. Supply an accessible values table when readers need precise numbers.

**Example request**

> Show how weekly ticket volume and resolution-time distributions changed across three queues. The charts need to work in a narrow report column and in grayscale.
