# Sales Performance Analysis Dashboard — Power BI

An end-to-end Power BI report that turns transactional retail sales data into decision-ready views of revenue, product performance, promotion impact, and year-on-year growth. Built on a star-schema model with DAX measures, interactive slicers, and a consistent report theme across all pages.

**Tools:** Power BI Desktop · Power Query · DAX · Excel
**Data:** `Store-Data.xlsx` (transactions, 2020–2023) · **Report:** `Sales_Performance_Analysis_Dashboard.pbix`

---

## Dashboard Pages

| Page | Purpose | Key visuals |
|------|---------|-------------|
| **1. Executive Sales Dashboard** | One-page view of overall performance | Net sales by city (map), total orders, discount by promotion, profit vs net sales, monthly net sales trend |
| **2. Product Performance** | Which products drive — and drag — the business | Top 4 / Bottom 4 products by sales, quantity, and profit |
| **3. Sales Comparison** | Year-on-year growth | Total sales, profit, and quantity sold: 2022 vs 2023 |
| **4. Transaction Explorer** | Row-level audit and drill-down | Filterable transaction table with customer, product, and promotion slicers |

### 1. Executive Sales Dashboard
![Executive Sales Dashboard](screenshots/01-executive-sales-dashboard.jpg)

### 2. Product Performance
![Product Performance](screenshots/02-product-performance.jpg)

### 3. Sales Comparison (2022 vs 2023)
![Sales Comparison](screenshots/03-sales-comparison.jpg)

### 4. Transaction Explorer
![Transaction Explorer](screenshots/04-transaction-explorer.jpg)

---

## Key Findings

- **Scale:** 3.51K orders in the dataset, with total net sales of about 122M across the full period.
- **Growth:** Net sales grew from 28.6M in 2022 to 32.3M in 2023 (**+12.9%**). Profit grew at the same rate (2.86M → 3.23M), while quantity sold rose from 1,741 to 1,913 units (**+9.9%**) — growth came from both higher volume and higher value per order.
- **Revenue concentration:** The top 4 products are all premium electronics — Apple iPhone 14 (21M), Apple MacBook Air (20M), Sony Bravia 55" TV (19M), and Samsung Galaxy S21 (15M). Together they contribute far more than the entire bottom tail: the weakest product, Colgate Toothpaste, contributes only 21K.
- **Volume vs value:** Raymond Suit (274 units) and Zara Casual Shirt (269 units) rank near the top by quantity but do not appear in the top 4 by sales — apparel moves units, electronics move revenue.
- **Seasonality:** Monthly net sales peak in October–November (festive season, ~12–13M) and dip in March–May and December (~8.5M). Inventory and promotion planning should be weighted toward the festive quarter.
- **Promotions:** Weekend Flash Sale and Clearance Sale account for most of the discount given; Summer Sale contributes comparatively little. Discount depth should be reviewed against the incremental volume each promotion actually drives.

---

## Data Model

Star schema, modelled in Power BI:

```
                 Dim Customers
                      │
Dim Product ───── Fact Table ───── Dim Promotion
                      │
                  Date Table
```

- **Fact Table** — one row per transaction: order, customer, product, promotion, date, units, price, discount, net sales, profit.
- **Dim Customers / Dim Product / Dim Promotion** — descriptive attributes for slicing and grouping.
- **Date Table** — calendar dimension enabling month and year analysis and the period-comparison measures.

### Measures (DAX)

- `Total Orders` — order count for the KPI card.
- `Sales 2022` / `Sales 2023`, `Profit 2022` / `Profit 2023`, `Quantity 2022` / `Quantity 2023` — period measures driven by the two date slicers on the comparison page, so any two periods can be compared without editing the report.

---

## Design Decisions

- **One theme, every page:** a custom Power BI theme (navy/teal palette, Segoe UI) plus a soft grey-blue canvas so cards read as distinct panels instead of blending into a white page.
- **Honest axes:** the monthly trend axis starts at zero, so seasonal swings are shown at their true size rather than exaggerated.
- **Linear interpolation** on the trend line — smooth curves invent values between months that do not exist in the data.
- **Top 4 / Bottom 4** instead of Top 5: every bar is visible without scrolling, which matters when the report is read as screenshots or in print.
- **2022 vs 2023 comparison:** 2024 contains almost no transactions in the source data, so the comparison uses the two most recent complete years.

---

## Repository Structure

```
sales-performance-analysis-dashboard/
│
├── screenshots/
│   ├── 01-executive-sales-dashboard.jpg
│   ├── 02-product-performance.jpg
│   ├── 03-sales-comparison.jpg
│   └── 04-transaction-explorer.jpg
├── Sales_Performance_Analysis_Dashboard.pbix
├── Store-Data.xlsx
├── Project-Requirements.pptx
└── README.md
```

| File | Description |
|------|-------------|
| `Sales_Performance_Analysis_Dashboard.pbix` | Interactive Power BI report |
| `Store-Data.xlsx` | Source sales dataset |
| `Project-Requirements.pptx` | Business requirements and project objectives |
| `screenshots/` | One screenshot per report page |

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/satyam-katara/sales-performance-analysis-dashboard.git
   ```
2. Keep `Store-Data.xlsx` in the same folder as the `.pbix` file.
3. Open `Sales_Performance_Analysis_Dashboard.pbix` in **Power BI Desktop**.
4. If Power BI reports a missing data-source path on refresh, go to **Home → Transform data → Data source settings → Change Source** and point it to the `Store-Data.xlsx` in your cloned folder. Refresh will then run normally.
5. Use the slicers on each page to filter by date, customer, product, and promotion.

---

## Limitations and Next Steps

- Profit in the source data is a fixed proportion of net sales, so margin analysis by product or promotion is not meaningful with this dataset; a cost column would be needed for true profitability work.
- 2024 is effectively empty in the source data and is excluded from period comparisons.
- Planned: add KPI cards with period context (vs previous year), a promotion ROI view (discount given vs incremental sales), and customer repeat-purchase analysis.

---

## Author

**Satyam Katara** — Aspiring Data Analyst
Final-year B.Tech, CSE (Data Science specialisation), HCST Mathura.

- GitHub: https://github.com/satyam-katara
- LinkedIn: https://www.linkedin.com/in/satyamkatara/
- Portfolio: https://satyam-katara-portfolio.vercel.app

## License

This project is intended for educational, portfolio, and demonstration purposes.
