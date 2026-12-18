# Superstore Sales Analysis: Exploratory Data Analysis
 A Python-based exploratory analysis of Superstore retail sales, uncovering what drives revenue and profit across categories, regions, customer segments, seasons and discount levels, and turning the results into practical business recommendations.
 
## Project Overview
This project is an Exploratory Data Analysis (EDA) of Superstore retail sales data. It examines customer purchase volume, monthly seasonality, category-wise revenue, and discount sensitivity, and turns the results into business takeaways and recommendations.

## Repository Contents
| File | Description |
|------|-------------|
| `Superstore-Sales-Analysis.ipynb` | Jupyter Notebook with the data cleaning code, analysis, charts and findings |
| `superstore_sales.csv` | Raw dataset |
| `superstore_sales_cleaned.csv` | Cleaned dataset produced by the notebook |

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Data Cleaning
- Raw file: 10,800 rows. Removed 800 invalid records where Row ID = "Yes" (all other fields blank) and 6 fully blank rows.
- Parsed Order Date and Ship Date to datetime and validated them.
- Filled 11 missing Postal Codes (all Burlington, Vermont) with 05401, and stored Postal Code as 5-digit text to preserve leading zeros.
- Converted Quantity to integer.
- Created Year, Month, Month Name and Year-Month columns for time-based analysis.
- Final dataset: **9,994 records, 26 columns**, no missing values or duplicates.

## Analysis Performed
- Overall business performance (sales, profit, orders, customers, margin)
- Sales and profit by Category, Sub-Category, Region and Customer Segment
- Customer purchase volume and order frequency
- Monthly trends, yearly growth and calendar-month seasonality
- Discount sensitivity, by discount level and by discount band

## Key Findings
1. **Technology leads, but Furniture is a profitability problem.** Technology earned the most sales (836,154) and profit (145,455). Furniture has high sales (741,999) but only a 2.49% margin, and Tables and Bookcases are loss-making.
2. **The West leads regional performance.** West margin is 14.94%, while Central lags at 7.92% with the heaviest discounting (about 24% on average).
3. **Consumers bring the most revenue at the lowest margin.** The segment accounts for about 51% of sales with an 11.55% margin.
4. **Sales are strongly seasonal and growing.** September, November and December make up about 43% of sales, and February is the weakest month. Yearly sales grew from 484K (2015) to 733K (2018).
5. **Discounts above 20% destroy profit.** Margin falls from 29.5% (no discount) to -15.3% (21-40%) and -77.4% (41-80%).
6. **Customers buy often, but top spenders are not always profitable.** About 6 orders per customer, with a median of 128 days between orders. 155 of 793 customers have negative total profit.

## Business Recommendations
- Review pricing and costs for Furniture, especially Tables and Bookcases
- Cap discounts and require approval above 20%
- Review discounting in the Central region
- Plan inventory and campaigns around the September to December peak
- Retain repeat customers with timed offers
- Track customer profitability alongside sales

## Limitations
The analysis is descriptive and does not prove causation. Seasonality rests on four years of data (2015-2018), and customer sales ranking is not the same as customer lifetime value.

## Prepared by

**Muoghalu .U. Christiana**

Data Analytics & Power BI Intern, Datheon
