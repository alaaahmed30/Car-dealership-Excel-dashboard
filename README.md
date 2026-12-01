# Car Dealership Sales Dashboard

An interactive Excel dashboard that analyzes year-to-date (YTD) car dealership sales across companies, body styles, colors, and dealer regions, with year-over-year (YoY) comparisons.

## Overview

This dashboard gives a fast view of sales performance for 2020 vs. 2021. It answers questions like:

- How much have we sold YTD, and how does that compare to last year?
- Which car brands, body styles, and colors drive the most revenue?
- Which dealer regions sell the most cars?
- How does sales performance trend week over week?

## Key Metrics (YTD)

| Metric | Value |
|---|---|
| YTD Total Sales | 371,185,120 |
| YTD Cars Sold | 13,261 |
| YTD Average Price | 27,990.73 |
| YoY Sales Growth | 1.24 |
| YoY Growth in Cars Sold | 1.25 |
| YoY Average Price Growth | -0.004 |

## Visuals

- **YTD Sales by Weekly Trend:** line chart showing cumulative sales over the weeks of the year
- **YTD Total Sales by Body Style:** pie chart (SUV, Hatchback, Sedan, Passenger, Hardtop)
- **YTD Total Sales by Color:** donut chart (Pale White, Black, Red)
- **YTD Cars Sold by Dealer Region:** bar chart (Austin, Janesville, Scottsdale, Pasco, Greenville, Aurora, Middletown)
- **YTD Total Sales by Company:** pivot table ranking brands by sales

## Filters (Slicers)

- **Year:** 2020, 2021
- **Month:** January to December
- **Transmission:** Auto, Manual

All visuals update together when a slicer is changed.

## Key Insights

- Chevrolet, Ford, and Dodge are the top three companies by YTD sales (about 27.1M, 25.4M, and 25.0M).
- Pale White is the best-selling color, accounting for nearly half of sales.
- Austin leads dealer regions in cars sold, followed by Janesville and Scottsdale.
- Sales volume grew strongly YoY, while average price per car stayed essentially flat (-0.4%), so growth came from selling more cars, not raising prices.
- [Add any other findings you want to highlight]

## Tools & Techniques

- Microsoft Excel
- Power Pivot (data model)
- DAX measures for YTD and YoY calculations
- PivotTables and PivotCharts
- Slicers for interactivity

## How to Use

1. Download `Car sales dashboard.xlsx`.
2. Open it in Microsoft Excel (Power Pivot requires a desktop version).
3. Use the Year, Month, and Transmission slicers to filter the dashboard.

## Files

- `Car sales dashboard.xlsx`: the dashboard workbook
- `dashboard.png`: dashboard screenshot
- `README.md`: this file
- `Car sales data.xlsx`: the original data
