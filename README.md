# 🛒 FMCG Sales, Marketing & Profitability Intelligence (2023–2025)

An end-to-end analytics project on FMCG order data: **Python cleaning → SQLite → 10 SQL business questions → one SQL-generated file → 2-page Power BI dashboard**.

**Tools:** Python (pandas, NumPy, Matplotlib) · SQLite / SQL · Power BI (DAX) · Jupyter Notebook

---

## 🎯 Business Problem

A FMCG business wants to understand where its growth and profit actually come from, and where money is being lost on discounts, marketing and weak products.

1. Are revenue and profit growing over time?
2. Which product categories and brands contribute the most revenue and profit?
3. Which regions and countries are the most profitable?
4. Which sales channels deliver the strongest profit margin?
5. Do higher discounts go together with lower profit margins?
6. Which promotion types give the best profit for the marketing spend?
7. Which customer type contributes more revenue and profit?
8. Which products (SKUs) are underperforming?

---

## 📂 Dataset

| Item | Detail |
|---|---|
| File | `fmcg_sales_marketing_profitability_2023_2025.csv` |
| Period | 2023–2025 |
| Key | `Order_ID` (one row per order) |
| Money columns | `Gross_Sales_USD`, `Net_Revenue_USD`, `COGS_USD`, `Logistics_Cost_USD`, `Marketing_Spend_USD`, `Profit_USD`, `Profit_Margin_Pct` |
| Dimensions | Product category, brand, product name, SKU, region, country, sales channel, promotion type, customer type |

> **Data note:** The dataset is analysed as supplied. Internal consistency was checked, but the records are not independently verified as real-world company transactions.

---

## 🧰 Tools & Technologies

| Category | Tool | Used for |
|---|---|---|
| Language | **Python** | Loading, cleaning, validation, derived fields |
| Libraries | **pandas, NumPy** | Type conversion, de-duplication, feature creation |
| Visualisation | **Matplotlib** | Charts inside the notebook |
| Database | **SQLite** | Storing the cleaned `fmcg_orders_clean` table |
| Query language | **SQL** | CTEs, window functions (`LAG`), `CASE` bucketing, joins, aggregations |
| Environment | **Jupyter Notebook** | Step-by-step analysis with insights |
| BI tool | **Power BI Desktop** | Interactive 2-page dashboard |
| Power BI language | **DAX** | Measures like Overall Profit Margin %, YoY Revenue Growth %, Profit-to-Marketing Spend |

---

## 🔄 Project Workflow

```
Raw CSV → Python cleaning → SQLite → SQL analysis (Q1–Q10) → SQL output CSV → Power BI
```

> **Rule followed:** Power BI uses **only** the final file created by SQL (`FMCG_PowerBI_Ready_SQL_Output.csv`). The original CSV and the intermediate Python dataframe are not Power BI sources.

### 🧹 1. Data Cleaning (Python)

- Trimmed whitespace in all text columns.
- Converted dates and numeric columns explicitly (invalid values become nulls).
- Removed duplicate orders using `Order_ID` as the business key.
- Removed rows missing fields essential for the analysis (order id, date, units, net revenue, profit).
- Recalculated Year, Month, Quarter, Month Name and Year-Month from `Order_Date` to avoid inconsistent source labels.
- Added analytical fields: calculated profit margin, marketing ROI %, discount bands (0–5%, 5–10%, 10–15%, 15–20%, 20%+).
- **Flagged** suspicious values (units ≤ 0, invalid discount, negative revenue or cost) instead of silently deleting them.

### ✅ 2. Financial Logic Checks

- **Profit** = Net Revenue − COGS − Logistics Cost − Marketing Spend, reconciled against the stated `Profit_USD`.
- **Net Revenue** = Gross Sales × (1 − Discount %), reconciled against the stated `Net_Revenue_USD`.

### 🔎 3. SQL Analysis (SQLite)

| # | Question | SQL techniques |
|---|---|---|
| Q1 | Overall business performance and profitability | Aggregations, `NULLIF` |
| Q2 | Year-wise revenue and profit growth | CTE, `LAG()` |
| Q3 | Monthly trend with MoM growth | CTE, `LAG()` |
| Q4 | Product category profitability | `GROUP BY`, weighted margin |
| Q5 | Region and country profitability | `GROUP BY` |
| Q6 | Sales-channel performance | `GROUP BY` |
| Q7 | Discount impact on profit margin | `CASE` bucketing |
| Q8 | Promotion and marketing effectiveness | Profit-to-spend ratio |
| Q9 | Customer type profitability | `GROUP BY` |
| Q10 | Bottom 10 products by profit | `ORDER BY`, `LIMIT` |

All margins are **weighted** (total profit ÷ total net revenue), not averages of row-level margins.

### 📄 4. Power BI Source File (created by SQL)

One transaction-level file (`FMCG_PowerBI_Ready_SQL_Output.csv`) with all cleaned order fields plus monthly and annual revenue/profit and **MoM and YoY growth** columns, built with CTEs, `LAG()` and `LEFT JOIN`s.

---

## 📈 Power BI Dashboard

### 🧭 Page 1: Executive Performance Overview
- KPI cards: Net Revenue, Profit, Total Orders, Overall Profit Margin %, YoY Revenue Growth %
- Line chart: monthly Net Revenue and Profit
- Net Revenue by Product Category
- Net Revenue by Country, plus Profit vs Net Revenue by Region
- Quarter-wise Net Revenue table

### 🔍 Page 2: Profitability & Business Drivers Analysis
- KPI cards: Marketing Spend, Avg Discount %, Overall Profit Margin %, Profit-to-Marketing Spend, Average Selling Price
- Profit by Product
- Net Revenue and Profit by Brand
- Profit Margin % by Product Category
- Profit by Promotion Type
- Profit and Margin % by Discount Band

> **Modelling note:** `Monthly_Revenue`, `Monthly_Profit`, `Annual_Revenue` and `Annual_Profit` repeat on every order row of that month or year. They must **not be summed** in Power BI. Totals use the transaction-level columns, and growth columns are used only in a single month/year context.

---

## 💡 Key Insights

> Fill these in from your notebook outputs and dashboard, using the actual numbers.

| Area | Finding |
|---|---|
| Growth | Revenue and profit change from 2023 to 2025: **XX%** and **XX%** |
| Category | Top category by profit: **XX** (margin **XX%**) |
| Geography | Most profitable country: **XX** ($**XX** profit) |
| Channel | Highest-margin channel: **XX** (**XX%**) |
| Discounts | Margin moves from **XX%** (0–5% discount) to **XX%** (20%+ discount) |
| Promotions | Best profit-to-marketing-spend ratio: **XX** (**XX%**) |
| Customers | Top customer type by profit: **XX** |
| Weak SKUs | Lowest-profit products: **XX** |

---

## ⚠️ Limitations

- Discount vs margin is an **association**, not proof that discounts alone caused margin changes.
- Profit-to-marketing-spend is a **ratio**, not an incremental campaign ROI.
- The data is analysed as supplied and has not been verified against real company records.

---

## 🗂️ Repository Structure

```
├── FMCG_Growth_Profitability_Intelligence.ipynb   # Python cleaning + SQLite + 10 SQL questions
├── FMCG_Dashboard.pbix                            # Power BI dashboard (2 pages)
├── fmcg_sales_marketing_profitability_2023_2025.csv   # Source data (add locally)
├── fmcg_project_outputs/
│   ├── FMCG_Growth_Profitability.db               # SQLite database
│   └── FMCG_PowerBI_Ready_SQL_Output.csv          # Only source used by Power BI
├── screenshots/                                   # Dashboard screenshots
└── README.md
```

## ▶️ How to Run

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook
```

1. Keep `fmcg_sales_marketing_profitability_2023_2025.csv` in the same folder as the notebook.
2. Run all cells. This creates the SQLite database and `FMCG_PowerBI_Ready_SQL_Output.csv`.
3. In Power BI Desktop, import **only** `FMCG_PowerBI_Ready_SQL_Output.csv` (or open the `.pbix` file).

## 🖼️ Dashboard Preview

| Page 1: Executive Overview | Page 2: Profitability Drivers |
|---|---|
| ![Page 1](screenshots/dashboard_page1.png) | ![Page 2](screenshots/dashboard_page2.png) |

## 👩‍💻 Author

**Taniya**: Data Analyst · Python · SQL · Power BI · Excel
