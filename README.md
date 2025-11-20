
Sales Analysis Project Link: https://app.powerbi.com/links/vkYk5FFDs3?ctid=e408812f-66d9-44bc-8c97-c834ca4e5fca&pbi_source=linkShare

📊 Sales Analysis Power BI Dashboard

A comprehensive Sales Analytics Dashboard built using Power BI to analyze customer behavior, product performance, promotional impact, and long-term sales trends. This dashboard provides business insights with interactive visuals, DAX calculations, filters, and data modeling best practices.

🚀 Project Overview

This Power BI project analyzes a multi-year sales dataset to answer business questions such as:

Who are the top customers by sales and profit?

What are the top & bottom performing products?

How do sales and profit trend over time?

What is the impact of discounts and promotions?

How do different date filters affect YoY performance?

The dashboard helps management make informed decisions in marketing, product planning, and customer strategy.

🧩 Data Model Overview

Your star-schema model includes:

Fact Table

CustomerID

Date (dd/mm/yyyy)

Discount Percentage

Discount Value

Index

Net Sales

Price Per Unit

Product ID

Profit

Dimension Tables
Dim Customers

Customer ID

Customer Name

City

State

Pincode

Phone

Email

Dim Product

Product ID

Product Name

Product Line

Price Per Unit

Dim Promotion

Promotion Name

Ad Type

Coupon Code

Price Reduction Type

Percentage

Date Table 1 & Date Table 2

Standard calendar date columns used for slicers

Used for year-on-year comparison filters

🔗 Relationships (Joins)
From Table	Column	To Table	Column	Cardinality	Type
Fact Table	CustomerID	Dim Customers	Customer ID	Many-to-One	Single direction
Fact Table	Product ID	Dim Product	ProductID	Many-to-One	Single direction
Fact Table	Date	Date Table 1	Date	Many-to-One	Single direction
Fact Table	Date	Date Table 2	Date	Many-to-One	Single direction
Fact Table	Coupon Code	Dim Promotion	Coupon Code	Many-to-One	Single direction

This ensures clean filtering and proper relationship flow.

🧮 DAX Measures Used

(From your screenshots)

1️⃣ Sum Of Net Sales
Sum Of Net Sales = SUM('Fact Table'[Net Sales])

2️⃣ Total Profit
Total Profit = SUM('Fact Table'[Profit])

3️⃣ Total Quantity
Total Quantity = SUM('Fact Table'[Index])

(Additional hidden measures from visuals such as Average Discounts & Sales Trends may exist)

Let me know if you want me to list all of them — I can help extract more if needed.

📈 Report Pages & Visuals
📌 Page 1 — Sum Of Net Sales (Customer Analysis)

Visuals:

Bar chart: Sum of Net Sales by CustomerID

Bar chart: Total Profit by CustomerID

This page highlights your highest-value customers.

📌 Page 2 — Top & Bottom 5 Product Analysis

Visuals:

Top 5 Products by Sales

Top 5 Products by Quantity

Top 5 Products by Profit

Bottom 5 Products by Sales

Bottom 5 Products by Quantity

Bottom 5 Products by Profit

This helps measure product-level performance and identify improvement areas.

📌 Page 3 — Sales Trend

Visuals:

Total Orders (Card)

Average Discount by Promotion Category

Scatter plot: Profit vs Net Sales

Line/Scatter visual: Sales Trends Over Time (2020–2024)

This page shows:

Seasonal spikes

Promotion impact

Profit-sales relationship

📌 Page 4 — Year-on-Year Sales Analysis

Visuals:

Date Filter 1 (Date Table 1)

Date Filter 2 (Date Table 2)

Bar chart: Net Sales (Sales 1 vs Sales 2)

Bar chart: Total Profit

Bar chart: Total Quantity Sold

This enables YoY comparison using independent date tables.

🛠️ Tools & Technologies Used

Power BI Desktop

Power Query (data transformation)

DAX (custom calculations)

Star Schema Data Modeling

Interactive Visualizations

Time Intelligence Filters
