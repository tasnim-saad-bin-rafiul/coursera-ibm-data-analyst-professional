# IBM Hands-On Lab — Looker Studio / Data Studio Visualizations

IBM guided lab work for **Data Visualization and Dashboards with Excel and Cognos** (Coursera).

## Lab Overview

This hands-on lab focuses on building multi-page, interactive reports in Google Looker Studio / Data Studio using CSV datasets provided by Coursera (no external dataset source was specified in the lab instructions).

- **Datasets Used:** `CustomerLoyaltyProgram.csv`, `cust_table.csv`, and `cust_loyalty_table.csv`
- **Interactive Report:** [Open in Looker Studio](PASTE_YOUR_SHAREABLE_LINK_HERE) *(required for map zoom, year slider, and metric switching)*

## Key Steps Completed

1. **Page Setup & Navigation:** Configured page settings, added multiple report pages, and organized views across the lab report.
2. **Data Blending & Bar Chart:** Uploaded `cust_loyalty_table.csv` and `cust_table.csv`, joined them on `Cust_ID` (left outer join), and built a vertical bar chart comparing quantity sold by gender.
3. **Controls, Filters & Combo Chart:** Added a `Gender` drop-down control, `Product Line` fixed-size list, `Order Year` and `Country` filters, and a `City` combo chart displaying `Unit Sale Price` and `Revenue`.
4. **Geospatial Maps, Heatmap & Treemap:** Created a Google Maps bubble map (with an `Order Year` slider), a satellite heatmap, and a hierarchical treemap (`Country` → `Province or State` → `City`) with `Quantity Sold` and optional `Revenue`.
5. **Community & Multi-Dimensional Visuals:** Added a Vega/Vega-Lite word cloud (`Province of State by Revenue`) and a scatter bubble chart comparing `Quantity Sold`, `Revenue`, and loyalty status.

## Visual Previews

![Gender Quantity Bar](gender-quantity-bar.png)
![City Revenue Combo](city-revenue-combo.png)
![Maps and Heatmap](maps-and-heatmap.png)
![Province Revenue Word Cloud](province-revenue-wordcloud.png)
![Loyalty Scatter Bubble](loyalty-scatter-bubble.png)
![Treemap](treemap.png)
