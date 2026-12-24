<a id="top"></a>

<div align="center">

<img src="Assets/Logo.png" alt="Starbucks Logo" width="110">

# ☕ Starbucks Store Performance Dashboard

### 📊 Sales &nbsp;•&nbsp; 🥤 Products &nbsp;•&nbsp; ⏱️ Operations &nbsp;•&nbsp; 🎁 Loyalty

<br>

<img src="https://img.shields.io/badge/POWER_BI-Interactive_Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black">
<img src="https://img.shields.io/badge/DAX-Measures-00704A?style=for-the-badge">
<img src="https://img.shields.io/badge/DATA_MODEL-Star_Schema-1E3932?style=for-the-badge">
<img src="https://img.shields.io/badge/REPORT-3_Pages-0078D4?style=for-the-badge">
<img src="https://img.shields.io/badge/STATUS-Completed-2E7D32?style=for-the-badge">

<br><br>

**`☕ Store Data` ➜ `🧮 DAX KPIs` ➜ `📈 Visual Insights` ➜ `💡 Better Decisions`**

</div>

<br>

---

<br>

<div align="center">

## ✨ Project Overview

The **Starbucks Store Performance Dashboard** is a three-page **Power BI** report that brings together store sales, product mix, service speed, waste, and loyalty behavior into one interactive decision-support tool.

It helps managers quickly see **where revenue comes from, what drives margin, where inventory leaks, and how efficiently stores serve customers.**

<br>

| 💰 Total Revenue | 📈 Gross Margin | 🏙️ Top Store | 📱 Top Channel |
|:---:|:---:|:---:|:---:|
| **$186,130** | **69.2%** | **Seattle** (`26.7%`) | **Mobile App** (`39.9%`) |

| ☕ Top Category | 🎁 Rewards Members | ⭐ CSAT Rating | 🥐 Food Attachment |
|:---:|:---:|:---:|:---:|
| **Espresso** (`61.7%`) | **65.0%** of orders | **4.7 / 5** | **18.0%** upsell chance |

<br>

> 💡 **Main Power BI File:** `Starbucks_Dashboard.pbix`

</div>

<br>

---

<br>

<div align="center">

## 🖼️ Dashboard Preview

### 📊 Page 1 &nbsp;|&nbsp; Store Performance Overview

<br>

<img src="Output/Page%20-%201.png" alt="Starbucks Store Performance Overview" width="100%">

<br><br>

*A high-level view of overall sales performance across stores, cities, and order channels.*

</div>

<br>

- 🔢 **KPI Cards:** Total Orders, Total Revenue (`$186,130`), Gross Profit (`69.2%` margin), and Avg Order Value
- 📊 **Charts:** Revenue by city (Seattle leads at `$49,615`), monthly revenue vs. gross profit trend, and order channel split (Mobile App leads at `39.9%`)
- 📋 **Detail Table:** City-level revenue, gross profit, and order volume
- 🎛️ **Slicers:** Date, City, Customer Type, and Order Channel

<br><br>

<div align="center">

### 🥤 Page 2 &nbsp;|&nbsp; Product & Beverage Analytics

<br>

<img src="Output/Page%20-%202.png" alt="Product and Beverage Analytics" width="100%">

<br><br>

*Focuses on what sells best, what drives margin, and where inventory waste occurs.*

</div>

<br>

- 🔢 **KPI Cards:** Beverage Sales, Top Product, Food Attachment (`18.0%`), and Waste % of COGS (`20.7%`)
- 📊 **Charts:** Revenue by subcategory (Espresso: `$114,844`), top products by orders, and Hot vs. Iced split (Iced drives `54.9%`)
- 📋 **Detail Table:** Product revenue and gross margin %
- 🎛️ **Slicers:** Category, Temperature, Size, and Customer Type

<br><br>

<div align="center">

### 🏪 Page 3 &nbsp;|&nbsp; Store Operations & Loyalty

<br>

<img src="Output/Page%20-%203.png" alt="Store Operations and Loyalty" width="100%">

<br><br>

*Monitors service speed against targets, customer satisfaction, and rewards activity.*

</div>

<br>

- ⏱️ **Service Cards:** Drive-Thru (`150s` target) and Walk-In (`90s` target)
- 🔢 **KPI Cards:** CSAT Rating (`4.7 / 5`), Rewards Member Share (`65.0%`), and Peak Hourly Orders
- 📊 **Charts:** Revenue by shift & city (Morning Peak: `45.9%`) and loyalty stars earned vs. redeemed
- 📋 **Detail Table:** Store-level revenue, CSAT, member %, and speed
- 🎛️ **Slicers:** Store, Shift, and Loyalty Tier

<br>

---

<br>

<div align="center">

## 📌 Key Metrics & Insights

<br>

| Metric | Value / Finding | What It Shows |
|:---|:---:|:---|
| 💰 **Total Revenue** | `$186,130` | Total sales across stores, channels, and products |
| 📈 **Gross Margin %** | `69.2%` | Healthy profitability across the product mix |
| 🏙️ **Top Store** | Seattle (`26.7%`) | Highest revenue store at `$49,615` |
| 📱 **Top Channel** | Mobile App (`39.9%`) | Primary ordering channel and growth lever |
| ☕ **Top Category** | Espresso (`61.7%`) | Core revenue driver earning `$114,844` |
| 🥐 **Food Attachment** | `18.0%` | Strong opportunity for food & beverage bundles |
| 🗑️ **Waste % of COGS** | `20.7%` | Cost leakage led by bakery items (`$6,101`) |
| ⭐ **CSAT Rating** | `4.7 / 5` | Consistently strong customer satisfaction |
| 🎁 **Rewards Members** | `65.0%` | Majority of orders placed by loyalty members |

</div>

<br>

---

<br>

<div align="center">

## 🗃️ Data Model

The report is built on a **Star Schema** connecting two fact tables, four dimension tables, and a centralized measure table.

<br>

| Table | Type | Purpose |
|:---|:---:|:---|
| `Fact_Sales` | ⭐ Fact | Orders, order channel, shift, service time (sec), and CSAT score |
| `Fact_Waste_Inventory` | ⭐ Fact | Wasted inventory records by product |
| `Dim_Store` | 🔷 Dimension | Store name and city |
| `Dim_Product` | 🔷 Dimension | Product, category, subcategory, size, and temperature |
| `Dim_Customer` | 🔷 Dimension | Customer type and loyalty tier |
| `Dim_Date` | 🔷 Dimension | Date and month attributes |
| `Measure Table` | 🧮 Measures | Centralized DAX measures used across all pages |

</div>

<br>

---

<br>

<div align="center">

## 🎛️ Interactivity & Design

<br>

<table>
<tr>
<td width="50%" valign="top">

### 🖱️ Interactivity

- 🎛️ Page-specific slicers for deep filtering
- 🧭 Clean page navigator across all 3 views
- 🔗 Instant cross-filtering between visuals
- 📋 Dynamic detail tables that update live

</td>
<td width="50%" valign="top">

### 🎨 Design

- 🟢 Starbucks green accents on warm cream
- ⬜ Clean white visual containers
- ☕ Consistent branded sidebar & KPI cards
- 💡 Key Insights panel on every page

</td>
</tr>
</table>

</div>

<br>

---

<br>

<div align="center">

## 🛠️ Tools & Technologies

<br>

| Tool | Purpose |
|:---|:---|
| 📊 **Microsoft Power BI** | Dashboard development & visualization |
| 🔄 **Power Query** | Data import & transformation |
| 🧮 **DAX** | Measures & KPI calculations |
| 🧩 **Star Schema** | Relational data modeling |
| 📄 **CSV Files** | Source datasets |

</div>

<br>

---

<br>

<div align="center">

## ▶️ How to Use

</div>

<br>

**💻 Requirements:** Microsoft Power BI Desktop &nbsp;•&nbsp; `Starbucks_Dashboard.pbix`

1. 📂 Open `Starbucks_Dashboard.pbix` in **Power BI Desktop**.
2. 🔄 If prompted, update the data source path to the `Dataset` folder and click **Refresh**.
3. 📊 Start on **Store Performance Overview** to review the headline KPIs.
4. 🎛️ Use slicers to filter by **City, Channel, Category, Temperature, Store, or Shift**.
5. 🧭 Navigate between **Overview**, **Products**, and **Operations** using the page navigator.
6. 🖱️ Click any bar, slice, or row to cross-filter visuals and compare segments.

<br>

---

<br>

<div align="center">

## 📁 Project Structure

</div>

```text
📦 Starbucks_Dashboard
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

<br>

---

<br>

<div align="center">

## 🧠 Skills Demonstrated

<br>

`Power BI Design` &nbsp; `DAX Measures` &nbsp; `Power Query` &nbsp; `Star Schema Modeling` &nbsp; `KPI Framework` &nbsp; `Retail Analytics` &nbsp; `Operations & CSAT` &nbsp; `Loyalty Analysis`

</div>

<br>

---

<br>

<div align="center">

## 👨‍💻 Author

### 🌟 Ayush Donga

**B.Sc IT Student &nbsp;|&nbsp; Aspiring Data Analyst & AI/ML Engineer 🤖**

`📊 Power BI` &nbsp;·&nbsp; `🗄️ SQL` &nbsp;·&nbsp; `📗 Excel` &nbsp;·&nbsp; `🐍 Python` &nbsp;·&nbsp; `📈 Data Analytics`

<br>

### ☕ Turn store data into smarter business decisions. 🚀

**💰 Sales &nbsp;•&nbsp; 🥤 Products &nbsp;•&nbsp; ⏱️ Operations &nbsp;•&nbsp; 🎁 Loyalty**

<br>

<a href="#top">⬆️ Back to top</a>

</div>
