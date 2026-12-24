<div align="center">

<img src="Assets/Logo.png" alt="Starbucks Logo" width="110">

# ☕ Starbucks Store Performance Dashboard

### 📊 Sales • 🥤 Products • ⏱️ Operations • 🎁 Loyalty

<img src="https://img.shields.io/badge/POWER_BI-Interactive_Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black">
<img src="https://img.shields.io/badge/RETAIL-Analytics-00704A?style=for-the-badge">
<img src="https://img.shields.io/badge/REPORT-3_Pages-0078D4?style=for-the-badge">

<br>

**`☕ Store Data` ➜ `🧩 Data Model` ➜ `🧮 DAX KPIs` ➜ `📈 Visual Insights` ➜ `💡 Business Decisions`**

</div>

<br>

---

## ✨ Executive Summary

This project delivers a **three-page Power BI report** that brings store sales, product performance, service speed, and loyalty behaviour into one decision-support tool. It shows **where revenue comes from, what drives margin, where cost leaks, and how well stores serve customers.**

Instead of checking separate sheets, a manager can open one report, filter it by city, channel, product, store, or shift, and see the effect on every KPI at once.

<div align="center">

| 💰 Revenue | 📈 Gross Margin | 🏙️ Top Store | 📱 Top Channel |
|:---:|:---:|:---:|:---:|
| **$186,130** | **69.2%** | **Seattle**<br>26.7% of revenue | **Mobile App**<br>39.9% of sales |

| ☕ Top Category | 🎁 Rewards Members | ⭐ CSAT Rating | 🥐 Food Attachment |
|:---:|:---:|:---:|:---:|
| **Espresso**<br>61.7% of revenue | **65.0%**<br>of all orders | **4.7 / 5** | **18.0%**<br>upsell opportunity |

</div>

<br>

---

## 🎯 Business Objectives

| # | Focus | Question the dashboard answers |
|:---:|---|---|
| 1️⃣ | 📊 **Performance** | How much revenue and profit do stores, cities, and order channels generate over time? |
| 2️⃣ | 🥤 **Product Mix** | Which categories and products drive sales and margin, and how do hot and iced items compare? |
| 3️⃣ | 🗑️ **Cost Control** | How much inventory is wasted, and which product groups contribute most? |
| 4️⃣ | ⏱️ **Service Quality** | Are drive-thru and walk-in orders served within target time, and how satisfied are customers? |
| 5️⃣ | 🎁 **Loyalty** | How much of the business comes from rewards members, and how active are they? |

<br>

---

## ✨ Project Overview

The **Starbucks Store Performance Dashboard** is a Power BI report created to explore store sales, product performance, service speed, waste, and loyalty behavior in one interactive report. It brings together sales, inventory waste, product, store, and customer records so managers can review revenue, spot cost leaks, and monitor how efficiently stores serve customers.

The report is organized into three main pages:

- 📊 **Store Performance Overview:** Revenue, profit, and order KPIs, city comparison, monthly trend, channel split, and a city detail table.
- 🥤 **Product & Beverage Analytics:** Beverage sales, top product, food attachment, waste %, subcategory revenue, hot vs. iced split, and a product table.
- 🏪 **Store Operations & Loyalty:** Drive-thru and walk-in service times, CSAT rating, rewards member share, peak hourly orders, shift performance, and a store table.

> 💡 **Main Power BI File:** `Starbucks_Dashboard.pbix`

<br>

---

## 🖼️ Dashboard Preview

### 📊 Page 1: Store Performance Overview

<p align="center">
<img src="Output/Page%20-%201.png" alt="Starbucks Store Performance Overview" width="100%">
</p>

A high-level view of overall sales performance across stores, cities, and order channels.

**Key elements:**
- 🔢 KPI cards for Total Orders, Total Revenue, Gross Profit, and Avg Order Value
- 📊 Column chart for revenue by city
- 📈 Line chart for monthly revenue vs. gross profit trend
- 🍩 Donut chart for revenue share by order channel
- 📋 City-level detail table
- 🎛️ Slicers for Date, City, Customer Type, and Order Channel

### 🥤 Page 2: Product & Beverage Analytics

<p align="center">
<img src="Output/Page%20-%202.png" alt="Product and Beverage Analytics" width="100%">
</p>

Focuses on what sells best, what earns margin, and where inventory waste occurs.

**Key elements:**
- 🔢 KPI cards for Beverage Sales, Top Product, Food Attachment, and Waste % of COGS
- 📊 Bar and column charts for subcategory revenue and top products by orders
- 🍩 Donut chart for hot vs. iced revenue split
- 📋 Product revenue and gross margin % table
- 🎛️ Slicers for Category, Temperature, Size, and Customer Type

### 🏪 Page 3: Store Operations & Loyalty

<p align="center">
<img src="Output/Page%20-%203.png" alt="Store Operations and Loyalty" width="100%">
</p>

Monitors service speed against targets, customer satisfaction, and rewards activity.

**Key elements:**
- ⏱️ Service time cards for Drive-Thru (150s target) and Walk-In (90s target)
- 🔢 KPI cards for CSAT Rating, Rewards Member Share, and Peak Hourly Orders
- 📊 Column chart for revenue by shift and city
- 📈 Trend chart for loyalty stars earned vs. redeemed
- 📋 Store-level detail table
- 🎛️ Slicers for Store, Shift, and Loyalty Tier

<br>

---

## 📌 Key Metrics & Analysis

| Metric / Visual | What it shows |
|---|---|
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

<br>

---

## 🗃️ Data Model

The report is built on a **Star Schema** from six tables plus a centralized measure table:

| File / Table | Purpose |
|---|---|
| `Fact_Sales` | Orders, order channel, shift, service time (sec), and CSAT score |
| `Fact_Waste_Inventory` | Wasted inventory records by product |
| `Dim_Store` | Store name and city |
| `Dim_Product` | Product, category, subcategory, size, and temperature |
| `Dim_Customer` | Customer type and loyalty tier |
| `Dim_Date` | Date and month attributes |
| `Measure Table` | All DAX measures used across the report |

Tables are connected through relationships, so slicers and chart selections update every visual on the page.

<br>

---

## 🎛️ Filters & Interactivity

- 🎛️ **Slicers** on every page to filter by Date, City, Channel, Category, Temperature, Size, Store, Shift, and Loyalty Tier.
- 🧭 **Page navigator** to switch between Overview, Products, and Operations.
- 🖱️ **Cross-filtering:** select a bar, slice, or row to see how other visuals respond.
- 📋 **Dynamic detail tables** that update live with every filter selection.

<br>

## 🎨 Dashboard Design

- 🟢 Starbucks green accents on a warm cream background
- ⬜ Clean white visual containers
- ☕ Branded sidebar and consistent KPI cards across all pages
- 💡 Key Insights panel at the end of every page
- 🧭 Consistent layout across all three views

<br>

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| 📊 **Microsoft Power BI** | Report development and visualization |
| 🔄 **Power Query** | Data import and transformation |
| 🧮 **DAX** | KPI and measure calculations |
| 🧩 **Star Schema Modelling** | Efficient, consistent data model |
| 📄 **CSV Files** | Source data |

<br>

---

## ▶️ How to Use

**💻 Requirements:** Microsoft Power BI Desktop and `Starbucks_Dashboard.pbix`

1. 📂 Open `Starbucks_Dashboard.pbix` in Power BI Desktop.
2. 🔄 If prompted, point the data sources to the files in the `Dataset` folder and click **Refresh**.
3. 📊 Start on **Overview** to review the headline KPIs.
4. 🎛️ Use the slicers to filter by city, channel, customer type, category, store, or shift.
5. 🧭 Switch to **Products** and **Operations** with the page navigator.
6. 🖱️ Select any bar, slice, or row to compare groups.

<br>

---

## 📁 Project Structure

```text
📦 Starbucks_Dashboard
│
├── 📊 Starbucks_Dashboard.pbix
├── 📄 README.md
├── 📁 Assets
├── 📁 Dataset
└── 📁 Output
    ├──  🖼️ Page - 1.png
    ├──  🖼️ Page - 2.png
    └──  🖼️ Page - 3.png
```

<br>

---

## 🧠 Skills Demonstrated

- 📊 Power BI dashboard development
- 🧹 Data cleaning and transformation
- 🧩 Star schema data modeling and relationships
- 🧮 DAX measures
- 🛍️ Retail and store performance analysis
- 🥤 Product mix, margin, and waste analysis
- ⏱️ Operations and CSAT analysis
- 🎁 Customer loyalty analysis
- 🎛️ Slicers and interactive navigation
- 🎨 Dashboard design and layout

<br>

---

## 👨‍💻 Author

<div align="center">

### 🌟 Ayush Donga

**B.Sc IT Student | Aspiring Data Analyst & AI/ML Engineer 🤖**

`📊 Power BI` · `📈 Data Analytics` · `📗 Excel` · `🗄️ SQL` · `🐍 Python`

**Project File:** `Starbucks_Dashboard.pbix`

</div>

---

<div align="center">

### ☕ Turn store data into smarter business decisions. 🚀

**💰 Sales • 🥤 Products • ⏱️ Operations • 🎁 Loyalty**

</div>