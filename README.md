 📊 Profit & Sales Analysis Dashboard (Power BI)

An interactive Power BI dashboard that turns **8,314 order lines (Jan 2021 – Aug 2024)** into clear answers on **revenue, profitability, customers, products and regions**.

![Dashboard Preview](https://github.com/Jainkanika09/Profit-Sales-Analysis/blob/main/Profit%20%26%20Sales%20Analysis%20Dashboad%20Screenshot.png)

---

## 🎯 Business Questions Answered
- How much are we selling, and **how much of it do we actually keep as profit?**
- Which **categories, sub-categories, states and products** drive (or destroy) profit?
- Who are our **top customers**?
- Is performance **improving year over year**?

---

## 📌 Headline KPIs

| Metric | Value |
|---|---|
| Total Sales | **$1.93M** |
| Total Profit | **$248K** |
| Profit Margin | **12.9%** |
| Units Sold | **31.5K** |
| Orders (lines) / Avg. Order Value | 8,314 / ~$232 |
| Customers / States / Products | 789 / 49 / 1,829 |

---

## 💰 Financial Insights

**1. Profit trend (2021 → 2023)**
Profit grew **$50K → $62K → $82K**, while margin improved **10.2% → 13.1% → 13.4%**. Growth came from better profitability, not just volume.

**2. 2024 is a partial year (data ends 31 Aug)**
The dip to $55K on the line chart is a timing effect. Like-for-like **Jan–Aug**, 2024 vs 2023:
- Sales: **$365K vs $300K (+22%)**
- Profit: **$55K vs $34K (+60%)**
- Margin: **15.1% vs 11.5%** (best of any period)

**3. Category mix: balanced sales, very different profit**

| Category | Sales Share | Profit | Margin |
|---|---|---|---|
| Technology | 36.5% | $122K | 17.3% |
| Furniture | 32.3% | $18K | **2.9%** |
| Office Supplies | 31.2% | $108K | 18.0% |

Furniture brings in a third of revenue but only **~7% of profit**.

**4. Loss-makers hiding in plain sight**
- **Tables** (−$12.3K, −7.4% margin) and **Bookcases** (−$2.4K) lose money despite **$269K in combined sales**.
- **~19% of all order lines are unprofitable**, together costing **~$123K** in lost profit.
- Furniture has the highest loss rate (**33% of lines**) vs ~15% elsewhere.
- Worst products: *Cubify CubeX 3D Printer* (−$8.9K), *Lexmark MX611dhe Printer* (−$4.6K).

**5. Geography**
- **California ($63K)** and **New York ($57K)** lead profit; **Washington, Michigan, Virginia** have strong margins (26–32%).
- **Texas (−$21K), Ohio (−$16K), Pennsylvania (−$12K)** are loss-making states, signalling discount or product-mix problems.

**6. Customers & products**
- Top customer: **Sean Miller ($25K)**. Top 10 customers = only ~7.7% of sales → **low concentration risk**.
- Top profit product: **Canon imageCLASS 2200 Copier ($16.2K)**, followed by binding machines.
- Copiers (36.7%), Paper (43%), Labels and Envelopes (42–45%) are the **highest-margin** sub-categories.

**7. Seasonality**
Sales peak in **Q4 (Nov–Dec) and Sep–Mar**, with a weak mid-year and a low in February.

---

## ✅ Recommendations
1. **Review pricing/discounting on Tables & Bookcases** (stop loss, renegotiate supplier cost, or reprice).
2. **Investigate Texas, Ohio and Pennsylvania**: discount levels, shipping costs, product mix.
3. **Push high-margin lines** (Copiers, Paper, Accessories) in marketing and bundles.
4. **Protect top customers** with loyalty offers while growing the long tail.
5. **Plan inventory and campaigns around Q4 and September peaks.**

---

## 🖥️ Dashboard Features
- **KPI cards:** Sales, Profit, Margin %, Quantity, Current Year (CY) vs Prior Year (PY)
- **Visuals:** Sales share by category (pie), Profit by year (line), Top 10 States, Products and Customers (bar)
- **Interactive filters:** Date range slider, Category, Sub-Category (cross-filter every visual)

---

## 🛠️ Tech Stack & Skills Demonstrated
- **Power BI Desktop**: data modelling, DAX measures, interactive visuals
- **DAX**: Profit Margin %, CY/PY time intelligence, Top N rankings
- **Excel**: source dataset
- **Data storytelling**: KPI-first layout, consistent colour theme, slicers for self-service analysis

---

## 📁 Repository Structure
```
├── Profit_Sales_Dashboard.pbix        # Power BI report
├── Sales_and_Profit_Dashboard_Data.xlsx   # Source data (8,314 rows, 11 columns)
├── Dashboard_Preview.png              # Screenshot
└── README.md
```

## 🚀 How to Use
1. Clone or download this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. If prompted, point the data source to `Sales_and_Profit_Dashboard_Data.xlsx`.
4. Use the slicers to explore.

---

## 📬 Connect
**[Kanika Jain]** · 
[LinkedIn](https://www.linkedin.com/in/kanika-jain-a46816228/) · 
[Portfolio](https://jainkanika09.github.io/jainkanika09.git.io/) .
[Power bi Dashboard] https://app.powerbi.com/groups/me/reports/a7aece54-c899-4549-9e34-465c2fa43e6f/c543b7832ed1de56186d?experience=power-bi

⭐ If you found this useful, give the repo a star!
