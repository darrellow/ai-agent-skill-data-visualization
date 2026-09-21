# Median processing time by queue

An operations team compares July's median time to process a request with its target of 24 hours. The analyst provided 95% bootstrap confidence intervals for the medians. Shorter time is preferred.

| Queue | Median (hours) | Lower 95% bound | Upper 95% bound |
| --- | ---: | ---: | ---: |
| Renewals | 18 | 16 | 21 |
| New requests | 23 | 20 | 26 |
| Appeals | 29 | 25 | 34 |

Draw one row per queue in table order, with renewals at the top. Use a linear horizontal scale of 14–36 hours. For each row draw a horizontal line from the lower to the upper bound and a solid circle at the median. Mark hour 24 with a dashed vertical line labeled “Target 24 h”. Label the horizontal axis “Processing time (hours)”.

For an API that accepts error widths, pass lower widths of 2, 3, 4 and upper widths of 3, 3, 5 in display order. If the graphics coordinate system draws rows from bottom to top, reverse the row axis once.

**Caption**

July processing time by queue. Circles show the median time per completed request. Lines show the supplied 95% bootstrap confidence intervals.

**Text alternative**

Renewals had the shortest median processing time at 18 hours and their interval lay below the 24-hour target. The new-request interval crossed the target. Appeals had the longest median at 29 hours and their interval lay above target.
