# Chart Selection and Statistical Notes

Use this guide to select a chart or evaluate its suitability. The table provides starting points, not mandatory mappings. Identify the relationship the audience most needs to see; split the presentation into simpler views when useful. This approach follows the [Office for National Statistics chart selection guidance](https://service-manual.ons.gov.uk/data-visualisation/chart-types/choosing-a-chart-type).

## Common Tasks

| Audience question | Starting point | Decision criteria and checks |
| --- | --- | --- |
| What is the exact value? | Table | Align values and units; specify precision and sorting. |
| Which is higher, and by how much? | Bar chart or dot plot | Horizontal layouts accommodate long names; avoid area judgments for small differences requiring precision. |
| How does it change over time? | Line chart; columns can also show period totals | Distinguish point-in-time values from period totals; do not silently replace missing observations with zero or connect across gaps. |
| How is a whole composed? | Stacked bars; pies can work for a few categories | Verify mutually exclusive categories, consistent denominators, and a complete whole; percentages do not replace absolute amounts. |
| How far are we from the target? | Actual value with a target marker | Identify the target's source; do not assume higher is always better. |
| How are observations distributed? | Histogram or box plot | Check binning and whisker definitions; small samples can be shown as individual observations. |
| Do two variables vary together? | Scatter plot | Identify the unit of observation; do not interpret correlation as causation. |
| Where are values high or low in a matrix? | Heatmap | State whether color encodes a value, proportion, or density; distinguish missing values. |

The classification of bars, lines, and composition charts is also reflected in the [ONS chart type navigation](https://service-manual.ons.gov.uk/data-visualisation/chart-types/choosing-a-chart-type). Other checks are practical additions for this skill.

For geographic, hierarchical, or flow tasks, first confirm that the data contains the corresponding structure. A location field alone does not justify a map. Do not represent ordinary associations as variable-width flows without flow quantities. Unfamiliar forms need additional reading guidance.

## Statistical Definitions and Corrections

### Pairplots

Diagonal panels usually show each variable's univariate distribution; off-diagonal panels show pairwise relationships. Do not repeat the source article's confusion between these roles. With many variables, first select a subset relevant to the task.

Source: [seaborn pairplot documentation](https://seaborn.pydata.org/generated/seaborn.pairplot.html).

### Box Plots

The box typically spans the first to third quartiles and marks the median. Whisker definitions depend on the implementation. By default, seaborn extends each whisker to the farthest observation within 1.5 × IQR of the corresponding quartile and plots points beyond separately. Do not automatically label whiskers as the minimum and maximum. State the actual convention in the caption.

Source: [seaborn boxplot documentation](https://seaborn.pydata.org/generated/seaborn.boxplot.html).

### KDE and Violin Plots

Bandwidth controls smoothing and can hide real peaks or introduce spurious ones. Curve height is density, not probability at a point; probability requires integration over an interval. Check natural boundaries to avoid meaningless negative tails for nonnegative data. For discrete data or many repeated values, consider displaying frequencies directly. Apply these checks to violin plots based on density estimates as well.

Source: [seaborn KDE documentation](https://seaborn.pydata.org/generated/seaborn.kdeplot.html).
