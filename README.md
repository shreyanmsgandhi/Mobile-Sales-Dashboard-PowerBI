# 📱 Mobile Sales Dashboard | Power BI

An interactive **Power BI dashboard** that analyses three years of mobile phone sales across brands, models, cities, payment methods and customer ratings, with time-intelligence reports (**MTD** and **Same Period Last Year**).

---

## 📌 Project Overview

A mobile retailer needs one place to answer questions like:

- How much did we sell, and how many units and transactions was that?
- Which **brands and models** drive the most revenue?
- Which **cities** are strongest?
- How do customers **pay**, and how do they **rate** us?
- How is this month doing compared with the **same period last year**?

This dashboard answers all of these with interactive slicers and drill-down visuals.

## 🎯 Objectives

- Track key KPIs: Total Sales, Total Quantity, Transactions, Average Price
- Compare performance by Brand, Mobile Model, City and Day of Week
- Analyse payment-method mix and customer rating distribution
- Build time-intelligence reports (Month-to-Date and Same Period Last Year)

---

## 📂 Dataset

| Item | Details |
|---|---|
| File | `raw/Mobile_Sales_Data.xlsx` |
| Rows | 3,835 transactions |
| Period | 9 Oct 2021 – 8 Oct 2024 |
| Brands | 5 (Apple, Samsung, OnePlus, Vivo, Xiaomi) |
| Mobile models | 15 |
| Cities | 19 |
| Payment methods | UPI, Debit Card, Credit Card, Cash |

**Columns:** Transaction ID, Day, Month, Year, Day Name, Brand, Units Sold, Price Per Unit, Customer Name, Customer Age, City, Payment Method, Customer Ratings, Mobile Model

---

## 🧹 Data Preparation (Power Query)

- Combined Day, Month and Year into a proper **Date** column
- Standardised inconsistent **Day Name** values (e.g. `Sat` / `Saturday`, `Wed` / `Wednesday`)
- Created a **Rating Status** column from Customer Ratings
- Created a **Custom_Calendar** date table for time-intelligence functions
- Checked for nulls and duplicates (none found)

---

## 🧮 DAX Measures

```DAX
Total_Quantity = SUM ( Sales_Data[Units Sold] )

Total_Sales =
SUMX ( Sales_Data, Sales_Data[Units Sold] * Sales_Data[Price Per Unit] )

Transactions = COUNTROWS ( Sales_Data )

Average_Price = AVERAGE ( Sales_Data[Price Per Unit] )

MTD = TOTALMTD ( [Total_Sales], Custom_Calendar[Date].[Date] )

Same Period Last Year =
CALCULATE ( [Total_Sales], SAMEPERIODLASTYEAR ( Custom_Calendar[Date].[Date] ) )
```

---

## 📊 Dashboard Pages

### 1️⃣ Dashboard (main page)
- **KPI cards:** Total Sales (769M), Total Quantity (19K), Transactions (4K), Average Price (40.11K)
- **Map:** Total Sales by City
- **Line chart:** Total Quantity by Month
- **Funnel chart:** Ratings by Rating Status (Good, Average, Poor)
- **Pie chart:** Transactions by Payment Method
- **Table:** Brand-wise Total Sales and Transactions
- **Bar chart:** Total Sales by Mobile Model
- **Area chart:** Total Sales by Day Name
- **Slicers:** Mobile Model, Payment Method, Brand, and month buttons
- **Navigation buttons:** MTD Report and Same Period Last Year

![Dashboard](images/Dashboard.png)

### 2️⃣ MTD Report
- Month-to-Date sales trend by Year, Quarter, Month and Day (line chart)
- KPI cards update with the selected period
- Slicers: Mobile Model, Payment Method, Year/Quarter/Month/Day, and month buttons

![MTD Report](images/MTD.png)

### 3️⃣ Same Period Last Year
- Table of Total Sales vs Same Period Last Year by Year and Quarter
- Column charts comparing both by Year, Quarter and Month
- Slicers: Mobile Model, Payment Method, Year/Quarter/Month/Day, and month buttons

![Same Period Last Year](images/SamePeriodLastYear.png)

---

## 🔍 Key Insights

- Total sales of about **₹76.9 crore** (₹769.2 million) from **19,150 units** across **3,835 transactions**
- **Apple** leads in revenue (≈ ₹16.2 cr), but the five brands are very close: Samsung, OnePlus, Vivo and Xiaomi follow within a narrow gap
- **iPhone SE** is the top model by sales, followed by **OnePlus Nord** and **Galaxy Note 20**
- **Delhi** (≈ 26.5% of sales) and **Mumbai** (≈ 16.5%) together contribute over 40% of revenue
- **UPI** is the most used payment method, but all four methods have a fairly even share
- About **39% of transactions** carry a 5-star rating
- In **2023**, sales were about **₹25.3 cr** vs **₹26.2 cr** in 2022, a drop of roughly **3.3%**
- 2021 and 2024 are partial years, so year-wise comparisons should be read with care

---

## 🛠️ Tools & Skills Used

- **Power BI Desktop**: data modelling, visuals, slicers, page navigation
- **Power Query**: data cleaning and transformation
- **DAX**: measures and time intelligence (`TOTALMTD`, `SAMEPERIODLASTYEAR`)
- **Excel**: source data

---

## 📁 Repository Structure

```
📦 Mobile-Sales-Dashboard
 ┣ 📁 raw/
 ┃ ┗ 📄 Mobile_Sales_Data.xlsx
 ┣ 📁 images/        (Dashboard.png, MTD.png, SamePeriodLastYear.png)
 ┣ 📁 icons/         (KPI icons used in the report)
 ┣ 📄 Mobile_Sales_Dashboard.pbix
 ┗ 📄 README.md
```

## ▶️ How to Use

1. Download `Mobile_Sales_Dashboard.pbix` and `raw/Mobile_Sales_Data.xlsx`
2. Open the `.pbix` file in **Power BI Desktop**
3. If asked, update the data source path: *Home → Transform data → Data source settings*
4. Use the slicers and the page navigator to explore
