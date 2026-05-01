# Superstore Dashboard (Sales & Profitability Analytics)

> An interactive Power BI dashboard analyzing retail sales performance, profitability, sub-category trends, and customer-level order details.

---

## Dashboard Preview

| Sales Overview | Profitability Analysis | Sub-Category Details |
|:-:|:-:|:-:|
| ![Sales Overview](Superstore-Analytics/overview.png) | ![Profitability Analysis](Superstore-Analytics/profitability-analysis.png) | ![Sub-Category Details](Superstore-Analytics/drillthrough-category.png) |

---

## Project Overview

This project delivers a comprehensive retail analytics solution for a **US-based Superstore**, covering sales performance, profit margins, sub-category profitability, and customer order details across 2014–2018. The dashboard enables business users to drill through data from high-level KPIs down to individual customer transactions.

All data modeling, relationships, and calculations were done entirely within **Power BI Desktop** using **DAX measures** — no external SQL Server or ETL pipeline required.

### Key Business Questions Answered
- What are the overall sales, profit, and order counts across years?
- Which product categories and sub-categories drive the most revenue?
- Which sub-categories are profitable vs loss-making?
- How do sales and profit trend across months?
- Which customer segments and regions contribute the most?
- Which individual customers and orders are most valuable?

---

## Dashboard Pages & Insights

### 1. Sales Overview

#### KPI Summary
| Metric | Value |
|--------|-------|
| Total Sales | **$2.3 Million** |
| Total Profit | **$286.41K** |
| Order Count | **5,009** |
| Profit Margin | **12.47%** |

#### Key Findings

**Category vs Sales**
| Category | Total Sales |
|----------|------------|
| Technology | $0.84M |
| Furniture | $0.74M |
| Office Supplies | $0.72M |

> **Insight:** Technology leads in sales at 36.6% of total revenue, closely followed by Furniture (32.2%) and Office Supplies (31.3%). The near-equal split suggests a well-diversified product portfolio with no over-reliance on a single category.

**Top 5 Sub-Categories by Sales**
| Rank | Sub-Category | Sales |
|------|-------------|-------|
| 1 | Phones | $0.33M |
| 2 | Chairs | $0.33M |
| 3 | Storage | $0.22M |
| 4 | Tables | $0.21M |
| 5 | Binders | $0.20M |

> **Insight:** Phones and Chairs are tied at the top ($0.33M each), making them the flagship revenue drivers. Combined, the top 5 sub-categories account for over $1.29M — more than half of total revenue.

**Sales by Customer Segment**
| Segment | Sales | Share |
|---------|-------|-------|
| Consumer | $661.38K | 51.17% |
| Corporate | $392.52K | 30.37% |
| Home Office | $238.5K | 18.45% |

> **Insight:** Consumer segment drives over half of all sales (51.17%). Corporate at 30.37% is significant — B2B growth could be a high-value focus area given typically larger order sizes.

**Category vs Sales Trend (Monthly)**
- Sales and profit trend downward from November (~$0.4M) toward February (~$0.1M)
- Peak sales occur in **November–December** (holiday season)
- Lowest sales in **January–February** (post-holiday dip)

> **Insight:** Strong seasonality is visible — Q4 drives the most revenue. Inventory planning and promotional campaigns should be concentrated around October–November to capitalize on peak demand.

**Filters Available**
- Order Year (2014, 2015, 2016, 2017)
- Category (Furniture, Office Supplies, Technology)
- Region
- Date range slider (1/1/2014 – 12/31/2018)

---

### 2. Profitability Analysis

#### Full Sub-Category Breakdown
| Sub-Category | Total Sales | Total Profit | Profit Margin | Total Qty | Avg Discount |
|-------------|------------|-------------|--------------|-----------|-------------|
| Labels | $12,486.31 | $5,546.25 | 44.42% | 1,400 | 0.07 |
| Paper | $78,479.21 | $34,053.57 | 43.39% | 5,178 | 0.07 |
| Envelopes | $16,476.40 | $6,964.18 | 42.27% | 906 | 0.08 |
| Copiers | $149,528.03 | $55,617.82 | 37.20% | 234 | 0.16 |
| Fasteners | $3,024.28 | $949.52 | 31.40% | 914 | 0.08 |
| Accessories | $167,380.32 | $41,936.64 | 25.05% | 2,976 | 0.08 |
| Art | $27,118.79 | $6,527.79 | 24.07% | 3,000 | 0.07 |
| Appliances | $107,532.16 | $18,138.01 | 16.87% | 1,729 | 0.17 |
| Binders | $203,412.73 | $30,221.76 | 14.86% | 5,974 | 0.37 |
| Furnishings | $91,705.16 | $13,059.14 | 14.24% | 3,563 | 0.14 |
| Phones | $330,007.05 | $44,515.73 | 13.49% | 3,289 | 0.15 |
| Storage | $223,843.61 | $21,278.83 | 9.51% | 3,158 | 0.07 |
| Chairs | $328,167.73 | $26,602.23 | 8.11% | 2,354 | 0.17 |
| Machines | $189,238.63 | $3,384.76 | 1.79% | 440 | 0.31 |
| Supplies | $46,673.54 | -$1,189.10 | -2.55% | 647 | 0.08 |
| Bookcases | $114,880.00 | -$3,472.56 | -3.02% | 868 | 0.21 |
| Tables | $206,965.53 | -$17,725.48 | -8.56% | 1,241 | 0.26 |
| **Total** | **$2,296,919.49** | **$286,409.08** | **12.47%** | **37,871** | **0.16** |

> **Insight — Top Profitable Sub-Categories:** Labels (44.42%), Paper (43.39%), and Envelopes (42.27%) have the highest profit margins despite lower sales volumes — low-cost, high-margin office supplies.

> **Insight — Loss-Making Sub-Categories:** Tables (-8.56%), Bookcases (-3.02%), and Supplies (-2.55%) are actively losing money. Tables have the worst loss at -$17,725. High average discounts (0.26) on Tables suggest over-discounting is driving the losses.

> **Insight — High Sales, Low Margin:** Chairs ($328K sales, 8.11% margin) and Phones ($330K sales, 13.49% margin) are top revenue generators but leave significant room for margin improvement.

**Sales vs Profit by Sub-Category (Bubble Chart)**
- **Copiers** — high profit relative to sales (top right cluster)
- **Phones & Chairs** — highest sales volume
- **Tables** — high sales but negative profit (bottom area)
- **Bookcases** — moderate sales, negative profit

**Profit Contribution Waterfall Chart**
- Phones, Chairs, and Storage are the biggest positive contributors to total profit
- Tables, Bookcases, and Supplies are the biggest profit drags
- Total cumulative profit reaches **$2.30M** across all sub-categories

**Sales Goal**
- Current Sales: **$307.65K** vs Goal: **$307.65K** (+0%) — exactly on target

---

### 3. Sub-Category Details (Drillthrough)

> This page is a **drillthrough page** — right-click any sub-category in the dashboard to drill through to this detailed view.

#### Shown for: Chairs (example)

#### KPI Summary (Chairs)
| Metric | Value |
|--------|-------|
| Total Sales | **$328.17K** |
| Total Profit | **$26.6K** |
| Profit Margin | **8.11%** |

**Category vs Sales Trend**
- Sales trend for Chairs shows a downward pattern from December (~$60K) toward February (~$10K)
- Mirrors the overall store seasonality — peak in Q4, low in Q1

**Customer-Level Order Detail Table**

Shows every individual order for the selected sub-category:

| Column | Description |
|--------|-------------|
| Customer Name | Individual customer |
| Order ID | Unique order reference |
| Sum of Sales | Revenue per order |
| Sum of Profit | Profit per order |
| Sum of Discount | Discount applied |

**Notable observations from Chairs drillthrough:**
- Ann Blume: $899.14 sales but **-$146.11 profit** — deep discounting hurting margins
- Anna Andreadi: $1,323.90 sales with $383.93 profit — strong 29% margin
- Anne McFarland: $1,604.90 sales with $481.47 profit — highest profit in view
- Total across all customers: $328,167.73 sales | $26,602.23 profit | $104.70 total discount

> **Insight:** Significant variance in per-customer profitability within the same sub-category suggests inconsistent discounting practices. Standardizing discount policies could meaningfully improve Chairs' overall margin from 8.11%.

---

## DAX Measures Used

All calculations were created natively in Power BI using DAX:

```
Total Sales
Total Profit
Profit Margin %
Order Count
Total Quantity
Average Discount
Total Sales by Category
Total Sales by Sub-Category
Total Profit by Sub-Category
Profit Contribution (Waterfall)
Sales Goal vs Actual
Sales by Segment
Monthly Sales & Profit Trend
```

---

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Power BI Desktop** | Data modeling, DAX measures, dashboard design |
| **DAX** | All KPI calculations, profit margin, waterfall logic |
| **Power Query (M)** | Data cleaning and transformation |
| **GitHub** | Version control and portfolio showcase |

---

## Author

**Erika Shrestha**
- Email: erikashrestha333@gmail.com
- LinkedIn: https://www.linkedin.com/in/erika-shrestha/
- GitHub: https://github.com/Erika-Shrestha/

---
