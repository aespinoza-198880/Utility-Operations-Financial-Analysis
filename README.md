# 📊 Utility Operations & Financial Data Analysis Portfolio

Welcome to my data and financial analytics portfolio. Combining hands-on field experience in **California water distribution operations** with **Python (`pandas`)**, these projects focus on cleaning operational logs, separating recoverable capital spend from operating expenses, and quantifying cost variances to drive actionable budget decisions.

---

## 🔍 Featured Projects

### 1. [Golden State Water (Norwalk / CA1910098): 9-Year Water Loss & Cost Variance Analysis](./GSWC_Norwalk_Water_Loss_Analysis.ipynb)
* **Tools:** Python, `pandas`, `matplotlib`, California DWR Regulatory Audit Data (`5,020+` records)
* **Business Problem:** Tracked 9 years (`2016–2024`) of state-validated water loss filings to isolate non-revenue water expenses and identify root causes behind annual cost fluctuations.
* **Key Quantified Results:**
  * Uncovered a **+$143,851.37 (+58.3%) Year-over-Year water loss cost surge** in 2024 (reaching **$390,566.80/year**, or a **$32,547.23/month run rate**) after 6 consecutive years of reductions.
  * Pinpointed an equal split between **real physical distribution leaks** (**+$73,558.47 YoY**, volume up **+111.3%** from `84.30 AF` to `178.16 AF`) and **apparent meter/unbilled losses** (**+$70,292.90 YoY**).

### 2. [Utility Work-Order Cost & Labor Optimization Analysis](./Data_Analyst_Session_1.ipynb)
* **Tools:** Python, `pandas`, Feature Engineering, Multi-Column Aggregation
* **Business Problem:** Segmented field maintenance work orders by accounting classification (`CapEx` vs. `OpEx`) and crew source (`In-House` vs. `3rd-Party Contractors`) to prevent recoverable capital work from distorting maintenance budgets and quantify outsourced labor premiums.
* **Key Quantified Results:**
  * Isolated **$1,250.00** in unrecoverable outsourced routine maintenance (`Contracted OpEx`) and proved contractors carried a **20.2% higher true blended hourly rate** (**$125.00/hr** vs. **$104.00/hr** in-house).
  * Demonstrated why **true blended rates** (`Total Spend ÷ Total Hours`) prevent budget shortfalls compared to simple per-job averages (**$117.86/hr**).

---

## 🛠️ Core Technical & Financial Skills
* **Data Wrangling & Analysis:** Python (`pandas`), CSV ingestion, missing/corrupt data filtering, string pattern matching, date parsing, multi-column `.groupby()` & `.agg()`
* **Financial & Operational Metrics:** CapEx vs. OpEx segmentation, Year-over-Year (YoY) budget variance, monthly/annual run rates, blended vs. weighted unit rates, non-revenue water (NRW) auditing
* **Visualization & Reporting:** Stacked and grouped bar charts, executive summary documentation
