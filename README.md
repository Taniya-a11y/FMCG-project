<h1 align="center"> FMCG Sales, Marketing & Profitability Intelligence |</h1>

<p align="center">
  Analysis of 18,240 FMCG orders (2023–2025) using Python, SQL and Power BI to track revenue and profit growth, category and channel profitability, discount impact and marketing efficiency.
</p>

---

## 📌 Project Overview

An FMCG business sells many products, through many channels, in many countries, with discounts and promotions on top. Revenue alone does not show where money is actually made. This project uses three years of order-level sales data to answer four questions: is the business growing, which categories, regions and channels earn the most profit, does discounting hurt margin, and is marketing spend paying off.

The work has three stages:

1. **Python:** clean the raw CSV step by step, verify the revenue and profit formulas, and add helper columns.
2. **SQL (SQLite inside Python):** answer ten business questions with CTEs, window functions and weighted margins.
3. **Power BI:** a 2-page dashboard built on one SQL output file, with a slide-in slicer panel made using bookmarks.

## ❓ Problem Statement

Raw order data has revenue, discount, cost and marketing columns, but no direct answer on where profit comes from. The goal is to turn it into a trusted, analysis-ready table and extract decision-ready insights on:

- Year-over-year and month-over-month revenue and profit growth
- Profitability by product category, region, country, sales channel and customer type
- Effect of discount level on profit margin
- Marketing return by promotion type
- Weak-performing products (SKUs)

## 📂 Dataset Description

| Item | Detail |
|---|---|
| Source | `fmcg_sales_marketing_profitability_2023_2025.csv` |
| Period | January 2023 – December 2025 (36 months, 3 complete years) |
| Raw size | 18,240 rows × 27 columns |
| Key columns | Order_ID, Order_Date, Region, Country, Product_Category, SKU, Product_Name, Brand, Sales_Channel, Customer_Type, Promotion_Type, Units_Sold, Discount_Pct, Gross_Sales_USD, Net_Revenue_USD, Marketing_Spend_USD, COGS_USD, Logistics_Cost_USD, Profit_USD |

All money columns are in USD. `Order_ID` is the unique transaction key.

## 🛠️ Tools & Technologies

| Area | Tools |
|---|---|
| Data cleaning | Python (pandas, NumPy) |
| Analysis | SQL (SQLite): CTEs, window functions (LAG), CASE WHEN, NULLIF |
| Visualization | Power BI (KPI cards, bar, column, line and combo charts, table, slicers, bookmarks, DAX measures) |
| Environment | Jupyter Notebook |

## ⚙️ Project Workflow

**1. Data loading and checks**
- Loaded 18,240 rows and 27 columns. Raw data is kept in `df_raw` and all cleaning is done on a copy.
- 0 missing values and 0 duplicate `Order_ID` values.
- `Order_Date` was converted from text to datetime. 0 unreadable dates.

**2. Cleaning (one step, one cell)**
- Trimmed extra spaces in all 15 text columns and set `Unknown` for missing text.
- Converted all 12 numeric columns, with no new nulls created.
- Rebuilt `Year`, `Month`, `Quarter` and `Year_Month` from the actual order date.
- Added `Profit_Margin_Calc_Pct`, `Marketing_ROI_Pct` (profit ÷ marketing spend) and `Discount_Band`.
- Added a `Quality_Flag` for suspicious values instead of deleting them. 0 rows were flagged.

**3. Consistency checks**
- Profit = Net Revenue − COGS − Logistics − Marketing: matches in **18,240 of 18,240 rows**.
- Net Revenue = Gross Sales × (1 − Discount%): matches in **18,240 of 18,240 rows**.
- All 18,240 rows were kept. The data needed almost no repair.

**4. SQL business analysis (10 questions)**

| # | Business question | Techniques |
|---|---|---|
| Q1 | Overall business size and weighted profit margin | `SUM`, `COUNT`, `NULLIF` |
| Q2 | Year-wise revenue and profit growth | CTE, `LAG` |
| Q3 | Monthly trend and month-over-month growth | CTE, `LAG` |
| Q4 | Product category profitability | `GROUP BY`, weighted margin |
| Q5 | Region and country profitability | Multi-column `GROUP BY` |
| Q6 | Sales channel performance | `GROUP BY`, weighted margin |
| Q7 | Discount band vs profit margin | `CASE WHEN` bands |
| Q8 | Promotion type and marketing effectiveness | Profit-to-spend ratio |
| Q9 | Customer type profitability | `GROUP BY`, contribution % |
| Q10 | Bottom 10 products by profit | `ORDER BY`, `LIMIT` |

**5. Power BI export and dashboard**
- One master SQL query keeps every order row and adds monthly and annual totals plus MoM and YoY growth through `LEFT JOIN`. Result: 18,240 rows × 44 columns, saved as `FMCG_PowerBI_Ready_SQL_Output.csv`.
- Built a 2-page dashboard on this single file with KPI cards, bar, column, line and combo charts, a quarterly table and a **bookmark-based slicer panel** on each page (see the Interactive Slicer Panel section below).
- Added DAX measures for `Overall Profit Margin %`, `YoY Revenue Growth %`, `Avg Discount %`, `Average Selling Price` and `Profit-to-Marketing Spend`.

## 💡 Key Insights

Findings from the ten SQL questions (2023–2025, margins are revenue-weighted).

**Q1: Overall business**
- **18,240 orders** sold **3,883,474 units**. Gross sales were **$17.08M** and net revenue **$14.45M**, so discounts cost about **$2.63M (15.4% of gross sales)**.
- Profit is **$3.31M**, a weighted margin of **22.90%**. Marketing spend was **$1.56M**, about 10.8% of net revenue.

**Q2: Year-over-year growth**
- 2023 is the base year (revenue **$4.59M**, margin **22.50%**).
- **2024:** revenue **+5.38%**, profit **+7.82%**, margin 23.02%.
- **2025:** revenue **+3.63%**, profit **+4.20%**, margin 23.15%.
- Profit grew faster than revenue in both years, so margin improved, but revenue growth slowed.

**Q3: Monthly trend**
- Highest month: **December 2025 ($490,724)**. Lowest: **November 2025 ($352,684)**. The peak is about 1.39x the low.
- Biggest month-on-month jump: **Dec 2025 (+39.14%)**. Biggest drop: **Feb 2025 (−17.89%)**.

**Q4: Category profitability**
- **Household** earns the most profit (**$832K, 25.2% of total**) with a 26.33% margin.
- Best margin: **Personal Care (28.09%)**. Lowest margin: **Beverages (14.02%)**, about 14 points below Personal Care.

**Q5: Region and country**
- Top country: **USA** with **$407K** profit and a 23.52% margin. The top 3 countries give **28.9%** of total profit.
- Top region: **Europe** with **$1.14M** profit. Lowest margin country: **UAE (18.80%)**.

**Q6: Sales channel**
- **Wholesale** gives the highest profit (**$1.35M** from 2,848 orders) and the best margin (**25.90%**).
- **Online** has the lowest margin (**12.41%**). The gap between best and worst channel is **13.49 points**, so channel mix matters a lot.

**Q7: Discount vs margin**
- Most orders sit in the **10–15%** discount band (5,842 orders, 32.0%). Discounts range from 0% to 28%.
- Margin is **18.26%** in the 0–5% band and **23.13%** in the 20%+ band. The correlation between discount and margin is only **+0.133**.
- Higher discounts do **not** reduce margin here. The likely reason is channel mix: Wholesale has the highest average discount (18.07%) and the best margin, while Online has the lowest discount (8.86%) and the lowest margin. This is an association, not proof of cause.

**Q8: Promotion and marketing**
- **No Promo** orders give the most profit (**$1.43M**) and the best profit-to-marketing-spend ratio (**316.6%**, about $3.17 profit per $1 spent).
- Lowest ratio: **Festival Campaign (122.6%)**. This is a simple ratio, not incremental campaign ROI.

**Q9: Customer type**
- **B2B** brings **75.5% of revenue** and **80.8% of profit** (**$2.67M**) at a 24.49% margin. **B2C** margin is 17.99%.

**Q10: Weakest products**
- Lowest-profit product: **Sparkling Water Berry (BEV-AG-102)** with **$29,852** profit and an **8.06%** margin.
- None of the bottom 10 makes a loss. **Beverages** has the most weak products (**3 of 10**).

## 📊 Dashboard Screenshots

**Page 1: FMCG | Executive Performance Overview**

Cards for Total Orders, Net Revenue, Total Profit, Profit Margin % and YoY Revenue Growth %. Charts: monthly revenue and profit line, category-wise revenue contribution, top 10 countries by revenue, revenue vs profit by region, and a quarterly revenue table by year. Filters: Year, Region, Product_Category and Country slicers (inside the slicer panel).


![Dashboard Page 1](executive.png)

![Dashboard Page 1](fmcg.png)

**Page 2: Profitability & Business Drivers Analysis**

Cards for Average Discount %, Profit Margin %, Average Selling Price, Profit-to-Marketing Spend and Total Marketing Spend. Charts: profit and margin by discount band, category-wise profit margin, brand-wise revenue vs profit (top 10), promotion-wise profitability and top 10 products by profit. Filters: Brand, Promotion_Type, Discount_Band_Label and Product_Category slicers (inside the slicer panel).

![Dashboard Page 2](business.png)

![Dashboard Page 2](profibilty.png)

### 🎛️ Interactive Slicer Panel (Bookmarks)

Slicers are not fixed on the canvas. Each page has a **slide-in slicer panel** built with **Bookmarks**, so the charts stay wide and uncluttered and the filters open only when needed.

- The **funnel icon** at the top right opens the panel.
- The red **✕ button** inside the panel closes it.
- The panel is a **group** of visuals: background shape, project logo, slicers and the close button. Bookmarks show and hide this group.
- Each page has its own open and close bookmarks, so the two pages work independently.
- All slicers use the dropdown style with **All** selected by default, so the report opens unfiltered.

| Page 1: Executive Performance Overview | Page 2: Profitability & Business Drivers |
|---|---|
| Year | Brand |
| Region | Promotion_Type |
| Product_Category | Discount_Band_Label |
| Country | Product_Category |

## 🗂️ Folder Structure

```
FMCG-Profitability-Analysis/
├── FMCG_Growth_Profitability_English_Insights.ipynb   # cleaning, SQL analysis, CSV export
├── fmcg.pbix                                          # Power BI dashboard (2 pages)
├── fmcg_sales_marketing_profitability_2023_2025.csv   # raw data
├── fmcg_project_outputs/
│   ├── FMCG_Growth_Profitability.db                   # SQLite database
│   └── FMCG_PowerBI_Ready_SQL_Output.csv              # single file used by Power BI
├── images/
│   ├── dashboard_page1.png
│   └── dashboard_page2.png
└── README.md
```

## ▶️ How to Run

1. Put `fmcg_sales_marketing_profitability_2023_2025.csv` in the same folder as the notebook.
2. Install the libraries: `pip install pandas numpy`. (`sqlite3` comes with Python.)
3. Run the notebook from top to bottom. Section 6 creates `FMCG_PowerBI_Ready_SQL_Output.csv` in `fmcg_project_outputs/`.
4. Open `fmcg.pbix` in Power BI Desktop and, if asked, point the data source to `fmcg_project_outputs/FMCG_PowerBI_Ready_SQL_Output.csv`.

## ⚠️ Limitations

- The data passed every internal check (0 nulls, 0 duplicates, formulas match in 100% of rows), which suggests a synthetic or pre-cleaned dataset. Results show patterns in this data, not proof about a real company.
- The profit-to-marketing-spend ratio is a simple ratio, not incremental ROI.
- The discount and margin link is an association, mostly explained by channel mix.
- Columns such as `Monthly_Revenue` and `Annual_Revenue` repeat on every order row in the Power BI file, so they should not be summed.
- Only three years of data are available, so growth trends are based on two year-over-year comparisons.

## 👩‍💻 Author

**Taniya**
Entry-level Data Analyst

- LinkedIn: https://www.linkedin.com/in/taniya-k-826856274
- GitHub: https://github.com/Taniya-a11y
- Email: Taniyakaushal513@gmail.com
