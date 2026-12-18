# Corporate Financial & Margin Performance Dashboard

An interactive Power BI dashboard that tracks revenue, COGS, discounts and margins, and compares actual results against budget targets across segments, countries, product lines and quarters.

## Overview

This project models the income statement (Gross Sales → Discounts → Net Sales → COGS → Profit), measures variance against budget, and includes a what-if scenario page for forecasting profit.

**Tools:** Power BI Desktop, Power Query (M), DAX
**Dataset:** Microsoft Financial Sample (700 records, Sep 2013 to Dec 2014)

## Key Findings

- Net Sales of **$118.73M** and Profit of **$16.89M** (gross margin **14.2%**).
- Profit is **$5.21M below budget** ($22.10M): **$2.81M** from excess discounts and **$2.40M** from COGS above target.
- Discounts ran at **7.2%** of gross sales against a 5% target.
- **Enterprise is loss-making** (-3.1% margin) because COGS is 96% of gross sales.
- Small Business and Government account for about 65% of the profit shortfall.
- Profit missed budget in **all six quarters**.

## Dashboard Pages

| Page | Contents |
|---|---|
| Executive Overview | KPI cards, revenue erosion waterfall, budget-to-actual profit bridge, net sales trend, discounts by discount band |
| Segment & Country | Actual vs budget matrix, profit variance by segment and country |
| Product & Quarterly | COGS variance and cost share by product line, quarterly profit and net sales |
| Scenario Forecast | Sliders for volume, discount and COGS changes with live scenario profit |

## Dashboard Preview

### Executive Overview
![Executive Overview](images/page1_executive_overview.png)

### Segment & Country Variance
![Segment and Country Variance](images/page2_segment_country.png)

### Product & Quarterly Performance
![Product and Quarterly Performance](images/page3_product_quarterly.png)

### Scenario Forecast
![Scenario Forecast](images/page4_scenario_forecast.png)

## Data Preparation

- Loaded the `financials` Excel table through Power Query.
- Renamed ` Sales` (hidden leading space) to `Net Sales`.
- Removed Month Number, Month Name and Year; replaced with a Calendar table.
- Built Segment, Country and Product dimension tables in a star schema.
- Validated on all 700 rows: Gross Sales − Discounts = Net Sales, and Net Sales − COGS = Profit.

## Data Model

```
DimSegment ──┬── Financials ──── Calendar
             │        │
             │     DimCountry
BudgetTargets┘     DimProduct
```

`BudgetTargets` connects to `DimSegment`. The scenario parameter tables are disconnected by design.

## Key DAX Measures

```dax
Gross Profit % = DIVIDE([Profit], [Net Sales])
COGS Ratio     = DIVIDE([COGS], [Net Sales])
Segment Margin = DIVIDE([Profit], [Net Sales])
Profit Variance = [Profit] - [Budget Profit]
Scenario Profit = [Scenario Net Sales] - [Scenario COGS]
```

## Budget Assumptions

The dataset has no budget, so a policy-target budget was created:

| Segment | Target discount (% of gross) | Target COGS (% of gross) |
|---|---|---|
| Channel Partners | 5% | 25% |
| Enterprise | 5% | 90% |
| Government | 5% | 72% |
| Midmarket | 5% | 66% |
| Small Business | 5% | 82% |

These targets are illustrative assumptions. Budget gross sales are set equal to actual, so variances reflect discount discipline and cost efficiency, not volume or price.

## Limitations

- Budget is assumed, not an approved company budget.
- No operating expenses in the data, so Gross Profit % stands in for operating margin.
- No cost-center field; COGS by product line is used as the manufacturing cost view.
- 2013 Q3 contains September only.

## Recommendations

1. Enforce the 5% discount cap, especially on high-discount deals.
2. Restructure Enterprise pricing and costs (about 3 points of COGS reduction reaches break-even).
3. Recover margin in Small Business and Government.
4. Review Paseo manufacturing costs.
5. Replace assumed targets with approved budgets and operating expenses.

## Repository Contents

```
├── financial_sample.xlsx            # Source dataset
├── Financial_KPI_Dashboard.pbix     # Power BI report
├── Financial_KPI_Dashboard.pdf      # Exported dashboard pages
├── Executive_Report                 # Written report
└── README.md
```

## Prepared by
**Muoghalu Ukamaka Christiana**

Data Analytics & Power BI Intern, Datheon
