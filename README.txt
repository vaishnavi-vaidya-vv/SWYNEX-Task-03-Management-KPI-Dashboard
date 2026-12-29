# Management KPI Dashboard – Task 03

## 1. Project Overview
This project presents an interactive Management KPI Dashboard created using Microsoft Power BI Desktop. It helps analyze retail sales performance, profitability, and product returns.

## 2. Tools Used
- Microsoft Power BI Desktop
- Microsoft Excel
- CSV dataset

## 3. Dataset Information
- Original records: 525
- Valid-date records used in the dashboard: 513
- Invalid-date records separated: 12
- Date range displayed: 01 January 2026 – 26 May 2026

## 4. Dashboard KPIs
- Net Sales
- Gross Profit
- Margin %
- Return Rate

## 5. Dashboard Visualizations
- Monthly Sales Trend
- Category-wise Gross Profit
- Region-wise Net Sales
- Month and Region slicers

## 6. Data Preparation
- Imported the retail sales CSV file.
- Checked and corrected data types.
- Cleaned category text.
- Separated records with invalid dates.
- Created Month and Month Sort columns.
- Created DAX measures for the KPIs.

## 7. Validation
Three filter scenarios were tested:
- All Regions and All Months
- North Region
- January filter

Screenshots of the dashboard tests are saved in the Evidence folder. The validation workbook records expected and actual values and their differences. Reconciliation differences remain under review and should not be treated as passed.

## 8. Files Included
- Management_KPI_Dashboard.pbix
- Task03_Dashboard_Validation.xlsx
- Evidence folder containing dashboard screenshots

## 9. Limitations
The dashboard uses the supplied practice dataset. KPI results depend on the selected filters and the assumptions used in the DAX calculations.

## 10. Conclusion
The dashboard provides an interactive view of sales, gross profit, margin, and return rate to support management-level performance analysis.