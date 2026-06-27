# Executive Sales Dashboard — Tableau Project

## Business Problem Summary
The retail leadership team requires an executive-level dashboard to monitor sales performance, profitability, customer segment behaviour, category health, shipping effectiveness, discount impact, and return patterns across regions and time periods.

---

## Dataset Description
- **File:** `data/dashboard_sales_data.xlsx`
- **Records:** 4,200 orders | **Period:** Jan 2024 – Dec 2025
- **Columns:** 20 (dimensions, measures, binary flags, date fields)
- **Nulls:** customer_rating (32), campaign_channel (24)

---

## Tableau Workbook
- **File:** `tableau/executive_dashboard.twbx`
- **Sheets:** 7 analysis worksheets + 1 executive dashboard
- **Open with:** Tableau Desktop 2023.1+

---

## Calculated Fields
| Field | Formula |
|---|---|
| Profit Margin | profit / sales |
| Cost | sales - profit |
| Avg Order Value | AVG(sales) |
| Return Rate | SUM(return_flag) / COUNT(order_id) |
| Shipping Delay Bucket | IF/THEN on delivery_days |
| Profit Flag | IF profit >= 0 THEN "Profitable" ELSE "Loss" |
| Order Year-Month | Date expression for time-series |

---

## Dashboard Components
- 4 KPI Cards, 7 charts, 2 heatmaps
- Filters: Region, Category, Segment, Ship Mode, Campaign Channel
- Dashboard actions: cross-chart filtering

---

## Key Business Insights
1. Technology drives 84% of total profit at 18.2% margin
2. Tables sub-category is loss-making — needs P&L review
3. South region outperforms all others by a wide margin
4. Discounts above 25% reliably produce loss-making orders
5. Technology has the highest return rate (~5.2%)
6. Q4 seasonality drives approximately 35% of annual revenue
7. East region underperforms South by ~₹15.8B in total sales
8. Profit concentration in one category is a strategic risk

---

## Dashboard Story Summary
Growing business (+61% over 2 years), 15.3% margin overall. Technology is the profit engine. South is the model region. Key risks: discount-driven losses, category concentration, and Technology return costs. Key opportunities: fix Furniture margins, close the East-South gap. Full story in outputs/dashboard_story.md.

---

## Assumptions & Limitations
- Profit taken at face value; may not include all fulfilment costs
- delivery_days may reflect dispatch not actual delivery
- 32 nulls in customer_rating; 24 nulls in campaign_channel excluded

---

## Screenshots Included
- screenshots/full_dashboard.png
- screenshots/sales_trend_view.png
- screenshots/regional_performance_view.png
- screenshots/category_profitability_view.png
- screenshots/filter_interaction_view.png
