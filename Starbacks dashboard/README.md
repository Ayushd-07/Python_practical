# ☕ Starbucks Store Performance Dashboard

### 📊 Sales • 🥤 Products • ⏱️ Operations • 🎁 Loyalty

**☕ Store Data → 📈 Business KPIs → 🧩 Visual Insights → 💡 Better Decisions**

## ✨ Project Overview

The **Starbucks Store Performance Dashboard** is a Power BI report created to explore store sales, product performance, service speed, waste, and loyalty behavior in one interactive report. It brings together sales, inventory waste, product, store, and customer records so managers can review revenue, spot cost leaks, and monitor how efficiently stores serve customers.

The report is organized into three main pages:

* 📊 **Store Performance Overview:** Revenue, profit, and order KPIs, city comparison, monthly trend, channel split, and a city detail table.

* 🥤 **Product & Beverage Analytics:** Beverage sales, top product, food attachment, waste %, subcategory revenue, hot vs. iced split, and a product table.

* 🏪 **Store Operations & Loyalty:** Drive-thru and walk-in service times, CSAT rating, rewards member share, peak hourly orders, shift performance, and a store table.

> 💡 **Main Power BI File:** `Starbucks_Dashboard.pbix`

## 🎯 Business Objectives

| \# | Focus Area | Key Question Answered | 
| ----- | ----- | ----- | 
| 1️⃣ | 📊 **Sales Performance** | How much revenue and profit do stores, cities, and order channels generate over time? | 
| 2️⃣ | 🥤 **Product Mix** | Which categories and beverages drive sales and margin, and how do hot vs. iced items compare? | 
| 3️⃣ | 🗑️ **Waste & Cost Control** | How much inventory is wasted as a share of COGS, and which product groups contribute most? | 
| 4️⃣ | ⏱️ **Service Efficiency** | Are drive-thru and walk-in orders meeting target service times, and how satisfied are customers? | 
| 5️⃣ | 🎁 **Loyalty Engagement** | What share of orders comes from rewards members, and how active is star earning vs. redemption? | 

## 🖼️ Dashboard Preview

### 📊 Page 1: Store Performance Overview

A high-level view of overall sales performance across stores, cities, and order channels.

**Key elements:**

* 🔢 KPI cards for Total Orders, Total Revenue, Gross Profit, and Avg Order Value

* 📊 Column chart for revenue by city

* 📈 Line chart for monthly revenue vs. gross profit trend

* 🍩 Donut chart for revenue share by order channel

* 📋 City-level detail table

* 🎛️ Slicers for Date, City, Customer Type, and Order Channel

### 🥤 Page 2: Product & Beverage Analytics

Focuses on what sells best, what earns margin, and where inventory waste occurs.

**Key elements:**

* 🔢 KPI cards for Beverage Sales, Top Product, Food Attachment, and Waste % of COGS

* 📊 Bar and column charts for subcategory revenue and top products by orders

* 🍩 Donut chart for hot vs. iced revenue split

* 📋 Product revenue and gross margin % table

* 🎛️ Slicers for Category, Temperature, Size, and Customer Type

### 🏪 Page 3: Store Operations & Loyalty

Monitors service speed against targets, customer satisfaction, and rewards activity.

**Key elements:**

* ⏱️ Service time cards for Drive-Thru (150s target) and Walk-In (90s target)

* 🔢 KPI cards for CSAT Rating, Rewards Member Share, and Peak Hourly Orders

* 📊 Column chart for revenue by shift and city

* 📈 Trend chart for loyalty stars earned vs. redeemed

* 📋 Store-level detail table

* 🎛️ Slicers for Store, Shift, and Loyalty Tier

## 📌 Key Metrics & Analysis

| Metric / Visual | What it shows | 
| ----- | ----- | 
| 💰 **Total Revenue** | `$186,130` in total sales across stores, channels, and products | 
| 📈 **Gross Margin %** | `69.2%` overall profitability across the product mix | 
| 🏙️ **Top Store** | Seattle leads with `$49,615` (`26.7%` of total revenue) | 
| 📱 **Top Channel** | Mobile App drives `39.9%` of total sales | 
| ☕ **Top Category** | Espresso leads with `$114,844` (`61.7%` of revenue) | 
| 🥐 **Food Attachment** | `18.0%` of orders include food (upsell opportunity) | 
| 🗑️ **Waste % of COGS** | `20.7%` of COGS, led by bakery items (`$6,101`) | 
| ⭐ **CSAT Rating** | Strong customer satisfaction score of `4.7 / 5` | 
| 🎁 **Rewards Members** | `65.0%` of all orders are placed by loyalty members | 

*Interactive selections may change the displayed results.*

## 💡 Key Findings & Recommendations

| Area | 🔍 Finding | ✅ Recommended Action | 
| ----- | ----- | ----- | 
| 🏙️ **Store Concentration** | Seattle generates `$49,615` (`26.7%` of revenue). | Replicate Seattle's operational and marketing practices across lower-performing stores. | 
| 📱 **Channel Mix** | Mobile App is the largest channel at `39.9%` of sales. | Prioritize in-app promotions and order-ahead experience to drive repeat purchases. | 
| ☕ **Product Mix** | Espresso earns `$114,844` (`61.7%`) and iced items drive `54.9%` of revenue. | Protect stock availability of top iced espresso drinks and reduce reliance on a single bestseller. | 
| 🥐 **Upsell Opportunity** | Food attachment is only `18.0%`. | Introduce beverage + food bundles and smart add-on prompts during mobile checkout. | 
| 🗑️ **Inventory Waste** | Waste is `20.7%` of COGS, with bakery contributing `$6,101`. | Align daily bakery prep levels with demand trends and review end-of-day markdowns. | 
| ⏱️ **Service Speed** | Both drive-thru and walk-in times exceed target thresholds. | Optimize staffing during the Morning Peak shift, which generates `45.9%` of revenue. | 
| 🎁 **Customer Loyalty** | Rewards members place `65.0%` of orders with a `4.7 / 5` CSAT score. | Use loyalty tier data to deliver personalized offers and retain high-frequency customers. | 

## 🗃️ Data Model

The report is built on a **Star Schema** from six tables plus a centralized measure table:

| File / Table | Type | Purpose | 
| ----- | ----- | ----- | 
| `Fact_Sales` | ⭐ Fact | Orders, order channel, shift, service time (sec), and CSAT score | 
| `Fact_Waste_Inventory` | ⭐ Fact | Wasted inventory records by product | 
| `Dim_Store` | 🔷 Dimension | Store name and city | 
| `Dim_Product` | 🔷 Dimension | Product, category, subcategory, size, and temperature | 
| `Dim_Customer` | 🔷 Dimension | Customer type and loyalty tier | 
| `Dim_Date` | 🔷 Dimension | Date and month attributes | 
| `Measure Table` | 🧮 Measures | All DAX measures used across the report | 

Tables are connected through relationships, so slicers and chart selections update every visual on the page.

## 🔬 Methodology

1. 📥 **Data Import & Cleaning:** Raw CSV files were loaded into Power BI via Power Query and standardized for analysis.

2. 🧩 **Star Schema Modeling:** Fact and dimension tables were connected with clean one-to-many relationships.

3. 🧮 **DAX Measure Development:** All KPIs were created as reusable DAX measures inside a dedicated `Measure Table`.

4. 📊 **Interactive Report Design:** Three focused pages were built with consistent KPI cards, visuals, detail tables, and slicers.

5. 💡 **Actionable Insights:** Every page highlights key takeaways to support faster, data-driven decisions.

## 🎛️ Filters & Interactivity

* 🎛️ **Slicers** on every page to filter by Date, City, Channel, Category, Temperature, Size, Store, Shift, and Loyalty Tier.

* 🧭 **Page navigator** to switch between Overview, Products, and Operations.

* 🖱️ **Cross-filtering:** select a bar, slice, or row to see how other visuals respond.

* 📋 **Dynamic detail tables** that update live with every filter selection.

## 🎨 Dashboard Design

* 🟢 Starbucks green accents on a warm cream background

* ⬜ Clean white visual containers

* ☕ Branded sidebar and consistent KPI cards across all pages

* 💡 Key Insights panel at the end of every page

* 🧭 Consistent layout across all three views

## 🛠️ Tools & Technologies

| Tool | Purpose | 
| ----- | ----- | 
| **Microsoft Power BI** | Dashboard development and data visualization | 
| **Power Query** | Data import and transformation | 
| **DAX** | Measures and KPI calculations | 
| **CSV Files** | Source data | 

## ▶️ How to Use

### 💻 Requirements

* Microsoft Power BI Desktop

* `Starbucks_Dashboard.pbix`

### 🚀 Steps

1. Open `Starbucks_Dashboard.pbix` in Power BI Desktop.

2. If prompted, point the data sources to the files in the `Dataset` folder and click **Refresh**.

3. Start on **Store Performance Overview** to review the main KPIs.

4. Use the slicers to filter by City, Channel, Category, Temperature, Store, or Shift.

5. Open **Product & Beverage Analytics** to explore product mix and waste patterns.

6. Open **Store Operations & Loyalty** to monitor service speed, CSAT, and rewards activity.

7. Clear or change selections to compare different stores and segments.

## 📁 Project Structure

```
📦 Starbucks_Dashboard
│
├── 📊 Starbucks_Dashboard.pbix
├── 📄 README.md
├── 📁 Assets
├── 📁 Dataset
└── 📁 Output
    ├── Page - 1.png
    ├── Page - 2.png
    └── Page - 3.png

```

## 🧠 Skills Demonstrated

* 📊 Power BI dashboard development

* 🧹 Data cleaning and transformation

* 🧩 Star schema data modeling and relationships

* 🧮 DAX measures

* 🛍️ Retail and store performance analysis

* 🥤 Product mix, margin, and waste analysis

* ⏱️ Operations and CSAT analysis

* 🎁 Customer loyalty analysis

* 🎛️ Slicers and interactive navigation

* 🎨 Dashboard design and layout

## 👨‍💻 Author

### 🌟 Ayush Donga

**B.Sc IT Student | Aspiring Data Analyst & AI/ML Engineer 🤖**

`📊 Power BI` · `📈 Data Analytics` · `📗 Excel` · `🐍 Python`

**Project File:** `Starbucks_Dashboard.pbix`

### ☕ Turn store data into smarter business decisions. 🚀

**💰 Sales • 🥤 Products • ⏱️ Operations • 🎁 Loyalty**
