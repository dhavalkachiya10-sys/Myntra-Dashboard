<div align="center">

# -- ! Myntra Sales Analysis — Power BI Dashboard ! --
### *Interactive Two-Page Power BI Report on 180,000 Fashion & Beauty Orders*

<br/>

> *"Fashion trends come and go — the data behind every order stays."*

[![Watch the Project Explanation Video](https://img.shields.io/badge/▶_Watch-Project_Explanation_Video-E44CA6?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1HWU_3HlYCrxBn3tk9RpJfTJ1Wg2xqM04/view?usp=drive_link)

</div>

---

## 🎥 Project Explanation Video

Watch the full walkthrough of the dashboard, from the data model and DAX measures to the final visuals and insights:

🔗 **Direct link:** [https://drive.google.com/file/d/1HWU_3HlYCrxBn3tk9RpJfTJ1Wg2xqM04/view?usp=drive_link](https://drive.google.com/file/d/1HWU_3HlYCrxBn3tk9RpJfTJ1Wg2xqM04/view?usp=drive_link)

---

## 📋 Table of Contents

- [🎥 Project Explanation Video](#-project-explanation-video)
- [📌 Overview](#-overview)
- [🖼️ Project Preview](#️-project-preview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [🏗️ Project Structure](#️-project-structure)
- [🔄 Project Workflow](#-project-workflow)
- [📥 Part A — Data & Data Model](#-part-a--data--data-model)
- [📊 Part B — Dashboard Pages](#-part-b--dashboard-pages)
- [🛠️ Tech Stack](#️-tech-stack)
- [📈 Results & Insights](#-results--insights)
- [⚠️ Notes & Possible Improvements](#️-notes--possible-improvements)
- [🏆 Advantages](#-advantages)
- [🚀 How to Use](#-how-to-use)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)

---

## 📌 Overview

**Myntra Sales Analysis** is a two-page **Power BI** dashboard built on a retail dataset of **180,000 orders** across 10 brands, 13 product categories and 8 cities. The report combines KPI cards, trend and distribution charts, a Top 10 product table and three slicers on a branded pink-and-navy theme.

This project is designed to:
- Practise the full Power BI workflow: load, clean, model, measure, visualise
- Combine several CSV sources into a single data model with relationships
- Write DAX measures for orders, revenue, quantity and size-wise stock
- Use `Top N` filters, slicers and page navigation to build an easy-to-read report
- Present sales, products and customers by brand, category and city tier

---

## 🖼️ Project Preview

<div align="center">

### 📌 Page 1 — Sales Overview
![Sales Overview](Sales_Overview.png)

### 🛍️ Page 2 — Product Analysis
![Product Analysis](Product_Analysis.png)

</div>

---

## 🎯 Problem Statement

> **Objective:** Analyse Myntra order data to find out *how many orders and how much revenue the business generates, which brands, categories and city tiers drive it, which products earn the most, and how orders end up (delivered, shipped, cancelled or returned).*

| 📂 Page | 📄 Purpose | 🔍 Main Visuals |
|---------|-----------|-----------------|
| **Page 1 — Sales Overview** | Orders and revenue at a glance | 2 KPI cards, line chart, column chart, bar chart, donut chart, 3 slicers |
| **Page 2 — Product Analysis** | Products, brands, cities and order outcomes | Donut, column, pie, bar, stacked column and a Top 10 table |

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 📌 **KPI Cards** | Total Orders and Total Revenue |
| 🎛️ **Slicers** | Filter Page 1 by **Brand**, **Category** and **City Tier** |
| 📊 **Eleven Charts & Tables** | Line, column, bar, donut, pie, stacked column and table visuals |
| 🏅 **Top N Filters** | Top 5 categories by quantity, Top 5 categories by size stock, Top 10 products by revenue |
| 🧮 **DAX Measures** | Total Orders, Total Revenue, Total Products and five size measures |
| 🔗 **Data Model** | Orders, season orders, product catalog and web catalog linked by Order ID and SKU |
| 🧭 **Page Navigator** | Sidebar buttons to switch between the two pages |
| 🎨 **Custom Design** | Navy header, Myntra logo, icons and a soft gradient background |

---

## 🏗️ Project Structure

```
📦 myntra-dashboard/
│
├── 📄 Myntra_Dashboard.pbix       ← Power BI report
│
├── 🖼️ Sales_Overview.png          ← Page 1 preview
├── 🖼️ Product_Analysis.png        ← Page 2 preview
│
└── 📄 README.md                   ← Project documentation
```

---

## 🔄 Project Workflow

```
Raw CSV Files (6 sources)
            │
            ▼
┌──────────────────────────────────┐
│  Load with Power Query           │  ← Promote headers, set data types
└────────────────┬─────────────────┘
                 ▼
┌──────────────────────────────────┐
│  Clean & Transform               │  ← Rename columns, trim & uppercase text
└────────────────┬─────────────────┘
                 ▼
┌──────────────────────────────────┐
│  Build Data Model                │  ← Relationships on Order ID and SKU
└────────────────┬─────────────────┘
                 ▼
┌──────────────────────────────────┐
│  Write DAX Measures              │  ← Orders, Revenue, Products, Sizes
└────────────────┬─────────────────┘
                 ▼
┌──────────────────────────────────┐
│  Design Report Pages             │  ← Visuals, slicers, Top N filters
└────────────────┬─────────────────┘
                 ▼
┌──────────────────────────────────┐
│  Format & Publish                │  ← Theme, icons, navigation
└──────────────────────────────────┘
```

---

## 📥 Part A — Data & Data Model

### 📝 1. Data Sources

| Table | Rows | Columns | Description |
|-------|------|---------|-------------|
| **Myntra Orders Master** | 180,000 | 20 | Main fact table used by the dashboard |
| **Myntra Festive Orders** | 45,000 | 18 | Festive-season orders |
| **Myntra Summer Orders** | 45,000 | 18 | Summer-season orders |
| **Myntra Winter Orders** | 45,000 | 18 | Winter-season orders |
| **Myntra Product Catalog** | 2,500 | 12 | One row per SKU with price, season and size-wise units |
| **Myntra Web Catalog** | 2,500 | 6 | SKU web rating (3.2 – 5.0, average 4.1) and review count |
| **Measure Table** | — | — | Holds all DAX measures |

### 📊 2. About the Orders Data

| Property | Value |
|----------|-------|
| 🧾 **Orders** | 180,000 unique Order IDs |
| 📅 **Order Period** | January 2023 – May 2025 |
| 🏷️ **Brands (10)** | Adidas, Campus, H&M, HRX, Levis, Nike, Puma, Roadster, US Polo, Zara |
| 🗂️ **Categories (13)** | Kids Wear, School Shoes, Face Wash, Lipstick, Jeans, Perfume, T-Shirts, Heels, Sneakers, Tops, Dresses, Shirts, Handbags |
| 👥 **Gender Groups** | Men, Kids, Women, Beauty |
| 📍 **Cities (8)** | Ahmedabad, Bengaluru, Delhi, Indore, Lucknow, Mumbai, Rajkot, Surat |
| 🏙️ **City Tiers** | Tier 1, Tier 2, Tier 3 |
| 💳 **Payment Modes** | Debit Card, Credit Card, Wallet, COD, UPI |
| 🚚 **Order Status** | Delivered, Shipped, Cancelled, Returned |
| 📦 **Products** | 2,059 products ordered, out of 2,500 SKUs in the catalog |

### 🗂️ 3. Column Reference (Orders Master)

| Column | Type | Description |
|--------|------|-------------|
| `Order ID`, `SKU` | Text | Order number and product code |
| `Brand Name`, `Product Name` | Text | Brand (uppercase) and product |
| `Category`, `Gender` | Text | Product category and target group |
| `Order Date` | Text | Date the order was placed |
| `Delivered Date` | Date | Delivery date |
| `City`, `City Tier` | Text | Customer location |
| `Order Status`, `Return Flag` | Text | Delivered / Shipped / Cancelled / Returned, and Yes / No |
| `Quantity` | Whole number | Units ordered |
| `Selling Price` | Decimal | Price per unit |
| `Gross Merchandise Value` | Decimal | Selling Price × Quantity |
| `Discount` | Decimal | Discount amount in ₹ |
| `Net Revenue` | Decimal | Gross Merchandise Value − Discount |
| `Payment Mode` | Text | Payment method |
| `Month`, `Year` | Whole number | Added columns used for the monthly trend |

### 🔧 4. Power Query Steps

Each CSV is loaded with the same pattern:

| Step | Applied To |
|------|-----------|
| Promote headers and set data types | All tables |
| Rename columns (`Order_ID` → `Order ID`, etc.) | Orders tables, Web Catalog |
| Trim and uppercase `Brand Name` | All order tables |
| Uppercase `Category` and `City Tier` | Orders Master |
| Sort by `City Tier` | Festive Orders |

### 🔗 5. Data Model & Relationships

| From | To | Key | Cardinality | Active |
|------|----|-----|-------------|--------|
| Festive Orders | Orders Master | `Order ID` | 1:1 | ✅ |
| Winter Orders | Orders Master | `Order ID` | 1:1 | ✅ |
| Festive / Summer Orders | Product Catalog | `SKU` | Many : 1 | ✅ |
| Orders Master | Product Catalog | `SKU` | Many : 1 | ⛔ Inactive |
| Winter Orders | Product Catalog | `SKU` | Many : 1 | ⛔ Inactive |
| Web Catalog | Product Catalog | `SKU` | 1:1 | ✅ |
| Order tables | Auto date tables | `Delivered Date` | Many : 1 | ✅ |

### 🧮 6. DAX Measures

| Measure | DAX |
|---------|-----|
| **Total Orders** | `DISTINCTCOUNT('Myntra Orders Master'[Order ID])` |
| **Total Revenue** | `SUM('Myntra Orders Master'[Net Revenue])` |
| **Total Products** | `SUM('Myntra Orders Master'[Quantity])` |
| **XSmall / Small / Medium / Large / XLarge** | `SUM('Myntra Product Catalog'[XS])`, `[S]`, `[M]`, `[L]`, `[XL]` |

---

## 📊 Part B — Dashboard Pages

### 📌 7. Page 1 — Sales Overview

![Sales Overview](Sales_Overview.png)

| Visual | Type | Fields | Shows |
|--------|------|--------|-------|
| Total Orders | Card | `Total Orders` | **1,80,000** |
| Total Revenue | Card | `Total Revenue` | **₹ 1,188.95M** |
| Monthly Orders Trends | Area / line chart | `Month`, `Total Orders` | Orders for each month number (1 – 12) |
| Orders by Category | Column chart | `Category`, `Total Orders` | Kids Wear (24K) leads, Handbags (9K) is lowest |
| Orders by Brand | Bar chart | `Brand Name`, `Total Orders` | Nike (20K) leads; all brands between 17K and 20K |
| Orders by City Tier | Donut chart | `City Tier`, `Total Orders` | Tier 2 90K (50%), Tier 1 67K (37%), Tier 3 23K (13%) |
| Slicers | Slicer | `Brand Name`, `Category`, `City Tier` | Filter every visual on the page |

---

### 🛍️ 8. Page 2 — Product Analysis

![Product Analysis](Product_Analysis.png)

| Visual | Type | Fields | Shows |
|--------|------|--------|-------|
| Top 5 Product Distribution | Donut chart | `Category`, `Total Products` (Top 5) | Kids Wear 60K (26.96%), School Shoes 55K (24.63%), Face Wash 40K (17.87%), Lipstick 35K (15.68%), Perfume 33K (14.87%) |
| City Tier Analysis (Revenue) | Column chart | `City Tier`, `Total Revenue` | Tier 2 ₹593.26M, Tier 1 ₹446.38M, Tier 3 ₹149.32M |
| Order Status Distribution | Pie chart | `Order Status`, `Total Orders` | Cancelled 25.05%, Shipped 25.00%, Returned 24.97%, Delivered 24.97% |
| Top 10 Products by Revenue | Table | `Product Name`, `Category`, `Total Orders`, `Total Revenue` (Top 10) | See table below |
| Brand Performance (Revenue) | Bar chart | `Brand Name`, `Total Revenue` | Nike ₹133.16M down to Campus ₹109.61M |
| Top 5 Category-Wise Total Product Across Sizes | Stacked column | `Category`, XSmall – XLarge | Size-wise units for the top 5 categories |

**Brand performance (revenue):**

| Brand | Revenue (₹M) | | Brand | Revenue (₹M) |
|-------|--------------|-|-------|--------------|
| Nike | 133.16 | | Zara | 116.24 |
| Puma | 125.43 | | Adidas | 112.42 |
| HRX | 124.99 | | Roadster | 111.16 |
| US Polo | 124.45 | | Levis | 110.22 |
| H&M | 121.27 | | Campus | 109.61 |

**Top 10 products by revenue:**

| Rank | Product | Category | Orders | Revenue (₹) |
|------|---------|----------|--------|-------------|
| 1 | Heels Product 174 | Heels | 283 | 22,95,365.96 |
| 2 | Face Wash Product 414 | Face Wash | 367 | 22,14,938.36 |
| 3 | Perfume Product 391 | Perfume | 222 | 22,08,499.40 |
| 4 | School Shoes Product 138 | School Shoes | 355 | 21,97,969.67 |
| 5 | Face Wash Product 17 | Face Wash | 216 | 21,68,916.38 |
| 6 | Kids Wear Product 262 | Kids Wear | 204 | 21,48,886.11 |
| 7 | School Shoes Product 25 | School Shoes | 177 | 21,44,759.84 |
| 8 | Heels Product 406 | Heels | 228 | 21,08,390.35 |
| 9 | School Shoes Product 471 | School Shoes | 222 | 20,19,327.77 |
| 10 | Jeans Product 385 | Jeans | 219 | 19,33,246.21 |
| | **Total** | | **2,493** | **2,14,40,300.05** |

**Size-wise units (Top 5 categories, product catalog):**

| Category | XS | S | M | L | XL | Total |
|----------|----|----|----|----|----|-------|
| Kids Wear | 32,931 | 50,556 | 67,108 | 49,526 | 32,038 | 2,32,159 |
| School Shoes | 28,890 | 45,654 | 59,289 | 45,322 | 31,354 | 2,10,509 |
| Face Wash | 24,653 | 32,579 | 40,638 | 34,903 | 20,693 | 1,53,466 |
| Lipstick | 18,412 | 28,882 | 39,910 | 29,278 | 19,410 | 1,35,892 |
| Jeans | 17,252 | 27,285 | 35,276 | 28,001 | 17,744 | 1,25,558 |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| 📊 **Power BI Desktop** | Report design and publishing |
| 🔧 **Power Query (M)** | Loading and cleaning six CSV files |
| 🧮 **DAX** | Measures for orders, revenue, quantity and sizes |
| 🔗 **Data Modelling** | Relationships between orders and catalogs |
| 🎛️ **Slicers, Top N filters, Page Navigator** | Interactivity and navigation |
| 🎨 **Custom visuals design** | Images, icons, shapes, gradient background |
| 📄 **CSV** | Source data format |

---

## 📈 Results & Insights

- 💵 **Overall** — 1,80,000 orders produced **₹1,188.95M** in net revenue, an average of about **₹6,600 per order**. Gross merchandise value was ₹1,441.96M, so discounts of ₹253.01M (about 17.5%) were given.
- 🏷️ **Brands** — **Nike** leads both orders (about 19.6K) and revenue (₹133.16M). Brand revenue is tightly clustered (₹109.6M – ₹133.2M), so no single brand dominates.
- 🗂️ **Categories** — **Kids Wear** is the top category with about 24K orders and 60K units, followed by **School Shoes** (22K orders, 55K units). **Handbags** has the fewest orders (9K).
- 🏙️ **City tiers** — **Tier 2** cities generate half of all orders and ₹593.26M in revenue; **Tier 3** is the smallest at 13% of orders (₹149.32M). Average order value is similar across all tiers (about ₹6,600).
- 🚚 **Order status** — Orders are split almost equally across Delivered, Shipped, Cancelled and Returned, with about 25% each. Returns and cancellations are therefore a major lever.
- 🏆 **Top products** — The top 10 products each earn ₹19 – ₹23 lakh, together ₹2.14 crore. That is only about 1.8% of total revenue, so revenue is spread across many products rather than concentrated in a few.
- 📏 **Sizes** — Medium is the largest size in every one of the top 5 categories, with XS and XL the smallest.

---

## ⚠️ Notes & Possible Improvements

These are observations from reading the report and data model, offered as ideas for a future version:

| Area | Observation | Suggestion |
|------|-------------|------------|
| 💰 **Revenue includes cancelled and returned orders** | `Total Revenue` sums `Net Revenue` for all statuses. Cancelled (₹297.7M) and Returned (₹297.2M) orders account for about half of the ₹1,188.95M. | Add a measure for revenue from Delivered and Shipped orders only (about ₹594M). |
| 📅 **Monthly trend looks like a drop** | The Monthly Orders chart adds up the same month across years. January – April include three years of data (2023, 2024 and 2025) while May – December include only two, so orders appear to fall from about 19K to 13K. Each month of 2023 and 2024 actually has about 6,000 – 6,700 orders. | Show a Year-Month axis or add a Year slicer so months are compared like for like. |
| 🔤 **Order Date stored as text** | Dates appear in mixed formats (`2023-02-02`, `21-02-2025`, `03/30/2025`), and 5,323 rows cannot be read by a standard date parser. A few hundred orders also land in months after April 2025, which looks like a parsing artefact. | Convert `Order Date` to a true date type in Power Query and build a proper date table. |
| 📊 **Very even distributions** | Order status (about 25% each), city revenue (₹147M – ₹150M per city) and payment modes are almost perfectly even, which suggests a synthetic dataset. | Mention in the README or report that the data is sample data. |
| 🔗 **Inactive relationships** | The link from Orders Master to Product Catalog is inactive, so size measures only work through catalog fields such as `Category`. | Activate the link, or use `USERELATIONSHIP` in the measures. |
| 📁 **Local file paths** | The sources point to `E:\Power bi project\Myntra Dashboard\Dataset\*.csv`, so the report cannot refresh on another computer. | Update the data source paths (Home → Transform data → Data source settings). |
| 🏷️ **Chart titles** | "Top 5 Category-Wise Total Product Across Sizes" shows catalog size units, not ordered quantity. | Retitle it, e.g. "Top 5 Categories — Catalog Units by Size". |

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🎓 **Beginner Friendly** | Clear two-page layout with simple, labelled visuals |
| 🎛️ **Interactive** | Slicers and a page navigator for easy exploration |
| 🔗 **Proper Data Model** | Facts and catalogs are linked, not merged into one flat table |
| 📚 **Educational** | Covers Power Query, relationships, DAX, Top N filters and design |
| 🧪 **Extensible** | Easy to add return-rate, payment-mode, gender or rating analysis |

---

## 🚀 How to Use

1. **Download** `Myntra_Dashboard.pbix` and open it in **Power BI Desktop**.
2. **Explore Page 1 (Sales Overview)** — use the **Brand**, **Category** and **City Tier** slicers to filter the charts.
3. **Switch to Page 2 (Product Analysis)** with the sidebar navigator.
4. **Refresh data** (optional) — update the CSV paths under *Transform data → Data source settings*, then click **Refresh**.
5. **Customise** — add new measures in the *Measure Table* or new visuals to either page.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```
MIT License — Free to use, modify, and distribute with attribution.
```

---

## 👤 Author

<div align="center">

### Dhaval Kachiya

[![GitHub](https://img.shields.io/badge/GitHub-yourhandle-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/)

> *"Every dataset has a story — build the dashboard that tells it."*

**📍 Location:** India \
**🛠️ Skills:** Power BI · DAX · Power Query · Data Modelling · Data Visualisation

</div>

---

## 🙏 Acknowledgements

- 📊 [Microsoft Power BI Documentation](https://learn.microsoft.com/power-bi/) — Official Power BI reference
- 🧮 [DAX Guide](https://dax.guide/) — DAX function reference
- 📖 [Kaggle Learn](https://www.kaggle.com/learn) — Data analysis courses
- 💬 [Stack Overflow Community](https://stackoverflow.com/) — Problem-solving support

---

<div align="center">

---

*Made with ❤️ and ☕ — Last updated: 30 December, 2026*

</div>
