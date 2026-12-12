AdventureWorks Sales & Performance Dashboard (Power BI)

An interactive, multi-page business intelligence report built in Microsoft Power BI using the AdventureWorks dataset. This project analyzes sales performance, profitability, product return rates, and customer purchasing behavior to support data-driven business decisions.

Project Overview

The goal of this dashboard is to give stakeholders a clear view of revenue trends, profit margins, product-level return risks, and individual customer value. The report is structured into three connected pages with dynamic filtering and drill-through capabilities.

Key Business Metrics Tracked

• Total Orders: Overall order volume across regions and time periods
• Total Revenue: Gross sales revenue generated across product categories
• Total Profit & Profit Margin %: Net profitability and margin efficiency
• Total Units Sold: Item-level sales volume
• Return Rate %: Percentage of sold units returned, used to identify quality or expectation gaps

Dashboard Pages & Features


1. Executive Sales Overview

• KPI Summary Strip: High-level cards displaying Total Orders, Total Revenue, Total Profit, and Profit Margin %.
• Interactive Slicers: Filter performance dynamically by Region and Year.
• Monthly Revenue Trend: Column chart tracking Total Revenue by Month to highlight seasonality and peak sales periods.
• Top Customers Breakdown: Ranked view of highest-revenue customers to identify key accounts.

2. Product & Return Rate Analysis

• Category & Product Matrix: Hierarchical drill-down table displaying units sold, revenue, profit margin, and return rates across product categories and individual SKUs.
• Units Sold vs. Return Rate % Scatter Plot: Visual correlation analysis comparing sales volume against return frequency to flag high-volume, high-return products.

3. Customer Purchase Profile (Drill-Through)

• Customer Demographics Card: Displays selected customer details including Full Name, Occupation, Annual Income, and Total Children.
• Customer KPIs: Dedicated cards for the selected customer's Total Orders and Total Revenue.
• Purchased Products Table: Itemized breakdown of every product and category purchased by the customer, complete with a Back navigation button to return to the main report.

Data Modeling & DAX Measures

The report follows a Star Schema data model connecting sales and returns fact tables to Product, Customer, Territory/Region, and Calendar dimension tables.

Core DAX Formulas

dax
Total Orders = DISTINCTCOUNT(Sales[OrderNumber])

Total Revenue = SUMX(Sales, Sales[OrderQuantity] * Related(Products[ProductPrice]))

Total Cost = SUMX(Sales, Sales[OrderQuantity] * Related(Products[ProductCost]))

Total Profit = [Total Revenue] - [Total Cost]

Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0)

Total Units Sold = SUM(Sales[OrderQuantity])

Total Returns = SUM(Returns[ReturnQuantity])

Return Rate % = DIVIDE([Total Returns], [Total Units Sold], 0)
Use code with caution.

Tools & Skills Demonstrated

• Power Query (ETL): Data cleaning, type formatting, table merging, and relationship preparation.
• Data Modeling: Star schema design with one-to-many active relationships and a dedicated Calendar table.
• DAX (Data Analysis Expressions): Custom calculated measures using iterators (SUMX), safe division (DIVIDE), and distinct counts.
• Report Design & UX: Custom theme styling, KPI cards, hierarchical matrices, scatter plot outlier analysis, and drill-through page navigation.

How to Use This Repository

1. Download the AdventureWorks_Sales_Dashboard.pbix file from this repository.
2. Open the file in Power BI Desktop (free download from Microsoft).
3. Use the top slicers (Region, Year, Category) to filter data, or right-click any customer name on Page 1 and select Drill through -> Customer Profile to inspect individual customer activity.


