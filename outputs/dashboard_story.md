# Dashboard Story — Executive Sales Performance
**Audience:** Retail Leadership Team  
**Period Covered:** January 2024 – December 2025  
**Prepared by:** Business Analytics Function

---

## Executive Summary

Across 4,200 orders and ₹217B in total sales over two years, the business is growing, profitable at a headline level, and driven overwhelmingly by a single category. Monthly sales have risen 61% from the start of 2024 to end of 2025. However, beneath this headline growth lies a concentration risk (84% of profit from Technology), a pricing discipline problem (loss-making orders at high discount rates), and an operational gap (premium shipping SLAs not consistently met).

The dashboard tells three interconnected stories: **where the growth is coming from, where the risk is hiding, and where the next opportunity lies**.

---

## What Is Performing Well

### 1. Technology Is a Powerhouse
Technology generates ₹153.9B in sales at an 18.2% profit margin — nearly three times the margin of Furniture. The South and North regions are the primary drivers of Technology revenue. This category is the engine of the business and should be protected at all costs.

### 2. South Region Is a Model Market
The South region outperforms all others on both sales volume (₹64.7B) and margin. It demonstrates that the business model works when properly executed. South's performance should be benchmarked and its playbook exported to underperforming regions, particularly East.

### 3. Overall Sales Growth Is Consistent
The monthly sales trend is on a clear upward trajectory with no reversal. Q4 seasonality is strong and repeating, suggesting the business is building brand equity and repeat purchasing behaviour. This is a healthy foundation.

---

## What Is Underperforming

### 1. Furniture Has a Structural Margin Problem
Furniture generates ₹51.6B in sales — a significant revenue line — but only 6.9% profit margin. Within Furniture, the Tables sub-category is loss-making. This means leadership is deploying capital, logistics capacity, and customer service resources on a category that barely covers its costs.

### 2. East Region Is Leaving Value on the Table
East is the weakest region despite having comparable infrastructure to West. The gap versus South (~₹15.8B in total sales) is not explained by obvious structural differences in the data. This is an execution problem, not a market problem.

### 3. Discount Rates Are Too High on Some Orders
Orders with 30%+ discounts are reliably loss-making. These are not rare — they appear consistently in the scatter plot across multiple categories and segments. The current discount governance model is allowing value destruction at scale.

---

## What Risks Are Visible

### Risk 1: Category Concentration
84% of profit from Technology is an existential concentration risk. Any margin compression from new competition, import cost increases, or a product recall would have a disproportionate impact on total profitability.

### Risk 2: Return Rate in Technology
Technology has the highest return rate (~5.2%). Given its high sales value, each return costs more to process and erodes a larger absolute profit. If return rates increase, Technology's margin advantage narrows quickly.

### Risk 3: Premium Shipping SLA Gaps
Some "Same Day" orders show delivery times of 2–3 days in the data. Customers paying a premium for speed and not receiving it will reduce satisfaction scores, increase churn, and generate complaints — all costs that don't appear in this dashboard but are real.

### Risk 4: Profitable-but-Fragile Profitability
The overall profit margin of 15.3% looks healthy, but it is supported almost entirely by Technology. Strip out Technology and the business runs at approximately 6% margin — barely enough to absorb unexpected cost increases.

---

## What Opportunities Are Visible

### Opportunity 1: Grow East to South-Level Performance
If East matched South's sales per region, it would add approximately ₹15.8B in annual revenue. Even a 50% improvement would be a meaningful uplift. Understanding what South does differently is the first step.

### Opportunity 2: Fix Furniture Margins
A 3-percentage-point improvement in Furniture margins (from 6.9% to 9.9%) would add approximately ₹1.5M to annual profit — a 4.5% improvement in total profitability without acquiring a single new customer.

### Opportunity 3: Reduce Loss-Making Discounting
Eliminating orders with >25% discounts (or requiring them to be margin-positive) would reduce revenue slightly but improve total profit disproportionately, since these orders currently generate losses.

### Opportunity 4: Leverage Campaign Channels More Precisely
Campaign channel data shows variation in order volume across Organic, Paid, Email, Referral, and Social. If Paid and Email channels drive higher-margin orders or lower return rates, reallocating marketing budget toward them is a quick win.

---

## Recommended Business Actions

1. **Protect Technology margins** — cap discounts in the Technology category at 20% without CFO approval.
2. **Commission a Furniture strategic review** — assess whether to exit Tables, restructure supplier pricing, or raise RRP.
3. **Launch an East Region improvement programme** — send South's top-performing playbook to East leadership.
4. **Audit premium shipping SLAs** — identify whether the delivery_days data reflects actual customer receipt or only dispatch.
5. **Introduce margin-based discount authorisation** — no discount above 20% on an order that would result in negative profit.
6. **Set return rate targets** — 4.5% overall and sub-4% for Technology within 12 months.

---

## Limitations of This Dashboard

- **No customer lifetime value:** The dashboard shows per-order metrics. A customer who returns frequently might still have high long-term value. LTV analysis requires transaction history beyond this dataset.
- **No cost breakdown:** Profit is taken at face value from the data. Whether it includes fulfilment, warehousing, and return costs is unclear.
- **Campaign channel has 24 null values** — these orders cannot be attributed to a channel and are excluded from channel analysis.
- **Customer rating has 32 nulls** — satisfaction analysis is based on 4,168 rather than 4,200 orders.
- **No competitive data:** Regional performance differences may be partly explained by local competitive dynamics not visible here.
- **Correlation ≠ Causation:** The discount vs profit scatter shows a relationship, but fixing discounts alone may not recover all the predicted profit if other factors are at play.

---

## Suggested Next Analysis

1. **Customer LTV segmentation** — identify high-LTV customers and their order patterns to inform loyalty strategy.
2. **Return root-cause analysis** — link return_flag to product_name to identify which specific SKUs drive returns.
3. **Shipping cost modelling** — estimate the margin impact of upgrading all Standard Class orders to First Class for high-value customers.
4. **Discount elasticity study** — use historical data to model whether removing discounts in certain categories reduces volume or not.
5. **State-level deep dive** — within the South region, identify the top 3 states driving outperformance and assess replicability in East.
