# Customer Cohort & Churn Analytics

Analysis of customer retention behaviour in the IBM Telco Customer Churn dataset, built as Task 3 of the Datheon internship. The project segments customers by tenure cohort, contract type, payment method and monthly charges, then measures retention, churn probability and high-risk segments.

## Objective

Understand who churns, when they churn, and why, in order to support strategic retention recommendations.

1. Calculate the baseline churn rate (churned customers ÷ total customers).
2. Segment customers by tenure cohort, contract, payment method and monthly charges.
3. Build cohort retention matrices and retention curves.
4. Quantify churn probability for each segment.
5. Identify high-risk segments (for example, Fiber optic customers without tech support).
6. Visualise churn by service tier with heatmaps.

## Dataset

- **Source:** IBM Telco Customer Churn sample dataset
- **Size:** 7,043 customers, 21 columns
- **Target:** `Churn` (Yes/No)
- **Data quality:** no missing values and no duplicates. `TotalCharges` was stored as text with 11 blank values (customers with tenure 0), which were set to 0.

## Tools

- **Excel:** data preparation, helper columns and PivotTables
- **Python:** Pandas, NumPy, Plotly (cleaning, EDA, cohort retention and heatmaps)
- **Power BI Desktop:** three-page interactive dashboard

## Repository structure

```
├── data/
│   ├── telco_customer_churn.csv      # raw dataset
│   ├── telco_churn_cleaned.csv       # cleaned data with engineered features
│   └── retention_curves.csv          # retention curves exported for Power BI
├── notebooks/
│   └── telco_customer_churn.ipynb    # full Python analysis
├── excel/
│   └── Telco_Churn_Analysis.xlsx     # cleaned data and PivotTables
├── powerbi/
│   └── Telco_Churn_Dashboard.pbix    # dashboard
├── reports/
│   ├── Churn_Analysis_Report.pdf
│   └── Retention_Recommendations.pdf
└── README.md
```

## Methodology

1. **Inspect:** structure, data types, missing values, duplicates and category checks.
2. **Clean and engineer features:**
   - `ChurnFlag` (1 = churned)
   - `TenureCohort` (0-12, 13-24, 25-36, 37-48, 49-60, 61-72 months)
   - `ChargeBand` (Low below $35.50, Medium $35.50 to $89.85, High above $89.85, based on quartiles)
3. **EDA:** churn split, distributions, churned vs retained comparison, correlations and demographics.
4. **Segment analysis:** churn rate by contract, payment method, internet service, charge band and tenure.
5. **Cohort retention:** the dataset has no signup dates, so retention is calculated by tenure using a survival-style (Kaplan-Meier) method.
6. **Heatmaps and high-risk segments:** churn rate across combinations of contract, payment method, internet service and tech support.

## Key findings

- Baseline churn is **26.5%** (1,869 of 7,043 customers), costing about **$139K in monthly revenue**.
- **Contract type is the strongest driver:** 42.7% churn for month-to-month, 11.3% for one-year and 2.8% for two-year contracts.
- **The first year is the danger zone:** churn is 47.4% in the 0-12 month cohort and falls to 6.6% in the 61-72 month cohort.
- **Electronic check customers churn at 45.3%**, about three times the rate of automatic payers.
- **Fiber optic customers churn at 41.9%**, and tech support roughly halves churn (49.4% without, 22.6% with).
- **Highest-risk segment:** Fiber optic, no tech support, month-to-month, electronic check. It has **1,138 customers (16% of the base)** churning at **62.9%**, which is 38% of all churn.

## Dashboard

| Page | Contents |
|---|---|
| Executive Overview | KPI cards, churn by contract, payment method, charge band, tech support and internet service |
| Cohort Analysis | Tenure × contract churn matrix, retention curves, cohort KPIs |
| Risk Heatmap | Churn heatmaps by service tier and the high-risk segment |

![Executive Overview](images/dashboard_overview.png)
![Cohort Analysis](images/dashboard_cohort.png)
![Risk Heatmap](images/dashboard_risk.png)

## Recommendations (summary)

1. Move month-to-month customers onto annual contracts.
2. Improve onboarding and retention offers in the first 12 months.
3. Encourage electronic check payers to switch to automatic payment.
4. Bundle tech support with Fiber optic plans, and test the effect with a pilot group.
5. Run proactive outreach for the highest-risk segment.
6. Review Fiber optic service quality and pricing, and add exit surveys.

See the full report in the `reports/` folder.

## Limitations

- The data is a snapshot with no signup dates, so cohorts are based on tenure rather than calendar dates.
- Results show association, not causation. Proposed interventions should be tested before a full rollout.
- Retention figures for late months and small groups (such as two-year contracts in the first 24 months) rest on few customers.

## Intern

**Muoghalu Ukamaka Christiana**
Datheon Internship, Task 3
