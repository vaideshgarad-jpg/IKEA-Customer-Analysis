# IKEA Gifting: Customer Analytics & RFM Segmentation

An end-to-end customer analytics project for **IKEA Gifting**, a UK-based non-store online retailer specializing in giftware and home decor across retail and wholesale buyers[cite: 2]. Using historical transaction data from **December 2009 to December 2011**, this pipeline cleans and combines multi-year order records, computes customer-level RFM scores and 90-day churn flags, and presents executive and regional insights in an interactive Power BI dashboard[cite: 2, 3, 4, 5].

---

## 1. Business Context & Objectives
Leadership needed a structured, data-driven view of customer value and disengagement to replace reactive, uniform marketing with targeted retention and spend prioritization[cite: 2]. The project is designed to answer[cite: 2]:
- Who are the most valuable customers, and how much revenue do they contribute[cite: 2]?
- Which customers have gone quiet and are at risk of churning[cite: 2]?
- How do customer value and retention trend month-over-month and year-over-year[cite: 2]?
- How do customer value and churn risk differ across geographic markets[cite: 2]?
- What specific actions should be taken for each customer segment[cite: 2]?

---

## 2. End-to-End Architecture & Workflow

### Step 1: Data Extraction, Type Conversion & Deduplication (SQL Server)
- Combined `dbo.[Year 2009 - 2010]` and `dbo.[year 2010 -2011]` via `UNION ALL` into `dbo.RetailCombined` with a `SourceSheet` tag (`2009-2010` vs. `2010-2011`)[cite: 2].
- Safely converted `InvoiceDate` (`datetime2` using format codes `120` and `105` via `COALESCE` + `TRY_CONVERT`) and `Price` (`decimal(10,2)` via `TRY_CONVERT`), verifying zero failed conversions.
- Ran data quality audits for missing `Customer_ID`, non-positive `Quantity` (`<= 0`), missing `Description`, and exact duplicate rows.
- Deduplicated using `ROW_NUMBER()` partitioned across all transaction attributes and materialized the clean table into `dbo.RetailCleaned` (exported to `RetailCleaned.csv` with **1,033,036 rows** and **9 columns**)[cite: 5].

### Step 2: RFM Modeling, Churn Flagging & Export (Python)
- Loaded `RetailCleaned.csv` in pandas (`1,033,036` records) and filtered to valid customer transactions (`Customer_ID` not null and `Quantity > 0`) for RFM calculation and transaction enrichment[cite: 5].
- Set a reference `snapshot_date` of **`2011-12-10`** and aggregated by `Customer_ID`[cite: 5]:
  - **Recency (`R`):** Days elapsed from each customer's last purchase (`InvoiceDate.max()`) to `2011-12-10`[cite: 2, 5].
  - **Frequency (`F`):** Count of unique `Invoice` IDs (`nunique`)[cite: 2, 5].
  - **Monetary (`M`):** Total spend (`sum` of `Quantity * Price`)[cite: 2, 5].
- Scored each dimension into quintiles (`1` to `5`) using `pd.qcut` (with `.rank(method='first')` on `Frequency` to handle ties cleanly), where `5` represents highest recency (most recent), highest frequency, and highest monetary value[cite: 5].
- Assigned six business segments based on `R_Score`, `F_Score`, and `M_Score`[cite: 2, 5]:
  - **Champions:** `R >= 4`, `F >= 4`, and `M >= 4`[cite: 5]
  - **Loyal:** `R >= 3` and `F >= 3` (outside Champions)[cite: 5]
  - **At Risk:** `R <= 2` and `F >= 3`[cite: 5]
  - **New:** `R >= 4` and `F <= 2`[cite: 5]
  - **Needs Attention:** `R == 3` and `F <= 2`[cite: 5]
  - **Lost:** All remaining customers[cite: 5]
- Flagged churn using a fixed **90-day inactivity rule** (`IsChurned = Recency > 90`)[cite: 2, 5].
- Added `InvoiceMonth` (month start timestamp) and `Revenue` (`Quantity * Price`), merged customer-level RFM metrics/segments/churn flags back onto the filtered transactions, and exported `EcommerceDashboardData.xlsx`[cite: 5].

### Step 3: Interactive Reporting & Visual Analysis (Power BI)
Built a multi-view Power BI report (`Business Overview` and `RFM Analysis` / `Country Performance Summary`) featuring global slicers (**Month**, **Quarter**, **Year**, **Segment**, **Country**, **IsChurned**), a **Clear all slicers** button, and a **Revenue / Customer** toggle[cite: 3, 4]:
- **Executive KPIs:** **5,881** total customers, **$17M** total revenue, **50.9%** churned rate, and **$2,954** average customer value[cite: 3].
- **Segment Revenue Concentration:** **Champions** generate **$11.8M (68%)** of total revenue, followed by **Loyal** at **$2.7M (16%)**, **At Risk** at **$1.6M (9%)**, **Lost** at **$0.7M (4%)**, **New** at **$0.4M**, and **Needs Attention** at **$0.2M**[cite: 3].
- **Time Trends:** Revenue climbs across quarters (**$3.4M** in Qtr 1, **$3.6M** in Qtr 2, **$4.2M** in Qtr 3, peaking at **$6.2M** in Qtr 4) and jumps from **$0.7M** in 2009 to **$8.4M** in 2010 and **$8.3M** in 2011, with monthly revenue peaking in November (**$2.32M**)[cite: 3].
- **Churn & Customer Value Trends:** Annual churned share moved from **40.2%** (2009) to **56.3%** (2010) and improved to **31.5%** (2011), while quarterly average customer value rose from **$1,195.12** (Qtr 2) to **$1,502.70** (Qtr 4)[cite: 4].
- **Geographic & RFM Breakdown:** Compares total customers, revenue, and average `R_Score`, `F_Score`, and `M_Score` across countries—led by the **United Kingdom** (**5,353** customers, **$14,389,235** revenue), alongside markets such as **EIRE** (**$616,571**), **Netherlands** (**$554,038**), **Germany** (**$425,020**), and **France** (**$348,769**)[cite: 4].

---

## 3. Scope, Assumptions & Constraints
- **In Scope:** SQL data cleaning and deduplication, Python RFM segmentation and 90-day churn flagging, and interactive Power BI reporting[cite: 2, 3, 4, 5].
- **Out of Scope:** Predictive churn modeling, SKU/product-level recommendations, real-time automated scoring, and live marketing campaign execution[cite: 2].
- **Assumptions & Constraints:**
  - Churn uses a fixed **90-day inactivity** threshold for clarity and business interpretability.
  - Wholesale and individual retail buyers are not separated unless clearly distinguishable in the source data[cite: 2].
  - Analysis reflects historical transaction records without external promotional calendars or macroeconomic/seasonality adjustments[cite: 2].
  - 
