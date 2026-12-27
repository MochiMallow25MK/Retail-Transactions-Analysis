# 🛍️ Retail Analytics Platform

> End-to-end data wrangling, SQL modelling, analysis and visualization of **530,104 online retail transactions**.

## 📌 Project Overview

Raw retail transaction logs are hard to use directly: they contain missing values, returns and cancellations, zero-price rows, extreme quantities and text-formatted dates. This project turns that raw data into a **clean, analysis-ready dataset** and uses it to answer practical business questions:

- 🌍 Where does the revenue come from?
- 📅 When do customers buy?
- 🛒 Which products matter most?

**Objectives**

1. 🧹 Clean and prepare the raw data with documented rules.
2. 🔄 Transform the data (feature engineering, scaling, encoding, aggregation).
3. 🗄️ Design a relational SQL database and query it with joins and analytical queries.
4. 📊 Analyze the data and visualize the findings.
5. 🖥️ Build an interactive Tableau dashboard for non-technical users.

**Workflow:** Collection → Cleaning → Transformation → SQL → Analysis → Visualization → Dashboard

---

## 📂 Dataset

| Item | Details |
|---|---|
| 📄 File | `Retail.csv` (raw) → `Retail_Dataset_Cleaned.csv` (cleaned) |
| 🏢 Content | Transactions of a UK-based online retailer |
| 📅 Period | 1 Dec 2010 – 9 Dec 2011 (December 2011 is a partial month) |
| 📏 Size | 541,909 rows × 8 columns (raw) → 530,104 rows (cleaned) |
| 🔗 Source | Matches the public *Online Retail* dataset from the UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/352/online+retail |

<!-- Confirm the source with your instructors/dataset provider and edit the row above if different. -->

**Columns**

| Column | Description |
|---|---|
| `InvoiceNo` | Invoice identifier (one invoice has many lines) |
| `StockCode` | Product code |
| `Description` | Product name |
| `Quantity` | Units on the line (negative = return) |
| `InvoiceDate` | Date and time of the invoice |
| `UnitPrice` | Price per unit |
| `CustomerID` | Customer identifier |
| `Country` | Customer country |

---

## 🧰 Tools & Libraries

| Category | Tools |
|---|---|
| 🐍 Language | Python 3 (Google Colab / Jupyter Notebook) |
| 🐼 Data wrangling | Pandas, NumPy |
| 📈 Visualization | Matplotlib, Seaborn |
| 🗃️ Database | SQLite (`sqlite3`) |
| 🖥️ Dashboard | Tableau |
| 📝 Deliverables | Word report, PowerPoint presentation |

---

## 🧹 Data Cleaning

| Step | Action | Rows affected |
|---|---|---|
| 🔤 Data types | `InvoiceDate` → datetime; `Quantity`, `UnitPrice` → numeric; text columns → string | — |
| ❓ Missing `Description` | Rows dropped (product cannot be identified) | 1,454 |
| 👤 Missing `CustomerID` | Filled with `"Unknown"` (dropping would remove ~25% of rows and ~18% of revenue) | 135,080 |
| ↩️ Zero / negative `Quantity` | Removed (returns and cancellations) | 10,624 |
| 💲 Zero / negative `UnitPrice` | Removed (adjustments and errors) | 2,517 |
| 📦 Extreme quantities | Capped at the 99th percentile (100 units) instead of deleted | 4,849 |

✅ **Result:** 541,909 → **530,104 rows** (11,805 rows, or 2.2%, removed).

> Row counts for individual steps overlap, so they do not add up to the total removed.

**🔄 Transformations**

- ➕ `TotalPrice = Quantity × UnitPrice`
- 📏 Min-max normalization of `TotalPrice` (`TotalPrice_Norm`)
- 🔢 One-hot encoding of `Country` (38 columns) and numeric codes for `CustomerID`
- 🕒 Time features: `Month`, `DayOfWeek`, `Hour`
- 📊 Aggregations: country summary and product revenue ranking

---

## 🗄️ SQL Database

A star schema was built in SQLite: two dimension tables and one fact table.

| Table | Role | Key columns | Rows |
|---|---|---|---|
| 🏷️ `products` | Dimension | `StockCode` (PK), `Description` | 3,922 |
| 👥 `customers` | Dimension | `CustomerID` (PK), `Country` | 4,339 |
| 🧾 `transactions` | Fact | `InvoiceNo`, `StockCode` (FK), `CustomerID` (FK), `Quantity`, `InvoiceDate`, `UnitPrice`, `TotalPrice` | 530,104 |

**Relationships:** one customer → many transactions, one product → many transactions (1 : N).

All four join types were demonstrated (INNER, LEFT, simulated RIGHT and FULL OUTER), followed by 10 analytical queries using `GROUP BY`, `HAVING`, `CASE WHEN`, CTEs, `LIKE` and window functions (`RANK()`, running `SUM() OVER`).

```sql
-- Top 5 known customers by spend (CTE)
WITH known_spend AS (
  SELECT CustomerID, SUM(TotalPrice) AS Spend
  FROM transactions
  WHERE CustomerID != 'Unknown'
  GROUP BY CustomerID)
SELECT CustomerID, ROUND(Spend, 2) AS Total_Spend
FROM known_spend
ORDER BY Total_Spend DESC
LIMIT 5;
```

---

## 🔍 Exploratory Data Analysis

What we investigated:

- 📌 Dataset shape, data types, null counts and summary statistics
- 📉 Distribution of `Quantity`, `UnitPrice` and `TotalPrice` (strongly right-skewed: median line 9.90 vs mean 17.77)
- 🌍 Revenue and order counts by country
- 📅 Monthly revenue trends and seasonality
- ⏰ Sales by day of the week and hour of the day
- 🛒 Top products by revenue and by units sold
- 👤 Top customers and the share of rows with no customer identity

| Metric | Value |
|---|---|
| 💰 Total revenue | ≈ 9.42M |
| 🧾 Orders (invoices) | 19,960 |
| 🏷️ Products | 3,922 |
| 👥 Customers | 4,338 identified (+ "Unknown") |
| 🧮 Average order value | ≈ 472 |

---

## 📊 Visualizations & Key Insights

Eight Python charts (Matplotlib / Seaborn) plus an interactive Tableau dashboard (4 KPI tiles and 5 coordinated charts; click any mark to filter the rest).

<!-- Add screenshots here, e.g. ![Dashboard](images/dashboard.png) -->

**💡 What we discovered**

1. 🇬🇧 **Revenue is concentrated in one market:** the UK generates **84.4%** of revenue. EIRE and the Netherlands earn about 256K and 219K from only 288 and 94 orders, so their order values are high.
2. 🎄 **Strong seasonality:** September to November brings **35.5%** of revenue, and **November 2011** is the peak at about 1.37M.
3. ⏰ **Weekday, mid-day buying:** orders peak at **12:00** and cluster between 10:00 and 15:00. Thursday earns the most, Sunday the least, and there are no Saturday transactions.
4. 🛍️ **Product insights:** by units, *JUMBO BAG RED RETROSPOT* leads (37,943). By revenue, *DOTCOM POSTAGE* is first, but postage, manual adjustments and fees are not products (**4.2%** of revenue).
5. 🕵️ **Weak customer identity:** **24.9%** of rows (≈ 18% of revenue) have no `CustomerID`; the top 10 identified customers bring **10.7%** of revenue.

**✅ Recommendations**

- 📦 Plan stock and campaigns for September to November.
- 👩‍💼 Staff customer service and fulfilment for weekday midday demand.
- 🌐 Grow selected export markets (EIRE, Germany, Netherlands, France).
- 🆔 Require a `CustomerID` at checkout to enable segmentation and loyalty programs.

**⚠️ Limitations:** one year of data, no cost data (revenue is not profit), returns were removed, December 2011 is incomplete.

## 👥 Team

| Name | ID |
|---|---|
| Mohamed Zouhir Kazan | 242500176 |
| Omar Osama Aboelenein | 242500282 |
| Maryam Ahmed Sherif | 242500955 |
| Abdulqader Saeed Alhaj | 242501046 |

🎓 **Instructors:** Dr. Raghda Essam & Dr. Arafa Taher
📚 **Course:** Data Wrangling and Visualization (Final Project)
