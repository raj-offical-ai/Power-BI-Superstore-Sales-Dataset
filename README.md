# Superstore Sales Dashboard – Power BI

## Project Overview
**Project Name:** Superstore Sales Dashboard  
**Tool:** Microsoft Power BI Desktop  
**Dataset/Table:** `Sample - Superstore`  
**Report File:** `Superstore Sales Dataset(1).pbix`

This project presents Superstore sales information in an interactive Power BI report. It provides a high-level sales dashboard and a separate order-level details page for reviewing transaction information.

## Report Pages

### 1. Sales_Dashboard
The main dashboard contains the following visuals:

- **Sales by Category:** Column chart showing total Sales by Category.
- **Profit by Region:** Column chart showing total Profit by Region.
- **Sales KPI Card:** Displays Sales.
- **Profit KPI Card:** Displays Profit.
- **Discount KPI Card:** Displays Discount.
- **Quantity KPI Card:** Displays Quantity.
- **Region Slicer:** Allows the report to be filtered by Region.
- **Category Slicer:** Allows the report to be filtered by Category.
- **Sales by Sub-Category:** Clustered bar chart showing Sales by Sub Category.

The dashboard page also has a page-level Shipping Mode filter configured for **Second Class** and **Standard Class**.

### 2. Order_Details
This page contains a table visual with order-level fields:

- Order ID (three fields named `Order ID.1`, `Order ID.2`, and `Order ID.3` in the report definition)
- Ship Date
- Shipping Mode
- Customer Name
- Segment
- City
- State
- Region
- Category
- Sub Category
- Sales
- Quantity
- Profit

Use this page to review the order and customer details shown in the table.

## Key Analysis Areas
- Sales performance by Category.
- Profit performance by Region.
- Sales contribution by Sub-Category.
- KPI overview for Sales, Profit, Discount, and Quantity.
- Order-level review by customer, location, shipping mode, and product category.

## How to Use the Report
1. Open `Superstore Sales Dataset(1).pbix` in Power BI Desktop.
2. Select the **Sales_Dashboard** page to view the summary visuals.
3. Use the **Region** and **Category** slicers to narrow the dashboard view.
4. Review the Sales, Profit, Discount, and Quantity KPI cards.
5. Compare Sales by Category, Profit by Region, and Sales by Sub-Category.
6. Select **Order_Details** to inspect the order-level table.

## Files
- `Superstore Sales Dataset(1).pbix` – Power BI report file.
- `README.md` – Project documentation.

https://drive.google.com/file/d/1uRK9VZnqE7Vn1X2KkxTstPERy0amJ4fA/view?usp=sharing


## Notes
- This README describes the report pages and visuals found in the supplied PBIX file.
- No unverified claims about data cleaning steps, DAX measures, relationships, or additional analysis have been included.
- Refreshing the report may require the original dataset/source connection to be available in Power BI Desktop.

