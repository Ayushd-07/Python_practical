<a id="top"></a>

<div align="center">

<img src="Assets/Logo.png" alt="Starbucks Logo" width="120">

# ☕ Starbucks Store Performance Dashboard

### 📊 Sales &nbsp;•&nbsp; 🥤 Products &nbsp;•&nbsp; ⏱️ Operations &nbsp;•&nbsp; 🎁 Loyalty

**An end-to-end Business Intelligence report that turns store data into clear, confident decisions.**

<br>

<img src="https://img.shields.io/badge/POWER_BI-Interactive_Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black">
<img src="https://img.shields.io/badge/DAX-Measures-00704A?style=for-the-badge">
<img src="https://img.shields.io/badge/DATA_MODEL-Star_Schema-1E3932?style=for-the-badge">
<img src="https://img.shields.io/badge/REPORT-3_Pages-0078D4?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-Completed-2E7D32?style=for-the-badge">

<br><br>

`☕ Store Data` ➜ `🧩 Data Model` ➜ `🧮 DAX KPIs` ➜ `📈 Visual Insights` ➜ `💡 Business Decisions`

<br>

[**✨ Summary**](#-executive-summary) &nbsp;•&nbsp;
[**🖼️ Dashboard**](#️-dashboard-preview) &nbsp;•&nbsp;
[**📌 KPIs**](#-kpi-framework) &nbsp;•&nbsp;
[**💡 Insights**](#-key-findings--recommendations) &nbsp;•&nbsp;
[**🗃️ Data Model**](#️-data-model) &nbsp;•&nbsp;
[**▶️ How to Use**](#️-how-to-use)

</div>

<br>

## 🧭 Table of Contents

| | | |
|---|---|---|
| [✨ Executive Summary](#-executive-summary) | [🎯 Business Objectives](#-business-objectives) | [🗺️ Dashboard at a Glance](#️-dashboard-at-a-glance) |
| [🖼️ Dashboard Preview](#️-dashboard-preview) | [📌 KPI Framework](#-kpi-framework) | [💡 Findings & Recommendations](#-key-findings--recommendations) |
| [🗃️ Data Model](#️-data-model) | [🔬 Methodology](#-methodology) | [🎛️ Interactivity & Design](#️-interactivity--design) |
| [🛠️ Tools](#️-tools--technologies) | [▶️ How to Use](#️-how-to-use) | [📁 Project Structure](#-project-structure) |
| [🧠 Skills Demonstrated](#-skills-demonstrated) | [👨‍💻 Author](#-author) | |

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

> [!IMPORTANT]
> The analysis highlights three improvement areas: **low food attachment (18.0%)**, **waste at 20.7% of COGS**, and **service times above target** for both drive-thru and walk-in.

> 💡 **Main Power BI file:** `Starbucks_Dashboard.pbix`

<div align="right"><a href="#top">⬆️ Back to top</a></div>

---

## 🎯 Business Objectives

| # | Focus | Question the dashboard answers |
|:---:|---|---|
| 1️⃣ | 📊 **Performance** | How much revenue and profit do stores, cities, and order channels generate over time? |
| 2️⃣ | 🥤 **Product Mix** | Which categories and products drive sales and margin, and how do hot and iced items compare? |
| 3️⃣ | 🗑️ **Cost Control** | How much inventory is wasted, and which product groups contribute most? |
| 4️⃣ | ⏱️ **Service Quality** | Are drive-thru and walk-in orders served within target time, and how satisfied are customers? |
| 5️⃣ | 🎁 **Loyalty** | How much of the business comes from rewards members, and how active are they? |

---

## 🗺️ Dashboard at a Glance

| | 📊 Overview | 🥤 Products | 🏪 Operations |
|---|---|---|---|
| **🎯 Focus** | Revenue, profit, stores, channels | Categories, beverages, waste | Service time, CSAT, loyalty |
| **🔢 KPI cards** | 4 | 4 | 5 |
| **📈 Main charts** | City, monthly trend, channel split | Subcategory, top products, hot vs iced | Shift by city, stars earned vs redeemed |
| **📋 Detail table** | City table | Product table | Store table |
| **🎛️ Filters** | Date, City, Customer Type, Channel | Category, Temperature, Size, Customer Type | Store, Shift, Loyalty Tier |
| **❓ Key question** | How is the business performing? | What sells and where is money lost? | How well do stores serve customers? |

---

## 🖼️ Dashboard Preview

> 👇 Click a section below to expand its details. The screenshots are always visible.

### 📊 Page 1 &nbsp;|&nbsp; Store Performance Overview

<p align="center">
<img src="Output/Page%20-%201.png" alt="Starbucks Store Performance Overview" width="100%">
</p>

> 🎯 **Purpose:** Track overall sales performance across stores, cities, and order channels.

<details>
<summary><b>🔎 View page elements & insights</b></summary>
<br>

- 🔢 **KPI cards:** Total Orders, Total Revenue, Total Gross Profit, Avg Order Value
- 📊 **Charts:** Revenue by city, monthly revenue vs gross profit trend, revenue share by order channel
- 📋 **Table:** City-level revenue, gross profit, and orders
- 🎛️ **Filters:** Date, City, Customer Type, Order Channel

**💡 Page insights**

- 🏙️ **Seattle** is the top store with $49,615 in revenue (26.7%).
- 📱 **Mobile App** leads all order channels with 39.9% of sales.
- 🥇 **Iced Brown Sugar Oatmilk Shaken Espresso** is the best seller at $34,269 (18.4%).
- 💹 Gross margin is a healthy **69.2%** on $186,130 in revenue.

</details>

<br>

### 🥤 Page 2 &nbsp;|&nbsp; Product & Beverage Analytics

<p align="center">
<img src="Output/Page%20-%202.png" alt="Product and Beverage Analytics" width="100%">
</p>

> 🎯 **Purpose:** Identify what sells, what earns margin, and where waste occurs.

<details>
<summary><b>🔎 View page elements & insights</b></summary>
<br>

- 🔢 **KPI cards:** Beverage Sales, Top Product, Food Attachment, Waste % of COGS
- 📊 **Charts:** Revenue by subcategory, top products by orders, hot vs iced revenue split
- 📋 **Table:** Product revenue and gross margin %
- 🎛️ **Filters:** Category, Temperature, Size, Customer Type

**💡 Page insights**

- ☕ **Espresso** is the top category with $114,844 (61.7%).
- 🧊 **Iced items** bring in 54.9% of total revenue.
- 🥐 **Food attachment** is only 18.0%, so there is room to upsell.
- 🗑️ **Waste** is 20.7% of COGS, and bakery leads at $6,101.

</details>

<br>

### 🏪 Page 3 &nbsp;|&nbsp; Store Operations & Loyalty

<p align="center">
<img src="Output/Page%20-%203.png" alt="Store Operations and Loyalty" width="100%">
</p>

> 🎯 **Purpose:** Monitor service speed, customer satisfaction, and rewards activity.

<details>
<summary><b>🔎 View page elements & insights</b></summary>
<br>

- ⏱️ **Service cards:** Drive-Thru (150s target) and Walk-In (90s target)
- 🔢 **KPI cards:** CSAT Rating, Rewards Member Share, Peak Hourly Orders
- 📊 **Charts:** Revenue by shift and city, loyalty stars earned vs redeemed by month
- 📋 **Table:** Store revenue, CSAT, member %, and speed
- 🎛️ **Filters:** Store, Shift, Loyalty Tier

**💡 Page insights**

- ⏱️ Service time is over target for **both** drive-thru and walk-in.
- 🌅 **Morning Peak** drives 45.9% of revenue.
- 🎁 **Rewards members** place 65.0% of all orders.
- ⭐ **CSAT** is strong at 4.7 out of 5.

</details>

<div align="right"><a href="#top">⬆️ Back to top</a></div>

---

## 📌 KPI Framework

All KPIs are **DAX measures** stored in a dedicated `Measure Table`, so they can be reused on any page and stay consistent.

| Area | Measure | Business meaning |
|---|---|---|
| 🧾 Sales | `Total Orders` | Order volume in the current selection |
| 💰 Sales | `Total Revenue` | Sales value across stores, channels, and products |
| 🛒 Sales | `Avg Order Value` | Average revenue per order |
| 📈 Profitability | `Total Gross Profit` | Revenue minus cost of goods sold |
| 💹 Profitability | `Gross Margin %` | Gross profit as a share of revenue |
| 🥤 Product | `Beverage Sales` | Revenue from beverage products |
| 🏆 Product | `Top Product Name` | Best-selling product for the selection |
| 🥐 Product | `Food Attachment` | Share of orders that include a food item |
| 🗑️ Cost | `Waste % of COGS` | Wasted inventory as a share of cost of goods sold |
| ⏱️ Operations | `Drive-Thru Service Time` / `Speed` | Average service time in seconds against target |
| ⭐ Operations | `CSAT Rating` | Customer satisfaction score out of 5 |
| 🚦 Operations | `Peak Hourly Orders` | Busiest hour by order volume |
| 🎁 Loyalty | `Rewards Member Share` / `Member %` | Share of orders placed by loyalty members |
| 🌟 Loyalty | `Loyalty Stars Earned` / `Redeemed` | Monthly loyalty activity |

*Interactive selections may change the displayed results.*

---

## 💡 Key Findings & Recommendations

| Area | 🔍 Finding | ✅ Recommended Action |
|---|---|---|
| 🏙️ **Store concentration** | Seattle generates $49,615, or 26.7% of revenue. | Study what drives Seattle's results and test those practices in lower-performing stores. |
| 📱 **Channel mix** | Mobile App is the largest channel at 39.9% of sales. | Invest in app promotions and the ordering experience, since it is already the main growth lever. |
| ☕ **Product mix** | Espresso earns $114,844 (61.7%), and iced items are 54.9% of revenue. The top seller, Iced Brown Sugar Oatmilk Shaken Espresso, earns $34,269 (18.4%). | Protect availability of core espresso and iced items, and watch dependence on a single best seller. |
| 🥐 **Upsell** | Food attachment is only 18.0%. | Introduce food and beverage bundles and prompt food add-ons at order time. |
| 🗑️ **Waste** | Waste is 20.7% of COGS, with bakery the largest contributor at $6,101. | Adjust bakery preparation levels to demand and review end-of-day stock. |
| ⏱️ **Service speed** | Drive-thru and walk-in times are both above target. | Review staffing in the Morning Peak, which drives 45.9% of revenue. |
| 🎁 **Loyalty** | Rewards members place 65.0% of orders, and CSAT is 4.7 out of 5. | Keep investing in the rewards programme and use loyalty data to target offers. |

<div align="right"><a href="#top">⬆️ Back to top</a></div>

---

## 🗃️ Data Model

The report is built on a **star schema** with two fact tables, four dimension tables, and a dedicated measure table.

| Table | Type | Role |
|---|:---:|---|
| `Fact_Sales` | ⭐ Fact | Orders, order channel, shift, service time (sec), and CSAT score |
| `Fact_Waste_Inventory` | ⭐ Fact | Wasted inventory by product |
| `Dim_Store` | 🔷 Dimension | Store name and city |
| `Dim_Product` | 🔷 Dimension | Product, category, subcategory, size, and temperature |
| `Dim_Customer` | 🔷 Dimension | Customer type and loyalty tier |
| `Dim_Date` | 🔷 Dimension | Date and month attributes |
| `Measure Table` | 🧮 Measures | All DAX measures used across the report |

Each dimension filters the fact tables through relationships, so every slicer and selection recalculates all measures consistently.

<details>
<summary><b>📖 Fields used in the report (click to expand)</b></summary>
<br>

| Table | Fields used |
|---|---|
| `Dim_Store` | `Store_Name`, `City` |
| `Dim_Product` | `Product_Name`, `Category`, `Subcategory`, `Size`, `Temperature` |
| `Dim_Customer` | `Customer_Type`, `Loyalty_Tier` |
| `Dim_Date` | `Date`, `Month_Name` |
| `Fact_Sales` | `Order_Channel`, `Shift`, `Service_Time_Sec`, `CSAT_Score` |

</details>

---

## 🔬 Methodology

```mermaid
flowchart LR
    A["📥 Import<br>Power Query"] --> B["🧩 Model<br>Star Schema"]
    B --> C["🧮 Measures<br>DAX"]
    C --> D["📊 Visualize<br>3 Pages"]
    D --> E["💡 Insights<br>Key Takeaways"]
```

<details>
<summary><b>📋 View the steps in detail</b></summary>
<br>

1. 📥 **Data import:** Source CSV files were loaded into Power BI using Power Query.
2. 🧩 **Data modelling:** Tables were organised into a star schema with defined relationships.
3. 🧮 **Measure development:** KPIs were written as DAX measures and grouped in one `Measure Table`.
4. 📊 **Report design:** Three pages were built around business questions, each with KPI cards, charts, a detail table, and filters.
5. 💡 **Insight generation:** A Key Insights panel on every page ends each view with a clear takeaway.

</details>

---

## 🎛️ Interactivity & Design

<table>
<tr>
<td width="50%" valign="top">

### 🖱️ Interactivity

- 🎛️ Slicers on every page, tailored to that page's analysis
- 🧭 Page navigator for Overview, Products, and Operations
- 🔗 Cross-filtering between charts, tables, and cards
- 📋 Detail tables that update with every filter

</td>
<td width="50%" valign="top">

### 🎨 Design

- 🟢 Starbucks green accents on a warm cream background
- ⬜ Clean white visual containers
- ☕ Coffee and bean imagery for a branded look
- 🔢 Consistent sidebar, filters, and KPI cards on all pages
- 💡 Key Insights panel on each page

</td>
</tr>
</table>

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| 📊 **Microsoft Power BI** | Report development and visualization |
| 🔄 **Power Query** | Data import and transformation |
| 🧮 **DAX** | KPI and measure calculations |
| 🧩 **Star Schema Modelling** | Efficient, consistent data model |
| 📄 **CSV Files** | Source data |

---

## ▶️ How to Use

**💻 Requirements:** Microsoft Power BI Desktop and `Starbucks_Dashboard.pbix`

1. 📂 Open `Starbucks_Dashboard.pbix` in Power BI Desktop.
2. 🔄 If prompted, point the data sources to the files in the `Dataset` folder and click **Refresh**.
3. 📊 Start on **Overview** to review the headline KPIs.
4. 🎛️ Use the slicers to filter by city, channel, customer type, category, store, or shift.
5. 🧭 Switch to **Products** and **Operations** with the page navigator.
6. 🖱️ Select any bar, slice, or row to compare groups.

<details>
<summary><b>💡 Tips for exploring the report</b></summary>
<br>

- 🏙️ Select a city on **Overview** to see how its revenue and orders compare with others.
- 🧊 Use the **Temperature** slicer on **Products** to compare hot and iced performance.
- 🌅 Use the **Shift** slicer on **Operations** to see how peak hours affect revenue and speed.
- 🔁 Click a selected item again to clear the filter.

</details>

<div align="right"><a href="#top">⬆️ Back to top</a></div>

---

## 📁 Project Structure

```text
📦 Starbucks dashboard
│
├── 📊 Starbucks_Dashboard.pbix
├── 📄 README.md
├── 📁 Assets
│   └── 🖼️ Logo.png
├── 📁 Dataset
└── 📁 Output
    ├── 🖼️ Page - 1.png
    ├── 🖼️ Page - 2.png
    └── 🖼️ Page - 3.png
```

---

## 🧠 Skills Demonstrated

| 📊 Reporting | 🧩 Modelling | 💡 Analysis |
|---|---|---|
| Power BI dashboard design | Star schema design | Retail and store performance |
| Slicers and navigation | Table relationships | Product mix and margin |
| Cross-filtering between visuals | DAX measures | Operations and CSAT |
| Layout and visual design | Power Query import | Loyalty and waste analysis |

---

## 👨‍💻 Author

<div align="center">

### 🌟 Ayush Donga

**B.Sc IT Student &nbsp;|&nbsp; Aspiring Data Analyst & AI/ML Engineer 🤖**

`📊 Power BI` &nbsp; `🗄️ SQL` &nbsp; `📗 Excel` &nbsp; `🐍 Python` &nbsp; `📈 Data Analytics`

<br>

### ☕ Turn store data into smarter business decisions. 🚀

**💰 Sales &nbsp;•&nbsp; 🥤 Products &nbsp;•&nbsp; ⏱️ Operations &nbsp;•&nbsp; 🎁 Loyalty**

<br>

<a href="#top">⬆️ Back to top</a>

</div>
