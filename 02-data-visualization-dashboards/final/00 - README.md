# SwiftAuto Traders — Final Project (Excel & Google Looker Studio)

Final assignment for **Data Visualization and Dashboards with Excel and Cognos** (IBM / Coursera).

## Project Overview

Acting as a data analyst for **SwiftAuto Traders**, I analyzed car sales, profit trends, dealer performance, customer sentiment, and vehicle recall data across two parts:

- **Part 1 (Excel):** Built visualizations in `part-1-excel/CarSalesByModelEnd_2.xlsx` based on the course workbook (`CarSalesByModelStart.xlsx`).
- **Part 2b (Google Looker Studio):** Created multi-view sales, sentiment, and recall dashboards exported in `part-2b-looker-studio/FINAL_ASSIGNMENT.pdf` (Part 2a — Cognos Analytics was skipped).
- **Dataset Source:** Modified subset from the **IBM Accelerator Catalog** (Automotive), subject to [IBM Developer Terms of Use](https://developer.ibm.com/terms/ibm-developer-terms-of-use/).
  - **Part 1 Catalog Reference:** [IBM Community Accelerators (Automotive)](https://community.ibm.com/accelerators/?context=analytics&type=Data&product=Cognos%20Analytics&industry=Automotive) | [Moved Domain — IBM Accelerator Catalog](https://accelerator.ca.analytics.ibm.com/bi/?perspective=authoring&pathRef=.public_folders%2FIBM%2BAccelerator%2BCatalog%2FIBM%2BAccelerator%2BCatalog&id=iF7884CDF92664BD0868E68D4D06AB5D0&objRef=iF7884CDF92664BD0868E68D4D06AB5D0&action=run&format=HTML&cmPropStr=%7B%22id%22%3A%22iF7884CDF92664BD0868E68D4D06AB5D0%22%2C%22type%22%3A%22report%22%2C%22defaultName%22%3A%22IBM%20Accelerator%20Catalog%22%2C%22permissions%22%3A%5B%22execute%22%2C%22read%22%2C%22traverse%22%5D%7D)
  - **Part 2b Dataset Reference:** [IBM Accelerator Catalog — DAT00142](https://accelerator.ca.analytics.ibm.com/bi/?utm_source=skills_network&utm_content=in_lab_content_link&utm_id=Lab-IBMSkillsNetwork-DV0130EN-Coursera&perspective=authoring&pathRef=.public_folders%2FIBM%2BAccelerator%2BCatalog%2FContent%2FDAT00142&id=i22898C2A4DD748F79E0FC2BD017F4FE8&objRef=i22898C2A4DD748F79E0FC2BD017F4FE8&action=run&format=HTML&cmPropStr=%7B%22id%22%3A%22i22898C2A4DD748F79E0FC2BD017F4FE8%22%2C%22type%22%3A%22reportView%22%2C%22defaultName%22%3A%22DAT00142%22%2C%22permissions%22%3A%5B%22execute%22%2C%22read%22%2C%22traverse%22%5D%7D)
  - *Note:* Both parts use a modified subset provided by the lab rather than pulling directly from the original catalog.
- **Interactive Report:** [Open in Looker Studio](PASTE_YOUR_SHAREABLE_LINK_HERE)

## Source Files & Deliverables

- **Excel Workbook:** `part-1-excel/CarSalesByModelEnd_2.xlsx`
- **Looker Studio Export:** `part-2b-looker-studio/FINAL_ASSIGNMENT.pdf`
- **CSV Tables:** `AU_Sales_By_Model.csv`, `AU_Car_Recalls.csv`, `AU_Car_Models.csv`, `AU_Dealers.csv`, `AU_Sentiment.csv` (and `AU_Daily_Sales.csv` locally/in Drive if omitted from GitHub upload)

## Key Steps Completed

1. **Part 1 — Excel Visualizations:** Prepared and modeled model-level sales and profit data in `CarSalesByModelEnd_2.xlsx`.
2. **Part 2b — Data Import & Blending:** Imported the `AU_*.csv` tables into Google Drive / Looker Studio to support sales, dealer, sentiment, and recall views.
3. **Reporting & Export:** Combined `Quantity Sold`, `Profit`, `Sentiment` filters (`Positive`, `Neutral`, `Negative`, `All`), and `Model` × `System_Affected` recall breakdowns into `FINAL_ASSIGNMENT.pdf`.

## Visual Previews

### Part 1 — Excel Visualizations

![Quantity Sold by Dealer ID](03%20-%20Quantity_Sold_by_Dealer_ID.png)
![Profit by Date and Model](04%20-%20Profit_by_Date_and_Model.png)
![Profit by Year and Dealer ID](05%20-%20Profit_by_Year_and_Dealer_ID.png)
![Sum of Profits for Hudson by Dealer ID](06%20-%20Sum_of_Profits_for_Hudson_by_Dealer_ID.png)

### Part 2b — Looker Studio Dashboard

![Sales Dashboard Overview](13%20-%20Sales_Dashboard_Overview.png)
![Service Dashboard Recalls and Sentiment](14%20-%20Service_Dashboard_Recalls_Sentiment.png)
