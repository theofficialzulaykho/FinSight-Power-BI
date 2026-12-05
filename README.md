# FinSight-Power-BI
This Data Analysis project aims to generate insight into the profit and loss performance of a company over 2024 and 2025. By analysing revenue, costs and margins in Power BI, we seek to find where the money went and tell a compelling story with the data.

# FinSight Class Documentation

## Project Topic: Profit and Loss Dashboard (Power BI)

### Project Overview

This project is a three-page Power BI report that shows how a company's revenue turns into profit, and why profit did not grow with sales. Revenue grew in 2025, but profit did not, so the report asks: where did the money go? The insights help management make better decisions and tell a compelling story with the data.

### Data Sources

The data is 4,500 financial transactions from January 2024 to December 2025, in Naira (NGN). It covers 8 branches, 10 departments, 12 cost centres and 38 accounts, and it is organised in one fact table and four dimension tables.

### Tools Used

- Power Query (for data cleaning)
- DAX (for the date table and 25 measures)
- Power BI Desktop (for modelling and the report)
- GitHub (for the portfolio)

### The Report

1. **P&L:** profit and loss by month, for each section and group
2. **Dashboard:** profit cards, growth cards, revenue trends and the expense breakdown
3. **Summary:** the profit bridge, growth chart and written findings

![P&L page](screenshots/01-pnl.png)
![Dashboard page](screenshots/02-dashboard.png)
![Summary page](screenshots/03-summary.png)

### Key Findings

- Revenue grew 52.6% in 2025 (N1.41bn to N2.15bn), but gross profit grew only 6.4%.
- Gross margin fell from 16.7% to 11.7%.
- The net loss widened from N691.1M to N1,375.4M.
- Operating expenses grew 78.0%, cost of sales 61.9%.
- Biggest cost increases: generator diesel +183%, outbound freight +190%, inbound freight +185%, import and customs +135%.
- Lagos Mainland's operating expenses grew 108% against revenue growth of 34%.

### What We Did

- **Power Query:** cleaned five tables, fixed data types, rounded amounts to 2 decimals, and replaced blank departments and cost centres with "Unassigned".
- **Data model:** built a date table with DAX and a star schema, with one-to-many relationships from each dimension to the fact table.
- **DAX:** wrote 25 measures, grouped in display folders (revenue and costs, profit, margins, year-on-year and month-on-month comparisons, year to date).
- **Visuals:** a matrix, cards, line, column and bar charts, a waterfall chart, slicers and page navigation buttons.

### Recommendations

1. Cut energy cost: review power options and set a fuel budget per branch.
2. Control logistics and import costs: consolidate shipments and renegotiate rates.
3. Set branch cost targets, review them monthly, and require a department on every transaction.

### Files

- `FinSight_Report.pbix`: the Power BI report (open it in Power BI Desktop)
- `FinSight_Report.pdf`: the report as a PDF
- `screenshots`: images of the three pages

### Team
CAPSTONE PROJECT (Group 161)
