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
**NEXORA** is a modern Business Intelligence project designed to transform raw Superstore sales data into meaningful business insights[cite: 1]. 
This project uses Microsoft Power BI to explore sales performance, profitability, product categories, and regional business trends through interactive visual reports[cite: 1].
> *Our vision: Make complex business data simple, visual and meaningful.*

---

## 📊 02. Project Highlights
* **BI Platform:** Microsoft Power BI Desktop[cite: 1]
* **Dataset:** Superstore Sales Dataset (~9,994 rows)[cite: 2, 3]
* **Report Pages:** 2 Interactive Pages[cite: 6]
* **KPI Cards:** 4 Core Performance Indicators[cite: 4]
* **Bar Charts:** Clustered Bar & Regional Visuals[cite: 4]
* **Interactive Elements:** Region & Category Slicers + Custom Interactions[cite: 5, 6]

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
> ![Product Insights](Screenshots/04_product_insights.png)
*Figure 4: Product category breakdowns and top-performing sub-categories.*

### Visual 05 — Detailed Order Records
> ![Detailed Records](Screenshots/05_mobile_preview.png)
*Figure 5: Secondary report page featuring granular order-level data tables.*

---

## 🎯 04. Business Objectives
* Understand overall sales performance and trends[cite: 4].
* Evaluate total profit and quantity sold dynamically[cite: 4].
* Compare product categories and regional profitability[cite: 4].
* Explore order-level details through structured tables[cite: 6].
* Utilize advanced interactive filters and cross-filtering for deep analysis[cite: 5, 6].

---

## 🗂️ 05. Dataset Information
* **Dataset Name:** Sample Superstore Sales Dataset[cite: 2]
* **Source:** Kaggle ([Dataset Link](https://kaggle.com/datasets/vivek468/superstore-dataset-final))[cite: 2]
* **Format:** CSV / Excel (`.xlsx`)[cite: 2]
* **Key Fields:** `Order ID`, `Order Date`, `Ship Date`, `Segment`, `Country`, `City`, `State`, `Region`, `Category`, `Sub-Category`, `Product Name`, `Sales`, `Quantity`, `Discount`, `Profit`[cite: 2].

---

## 🧹 06. Data Preparation — Power Query
The project follows a rigorous data cleaning and transformation workflow in **Power Query Editor**:
1. Connected directly to the Superstore dataset source[cite: 3].
2. Explored column quality, distribution, and profile from the View tab[cite: 3].
3. Renamed columns for better readability (e.g., `Sub-Category` to `Sub Category`)[cite: 3].
4. Set correct data types (`Order Date` as Date, `Sales`/`Profit`/`Discount` as Decimal, `Quantity` as Whole Number)[cite: 3].
5. Verified and handled missing or null values in critical financial fields[cite: 3].
6. Filtered the dataset to retain specific business segments (Consumer & Corporate)[cite: 3].
7. Split the `Order ID` column by delimiter (`-`) to extract region codes[cite: 3].
8. Removed unnecessary columns (`Row ID`, `Country`, `Postal Code`) to optimize model performance[cite: 3].
9. Applied changes and loaded cleaned data into the data model (`Close & Apply`)[cite: 3].

---

## 💎 07. KPI Intelligence
The dashboard features four primary KPI cards positioned at the top of the report:
* **Total Sales:** Tracks overall revenue generation (`SUM of Sales`)[cite: 4].
* **Total Profit:** Measures net business profitability[cite: 4].
* **Total Quantity:** Displays total units sold across transactions[cite: 4].
* **Average Discount:** Calculates average discount applied across orders (`AVERAGE of Discount`)[cite: 4].

---

## 🎛️ 08. Interactive Features & Filtering
* **Slicers:** Region and Category slicers positioned horizontally for smooth filtering[cite: 5].
* **Filter Panel:** Configured page-level filters (`Ship Mode` restrictions) and visual-level top-N filters[cite: 5].
* **Cross-Filtering:** Customized visual interactions across 3+ visual pairs to enable dynamic highlighting and filtering[cite: 6].

---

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
└── README.md
```

---

## 👩‍💻 10. Project Author & Submission
* **Author:** Dhruvi Pattni[cite: 8]
* **Domain:** Power BI | Data Analytics | Business Intelligence[cite: 8]
* **Institute:** Red & White Skill Education (`Shaping Skills for Scaling Higher`)[cite: 1]
* **Project:** Practical Report 1 (PR 1)[cite: 1]

<p align="center">
  <b>✦ NEXORA — SEE BEYOND THE NUMBERS</b><br>
  <i>Data tells a story. NEXORA helps reveal it.</i>
</p>
