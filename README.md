# blink-it dasboard
🛒 Blinkit Sales Insights Dashboard
An interactive Power BI dashboard that analyzes Blinkit’s sales, item categories, customer ratings and outlet performance.

1. Short Description / Purpose
This dashboard shows which products and outlets drive Blinkit’s sales. It is intended for business analysts, category managers and operations teams who want to compare performance by outlet size, location, type and item category.

2. Tech Stack
• 📊 Power BI Desktop: report design and visualization
• 📂 Power Query: data cleaning and transformation
• 🧠 DAX: measures for total sales, average sales, item count and average rating
• 📝 Data Modeling: structuring the data for filtering and aggregation
• 📁 File Format: .pbix for development, .png for previews

3. Data Source
Source: https://drive.google.com/drive/folders/1mKh61zKVBnPJN0A5lc77osGNkmNa-loI

Blinkit grocery sales data with item details (type, fat content, visibility, rating) and outlet details (type, size, location tier, establishment year).

4. Features / Highlights
Business Problem
Sales data spread across many items and outlets makes it hard to see what is performing well and where to focus.

Goal of the Dashboard
• Track the main sales KPIs in one view
• Compare performance across outlets and item categories
• Let users filter and switch metrics to explore the data

Walkthrough of Key Visuals
KPI cards

Total Sales Avg Sales No. of Items Avg Rating
$1.20M $141 8,523 3.9

• Slicers: Outlet Location Type, Outlet Size and Item Type
• Metric selector: Total Sales, Avg Sales, No. of Items and Avg Rating
• Fat Content (donut): compares Regular and Low Fat items
• Fat by Outlet (bar): compares fat content across location tiers
• Item Type (bar): ranks product categories
• Outlet Establishment (area): sales by the year each outlet opened
• Outlet Size (donut): Small, Medium and High outlets
• Outlet Location (funnel): Tier 1, Tier 2 and Tier 3
• Outlet Type (matrix): sales, items, average sales, rating and item visibility

Business Impact & Insights
• Supermarket Type1 leads: $787.55K, about 66% of total sales.
• Tier 3 is the top location: $472.13K, ahead of Tier 2 ($393.15K) and Tier 1 ($336.40K).
• Medium outlets sell the most: $507.90K, followed by Small ($444.79K) and High ($248.99K).
• Outlets opened in 2018 stand out: $205K, compared with about $130K for most other years.
• Average sales are consistent: Regular ($142) and Low Fat ($141) items are nearly equal.
• Top categories by average sales: Household ($149), Dairy ($148) and Starchy Foods ($148).
• Volume drives the gaps between outlet types: average sales stay between $140 and $142, so differences in total sales come mainly from item count.

5.screenshot/demos
https://github.com/bvrahul652/blink-it-/blob/main/Screenshot%202026-12-28%20022222.png
