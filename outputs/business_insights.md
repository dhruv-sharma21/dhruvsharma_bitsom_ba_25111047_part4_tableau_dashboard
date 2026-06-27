# Business Insights — Executive Sales Dashboard

## Dataset Overview
- **4,200 orders** across 2 years (Jan 2024 – Dec 2025)
- **Total Sales:** ₹217.0B | **Total Profit:** ₹33.3M | **Avg Profit Margin:** 15.3%
- **Return Rate:** 4.5% | **Regions:** North, South, East, West | **Categories:** 3 | **Sub-categories:** 17

---

## Calculated Fields Created
| Field | Formula | Purpose |
|---|---|---|
| Profit Margin | `[profit] / [sales]` | Measures profitability efficiency per order |
| Cost | `[sales] - [profit]` | Reveals cost of goods/delivery per transaction |
| Avg Order Value | `AVG([sales])` | Benchmarks transaction size by segment/region |
| Return Rate | `SUM([return_flag]) / COUNT([order_id])` | Tracks return risk by dimension |
| Shipping Delay Bucket | IF/THEN on `[delivery_days]` | Groups delivery into Same Day, Fast, Standard, Slow |
| Profit Flag | IF `[profit] >= 0` THEN "Profitable" ELSE "Loss" | Enables filter on loss-making orders |
| Order Year-Month | Date expression | Enables time-series trend views |

---

## Insight 1 — Sales Trend: Strong Growth with Seasonal Peaks
**Observation:** Monthly sales show an upward trend from ₹7.5B in Jan 2024 to ₹12.1B by Dec 2025, with noticeable peaks in Q4 (Oct–Dec) both years.

**Data Evidence:** The Q4 2025 peak (~₹12.1B) is approximately 61% higher than the Jan 2024 baseline.

**Business Interpretation:** Seasonal demand in Q4 — likely driven by holiday purchasing and corporate year-end spending — is material and growing.

**Recommended Action:** Pre-position inventory and marketing budgets for Q4 by September each year. Explore whether off-peak promotional campaigns can reduce the trough in Q1–Q2.

---

## Insight 2 — Regional Performance: South Dominates, East Underperforms
**Observation:** The South region generates the highest total sales (₹64.7B) and profit, while East and West are broadly similar at ~₹49B each. North is mid-table at ₹54.6B.

**Data Evidence:** South's sales are 32% higher than East's (₹64.7B vs ₹48.9B). South also has the highest profit margin among regions.

**Business Interpretation:** The South region has structural advantages — possibly higher population density, a stronger corporate customer base, or better store/partner coverage.

**Recommended Action:** Study what the South region is doing differently (product mix, pricing, team structure) and replicate best practices in East. Review East for underperforming stores or territories.

---

## Insight 3 — Category Profitability: Technology Drives 84% of Total Profit
**Observation:** Technology generates ₹153.9B in sales and ₹28.0M in profit — by far the largest contribution. Furniture generates ₹51.6B in sales but only ₹3.6M in profit (7% margin). Office Supplies is the smallest category.

**Data Evidence:** Technology's profit share (84% of total) dwarfs its sales share (71%). Furniture's margin (6.9%) is less than half of Technology's (18.2%).

**Business Interpretation:** The business is highly dependent on Technology. Furniture is a high-revenue but low-margin category — it may be consuming disproportionate warehousing, delivery, and return costs.

**Recommended Action:** Investigate Furniture's cost structure. Consider de-prioritising low-margin Furniture SKUs. Protect Technology margins — watch for discount creep in this category.

---

## Insight 4 — Sub-Category Risk: Tables Are Generating Losses
**Observation:** The Tables sub-category shows negative profit in the dataset, making it the only loss-making sub-category.

**Data Evidence:** Tables profit is negative despite meaningful sales volume, suggesting high discounting, high return rates, or high fulfilment costs.

**Business Interpretation:** Tables as a product line may be value-destructive. The negative margin could be driven by aggressive discounting to compete or by high return/damage rates for a large, difficult-to-ship item.

**Recommended Action:** Conduct a Tables-specific P&L review. Consider whether to exit the category, raise prices, or tighten discount authorisation for Tables.

---

## Insight 5 — Discount Impact: Higher Discounts Reliably Destroy Profit
**Observation:** The scatter plot of discount rate vs profit shows a clear downward trend — orders with discounts above 25% are almost universally unprofitable (red points).

**Data Evidence:** At 0% discount, orders cluster in positive profit territory. At 30–35% discount, the majority of orders are loss-making.

**Business Interpretation:** Discounting is being applied at levels that make individual orders unprofitable. This may reflect a misaligned incentive structure for sales teams.

**Recommended Action:** Set a maximum discount threshold of 20% without senior approval. Build a discount authorisation workflow. Track discount rate alongside margin in sales team scorecards.

---

## Insight 6 — Shipping Performance: Same Day Shipping Has Longest Avg Delivery
**Observation:** Counter-intuitively, "Same Day" ship mode does not always result in the fastest delivery. Standard Class averages 4.5 days but is used for the majority of orders.

**Data Evidence:** Delivery days distribution across ship modes shows overlap — some Same Day shipments still take 2–3 days in delivery data.

**Business Interpretation:** Either the "Same Day" classification reflects dispatch, not delivery, or there are fulfilment failures in premium shipping. Customers paying for premium shipping but not receiving it is a satisfaction and trust risk.

**Recommended Action:** Audit the definition of delivery_days vs. ship_date. Investigate whether Same Day shipping SLAs are being met. Consider refund/credit policies for SLA breaches.

---

## Insight 7 — Return Patterns: Technology Has the Highest Return Rate
**Observation:** Technology products have a higher return rate than Furniture or Office Supplies.

**Data Evidence:** Technology return rate ~5.2% vs Furniture ~4.1% and Office Supplies ~3.8%.

**Business Interpretation:** Technology returns may be driven by product defects, compatibility issues, or impulse purchases that don't meet customer expectations. Each return erodes the margin on the original sale and incurs reverse-logistics cost.

**Recommended Action:** Analyse which Technology sub-categories (Phones, Copiers, Accessories) drive the most returns. Add product compatibility information at the point of sale. Consider a restocking fee for non-defective Technology returns.

---

## Insight 8 — Business Risk: Profit Concentration in One Category
**Observation:** 84% of total profit comes from Technology. If technology margins compress (due to increased competition, supplier cost increases, or heavy discounting), the entire business profitability is at risk.

**Data Evidence:** Technology profit: ₹28.0M. Total profit: ₹33.3M. Furniture + Office Supplies combined: ₹5.3M.

**Business Interpretation:** The business has significant category concentration risk. A 5% decline in Technology profit margin would reduce total profit by approximately 14%.

**Recommended Action:** Set a strategic objective to grow Furniture and Office Supplies profit margins to above 10% within 18 months. Explore higher-margin product lines within these categories. Protect Technology by monitoring competitor pricing quarterly.
