# Coca-Cola_Financial_Data_Cleaning_Analysis.xlsx
Cleaned and transformed Coca-Cola financial statement data analyzed using Excel Power Query, PivotTables, and interactive dashboard visualizations.
# Coca-Cola Financial Data Cleaning & Analysis

An Excel project that takes 10 years (FY2009–FY2018) of The Coca-Cola Company's financial statement data — sourced from SimFin — and cleans, restructures, and visualizes it into a dashboard-ready format.

## Overview

The raw data starts as a long/unpivoted list of financial line items (Income Statement, Balance Sheet, and Cash Flow Statement) and is transformed step by step into structured, analysis-ready tables and an interactive dashboard.

## Workflow

The workbook is organized into sheets that reflect the stages of the cleaning process:

| Sheet | Purpose |
|---|---|
| `Table1` | Raw source data in long format — `Financial Items`, `Year`, `Amount` (827 rows) |
| `Pivot tables.` | PivotTables built from `Table1` to reshape the data (years as columns, one metric per table) |
| `Working sheet.` | Cleaned, wide-format financial statements — Income Statement, Balance Sheet, and Cash Flow Statement side by side, FY09–FY18 |
| `COCA COLA CO` | Final formatted financial statements, styled for presentation |
| `Dahboard.` | Dashboard sheet bringing together key trend charts |

## What's covered

- **Income Statement**: Net Operating Revenues, COGS, Gross Profit, SG&A, Operating Income, Net Income, and related line items
- **Balance Sheet**: Assets, Liabilities, and Equity
- **Cash Flow Statement**: Operating, Investing, and Financing activities

## Dashboard

The dashboard includes trend and comparison charts built from the PivotTables, including:
- Net Operating Revenue Trend (FY09–FY18)
- Revenue vs. Cost of Goods Sold
- Gross Profit Trend
- Gross Profit vs. Operating Income

## Data cleaning steps applied

- Converted long/unpivoted raw data into structured PivotTables
- Reshaped year-by-metric data into a consistent wide format (years as columns)
- Removed duplicate/redundant line items and standardized labels
- Cross-checked totals (e.g. Gross Profit, Operating Income) using `SUM` formulas
- Aligned Income Statement, Balance Sheet, and Cash Flow data on a common fiscal year structure (FY09–FY18)
- Built charts directly off the cleaned PivotTable output for consistency

## Tools

- Microsoft Excel (PivotTables, PivotCharts, formulas)

## Data Source

Financial data provided by [SimFin](https://simfin.com/), covering The Coca-Cola Company, FY2009–FY2018.

## File

- `Coca-Cola_Financial_Data_Cleaning_Analysis.xlsx`

## Author

[Mohameddeq Bashir]
