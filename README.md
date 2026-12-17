# Superstore Executive Analytics & DAX Case Studies (Power BI)

An end-to-end business intelligence and DAX case study repository built on the **Sample Superstore** dataset. This project solves seven real-world retail analytics challenges across data modeling, interactive dashboard storytelling, margin protection, supply chain efficiency, and time-intelligence calculations.

## Interactive Dashboard Link
* **Local HTML Dashboard:** [Open Superstore Executive Dashboards (`#profit`)](file:///D:/New%20folder/Superstore%20Executive%20Dashboards%20(1).html#profit)

> **Note:** `file:///` links point to your local machine and will not open for others on GitHub. Once uploaded to the repository, update the link to a relative path (such as `./Superstore%20Executive%20Dashboards%20(1).html#profit`) or publish via GitHub Pages.

## Business Case Studies Covered

1. **Executive Profitability Model (Data Modeling & Foundations)**
   * Built a single-source-of-truth data model across Order, Customer, Product, and Region dimensions.
   * Engineered filter-invariant DAX KPIs (`Stable Profit`, `Stable Sales`, `Stable Discount`) that remain unaffected when slicing by Category, Sub-Category, or Region.

2. **Dynamic Executive Dashboard (Advanced Interactivity)**
   * Designed a click-based storytelling experience minimizing traditional filter clutter.
   * Enabled category cross-filtering across KPI cards, trend charts, and customer rankings alongside dynamic field parameters for Metric (`Sales` / `Profit` / `Quantity`) and Time Grain (`Year` / `Quarter` / `Month`).

3. **Discount Abuse Detection (Business Logic & Margin Protection)**
   * Identified profit-eroding transactions where `Discount > 30%` and `Profit < 0` across regions.
   * Implemented a Red / Amber / Green (RAG) flagging mechanism with executive drill-down capabilities.

4. **Product Sales Contribution Analysis (80/20 Pareto Analysis)**
   * Ranked products in descending order of total sales and calculated running totals alongside cumulative sales percentages (`Cumulative Sales / Overall Total Sales`) to separate high-impact revenue drivers from long-tail SKUs.

5. **Dynamic Product Ranking by Sales**
   * Created dynamic product rank calculations to isolate top-performing revenue generators and flag underperforming items for inventory and promotional optimization.

6. **Average Shipping Days & Delivery Efficiency Analysis**
   * Derived shipping lead time (`Ship Date - Order Date`) and average shipping days across regions and products, highlighting delivery bottlenecks versus high-efficiency fulfillment zones.

7. **Cumulative Sales & Rolling 12-Month Performance**
   * Combined cumulative lifetime sales with a Rolling 12-Month (R12M) sales trend to balance long-term growth tracking with smoothed short-term seasonality analysis[cite: 2, 3, 4, 5].

## Tools & Technical Concepts
* **Microsoft Power BI Desktop:** Star-schema data modeling, field parameters, bookmarks, drill-through/drill-down, and conditional formatting
* **DAX (Data Analysis Expressions):** `CALCULATE`, `ALL` / `REMOVEFILTERS`, `RANKX`, running totals, Pareto cumulative percentages, date/time intelligence (Rolling 12M), and `DATEDIFF` metrics
* **Dataset:** Sample Superstore Retail Dataset[cite: 2, 3, 4, 5]

## How to Use
1. Clone or download this repository.
2. Open the `.pbix` file in **Power BI Desktop** (or open the HTML dashboard file in a browser).
3. Navigate through the report pages corresponding to each business case study and interact with the category visuals, metric switchers, and drill-down hierarchies[cite: 2, 3].
