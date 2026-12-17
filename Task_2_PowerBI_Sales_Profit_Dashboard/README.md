# Superstore Executive Sales & Profit Dashboard

An interactive, two-page Power BI dashboard that turns raw Superstore sales records into an executive view of sales, profit, margin and order performance, with a second page that shows exactly where profit is made and lost.

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/Language-DAX-3859C3)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query-112C85)

## Project Overview

**Goal:** Transform raw sales records into an interactive executive dashboard with KPI scorecards, dynamic date slicers, regional performance treemaps and product profitability views.

**What this project covers**

- Cleaning the raw CSV in Power Query (removing 806 blank rows, fixing data types).
- Modelling the data as a **star schema**: `Fact Orders`, `Dim Customers`, `Dim Products`, `Dim Date`.
- Writing DAX measures for sales, profit, margin and year-over-year growth.
- Building an executive summary page and a profit analysis page with synced slicers.
- Turning the findings into practical, data-backed business recommendations.

---

## Dashboard Preview

| Executive Summary | Profit Analysis |
|---|---|
| ![Executive Dashboard](Page1_Executive_Dashboard.png) | ![Profit Analysis](Page2_Profit_Analysis.png) |

---

## Key Insights

| Metric | Value |
|---|---|
| Total Sales | **$2.30M** |
| Total Profit | **$286K** |
| Profit Margin | **12.5%** |
| Total Orders | **5,009** |
| Period covered | Jan 2015 to Dec 2018 |

- **Growth:** Sales grew 20.4% in 2018 and profit grew 14.2%, though margin slipped slightly from 13.4% to 12.7%.
- **Discounts drive losses:** Orders with no discount earn a 29.5% margin. Orders discounted above 20% lose money, and those above 50% lose more than they sell for (about -119% margin).
- **Loss-making orders:** About 18.7% of order lines lose money, totalling roughly **$156K**.
- **Weak sub-categories:** Tables, Bookcases and Supplies are the only sub-categories with negative profit.
- **Regions:** West has the best margin (14.9%). Central is the weakest (7.9%) and gives an average discount of 24%, against 13% elsewhere.
- **Categories:** Technology and Office Supplies earn about 17% margin. Furniture earns only 2.5%.

---

## Dataset

- **File:** `superstore_sales.csv`
- **Rows:** 10,800 raw rows, 9,994 valid order lines after removing blank rows
- **Fields:** order and ship dates, customer and segment, geography (country, region, state, city, postal code), product (category, sub-category, name), Sales, Quantity, Discount, Profit
- **Source:** [Datheon Superstore dataset](https://www.datheon.in/datasets/superstore_sales.csv)

### Cleaning steps (Power Query)

| Issue | Action |
|---|---|
| 806 completely blank rows | Removed |
| Mixed or text data types | Set explicit types for dates, decimals and whole numbers |
| Some Product IDs map to several product names | Created a surrogate `ProductKey` |
| Customer and product attributes repeated on every fact row | Moved to dimension tables and removed from the fact table |

---

## Data Model

The model follows a star schema, so every slicer filters the facts through one clear path.

| Table | Type | Contents |
|---|---|---|
| `Fact Orders` | Fact | Keys, Sales, Quantity, Discount, Profit, dates, region |
| `Dim Customers` | Dimension | Customer ID, name, segment |
| `Dim Products` | Dimension | ProductKey, product ID, name, category, sub-category |
| `Dim Date` | Dimension | Calendar table, marked as the date table |

All relationships are one-to-many with single-direction filtering. `Dim Date[Date]` relates to `Fact Orders[Order Date]`, and Auto date/time is turned off.

---

## DAX Measures

```DAX
Total Sales = SUM('Fact Orders'[Sales])

Total Profit = SUM('Fact Orders'[Profit])

Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0)

Total Orders = DISTINCTCOUNT('Fact Orders'[Order ID])

Total Quantity = SUM('Fact Orders'[Quantity])

Previous Year Sales =
CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Dim Date'[Date]))

YoY Sales Growth % =
VAR PY = [Previous Year Sales]
RETURN IF(ISBLANK(PY), BLANK(), DIVIDE([Total Sales] - PY, PY))
```

**Profit Analysis page measures**

```DAX
Previous Year Profit =
CALCULATE([Total Profit], SAMEPERIODLASTYEAR('Dim Date'[Date]))

Profit YoY Growth % =
VAR PY = [Previous Year Profit]
RETURN IF(ISBLANK(PY), BLANK(), DIVIDE([Total Profit] - PY, PY))

Loss-Making Lines % =
DIVIDE(
    CALCULATE(COUNTROWS('Fact Orders'), 'Fact Orders'[Profit] < 0),
    COUNTROWS('Fact Orders')
)

Avg Discount % = AVERAGE('Fact Orders'[Discount])
```

---

## Dashboard Pages

### Page 1: Executive Summary

- KPI cards: Total Sales, Total Profit, Profit Margin %, Total Orders (with YoY growth)
- Monthly sales trend
- Treemaps: sales by region, category and sub-category
- Slicers: date range, region, category

### Page 2: Profit Analysis

- KPI cards: Total Profit, Profit Margin %, Profit YoY %, Loss-Making Lines %, Avg Discount %
- Profit by sub-category (losses highlighted in red)
- Top 10 and bottom 10 products by profit
- Profit matrix: Region × Category
- Profit margin by discount band
- Slicers synced with Page 1

---

## Business Recommendations

1. **Cap discounts at 20%.** Orders above 20% lost $135K, nearly half of total profit. Require manager approval for anything higher.
2. **Apply the cap to the Central region first.** Reaching the company margin of 12.5% would add about $23K.
3. **Keep selling Tables and Bookcases, but stop deep discounts.** Both make a profit at 20% off or less.
4. **Raise Supplies prices by about 5%.** They lose money even with low discounts, so the price is too low.
5. **Stop selling or reprice the 10 worst products.**
6. **Promote Technology and Office Supplies**, which earn about 17% margin, and use West region pricing as the model.
7. **Set a 15% margin target** and track Profit Margin % and Loss-Making Lines % every month.

> Dollar impacts are estimates based on comparing profit above and below the 20% discount line. They assume the same orders would still happen at a lower discount.

---

## Repository Structure

```
├── Superstore_sales_clean.pbix       # Power BI report (model, DAX, visuals)
├── data/
│   └── superstore_sales.csv          # Raw dataset
├── reports/
│   └── Superstore_Executive_Dashboard_Report.pdf
├── docs/
│   └── Project_Report.docx           # Full written project report
├── images/
│   ├── page1_executive_summary.png
│   └── page2_profit_analysis.png
└── README.md
```

---

## How to Use

1. Clone or download this repository.
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
3. Open `Superstore_sales_clean.pbix`.
4. If Power BI asks for the data source, point it to `data/superstore_sales.csv` (Home → Transform data → Data source settings).
5. Use the date, region and category slicers to explore. Selections carry across both pages.

**To export your own PDF:** File → Export → Export to PDF.

---

## Tools Used

- **Power BI Desktop**: report design and interactivity
- **Power Query**: data cleaning and shaping
- **DAX**: measures and time intelligence

---

## Prepared by

**Muoghalu Ukamaka Christiana**

Data Analytics & Power BI Intern, Datheon
