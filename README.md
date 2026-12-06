# E-Commerce Sales Analysis – Power BI (DAX and Data Visualization)

## Project Overview
This project involves modeling e-commerce sales data in Power BI, writing DAX calculated columns and measures, and building visuals to analyze sales, profit, targets and order patterns.

## Tools Used
- Power BI Desktop
- DAX (Data Analysis Expressions)

## Dataset
Three CSV files were used:

- **List of Orders:** Order IDs, order dates, customer names, city and state.
- **Order Details:** Order IDs, category, sub-category, quantity, amount and profit.
- **Sales Target:** Monthly sales targets for each product category.

## Tasks Performed

### 1. Date Table
- Created a `Date_Table` using `CALENDAR` with the minimum and maximum Order Date, so it covers exactly the period of the data.
- Added Year, Month, Month_Name and Day_Name columns.
- Marked it as a date table so time intelligence functions like `TOTALYTD` work correctly.
- Created a Year and Month_Name hierarchy so months show in order from April 2018 to March 2019 in the line chart and matrix.

### 2. Calculated Columns
Created in the Order Details table:

- **Category Type:** combined Category and Sub-Category into one column.
- **Revenue:** multiplied Amount by Quantity to get revenue per order line.
- **Sales Category:** compared each Amount with the average Amount and labelled it Above Average or Below Average.

Created in other tables:

- **Target Month (Sales target):** the month values in the target file (like "Apr-18") were read by Power BI as a day and month of 2026 (18 April 2026). I made a new column that takes the 18 as the year 2018 and sets the date to the 1st of that month. This gives a proper date that can be related to the Date_Table.
- **map_location (List of Orders):** combined City with "India" so the map plots each city in the right country. Without it, a city like Surat was placed in Australia.

### 3. Data Modeling
Created relationships in Model View:

- Order Details and List of Orders using Order ID (many-to-one), so order details can be filtered by city, state and date.
- List of Orders and Date_Table using Order Date and Date, so sales can be analyzed by month.
- Sales target and Date_Table using Target Month and Date, so targets can be shown by month next to sales.
- Sales target and Order Details using Category (many-to-many), because Category repeats in both tables and is the only common field. This lets targets and actual sales be compared by category.

### 4. Calculated Measures

- **count_of_orders:** distinct count of Order ID, because each order has several lines in Order Details.
- **Average_profit_Delhi:** average profit with a filter on the city Delhi.
- **YTD_sales:** year-to-date total of sales using `TOTALYTD` with the Date_Table.
- **Total_sales:** sum of Amount. I used Amount instead of Revenue because the sales targets are on the same scale as Amount.
- **Total_sales_target:** sum of Target.
- **min_sales_target:** minimum Target, used in the multi-row card for the minimum target by category.
- **max_profit_margin:** highest profit divided by amount, used in the donut chart by sub-category.
- **min_date and max_date:** first and last order date.

### 5. Data Visualization

| Page | Visual | Fields Used |
|---|---|---|
| Sales Target Achievement by Category | Clustered column chart | Axis: Category. Values: Amount, Target |
| Max Profit Margin by Sub-Category | Donut chart | Legend: Sub-Category. Values: max_profit_margin |
| Monthly Sales Trend | Line chart | X axis: Year and Month_Name hierarchy. Y axis: Amount |
| Comparison of Profit and Quantity by Sub-Category | Scatter chart | Details: Sub-Category. X axis: Quantity. Y axis: Profit |
| Comparison of Total Sales Amount and Target | Cards and multi-row card | Cards: Total_sales, Total_sales_target. Multi-row card: min_sales_target by Category |
| Sales Performance Matrix | Matrix | Rows: Year and Month_Name hierarchy. Columns: Category. Values: Total_sales, Total_sales_target |
| Geographic Sales Analysis | Map | Location: map_location. Bubble size: Total_sales |
| Sales Distribution by Sub-Category | Treemap | Group: Sub-Category. Values: Total_sales |
| Order Count Analysis by State | Funnel chart | Category: State. Values: count_of_orders |
| Calculated measures | Cards | Average_profit_Delhi, count_of_orders, YTD_sales, Total_sales, max_profit_margin, min_date, max_date |

### 6. Formatting
Formatted each chart with titles, data labels, axis titles and colours.

## Key Concepts Practiced
- Data modeling and relationships
- Date table and time intelligence
- Calculated columns
- DAX measures
- Data visualization and chart formatting

## Outcome
Built a data model with a date table and relationships between the order, order detail and target tables, created calculated columns and measures with DAX, and presented sales, profit, target and order analysis through a set of formatted Power BI visuals.
