# 🧸 E-Commerce Sales, Marketing & Product Analytics Dashboard (Maven Fuzzy Factory)

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power_Query-ETL-blue?style=for-the-badge)
![Power Pivot](https://img.shields.io/badge/Power_Pivot-Data_Modeling-orange?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-Measures-yellow?style=for-the-badge)

## 📌 Project Overview
An end-to-end Business Intelligence and Data Analytics solution built in **Microsoft Excel** analyzing three years of e-commerce operations (**March 2012 – March 2015**) for an online toy retailer (**Maven Fuzzy Factory**). 

The project transforms raw transactional and web traffic logs—including **1.18M+ pageviews** and **472K+ website sessions**—into an interactive, multi-page executive dashboard covering financial performance, marketing channel attribution, device conversion funnels, and product profitability.

---

## 🎯 Business Objectives
1. **Executive Financial Performance:** Track overall revenue, COGS, gross profit, profit margins, refund impact, and net revenue growth across years and seasons.
2. **Traffic & Conversion Funnel:** Evaluate session-to-order conversion rates (`CVR`), average order value (`AOV`), and revenue per session (`RPV`).
3. **Marketing & Device Attribution:** Compare paid vs. organic acquisition channels (`gsearch`, `bsearch`, `socialbook`, `Organic Search`, `Direct`) and analyze `Desktop` vs. `Mobile` user behavior.
4. **Product Mix & Quality Analysis:** Assess unit sales, profit margins, cross-selling trends, and product-level refund rates.

---

## 🛠️ Technical Architecture & Workflow

### 1. Data Extraction & Transformation (Power Query)
* Handled large-scale data (`website_pageviews.csv` exceeding Excel's 1,048,576 row limit) by loading directly into the **Data Model** via Power Query connections.
* Engineered a custom `Marketing_Channel` classification column parsing `utm_source` and `http_referer` to distinguish between Paid Search, Paid Social, Organic Search, and Direct traffic.
* Separated `Date` and `Time` attributes across fact tables and built a dedicated dynamic **`Calendar` Dimension Table** (2012–2015).

### 2. Data Modeling (Power Pivot — Galaxy Schema)
* Designed a multi-fact **Galaxy Schema** linking 2 Dimension tables (`Calendar`, `products`) with 5 Fact tables (`website_sessions`, `website_pageviews`, `orders`, `order_items`, `order_item_refunds`).
* Managed active and inactive relationships (`USERELATIONSHIP`) to accurately filter both session dates and order dates using a unified `Calendar` table.

### 3. DAX Measures & Interactive Dashboard
* Built a dedicated `_Measures` table containing core KPIs (`Total Sessions`, `Conversion Rate`, `Gross Margin %`, `Net Revenue`, `AOV`, `Revenue per Session`, `Product Refund Rate %`).
* Designed a 3-page custom UI dashboard (**Executive Overview**, **Marketing Overview**, **Product Overview**) with dynamic month slicers and combo charts.

---

## 📊 Key Metrics & Findings

### Executive Summary (2012 – 2015)
| Metric | Value | Metric | Value |
| :--- | :---: | :--- | :---: |
| **Total Sessions** | 472,871 | **Gross Revenue** | $1,938,509.75 |
| **Total Orders** | 32,313 | **Total COGS** | $722,370.25 |
| **Units Sold** | 40,025 | **Gross Profit** | $1,216,139.50 (62.74%) |
| **Conversion Rate (CVR)** | 6.83% | **Total Refunds** | $85,338.69 (4.40%) |
| **Average Order Value (AOV)** | $59.99 | **Net Revenue** | $1,853,171.06 |
| **Revenue per Session (RPV)** | $4.10 | **Desktop vs. Mobile CVR** | 8.50% vs. 3.09% |

### Channel & Product Breakdown
* **Marketing Channels:** `gsearch` drives **66.8%** of total traffic (316,035 sessions, $1.28M revenue, 6.75% CVR), while `Organic Search` achieves the highest efficiency (**7.51% CVR**, **$4.53 RPV**), followed closely by `bsearch` (**7.19% CVR**). Paid social (`socialbook`) lags behind at **3.21% CVR** ($2.08 RPV).
* **Product Performance:**
  * **The Original Mr. Fuzzy:** 24,226 units | $1,211,058 revenue | $738,893 profit (61.01% margin) | 5.11% refund rate.
  * **The Forever Love Bear:** 5,796 units | $347,702 revenue | $217,350 profit (62.51% margin) | 2.23% refund rate.
  * **The Birthday Sugar Panda:** 4,985 units | $229,260 revenue | $157,028 profit (68.49% margin) | **6.04% refund rate**.
  * **The Hudson River Mini bear:** 5,018 units | $150,490 revenue | $102,869 profit (68.36% margin) | **1.28% refund rate**.

---

## 💡 Strategic Business Recommendations
1. **Optimize Mobile Checkout UX:** Mobile traffic accounts for ~31% of sessions (145,844) but converts at only **3.09%** compared to **8.50%** on Desktop. Auditing the mobile cart and payment funnel represents the highest-ROI opportunity to lift revenue without increasing ad spend.
2. **Diversify Acquisition & Reallocate Ad Spend:** Reduce over-reliance on `gsearch` by scaling high-converting `bsearch` campaigns (7.19% CVR) and investing in SEO (`Organic Search` at 7.51% CVR), while restructuring or pausing underperforming `socialbook` campaigns (3.21% CVR).
3. **Address Product Quality & Expand Cross-Selling:** Investigate manufacturing/expectation gaps causing the elevated **6.04% refund rate** on *The Birthday Sugar Panda*, and bundle *The Hudson River Mini bear* (1.28% refund rate, 68.36% margin) as a cross-sell add-on to boost `AOV`.
4. **Capitalize on Seasonal Peaks:** Leverage Q4 holiday surges (November–December) and Valentine's Day (February) with targeted bundles, while running promotional campaigns during Q2–Q3 to smooth off-peak demand.

---

## 🖼️ Dashboard Preview

### 1. Executive Overview
<img width="1896" height="974" alt="Screenshot 2026-12-03 003653" src="https://github.com/user-attachments/assets/32f9e74d-58e4-44af-bbb3-262be11d6a05" />

### 2. Marketing Overview
<img width="1895" height="974" alt="Screenshot 2026-12-03 003627" src="https://github.com/user-attachments/assets/b1f0eca6-cc81-40e7-9a6e-d26e931bdcf5" />


### 3. Product Overview
<img width="1894" height="968" alt="Screenshot 2026-12-03 012443" src="https://github.com/user-attachments/assets/c0ad1004-acdf-4f6a-8641-4d2f4bf1d870" />


