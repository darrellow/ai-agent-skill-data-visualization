# Position and scales

Sort unordered categories by the comparison that matters, such as estimated duration. Keep semantic order for ordered levels or repeated reports where the audience scans by position. Align shared categories across panels.

Set the numeric domain from the union of interval endpoints, displayed estimates, and applicable targets. Include enough room for labels. Dot positions encode values against a numeric scale, so a zero baseline is optional when a tighter domain reveals meaningful differences. Label the ticks clearly. Bar lengths require a meaningful baseline.

A single shared target belongs on the same numeric axis as the estimates. If each category has its own target, show per-row target markers or plot deviations from target, carrying the same offset through the interval endpoints. When comparing panels, use a common scale if readers will compare distances by eye.

Check whether the source stores bounds as endpoints or as distances from the estimate. Libraries that expect asymmetric error widths need the differences between estimate and lower bound and between upper bound and estimate. Use explicit endpoint marks if a supplied interval does not contain its point estimate.
