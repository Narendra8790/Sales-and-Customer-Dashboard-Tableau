# 📊 Sales & Customer Performance Dashboard using Tableau

<img width="1919" height="1022" alt="Screenshot 2025-11-11 091002" src="https://github.com/user-attachments/assets/a0842993-14e2-4a6d-9212-d0e54d0a4ac2" />


## 🧩 Overview
This Tableau project visualizes **sales**, **profit**, and **customer performance** insights using multiple datasets.  
The dashboard provides key metrics, trend analysis, and category-level performance to help businesses make **data-driven decisions**.

---

## 🎯 Objective
To design an **interactive and dynamic dashboard** in Tableau that tracks:
- Year-over-year (YoY) performance for **Sales**, **Profit**, and **Quantity**
- **Best and worst performing product subcategories**
- **Monthly sales and profit trends**
- **Customer and regional distribution insights**

---

## 📈 Key Features
- **KPI Overview Cards:** Total Sales, Profit, and Quantity with YoY comparison  
- **Monthly Trend Lines:** Visualizes peak and low-performing months  
- **Sales & Profit by Subcategory:** Compare 2023 vs 2022 performance  
- **Profit/Loss Highlights:** Blue for profit, red for loss  
- **Customer Insights:** Region-wise and segment-based analysis  
- **Interactive Filters:** Allows drill-down by subcategory and time period  

---

## 📂 Datasets Used

| File Name | Description | Key Columns |
|------------|--------------|--------------|
| `Customers.csv` | Customer and segment details | Customer ID, Segment, Country, Region |
| `Location.csv` | Customer location mapping | City, State, Postal Code, Region |
| `Orders.csv` | Transaction-level sales data | Order ID, Product ID, Sales, Profit, Quantity |
| `Products.csv` | Product details and categories | Product ID, Category, Sub-Category, Product Name |

All datasets were connected and joined in Tableau using **Customer ID** and **Product ID** as primary keys.

---

## 🧮 Data Integration in Tableau

**Steps:**
1. Open **Tableau Desktop / Tableau Public**
2. Connect to all four `.csv` datasets
3. Create the following joins:
   - `Orders.Customer ID` → `Customers.Customer ID`
   - `Orders.Product ID` → `Products.Product ID`
   - `Customers.City` → `Location.City`
4. Use **Inner Joins** for consistent record matching
5. Verify and clean columns for accurate data types (Sales → Number, Date → Date)

---

## 📊 Dashboard Insights (2023)

| Metric | Value | Change vs PY | Insight |
|--------|--------|--------------|----------|
| **Total Sales** | 💰 $733K | ▲ 20.4% | Strong YoY revenue growth |
| **Total Profit** | 💵 $93K | ▲ 12.5% | Healthy profit margin improvement |
| **Total Quantity** | 📦 12K | ▲ 26.8% | Increased product sales volume |
| **Top Subcategory** | 📱 Phones | High revenue and profit margin |
| **Lowest Subcategory** | ⚙️ Fasteners | Consistent losses |
| **Peak Month** | 🎄 December | Highest seasonal sales |
| **Low Month** | ❄️ January | Post-holiday sales dip |

---

## 📊 Visual Components

- **KPI Dashboard** – Sales, Profit, and Quantity with YoY comparison  
- **Sales by Subcategory** – Bar chart comparing 2023 vs 2022  
- **Sales & Profit Trends** – Dual-line chart for sales and profit tracking  
- **Customer Distribution Map** – Regional segmentation view  
- **Interactive Filters** – By year, subcategory, and region  

---

## 🛠 Tools & Technologies
- **Tableau Desktop / Tableau Public**
- **Microsoft Excel / CSV Files**
- **Data Cleaning & Transformation**
- **Data Visualization & Storytelling**

---

## 🧠 Insights & Business Impact
- Revenue increased by **20% YoY**, driven by strong growth in electronics and office supplies.
- Profit margin improved despite higher quantity sold, indicating better cost control.
- Identified **Phones, Chairs, and Binders** as key revenue contributors.
- Enabled management to make faster, data-driven strategic decisions.

---

## 📈 Skills Demonstrated
- Tableau Dashboard Development  
- Data Integration & Relationship Modeling  
- KPI Metric Design & Trend Analysis  
- Profitability & Performance Insights  
- Data Storytelling & Visualization Design  

---

## 📄 Project Files
📁 `Sales & Customer Dashboards.twbx` – Tableau packaged workbook  
📄 `Customers.csv` – Customer details  
📄 `Location.csv` – Location information  
📄 `Orders.csv` – Transactional data  
📄 `Products.csv` – Product catalog  
🖼 `Screenshot 2025-11-11 091002.png` – Dashboard preview image  

