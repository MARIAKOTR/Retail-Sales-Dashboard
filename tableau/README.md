# Tableau – Retail Sales Dashboard (Build Guide)

**Datasource:** `../data/cleaned/retail_sales_cleaned.csv`

## Sheets
1) **KPIs**
   - Total Sales: `SUM([Total Amount])`
   - Avg Transaction Value: `SUM([Total Amount]) / COUNTD([Transaction ID])`
   - Unique Customers: `COUNTD([Customer ID])`

2) **Monthly Sales Trend**
   - Columns: `Month (Full Name)`
   - Rows: `SUM([Total Amount])`
   - Color: `Product Category`
   - Filter: `Year (Show Filter)`
   - (Optional) Analytics → Average Line (Table)

3) **Category Breakdown**
   - Rows: `Product Category`
   - Columns: `SUM([Total Amount])`
   - Label: value (+ optional `% of Total` via Quick Table Calculation)
   - Sort Descending

## Dashboard (1200×800)
- Top: 3 KPI cards
- Middle: Monthly Trend
- Bottom: Category Breakdown
- Right Sidebar: Filters (Year, Gender, Product Category)

## Interaction
Dashboard → Actions → **Filter** (Source: Category Breakdown → Target: Monthly Trend, Run on Select)

## Publish
- File → Export **Packaged Workbook (.twbx)** to this folder
- File → Save to Tableau Public and add description/screenshot
