# Shopping Trends Dashboard | Excel Data Analysis

An interactive Excel dashboard analyzing **3,900 customer transactions** to explore shopping behavior, purchasing patterns, and sales performance.

![Dashboard Preview]([images/dashboard.png](https://github.com/mo7amedsaied125/Shopping-Trends-Analysis-Excel/blob/main/dashboard.png))

## Project Overview

This project uses Microsoft Excel to turn customer transaction data into an organized analysis and an interactive dashboard. It explores what customers buy, when they shop, how they pay, and how purchasing patterns differ across customer segments.

## Key Findings

| Metric | Result |
|---|---:|
| Total revenue | **$233,081** |
| Number of purchases | **3,900** |
| Average purchase amount | **$59.76** |
| Average review rating | **3.75 / 5** |
| Subscribers | **27%** |
| Discount usage | **43%** |

- Clothing represents approximately **45%** of revenue, followed by Accessories at approximately **32%**.
- Revenue is relatively balanced across seasons. Fall records the highest revenue (**$60.0K**) and Summer the lowest (**$55.8K**).
- Credit Card is the highest-revenue payment method (**$42.6K**), while the six payment methods are relatively close.
- The **25–34** and **45–54** age groups generate the highest revenue; customers aged **65+** generate the least.
- Male customers account for approximately **68%** of revenue and female customers approximately **32%**.
- Montana, Illinois, and California are the top states by revenue in this dataset.

## Project Workflow

### 1. Raw Data
The original dataset is preserved in its own worksheet, with 3,900 records and 19 columns.

### 2. Data Cleaning
A formula-driven cleaning layer was created to:
- Trim and standardize text values.
- Standardize category, payment method, and purchase-frequency labels.
- Validate age and rating ranges.
- Flag questionable values with `CHECK`.
- Create an **Age Group** field for customer segmentation.

### 3. Pivot Table Analysis
The workbook includes 8 PivotTables covering dimensions such as product category, season, payment method, age group, and category by season.

### 4. Interactive Dashboard
The dashboard includes KPI cards and 7 charts, with filters for:
- Category
- Season
- Gender

## Workbook Structure

| Worksheet | Purpose |
|---|---|
| **Raw Data** | Original dataset, preserved unchanged |
| **Cleaning** | Formula-driven cleaning and validation layer |
| **Pivot Tables** | PivotTable analysis |
| **Dashboard** | KPI cards, charts, and interactive filters |
| **Dashboard Data** | Supporting calculations for KPIs and charts |

## Tools & Skills

- Microsoft Excel
- Data Cleaning and Validation
- PivotTables
- Data Analysis
- KPI Design
- Data Visualization
- Interactive Dashboard Development

## How to Use

1. Download `Shopping_Trends.xlsx`.
2. Open the workbook in Microsoft Excel.
3. Navigate to the **Dashboard** worksheet.
4. Use the **Category**, **Season**, and **Gender** filters to explore the results.

## Dataset

The workbook analyzes the Shopping Trends dataset containing 3,900 customer transactions. The original dataset source URL was not included in the supplied project files.

## Author

**Muhammad Saied 
Final-year Communication Engineering Student  
Data Analysis Learner | NTI

- LinkedIn: mohamed-saied-9ba021260
- GitHub:(https://github.com/mo7amedsaied125)
