# 🛒 Blinkit Sales Analysis Dashboard | Microsoft Excel

## 📌 Project Overview

This project focuses on analyzing Blinkit's grocery sales performance using **Microsoft Excel** to build an interactive and dynamic sales analysis dashboard.

The objective is to transform raw grocery sales data into meaningful business insights by analyzing product categories, fat content, outlet performance, outlet locations, outlet sizes, and establishment years.

The dashboard enables users to monitor key business performance indicators (KPIs), identify sales trends, compare outlet performance, and explore business metrics using interactive slicers and filters.

## 🎯 Business Objectives

The main objectives of this project are:

- Analyze overall sales performance and revenue generation.
- Identify sales distribution based on product fat content.
- Understand sales performance across different item categories.
- Analyze outlet performance based on establishment year.
- Compare sales across different outlet sizes and locations.
- Evaluate sales performance across different outlet types.
- Build an interactive dashboard to support data-driven business decisions.

## 📊 Dataset Description

The dataset contains approximately **8,523 records and 12 original columns**, representing grocery item sales and outlet information.

### Dataset Attributes

| Column | Description |
|---|---|
| Item Fat Content | Fat classification of the product (Low Fat / Regular) |
| Item Identifier | Unique product identification code |
| Item Type | Category of the grocery product |
| Outlet Establishment Year | Year in which the outlet was established |
| Outlet Identifier | Unique outlet identification code |
| Outlet Location Type | Outlet location classification (Tier 1, Tier 2, Tier 3) |
| Outlet Size | Outlet size (Small, Medium, High) |
| Outlet Type | Type of grocery outlet |
| Item Visibility | Visibility percentage of the product |
| Item Weight | Weight of the product |
| Sales | Revenue generated from the product |
| Rating | Customer rating for the purchased product |

An additional Serial Number column was created during the analysis to calculate the total number of items.

## 📈 Key Performance Indicators (KPIs)

The dashboard includes four major KPIs:

| KPI | Description |
|---|---|
| Total Sales | Overall revenue generated from all products |
| Average Sales | Average revenue generated per sales record |
| Number of Items | Total number of item records |
| Average Rating | Average customer rating across the dataset |

### Initial Dataset Summary

The following values are demonstrated in the project before applying dashboard filters:

- **Total Sales:** Approximately $1.20 Million
- **Average Sales:** Approximately $141
- **Number of Items:** 8,523
- **Average Rating:** 4.0

*Note: These are the initial unfiltered dashboard values shown in the tutorial.*

## 🧹 Data Cleaning and Preparation

Before creating the dashboard, the raw dataset was examined and cleaned to improve data consistency and reliability.

The following activities were performed:

1. Converted the raw dataset into an Excel Table using `Ctrl + T`.
2. Identified inconsistent values in the Item Fat Content column.
3. Standardized `LF` and `Low Fat` into `Low Fat`.
4. Standardized `R` and `Regular` into `Regular`.
5. Checked columns for missing values and inconsistencies.
6. Verified numeric fields such as Sales, Item Weight and Rating.
7. Reviewed the outlet establishment year and outlet-related attributes.
8. Created a Serial Number column to calculate the total number of records.

## 📊 Exploratory Data Analysis and Visualizations

The dashboard contains the following visualizations:
![Dashboard overview](icons/Screenshot 2026-12-04 112421.jpg)

### 1. Total Sales by Fat Content
- Visualization: Donut Chart
- Analyzes total sales distribution between Low Fat and Regular products.
- Helps understand the contribution of different product fat categories.

### 2. Total Sales by Item Type
- Visualization: Bar Chart
- Compares sales across different grocery product categories.
- Helps identify product categories contributing to overall revenue.

### 3. Fat Content by Outlet
- Visualization: Stacked Column Chart
- Compares Low Fat and Regular product sales across outlets.
- Helps understand product category performance across outlet segments.

### 4. Sales by Outlet Establishment Year
- Visualization: Line Chart
- Analyzes sales trends based on the year outlets were established.
- Helps understand sales distribution across outlet establishment periods.

### 5. Sales by Outlet Size
- Visualization: Column Chart
- Compares sales performance across Small, Medium and High outlet sizes.
- Helps evaluate the contribution of different outlet sizes.

### 6. Sales by Outlet Location
- Visualization: Funnel Chart
- Analyzes sales across Tier 1, Tier 2 and Tier 3 outlet locations.
- Helps compare sales contributions across geographical outlet segments.

### 7. Outlet Type Performance
- Visualization: Summary Matrix
- Compares different outlet types using:
  - Total Sales
  - Average Sales
  - Number of Items

## 🎛️ Interactive Dashboard Features

The dashboard is designed to be fully interactive using Excel Slicers.

### Available Filters

**1. Outlet Size**
- High
- Medium
- Small

**2. Outlet Location**
- Tier 1
- Tier 2
- Tier 3

**3. Item Type**
- Allows users to filter the dashboard by individual grocery categories.

### Additional Features

- Dynamic KPI cards that update based on selected filters.
- Connected slicers across multiple Pivot Tables and Pivot Charts using Report Connections.
- Clear Filter functionality to restore the complete dataset view.
- Navigation buttons to move between Dashboard, Analysis and Raw Data sheets.
- Consistent dashboard formatting using Blinkit's yellow and green color theme.

## 🛠️ Tools and Technologies Used

| Tool / Feature | Purpose |
|---|---|
| Microsoft Excel 2021 | Dashboard development and analysis |
| Excel Tables | Structured data management |
| Pivot Tables | Data aggregation and summarization |
| Pivot Charts | Visual representation of sales metrics |
| Excel Slicers | Interactive filtering |
| Excel Formulas | Dynamic KPI references |
| Conditional Formatting | Data presentation |
| Shapes and Text Boxes | Dashboard layout and design |
| Hyperlinks | Dashboard navigation |

## 🔄 Project Workflow

The project follows the below workflow:

1. Data Collection
2. Data Understanding
3. Data Cleaning and Standardization
4. Data Validation
5. KPI Calculation
6. Pivot Table Creation
7. Pivot Chart Development
8. Dashboard Design and Formatting
9. Slicer Integration
10. Dashboard Testing and Validation
11. Business Insights Generation

## 💡 Business Insights and Applications

This dashboard helps business stakeholders:

- Understand overall grocery sales performance.
- Compare product category contributions.
- Evaluate the sales distribution of Low Fat and Regular products.
- Monitor outlet sales based on establishment year.
- Compare sales across different outlet sizes.
- Analyze sales performance across outlet location tiers.
- Evaluate the contribution of different outlet types.
- Make informed decisions through interactive data exploration.

The dashboard provides a consolidated view of sales performance and allows business users to explore different dimensions without manually filtering the raw dataset.


## ▶️ How to Use This Project

1. Clone or download this repository.
2. Download the Excel workbook.
3. Open the workbook using Microsoft Excel 2019 or later (Excel 2021 was used for development).
4. Navigate to the Dashboard worksheet.
5. Use the available slicers to filter the data.
6. Explore the KPIs and charts to understand different sales dimensions.
7. Use the navigation buttons to access the analysis sheets and raw dataset.

## 🎓 Key Learning Outcomes

Through this project, I gained practical experience in:

- Data cleaning and standardization.
- Understanding business requirements.
- Exploratory Data Analysis (EDA).
- Creating and managing Pivot Tables.
- Building interactive Pivot Charts.
- Developing dynamic KPI cards.
- Implementing Excel Slicers and Report Connections.
- Designing professional business dashboards.
- Converting raw business data into actionable insights.



---

## 👨‍💻 Author

**Vijaysimha Sathuluri**

Aspiring Data Analyst | Excel | SQL | Power BI | Data Visualization

This project demonstrates practical Excel data analytics skills, from raw data preparation to interactive dashboard development.

⭐ If you find this project useful, feel free to explore the repository and share your feedback!
