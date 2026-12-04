![Uploading image.png…]()

 <p align="center">
  <img src="Assets/banner.png" alt="Nexora Banner" width="100%">
</p>

# ✦ NEXORA — SALES INTELLIGENCE & PERFORMANCE ANALYTICS
<p align="center">
  <b>Turning Sales Data Into Smarter Business Decisions</b>
</p>

[![Power BI Desktop](https://img.shields.io/badge/Tool-Power%20BI%20Desktop-yellow?style=for-the-badge&logo=powerbi)](https://powerbi.microsoft.com/)
[![Dataset](https://img.shields.io/badge/Dataset-Superstore%20Sales-blue?style=for-the-badge&logo=kaggle)](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
[![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)]()

---

## ✨ 01. Welcome to NEXORA
**NEXORA** is a modern Business Intelligence project designed to transform raw Superstore sales data into meaningful business insights. 
This project uses Microsoft Power BI to explore sales performance, profitability, product categories, and regional business trends through interactive visual reports.
> *Our vision: Make complex business data simple, visual and meaningful.*

---

## 📊 02. Project Highlights
- **BI Platform:** Microsoft Power BI Desktop
- **Dataset:** Superstore Sales Dataset (~9,994 rows)
- **Report Pages:** 2 Interactive Pages
- **KPI Cards:** 4 Core Performance Indicators
- **Bar Charts:** Clustered Bar & Regional Visuals
- **Interactive Elements:** Region & Category Slicers + Custom Interactions

---

## 🎨 03. Visual Dashboard Experience

### Visual 01 — Executive Sales Overview
> ![Executive Overview](Screenshots/01_executive_overview.png)
*Figure 1: High-level executive sales overview showcasing top-level revenue metrics.*

### Visual 02 — Revenue Performance
> ![Revenue Analysis](Screenshots/02_revenue_analysis.png)
*Figure 2: Detailed revenue trends and category performance analysis.*

### Visual 03 — Regional Intelligence
> ![Regional Analysis](Screenshots/03_regional_analysis.png)
*Figure 3: Geographical distribution and regional profitability matrix.*

### Visual 04 — Product Insights
> ![Product Insights](Screenshots/04_product_insights.png)6. 05_regional_summary.png

*Figure 4: Product category breakdowns and top-performing sub-categories.*

### Visual 05 — Detailed Order Records
> ![Detailed Records](Screenshots/05_mobile_preview.png)
*Figure 5: Secondary report page featuring granular order-level data tables.*

---

## 🎯 04. Business Objectives
- Understand overall sales performance and trends.
- Evaluate total profit and quantity sold dynamically.
- Compare product categories and regional profitability.
- Explore order-level details through structured tables.
- Utilize advanced interactive filters and cross-filtering for deep analysis.

---

## 🗂️ 05. Dataset Information
- **Dataset Name:** Sample Superstore Sales Dataset
- **Source:** Kaggle ([Dataset Link](https://kaggle.com/datasets/vivek468/superstore-dataset-final))
- **Format:** CSV / Excel (`.xlsx`)
- **Key Fields:** `Order ID`, `Order Date`, `Ship Date`, `Segment`, `Country`, `City`, `State`, `Region`, `Category`, `Sub-Category`, `Product Name`, `Sales`, `Quantity`, `Discount`, `Profit`.

---

## 🧹 06. Data Preparation — Power Query
The project follows a rigorous data cleaning and transformation workflow in **Power Query Editor**:
1. Connected directly to the Superstore dataset source.
2. Explored column quality, distribution, and profile from the View tab.
3. Renamed columns for better readability (e.g., `Sub-Category` to `Sub Category`).
4. Set correct data types (`Order Date` as Date, `Sales`/`Profit`/`Discount` as Decimal, `Quantity` as Whole Number).
5. Verified and handled missing or null values in critical financial fields.
6. Filtered the dataset to retain specific business segments (Consumer & Corporate).
7. Split the `Order ID` column by delimiter (`-`) to extract region codes.
8. Removed unnecessary columns (`Row ID`, `Country`, `Postal Code`) to optimize model performance.
9. Applied changes and loaded cleaned data into the data model (`Close & Apply`).

---

## 💎 07. KPI Intelligence
The dashboard features four primary KPI cards positioned at the top of the report:
- **Total Sales:** Tracks overall revenue generation (`SUM of Sales`).
- **Total Profit:** Measures net business profitability.
- **Total Quantity:** Displays total units sold across transactions.
- **Average Discount:** Calculates average discount applied across orders (`AVERAGE of Discount`).

---

## 🎛️ 08. Interactive Features & Filtering
- **Slicers:** Region and Category slicers positioned horizontally for smooth filtering.
- **Filter Panel:** Configured page-level filters (`Ship Mode` restrictions) and visual-level top-N filters.
- **Cross-Filtering:** Customized visual interactions across 3+ visual pairs to enable dynamic highlighting and filtering.

---
<img width="1415" height="995" alt="02_detailed_sales_data" src="https://github.com/user-attachments/assets/dfc62492-30bd-46e6-9e05-dd69c49ac7c8" />
## 🏗️ 09. Project Architecture
```text
NEXORA-SALES-INTELLIGENCE/
│
├── Assets/
│   ├── banner.png
│   └── logo.png
│
├── Dataset/
│   └── Superstore.csv
│
├── Screenshots/
│   ├── 01_executive_overview.png
│   ├── 02_revenue_analysis.png
│   ├── 03_regional_analysis.png
│   ├── 04_product_insights.png
│   └── 05_mobile_preview.png
│
├── Superstore_Project.pbix
│
<img width="1902" height="1011" alt="image" src="https://github.com/user-attachments/assets/ce424f6e-23f7-4bd1-9abb-4af355f84351" /><img width="1902" height="1011" alt="image" src="https://github.com/user-attachments/assets/ce424f6e-23f7-4bd1-9abb-4af355f84351" />
└── README.md
