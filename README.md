# Sales Data Analysis Dashboard -- Power BI

## Dashboard Link

Power BI Service Dashboard: *Add your published Power BI report link
here.*

## Problem Statement

The objective of this project is to analyse store sales data and
understand product performance, sales trends, profitability, quantity
sold, promotional performance, and city-wise sales distribution.

The dashboard provides interactive views that help users identify the
best- and worst-performing products, compare sales and profit over time,
and explore how performance changes when different date and category
filters are applied.

## Dataset

-   **Dataset name:** Store Data
-   **Source:** Kaggle
-   **File:** `Store Data.xlsx`
-   **Import method:** The Excel workbook was imported directly into
    Power BI.
-   **Kaggle link:** Not included, as requested.

The workbook contains the following tables:

  Table                           Rows (excluding header) Purpose
  ----------------------------- ------------------------- ------------------------
  Dim Customers                                        50 Customer information
  Dim Product                                          30 Product details
  Dim Promotion                                         5 Promotion information
  Sales fact table (`Sheet3`)                       3,510 Sales transaction data

## Steps Followed

### Step 1: Load Data

The `Store Data.xlsx` Excel workbook was imported into Power BI Desktop.
The workbook contains customer, product, promotion, and sales
transaction data.

### Step 2: Data Cleaning and Transformation

The data was prepared in Power Query Editor. The following operations
were performed:

-   Removed duplicate rows.
-   Handled null and blank values.
-   Changed column data types where required.
-   Renamed columns.
-   Removed unnecessary columns.
-   Created or modified columns where required.

### Step 3: Data Profiling

Data profiling options were used to review the quality and distribution
of the data and to identify potential data-quality issues during
preparation.

### Step 4: Data Modelling

A Star Schema was created using the sales table as the fact table and
the customer, product, and promotion tables as dimension tables.

The relationships were established using primary-key and foreign-key
columns. One-to-Many (1:\*) cardinality was used for the relationships.

The model includes:

-   `Sheet3` -- Sales fact table
-   `Dim Customers` -- Customer dimension
-   `Dim Product` -- Product dimension
-   `Dim Promotion` -- Promotion dimension

### Step 5: DAX Calculations

DAX measures were created for the dashboard's key calculations,
including:

-   Net Sales
-   Net Profit
-   Total Quantity Sold
-   Average Discount
-   Top 5 and Bottom 5 product analysis

DAX functions used include `SUM()`, `CALCULATE()`, `RANKX()`,
`FILTER()`, `ALL()`, and `DIVIDE()`.

*Note: The exact DAX expressions are not included here because the
formula text has not yet been supplied. They can be added after checking
the measures in the Power BI file.*

### Step 6: Top and Bottom 5 Analysis

A report page was created to compare the top-performing and
lowest-performing products using:

-   Sales
-   Quantity sold
-   Profit

This page helps identify products with the strongest and weakest
performance across these metrics.

### Step 7: Sales Dashboard Overview

An overview page was created to present key sales information through
visualisations, including:

-   Net Sales by Date
-   Net Profit versus Net Sales
-   Average Discount Value by Promotion Name
-   Discount Value by City

### Step 8: Sales, Profit and Quantity Analysis

A separate report page was created to explore Sales, Profit, and
Quantity in relation to the selected date range. A date-range filter
allows users to examine performance over a chosen period.

### Step 9: Filters and Interactivity

Interactive report features were added, including:

-   Date Range Slicer
-   Product Name Filter
-   Promotion Name Filter
-   City Filter
-   Dynamic Top 5 / Bottom 5 selection
-   Edit Interactions between visuals
-   Drill-down and Drill-through functionality

These features allow users to filter the report and explore the data
from different perspectives.

### Step 10: Dashboard Publication

The report can be published to Power BI Service and its shareable report
link can be added in the **Dashboard Link** section above.

## Dashboard Snapshots

### 1. Top/Bottom 5 Analysis

This page presents the top 5 and bottom 5 products by Sales, Quantity,
and Profit.

![Top/Bottom 5 Analysis](Screenshots/Top_Bottom_5_Analysis.webp)

### 2. Sales Dashboard Overview

This page provides an overview of sales trends, net profit versus net
sales, promotional discounts, and city-wise discount value.

![Sales Dashboard Overview](Screenshots/Sales_Dashboard_Overview.webp)

### 3. Sales, Profit and Quantity Analysis

This page allows users to compare Sales, Profit, and Quantity using a
date-range filter.

![Sales, Profit and Quantity
Analysis](Screenshots/Sales_Profit_Quantity_Date_Filter.webp)

## Insights

The dashboard is designed to help users explore the following business
questions:

1.  Which products are among the top 5 and bottom 5 based on Sales?
2.  Which products perform best and worst based on Quantity Sold?
3.  Which products generate the highest and lowest Profit?
4.  How do Net Sales change over time?
5.  How do Net Profit and Net Sales compare?
6.  How does the average discount vary by Promotion Name?
7.  How is Discount Value distributed across cities?
8.  How do Sales, Profit, and Quantity change for a selected date range?

**Note:** Specific product names, totals, rankings, and numerical
findings should be added after validating the dashboard values. No
numerical business conclusions have been assumed in this README.

## Tools and Technologies

-   Power BI Desktop
-   Power Query
-   DAX
-   Microsoft Excel
-   Data Modelling (Star Schema)
-   Data Visualisation
