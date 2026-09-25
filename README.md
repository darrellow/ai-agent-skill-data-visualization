# Data visualization agent skill

Choose and implement charts for trends, distributions, comparisons, relationships, and geographic data. The skill guides encoding choices and checks the rendered chart against its intended reading task. A [worked example](examples/processing-times.md) compares processing times and confidence intervals.

Use the whole repository folder in your agent's skill search path. For a single visualization, provide [SKILL.md](SKILL.md) with the source table, the reader's question, and the intended output format.

**Example prompt**

> Design a two-panel chart for this weekly operations report. Show arrivals over time and compare the wait-time distributions across queues. Include captions and text alternatives for the PDF.
