# # 🛒 FreshMart Supermarkets – Basket Size Investigation

## 📊 Project Overview

This project focuses on analysing FreshMart Supermarkets' transaction and operational data to understand customer purchasing behaviour, basket size trends, and store performance.

The objective is to identify insights that can help FreshMart improve customer spending, increase basket sizes, optimise store operations, and support data-driven business decisions.

The analysis uses a representative dataset covering **1 January 2025 to 31 December 2025** across 42 supermarket stores in South Africa.

## 🎯 Business Objectives

The main objectives of this project are to:

- Analyse customer purchasing behaviour and basket sizes.
- Identify trends in average basket value and number of items purchased.
- Compare purchasing patterns between loyalty and non-loyalty customers.
- Investigate differences in performance across store formats and provinces.
- Understand the impact of nearby competitors on store performance.
- Analyse stockout events and their potential operational impact.
- Provide actionable recommendations to improve business performance.

## 📁 Dataset Description

The Excel workbook contains four main data tables and a data dictionary.

| Table | Description |
|---|---|
| Transactions | Customer purchases and basket information |
| Stores | Store locations, formats and operational characteristics |
| Stockouts | Recorded product category stockout events |
| Data_Dictionary | Definitions of dataset fields |

### Dataset Statistics

- **64,330** transactions
- **42** supermarket stores
- **119** stockout events
- **3** provinces
- **12 months** of transaction data
- Currency: South African Rand (ZAR)

## 🔍 Key Analysis Areas

### 1. Customer Purchasing Behaviour
- Average basket size.
- Average basket value.
- Number of items purchased per transaction.
- Loyalty versus non-loyalty customer behaviour.
- Preferred payment methods.

### 2. Sales and Transaction Trends
- Daily and monthly transaction trends.
- Purchasing behaviour by day of the week.
- Basket value comparisons across different periods.
- Identification of high-performing purchasing periods.

### 3. Store Performance Analysis
- Performance comparison by province.
- Large, Medium and Express store comparisons.
- Store floor area and purchasing patterns.
- Regional store performance.

### 4. Competitor Analysis
- Compare stores with and without nearby competitors.
- Investigate purchasing trends following competitor openings.
- Identify stores potentially affected by competitive pressure.

### 5. Stockout Analysis
- Identify frequently affected product categories.
- Analyse stockout duration.
- Compare stockout events across stores.
- Investigate opportunities to improve inventory management.

## 🗂️ Database Structure

The project contains three main analytical tables:

**Transactions (Fact Table)**
- transaction_id
- store_id
- transaction_date
- day_of_week
- customer_id
- is_loyalty_member
- num_items
- basket_value_zar
- payment_method

**Stores (Dimension Table)**
- store_id
- store_name
- province
- store_format
- floor_area_sqm
- opened_year
- region_manager
- has_nearby_competitor
- competitor_open_date

**Stockouts (Operational Events Table)**
- stockout_id
- store_id
- date
- category
- duration_hours
- note

**Primary Join Key:** `store_id`

The `store_id` field connects the Transactions and Stockouts tables to the Stores table.

## 🛠️ Tools and Technologies

Tools suitable for conducting this analysis include:

- **Microsoft Excel:** Data exploration and preparation.
- **SQL:** Data querying, aggregation and analysis.
- **Power BI:** Interactive dashboards and data visualisation.
- **GitHub:** Project documentation and portfolio management.

## 📈 Expected Business Recommendations

The analysis aims to provide recommendations in the following areas:

1. **Increase Basket Size:** Develop strategies to encourage customers to purchase more items per transaction.
2. **Customer Loyalty:** Improve loyalty programmes to encourage repeat purchases and higher customer spending.
3. **Store Optimisation:** Identify high-performing and underperforming stores and investigate opportunities for improvement.
4. **Inventory Management:** Reduce stockout occurrences through better stock planning and replenishment.
5. **Competitive Strategy:** Develop targeted strategies for stores operating near competing supermarkets.
6. **Data-Driven Decisions:** Use transaction trends to support operational and commercial planning.

## 💡 Project Value

This project demonstrates the application of Business Analytics to real-world supermarket operations.

By combining customer transaction data, store information and stockout events, the analysis aims to transform raw data into meaningful business insights that support strategic decision-making.

## 👨‍💻 Author

**Business Analytics Portfolio Project**

Focus Areas:
- Data Analysis
- SQL
- Business Intelligence
- Data Visualisation
- Customer Behaviour Analysis
- Business Performance Reporting

---

*Dataset: FreshMart Supermarkets – Basket Size Investigation (Representative Extract, 2025).*  
*Currency: South African Rand (ZAR).* 
_Supermarket_Business_Analysis
