# ☕ Starbucks Store Performance Dashboard

### 📊 Sales • 🥤 Products • ⏱️ Operations • 🎁 Loyalty

**☕ Store Data → 🧮 DAX KPIs → 📈 Visual Insights → 💡 Better Decisions**

## ✨ Project Overview

The **Starbucks Store Performance Dashboard** is a three-page Power BI report created to explore sales, product mix, service speed, waste, and loyalty behavior in one interactive report. It brings together revenue, margin, operational speed, and customer satisfaction records so managers can spot top performers, control waste, and improve service speed.

The report is organized into three main pages:

* 📊 **Store Performance Overview:** Revenue, gross profit, order volume, city performance, monthly trends, and channel split.

* 🥤 **Product & Beverage Analytics:** Category mix, top-selling products, hot vs. iced split, food attachment, and inventory waste.

* 🏪 **Store Operations & Loyalty:** Drive-thru and walk-in service speed vs. targets, CSAT rating, peak shift analysis, and rewards activity.

> 💡 **Main Power BI File:** `Starbucks_Dashboard.pbix`

## 🖼️ Dashboard Preview

### 📊 Page 1: Store Performance Overview

A high-level view of overall sales performance across stores, cities, and order channels.

**Key elements:**

* 🔢 KPI cards for Total Orders, Total Revenue (`$186,130`), Gross Profit (`69.2%` margin), and Avg Order Value

* 📊 Column chart for revenue by city (Seattle leads at `$49,615` / `26.7%`)

* 📈 Line chart for monthly revenue vs. gross profit trend

* 🍩 Donut chart for revenue share by order channel (Mobile App leads at `39.9%`)

* 📋 City-level detail table

* 🎛️ Slicers for Date, City, Customer Type, and Order Channel

### 🥤 Page 2: Product & Beverage Analytics

Focuses on what sells, what drives margin, and where inventory waste occurs.

**Key elements:**

* 🔢 KPI cards for Beverage Sales, Top Product, Food Attachment (`18.0%`), and Waste % of COGS (`20.7%`)

* 📊 Bar and column charts for subcategory revenue (Espresso: `$114,844` / `61.7%`) and top products

* 🍩 Donut chart for Hot vs. Iced split (Iced items drive `54.9%` of revenue)

* 📋 Product revenue and gross margin % table

* 🎛️ Slicers for Category, Temperature, Size, and Customer Type

### 🏪 Page 3: Store Operations & Loyalty

Monitors service speed against targets, customer satisfaction, and loyalty member activity.

**Key elements:**

* ⏱️ Service cards for Drive-Thru (`150s` target) and Walk-In (`90s` target)

* 🔢 KPI cards for CSAT Rating (`4.7 / 5`), Rewards Member Share (`65.0%`), and Peak Hourly Orders

* 📊 Charts for revenue by shift & city (Morning Peak: `45.9%`) and loyalty stars earned vs. redeemed

* 📋 Store-level detail table

* 🎛️ Slicers for Store, Shift, and Loyalty Tier

## 📌 Key Metrics & Analysis

| Metric / Visual | What it shows | 
| ----- | ----- | 
| 💰 **Total Revenue** | `$186,130` total sales across stores, channels, and products | 
| 📈 **Gross Margin %** | `69.2%` gross profit as a share of total revenue | 
| 🏙️ **Top Store** | Seattle leading with `$49,615` (`26.7%` of revenue) | 
| 📱 **Top Channel** | Mobile App generating `39.9%` of all sales | 
| ☕ **Top Category** | Espresso driving `$114,844` (`61.7%` of revenue) | 
| 🥐 **Food Attachment** | `18.0%` of orders include food (key upsell opportunity) | 
| 🗑️ **Waste % of COGS** | `20.7%` wasted inventory, led by bakery (`$6,101`) | 
| ⭐ **CSAT Rating** | `4.7 / 5` overall customer satisfaction score | 
| 🎁 **Rewards Members** | `65.0%` of all orders placed by loyalty members | 

*Interactive selections may change the displayed results.*

## 🗃️ Data Model

The report is built on a **Star Schema** connecting two fact tables, four dimension tables, and a centralized measure table:

| Table | Type | Purpose | 
| ----- | ----- | ----- | 
| `Fact_Sales` | Fact | Orders, order channel, shift, service time (sec), and CSAT score | 
| `Fact_Waste_Inventory` | Fact | Wasted inventory records by product | 
| `Dim_Store` | Dimension | Store name and city | 
| `Dim_Product` | Dimension | Product, category, subcategory, size, and temperature | 
| `Dim_Customer` | Dimension | Customer type and loyalty tier | 
| `Dim_Date` | Dimension | Date and month attributes | 
| `Measure Table` | Measures | Centralized DAX measures used across all pages | 

Tables are connected through relationships, so slicers and chart selections update every visual on the page consistently.

## 🎛️ Filters & Interactivity

* 🎛️ **Slicers** tailored to each page (Date, City, Channel, Category, Temperature, Size, Store, Shift, Loyalty Tier).

* 🧭 **Page navigator** to switch smoothly between Overview, Products, and Operations.

* 🖱️ **Cross-filtering:** select a bar, slice, or row to see how other visuals respond instantly.

* 📋 **Dynamic tables** that recalculate with every filter selection.

## 🎨 Dashboard Design

* 🟢 Starbucks green accents on a warm cream background

* ⬜ Clean white visual containers for readability

* ☕ Consistent branded sidebar, filters, and KPI cards across all pages

* 💡 Dedicated Key Insights panel summarizing takeaways on each page

## 🛠️ Tools & Technologies

| Tool | Purpose | 
| ----- | ----- | 
| **Microsoft Power BI** | Dashboard development and data visualization | 
| **Power Query** | Data import and cleaning | 
| **DAX** | Measures and KPI calculations | 
| **Star Schema** | Relational data modeling | 
| **CSV Files** | Source data | 

## ▶️ How to Use

### 💻 Requirements

* Microsoft Power BI Desktop

* `Starbucks_Dashboard.pbix`

### 🚀 Steps

1. Open `Starbucks_Dashboard.pbix` in Power BI Desktop.

2. If prompted, point the data sources to the files in the `Dataset` folder and click **Refresh**.

3. Start on **Store Performance Overview** to review the main KPIs.

4. Use the slicers to filter by City, Channel, Customer Type, Category, Store, or Shift.

5. Switch to **Product & Beverage Analytics** to explore category mix and waste.

6. Switch to **Store Operations & Loyalty** to check service speed, CSAT, and rewards activity.

7. Clear or change selections to compare different stores and time periods.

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

* 🧹 Data cleaning and transformation (Power Query)

* 🧩 Star schema data modeling and relationships

* 🧮 DAX measures and KPI framework design

* ☕ Retail and store performance analysis

* 🥤 Product mix, margin, and waste analysis

* ⏱️ Operations speed and CSAT tracking

* 🎁 Customer loyalty and shift analysis

* 🎛️ Slicers and interactive navigation

* 🎨 Branded dashboard design and layout

## 👨‍💻 Author

### 🌟 Ayush Donga

**B.Sc IT Student | Aspiring Data Analyst & AI/ML Engineer 🤖**

`📊 Power BI` · `🗄️ SQL` · `📗 Excel` · `🐍 Python` · `📈 Data Analytics`

**Project File:** `Starbucks_Dashboard.pbix`

### ☕ Turn store data into smarter business decisions. 🚀

**💰 Sales • 🥤 Products • ⏱️ Operations • 🎁 Loyalty**