# Utility Operations & Financial Analysis

Python scripts analyzing California water utility operations and cost variance using `pandas`.

### Projects
* **[GSWC_Norwalk_Water_Loss_Analysis.ipynb](./GSWC_Norwalk_Water_Loss_Analysis.ipynb)** — Analyzed 9 years (2016–2024) of California DWR water loss audit data for Golden State Water's Norwalk system (`CA1910098`). Found a +$143,851 (+58.3%) YoY jump in water loss costs in 2024 ($32,547/month run rate), split between physical leaks (+111.3% volume) and meter/unbilled losses.
* **[Data_Analyst_Session_1.ipynb](./Data_Analyst_Session_1.ipynb)** — Cleaned and segmented field work-order logs by budget type (`CapEx` vs. `OpEx`) and crew source (`In-House` vs. `Contractors`) to isolate non-recoverable contractor spend ($1,250) and compare blended hourly rates ($125/hr vs. $104/hr).

- **[Interactive Tableau Dashboard: Gateway Cities Water Loss (2016–2024)](https://public.tableau.com/views/GatewayCitiesWaterLossAnalysis/Dashboard1?:language=en-US&:sid=&:redirect=auth&showOnboarding=true&:display_count=n&:origin=viz_share_link)** — Interactive Tableau Public dashboard visualizing multi-year water loss costs and average physical leak volumes across Golden State Water - Norwalk and five neighboring Gateway Cities utilities.

- **[Google Sheets Model: Gateway Cities Water Loss Variance & XLOOKUP Summary](https://docs.google.com/spreadsheets/d/1fVcXomJQQ4dehhTdrdPrnueIRIhJJrF6H1kvQ2PKjd8/edit?usp=sharing)** — Built a multi-tab variance model in Google Sheets featuring automated YoY cost-spike conditional formatting, a regional Pivot Table, and an interactive `XLOOKUP` summary tab.

- **[Pipe Asset & Main-Break Risk Modeling (Multi-Table SQL + Python)](Pipe_Asset_Risk_Analysis.ipynb)** — Built a 3-table relational SQLite database (`pipes`, `pressure_zones`, `repair_orders`) using `INNER/LEFT JOIN`s, CTEs (`WITH`), and `CASE WHEN` risk tiering to rank aging Cast Iron and AC mains by breaks per mile, isolate $9k+ contractor cost outliers, and model 5-year OpEx burn vs. CapEx replacement priority.
