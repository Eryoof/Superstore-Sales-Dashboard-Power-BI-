# Superstore-Sales-Dashboard-Power-BI-

An interactive 2-page Power BI dashboard analyzing retail sales and profitability, built to answer: where does profit come from, and where do losses occur?

## Dataset
Superstore Sales dataset from Kaggle (9,994 rows).
Source: [ https://www.kaggle.com/datasets/ishanshrivastava28/superstore-sales ]

## Data Cleaning (Power Query)
- Converted text dates (dd-MM-yyyy) to Date type
- Set numeric data types for Sales, Quantity, Discount, and Profit
- Added a `Shipping Days` column (Ship Date - Order Date)
- Removed unused columns

## Data Model
- A dedicated `Dates` table (2011-2014), marked as a date table
- One-to-many relationship: `Dates[Date]` -> `Superstore[Order Date]`

## DAX Measures
Total Sales = SUM(Superstore[Sales])
Total Profit = SUM(Superstore[Profit])
Profit Margin % = DIVIDE([Total Profit], [Total Sales])
Sales Last Year = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(Dates[Date]))
YoY Growth % = DIVIDE([Total Sales] - [Sales Last Year], [Sales Last Year])
## Dashboard Pages
1. **Sales Performance Dashboard:** KPI cards, sales trend by year, sales by region, profit by category, a year-over-year table, and region/date slicers.
2. **Detailed Analysis:** profit by sub-category, loss-making sub-categories, and profit by discount level.

## Key Findings
- Total sales: **2,297,200.86** | Total profit: **286,397.02** | Profit margin: **12.5%**
- **Year-over-year sales growth:** 2012: **-2.83%**, 2013: **+29.32%**, 2014: **+20.62%**
- **Copiers** is the most profitable sub-category (**55,617.82**).
- **Machines** is the most loss-making sub-category (**-19,121.01**). Tables, Binders, and Supplies are also negative.
- Sales with **0% and 20%** discount were profitable (320,987.60 and 90,337.31).
- Every discount level from **30% and above** showed a net loss (e.g., 30%: -10,369.28; 70%: -40,075.36). This is a correlation observed in the data, not proof of causation.

## Screenshots
![Sales Performance Dashboard](screenshots/dashboard-page1.png)
![Detailed Analysis](screenshots/dashboard-page2.png)
![Data Model](screenshots/data-model.png)

## Tools
Power BI Desktop, Power Query, DAX