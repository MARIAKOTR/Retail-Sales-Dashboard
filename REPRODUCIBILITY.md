# Reproducibility Guide

This guide explains how to reproduce the analysis and dashboard using the CC0 Retail Sales dataset.

## 1) Data
- Raw CSV: `data/raw/retail_sales_dataset.csv`

## 2) Cleaning (pandas)
```python
import pandas as pd
df = pd.read_csv("data/raw/retail_sales_dataset.csv", sep=";")
df.columns = [c.strip().replace(" ","_").lower() for c in df.columns]
df["date"] = pd.to_datetime(df["date"], dayfirst=True)
df["month"] = df["date"].dt.month_name()
df["year"]  = df["date"].dt.year
df["calculated_total"] = df["quantity"] * df["price_per_unit"]
df["total_match"] = df["total_amount"] == df["calculated_total"]
df.to_csv("data/cleaned/retail_sales_cleaned.csv", index=False)
```

## 3) Tableau
- Connect to `data/cleaned/retail_sales_cleaned.csv`
- Build the 3 sheets (KPIs, Monthly Trend, Category Breakdown)
- Dashboard (1200×800) with filters on the right
- Add a Filter Action (Category → Trend)
- Export `.twbx` to `tableau/`

## Data Snapshot
- Rows: 1,000
