 [Українська](README.uk.md) | [English](README.md)

# Excel Sales Analysis Dashboard

Microsoft Excel • Data Cleaning • Data Preparation • Lookup Functions • Pivot Tables • Data Analysis • Dashboard Development • Data Visualization

## 📌 Project Overview

This project focuses on analyzing sales data using Microsoft Excel. It covers data preparation from multiple related tables, analysis of business metrics, and development of an interactive dashboard.

**Project Goal:** to prepare an analytical dataset, analyze sales performance, and present the results in an interactive dashboard for business reporting.

## 📌 Dashboard Preview

![Dashboard](screenshots/dashboard.png)

[Download Excel Workbook](https://github.com/NataliaGnitetska/excel-sales-analysis-dashboard/raw/refs/heads/main/Excel_Sales_Analysis_Dashboard.xlsx)

## 📌 Dataset

The project uses an artificially generated sales dataset.

The dataset consists of three tables:
- **Orders** — order details, dates, products, and sales managers.
- **Customers** — customer names, cities, and segments.
- **Products** — product names, categories, and prices.

**Dataset Size:**
- Orders — 500 records.
- Customers — 50 records.
- Products — 30 records.

Order period: January 3, 2025 – December 31, 2025.

## 📌 Data Model

The tables are linked through the Customer ID and Product ID fields, forming a simple relational data model.

```text
Customers
    ▲
    │ Customer ID
    │
  Orders
    │
    │ Product ID
    ▼
  Products
```

## 📌 Data Quality Checks

Before analysis, data accuracy and consistency were checked:

- No missing values.
- Customer ID and Product ID are unique in their respective lookup tables.
- All Customer ID and Product ID values in the Orders table exist in the corresponding tables.
- Order Date was converted to Excel date format.

## 📌 Data Preparation

A unified analytical table was created based on Orders, with additional information from the Customers and Products tables.

Key operations:
- **VLOOKUP** — retrieving customer names, cities, and segments.
- **INDEX + MATCH** — retrieving product names, categories, and prices.
- Calculating **Revenue** using the formula `Qty × Unit Price`.

The prepared table served as the data source for Pivot Tables, charts, and the dashboard.

## 📌 Data Analysis

Pivot Tables were used to analyze key aspects of sales:

- Revenue trends throughout the year.
- Revenue by product categories and individual products.
- Revenue by cities and customer segments.
- Sales manager performance.
- Units sold by product category.

## 📌 Interactive Dashboard

An interactive dashboard was created in Microsoft Excel to provide an overview of sales performance and support business decision-making.

**Key Components:**

- KPI Cards: Total Revenue, Total Orders, Total Quantity Sold, and Average Order Value.
- Pivot Charts: revenue by month, category, city, customer segment, and sales manager, as well as the Top 10 products by revenue.
- Interactive Slicers for filtering by product category, customer segment, and city.

Changing the filters automatically updates the metrics and charts, allowing users to explore the data from different perspectives.

## 📌 Key Findings & Business Recommendations

- **Sales Seasonality:** September recorded the highest revenue, while January had the lowest. These trends should be considered when planning inventory and marketing campaigns.
- **Categories & Products:** The **Tech** category generated the highest revenue, while **Laptop** was the top-performing product by revenue. Maintaining their availability and exploring opportunities to expand the product range may be beneficial.
- **Sales Geography:** **Kyiv** generated the highest revenue. Opportunities to increase sales in other cities could be explored.
- **Customer Segments:** The **Regular** and **VIP** segments accounted for the largest share of revenue. Customer retention and loyalty initiatives could help maintain their contribution.
- **Sales Manager Performance:** **Oleh** generated the highest revenue among sales managers. His approach could be analyzed and shared with the team to encourage knowledge exchange.
- **Sales Structure:** **Accessories** had a higher sales volume than **Furniture**, but generated less revenue. Evaluating average product prices and opportunities to increase revenue in this category may be worthwhile.

## 📌 Key Skills

- **Data Preparation:** Excel Tables, structured references, Data Validation.
- **Data Handling:** VLOOKUP, INDEX + MATCH, COUNTIF, COUNTA, IF, MIN, MAX.
- **Analysis:** Pivot Tables, sorting, Top 10 Filters.
- **Visualization:** Pivot Charts, KPI Cards, Slicers, Conditional Formatting.
