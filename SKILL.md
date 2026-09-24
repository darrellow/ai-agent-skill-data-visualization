---
name: ai-agent-skill-data-visualization
description: Design and review comparison charts that display estimates, intervals, and a reference target across named categories.
---

# Compare estimates with intervals

Identify the reader's comparison. Establish the metric unit, population, direction of improvement, and interval meaning. Ask for the interval definition or label it as unspecified if the source omits it.

- Validate one estimate per displayed category and period. Check that endpoints are ordered and share the metric scale. A missing interval can be shown as an estimate alone with a note.
- For a category comparison, plot the estimate as a dot and its interval as a horizontal line on a shared numeric axis. Place a reference line at the target when the target applies to the whole panel. See [position and scales](references/position-and-scales.md) when categories or panels have different ranges.
- Use meaningful category order, direct labels, and sufficient spacing for the smallest output size. Carry units and the interval definition into the rendered caption.
- Supply a text alternative and a compact values table when the reader needs exact figures. Verify scale, reading order, and target interpretation using [accessible handoff](references/accessible-handoff.md).

The [processing-time example](examples/processing-times.md) shows a chart specification an agent can render with the user's charting library.
