# Chart Selection Justification

## Design Philosophy
Every chart in the dashboard was chosen to answer a specific business question using the most honest, legible visual encoding. Charts were not added for decoration — each must earn its space by reducing ambiguity or revealing an insight that text alone cannot.

The colour palette uses a single primary blue (#1F4E79 / #2E75B6) for neutral data, green for positive/profit, orange for caution, and red only for losses or risk. This semantic colour system allows the viewer to read the dashboard emotionally before reading labels.

---

## Chart 1: KPI Cards — Total Sales, Total Profit, Avg Margin, Return Rate

**Question answered:** What is the overall health of the business right now?

**Why appropriate:** KPI cards deliver the most important numbers in under 2 seconds. They require no decoding and set expectations before the viewer looks at any detail chart. Using them as a header row gives every other chart a reference point.

**Design applied:** Large font for the value, small font for the label. Semantic colours (green for positive, orange for warning). No borders, no unnecessary decoration.

**Mistake avoided:** Not including too many KPIs. Four numbers can be absorbed instantly; eight cannot. Only genuinely top-line metrics are shown here.

---

## Chart 2: Line Chart — Monthly Sales Trend

**Question answered:** How are sales changing over time? Is growth accelerating, decelerating, or flat?

**Why appropriate:** A line chart is the standard for continuous time-series data. It makes the direction, rate, and seasonality of change immediately visible. A bar chart would work but produces more visual noise for monthly data across 24 periods.

**Fields used:** X-axis = order_date (monthly), Y-axis = SUM(sales), filled area under line to emphasise magnitude.

**Design applied:** Light fill under the line to show cumulative scale without obscuring data. Gridlines on y-axis only to reduce noise.

**Mistake avoided:** Not starting the y-axis at zero would exaggerate month-to-month variation. The axis starts at zero.

---

## Chart 3: Grouped Bar Chart — Regional Sales vs Profit

**Question answered:** Which region contributes most to sales and profit? Do high-sales regions also have high profit?

**Why appropriate:** A grouped bar chart allows direct comparison of two related metrics (sales and profit) side by side across a small number of categories (4 regions). A stacked bar would make the profit share visually unclear.

**Fields used:** X-axis = region, Y-axis = ₹M, two bars per region coloured blue (sales) and green (profit).

**Design applied:** Sorted by sales descending to make ranking instantly readable. Labels on the bars.

**Mistake avoided:** Not using a map here — a state-level map would be appropriate for sub-regional analysis, but at regional level (only 4 categories), a bar chart is more legible than a 4-colour choropleth.

---

## Chart 4: Horizontal Bar Chart — Sub-Category Profit

**Question answered:** Which product sub-categories are making money and which are losing it?

**Why appropriate:** A horizontal bar chart handles long category names better than a vertical one and allows easy comparison of magnitudes. The diverging colour encoding (red for negative, green for positive) makes profitable and loss-making sub-categories immediately distinguishable — more honest than using a single colour.

**Fields used:** Y-axis = sub_category (sorted by profit), X-axis = SUM(profit), colour = Profit Flag (red/green).

**Design applied:** Sorted ascending so losses appear at the top, making the problem visible first. Zero reference line drawn.

**Mistake avoided:** Not using a pie chart here — pies cannot show negative values and are poor for comparing 17 categories.

---

## Chart 5: Pie Chart — Sales by Customer Segment

**Question answered:** What share of sales comes from each customer segment?

**Why appropriate:** A pie chart is appropriate here because there are only 3 segments (Consumer, Corporate, Home Office) and the question is specifically about proportional share, not absolute comparison. With 3 slices, the pie is not misleading.

**Fields used:** Slices = customer_segment, size = SUM(sales), labels with percentage.

**Design applied:** Three distinct colours from the palette. Percentage labels on slices to avoid requiring mental calculation.

**Mistake avoided:** Not using a pie for sub-category analysis (17 categories) — this would be unreadable. Reserved for the one view where it is genuinely appropriate.

---

## Chart 6: Scatter Plot — Discount Rate vs Profit

**Question answered:** Does offering higher discounts hurt profitability? Where is the tipping point?

**Why appropriate:** A scatter plot is the only chart type that can show the relationship between two continuous variables (discount rate and profit) across thousands of individual orders simultaneously. No aggregation is applied — each point is a real order, making the pattern honest and granular.

**Fields used:** X-axis = discount, Y-axis = profit (₹K), colour = Profit Flag (red = loss, blue = profitable), sample of 600 orders for readability.

**Design applied:** Horizontal reference line at profit = 0 to clearly demarcate the loss zone. Transparency (alpha = 0.4) to show density without overplotting.

**Mistake avoided:** Not using a line chart — fitting a line through this data would imply a smooth predictive relationship that doesn't exist at the order level. The scatter is more honest.

---

## Chart 7: Bar Chart — Avg Delivery Days by Ship Mode

**Question answered:** Does the shipping mode chosen actually result in faster delivery?

**Why appropriate:** A bar chart comparing averages across 4 categories (ship modes) is the simplest, most readable format for this comparison. A box plot would show distribution better but is less accessible for a leadership audience.

**Fields used:** X-axis = ship_mode, Y-axis = AVG(delivery_days), colour-coded by ship mode.

**Design applied:** Value labels on top of bars for precision. Sorted by expected speed (Same Day → Standard) to tell the story of expectation vs. reality.

**Mistake avoided:** Not omitting the y-axis scale — even with labels on bars, a proper axis ensures the chart is honest about the baseline.

---

## Chart 8: Bar Chart — Return Rate by Category

**Question answered:** Which product categories generate the most returns? Is there a return risk concentration?

**Why appropriate:** With only 3 categories, a bar chart is the most legible format. A more complex chart type would obscure a simple comparison.

**Fields used:** X-axis = category, Y-axis = Return Rate (%), colour-coded by category.

**Design applied:** Percentage labels above bars. Consistent colour scheme with other category charts for cross-chart readability.

**Mistake avoided:** Not showing raw return counts instead of rates — absolute counts would be biased toward the highest-volume category (Technology) without showing the rate.

---

## Chart 9: Heat Map — Segment × Region and Region × Category Profit Margin

**Question answered:** Where do segment, region, and category intersect to create the best and worst profit outcomes?

**Why appropriate:** A heat map efficiently encodes a 2-dimensional matrix of values using colour. It allows leadership to spot hot spots (high margin) and cold spots (low margin) across combinations that would require many individual charts otherwise.

**Fields used:** Rows = region/segment, columns = category/region, colour = profit margin % (Red-Yellow-Green scale).

**Design applied:** Cell values shown in text for precision. Diverging colour scale centred at 0% to immediately flag loss-making cells.

**Mistake avoided:** Not using a 3D chart — 3D charts distort relative magnitudes and are never appropriate in business analytics.
