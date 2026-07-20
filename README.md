# Tech Gadget Logistics & Sales Dashboard

## Project Overview

This project showcases an end-to-end Power BI dashboard developed to analyze sales performance, logistics operations, and customer behavior for a technology retail business. The dashboard transforms raw transactional data into actionable insights through data cleaning, DAX calculations, and interactive visualizations.

The goal of this project was to build a user-friendly and interactive reporting solution that enables stakeholders to monitor key business metrics, identify top-performing products, track delivery performance, and understand customer trends.


## Problem Statement

Businesses generate large volumes of sales and logistics data daily, making it difficult to identify trends and make informed decisions. This dashboard was developed to provide a centralized view of:

- Sales performance over time
- Regional sales distribution
- Top-selling products
- Customer segmentation
- Delivery status tracking
- Key performance indicators (KPIs)

---

## Tools & Technologies Used

- Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel
- Git & GitHub

---

## Data Preparation

The dataset was cleaned and transformed using Power Query. The following steps were performed:

- Removed unnecessary columns
- Corrected data types
- Created Month and Month Abbreviation columns
- Standardized categorical values
- Prepared data for visualization and analysis

---

## DAX Measures

The following measures were created:

DAX
Total Sales =
SUM(SalesData[SalesAmountUSD])

Total Orders =
DISTINCTCOUNT(SalesData[OrderID])

Total Quantity =
SUM(SalesData[Quantity])

Average Order Value =
DIVIDE([Total Sales], [Total Orders])

Delivered Orders =
CALCULATE(
    DISTINCTCOUNT(SalesData[OrderID]),
    SalesData[DeliveryStatus] = "Delivered"
)


---

## Dashboard Features

- Interactive KPI Cards
- Sales Trend Analysis by Month
- Regional Sales Performance
- Top 10 Product Analysis
- Customer Distribution Analysis
- Delivery Status Monitoring
- Dynamic Filtering with Slicers

---

## Visualizations Used

- KPI Cards
- Line Chart
- Clustered Bar Charts
- Donut Chart
- Slicers

---

## Interactive Features

Users can interact with the dashboard through:

- Month Filter
- Region Filter
- Customer Type Filter
- Delivery Status Filter

All visuals and KPIs update dynamically based on user selections.

---

## Key Insights

- Identified the highest-performing products.
- Tracked sales performance across different regions.
- Analyzed customer distribution patterns.
- Evaluated logistics performance through delivery status metrics.
- Monitored overall business performance using KPI cards.

---

## Skills Demonstrated

- Data Cleaning
- Data Transformation
- Data Visualization
- DAX Calculations
- Dashboard Design
- Business Intelligence Reporting
- Interactive Report Development

---

## Repository Contents

text
Tech-Gadget-Logistics-Sales-Dashboard/
│
├── Dashboard.pbix
├── Dataset.xlsx
├── README.md
├── dashboard-overview.png
├── dashboard-filtered.png
├── raw-data.png
├── power-query-cleaning.png
├── dax-measures.png
└── data-model.png


---

## About This Project

This project was built as part of my Power BI portfolio to demonstrate my ability to work across the entire data analytics workflow—from raw data preparation to creating interactive business intelligence dashboards.

---

## Author

*Lawrence Igbaji*

- Aspiring Data Analyst
- Power BI Enthusiast
- Building projects in Data Analytics and Business Intelligence

---

### Connect With Me

Feel free to connect with me and explore my other projects as I continue building my portfolio in Data Analytics and Business Intelligence.
