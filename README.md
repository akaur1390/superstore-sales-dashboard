# Superstore Sales Dashboard

An interactive Excel dashboard analysing four years of US retail sales (2014–2017) with Power Query, Power Pivot and PivotTables.

![Dashboard](Dashboard1.png)

## Key findings
- Total sales of $2.30M with a 12.5% profit margin.
- Technology earns the most profit; Furniture earns only about $18K despite $742K in sales.
- Tables, Bookcases and Supplies are the only loss-making sub-categories.
- Orders with discounts above 20% lose money (about -$135K combined).
- Recommendation: review discount rules above 20%, starting with Tables and Bookcases.

*Note: sales figures are after discount. The data has no cost column, so the discount link shows an association, not proof of cause.*

## Tools used
- Excel Power Query (data cleaning)
- Power Pivot / Data Model (relationships and DAX measures)
- PivotTables, PivotCharts and slicers

## What I did
1. Cleaned the data in Power Query: set data types, fixed US-format dates, restored postal codes, removed empty columns.
2. Added columns: Delivery Days, Discount Band, Profit Margin.
3. Built a Data Model with Sales, Customers and Products tables.
4. Created measures: Total Sales, Total Profit, Profit Margin %, Total Orders (distinct count), Total Customers, Avg Discount.
5. Built 8 charts, KPI cards and slicers connected to every PivotTable.

## How to use
1. Click `report.xlsx` above, then click **Download raw file**.
2. Open it in Excel 2016 or later (or Microsoft 365).
3. Go to the **Dashboard** sheet and use the slicers (Year, Region, Category, Segment).
4. To refresh, go to **Data → Refresh All**.

## Skills demonstrated
Data cleaning, data modelling, DAX measures, PivotTables, dashboard design, business insight writing.

## Data source
Superstore dataset from [Kaggle](https://www.kaggle.com).

## Files
- `Superstore_Sales_Dashboard.xlsx` – the final dashboard
- `Dashboard1.png` – screenshot of the dashboard
