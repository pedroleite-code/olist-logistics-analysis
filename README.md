# Olist Logistics Analysis

Where and why do Brazilian e-commerce orders arrive late, and what does it cost in customer satisfaction and freight? An end-to-end analysis of 99,441 Olist orders with SQL, Python, Excel and Power BI, in which every published number has a traceable source and the numbers shown in the workbook summary and the dashboard are checked against independent references.

**Main result:** 6.77% of delivered orders arrive after the promised date. Reviewed late orders average 2.27 out of 5 against 4.29 for the others, and for most of them the review survey was created before the order arrived. Late rates vary far more by destination state (2.76% to 21.41%, states with at least 100 orders) than by product category (4.32% to 8.05%, categories with at least 500 items).

![Executive overview of the Power BI dashboard](docs/images/dashboard_executive.png)

## Business problem

Main question: where and why are orders late, and what is the impact on customer satisfaction and freight cost?

Secondary questions:

1. What is the late rate, and how does it evolve month by month?
2. Which seller-state to customer-state routes are the most critical?
3. How much does the review score drop when an order is late?
4. How much of the order value is freight, by region and state?
5. Is the problem concentrated in a few sellers or categories?

## Data

- **Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle, `olistbr/brazilian-ecommerce`).
- **License:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (non-commercial use, attribution, share alike).
- **Size:** 99,441 orders placed from September 2016 to October 2018, in 9 CSV files: orders, order items, payments, reviews, customers, sellers, products, category translation and geolocation; the geolocation table alone has 1,000,163 rows (D8).
- **Not included:** the raw data is not in this repository (size and license). See [How to reproduce](#how-to-reproduce).

**Scope and definitions** (all decisions are in [`docs/decisions.md`](docs/decisions.md)):

- **Delay scope:** delivered orders with a delivery date, 96,470 of 99,441 orders (D2).
- **Late:** delivered after the estimated date, comparing calendar dates (D9). The estimated date has no time of day, so a timestamp comparison would mark as late every order delivered on the promised day (8.11% instead of 6.77%). Figures from analyses that compare timestamps are therefore not comparable.
- **Order value:** price plus freight from the order items; freight share is always a ratio of sums (D4).
- **Reviews:** one review per order, the latest (D5).

**Data limitations:**

- 299 delivered orders have item and payment totals that differ by more than R$ 0.01 (R$ 2,688.02 in total, 0.017%); the cause was not identified (D4).
- 547 orders have more than one review; keeping the latest one is an assumption (D5).
- 1,373 delivered orders have inconsistent timestamps; they are kept and flagged (D3).
- Products without a category are labeled `unknown` (1.44% of delivered orders), and two categories have no English translation (D6).
- 481 orders in the delay scope (0.50%) have no seller-to-customer distance, and distance is a straight line between ZIP prefix centroids, not road distance (D7, D8, D14).

## Approach

```
Raw CSVs ─► PostgreSQL (staging, audit, typed views, queries) ─► Python (cleaning, features, EDA)
         ─► processed CSVs ─► Excel (pivots, reconciliation, executive summary)
                           └─► Power BI (dashboard and Data checks page)
```

| Stage | Tool | What was done | Files |
| --- | --- | --- | --- |
| 1. SQL | PostgreSQL | Raw load as text, data quality audit (keys, duplicates, missing values, inconsistent dates), typed views and analytical queries with CTEs and window functions | `sql/01` to `sql/04`, `notebooks/01_load_staging.ipynb` |
| 2. Python | pandas, SciPy | Delivery times, delay and distance features, two exported tables (order grain and item grain), exploratory analysis and one statistical test | `notebooks/02_data_preparation.ipynb`, `notebooks/03_eda.ipynb` |
| 3. Excel | Excel for Microsoft 365, Power Query, Data Model | Six analysis pivots, a reconciliation sheet and a one-page executive summary | `excel/olist_logistics_summary.xlsx` |
| 4. Power BI | Power BI Desktop | Three dashboard pages and a `Data checks` page | `powerbi/olist_logistics_dashboard.pbix` and `.pdf` |
| 5. Findings | | Key findings and recommendations | this README |
| 6. Publication | | Independent consistency audit, README | this README, `docs/decisions.md` |

**Avoiding double counting.** An order can have several items, sellers, payments and reviews. Values are aggregated to the right grain before any join. Route and seller analyses count (order, seller state) and (order, seller) pairs, and the double counting this implies is stated (D11). Averages use one value per order, not per item (D15).

**Power BI model.** A multi-fact model with shared dimensions: an `orders` table (one row per order), `order_items` and `route_pairs` (one row per order and seller state), with state/region and calendar dimensions related only to `orders`, all relationships many-to-one in a single direction (D23). Each measure carries its own scope, and route shares are computed before the 100-pair minimum filter (D24).

**Statistical test.** Review scores of late and not-late orders are compared with a two-sided Mann-Whitney U test, because the score is ordinal (1 to 5) and the distances between levels are not known to be equal. The conclusion rests on the effect size (rank-biserial correlation), not on the p-value, which is uninformative with about 95,000 orders (D17).

**Validation.**

- Control totals (orders, scope, late orders, items, money, reviews, pairs) were reconciled across SQL, pandas, Excel and Power BI.
- The workbook's `Reconciliation` sheet compares each number with its reference: 58 PASS, 0 FAIL, 1 NOT RUN (a value the workbook cannot reproduce, with the reason).
- Visible-number rule: every number printed on the dashboard has a row on the `Data checks` page, either computed and checked against a reference stored in the file or cited with its source (108 rows: 97 PASS, 0 FAIL, 0 NOT RUN, 11 cited) (D25).
- Thresholds, minimum volumes and test criteria were written down before the results they filter; where this cannot be verified, the decision says so.
- Data treatment and modeling choices are documented in [`docs/decisions.md`](docs/decisions.md) as decision, reason and impact (D1 to D26).

**Use of AI agents.** Checks and reviews were done with an AI assistant following instruction files kept in [`.claude/agents/`](.claude/agents/): `database-specialist` (SQL), `data-validator` (cross-tool checks), `code-reviewer` (notebooks and repository hygiene) and `readme-writer` (this text). The author ran every query and notebook and made every decision. Examples of problems found during these checks, each documented in the decision cited:

- A slack difference published as 3.73 days came from subtracting averages already rounded to two decimals; the correct value is 3.74 (D20).
- A control pivot left with its scope filter on "All" averaged the promised time over all orders (24.40 instead of 24.37 days) (D24).
- Before publication, a separate agent with no access to the working history audited the repository read-only and recomputed the main figures from the processed CSVs. It found no wrong published number; the documentation fixes it found (a stale file size, overstated check coverage, sources that did not contain the cited value, causal wording in the summary) were applied (D18, D25).

### Repository structure

```
├── .claude/agents/   instruction files of the AI agents
├── data/raw/         raw CSVs (not versioned)
├── data/processed/   orders.csv and order_items.csv (not versioned: download from the v1.0 release or regenerate)
├── docs/             decisions.md and dashboard screenshots
├── excel/            olist_logistics_summary.xlsx
├── notebooks/        01 load, 02 data preparation, 03 EDA
├── powerbi/          dashboard (.pbix) and PDF export
├── sql/              01 staging tables, 02 audit, 03 typed views, 04 analytical queries
├── .env.example      database variables (copy to .env)
├── LICENSE           MIT license for the code
└── requirements.txt
```

## Key findings

1. **Late orders are rated far lower, and most of those ratings were requested before the order arrived.**
   - Reviewed late orders average **2.27** out of 5, against **4.29** for orders that were not late.
   - Scores of 1 or 2 make up **62.42%** of reviewed late orders and **9.27%** of the other reviewed orders.
   - The difference is large (rank-biserial r = **0.638**, Mann-Whitney U).
   - For **74.5%** of the reviewed late orders, the review survey was created before the order was delivered, so part of the gap reflects the missed promise more than the product. Whether those reviews were also answered before delivery was not checked.
   - *Recommendation:* send the review survey after the actual delivery, and warn customers proactively when a delay is expected.

2. **Late rates vary far more by destination than by product category.**
   - Among states with at least 100 orders, the late rate ranges from **2.76%** (AM) to **21.41%** (AL), with RJ at **12.11%**.
   - Among categories with at least 500 items, it ranges only from **4.32%** to **8.05%**.
   - SP → RJ carries **17.62%** of late route pairs, at a late rate of **14.07%**.
   - SP → SP carries more late pairs (**21.84%**), but it is also **31.79%** of all pairs and is late only **4.63%** of the time: a volume route, not a problem route.
   - Category rates are not adjusted for the mix of destination states.
   - *Recommendation:* prioritize delivery performance on routes into RJ and the Northeast. The dataset does not identify the carrier, so the next step is to find out who serves those routes.

3. **The Northeast combines a high freight share with the highest regional late rate.**
   - Freight is **17.86%** of order value in the Northeast, against **14.26%** nationally.
   - The Northeast is late **12.72%** of the time, against **6.77%** nationally.
   - In MA, the figures are **20.83%** and **17.4%**.
   - The North pays even more for freight (**18.50%**) but is late less often (**8.57%**).
   - *Recommendation:* review logistics coverage and freight pricing for Northeast destinations, where customers pay a larger share of the order value for freight and still receive their orders late more often.

4. **Late delivery and non-delivery are different problems.**
   - **6.77%** of delivered orders arrived after the estimated date (**6,534** orders), on average **10.62** days late.
   - Month by month, over the 20 months that meet the completeness criteria of D10 (January 2017 to August 2018), the late rate ranged from **1.16%** (June 2018) to **18.96%** (March 2018).
   - Separately, **1,729** orders were never delivered and were already past their estimated date when the data ends. Counting them as late would raise the rate to **8.41%**.
   - *Recommendation:* track undelivered overdue orders as a separate delivery-failure KPI instead of folding them into the late rate.

### Exploratory result: the North's delivery promise

- **Why the North:** in the first look at the data, some North states combined a high freight share with very low late rates (RO 2.88%, AM 2.76%).
- **Criteria, fixed before the test:**
  - the North's median slack (promised minus actual delivery days) must exceed the national median by at least 5 days, a difference a customer would notice;
  - the North must not deliver faster than the country;
  - most North states must agree.
  - States with fewer than 100 orders are not reported on their own, because their rates can swing by several points.
- **Result: supported, but fragile.**
  - The North's median slack is **17** days against **12** nationally, exactly at the boundary (17 = 12 + 5).
  - In averages, the difference is only **3.74** days.
  - The North is promised **38.15** days and receives its orders in **22.54** on average, yet as a region it is still late **8.57%** of the time, above the national rate.
  - The hypothesis came from the same dataset it was tested on, so the result is exploratory, not confirmatory.

<details>
<summary>Where each number comes from</summary>

A decision number (D) names the decision in [`docs/decisions.md`](docs/decisions.md) that defines the metric; the value may be in the workbook row, notebook or query named next to it. "Reconciliation" rows are in `excel/olist_logistics_summary.xlsx`; "Data checks" ids are on page 4 of the [dashboard PDF](powerbi/olist_logistics_dashboard.pdf); Q numbers are queries in [`sql/04_analytical_queries.sql`](sql/04_analytical_queries.sql).

| Number | Source |
| --- | --- |
| 99,441 orders; 96,470 in the delay scope | D2, D15; Reconciliation rows 5–6 |
| 6.77% late; 6,534 late orders; 10.62 days | D9; Reconciliation rows 7–9; Data checks 3–5 |
| 8.11% with a timestamp comparison | D9 |
| 2.27 and 4.29 average scores | D5, D24; Reconciliation rows 13–14; Data checks 47–48 |
| 62.42% and 9.27% scores 1–2 | D17; Reconciliation rows 48–49; Data checks 49–50 |
| r = 0.638 | D17; notebook 03 |
| 74.5% surveyed before delivery | D5 |
| AM 2.76%, AL 21.41% (states with at least 100 orders) | Reconciliation rows 56–57 |
| RJ 12.11% | Reconciliation row 34 |
| Categories 4.32% to 8.05% (at least 500 items) | D12; Q4b |
| SP → RJ 17.62% and 14.07% | D22; Reconciliation rows 45–46 |
| SP → SP 21.84%, 31.79% and 4.63% | D22; Reconciliation rows 42–44 |
| Northeast 17.86% freight, 12.72% late | Reconciliation rows 61 and 30 |
| Brazil 14.26% freight | D4; Reconciliation row 22 |
| MA 20.83% freight, 17.4% late | Reconciliation rows 53 and 52 |
| North 18.50% freight | D24; Data checks 28 |
| North 8.57% late | D16, D19; Reconciliation row 28 |
| Monthly late rate 1.16% (June 2018) to 18.96% (March 2018) | D10; Data checks 70 and 67 |
| 1,729 undelivered overdue orders; 8.41% | D10 |
| RO 2.88%, AM 2.76% (first look) | `docs/decisions.md`, not-investigated item 8 |
| Median slack 17 and 12 days | D16; notebook 03 |
| 3.74 days difference in average slack | D20; Reconciliation row 39 |
| 38.15 and 22.54 days (North averages) | Reconciliation rows 35–36 |
| 58 PASS, 0 FAIL, 1 NOT RUN | Reconciliation sheet |
| 108 checks: 97 PASS, 11 cited | D25; Data checks page |

</details>

## Screenshots

| Executive overview | Regional logistics | Satisfaction vs delay |
| --- | --- | --- |
| ![Executive overview](docs/images/dashboard_executive.png) | ![Regional logistics](docs/images/dashboard_regional.png) | ![Satisfaction vs delay](docs/images/dashboard_satisfaction.png) |

The full dashboard, including the `Data checks` page, is in [`powerbi/olist_logistics_dashboard.pdf`](powerbi/olist_logistics_dashboard.pdf).

## How to reproduce

**Shortcut without a database.** The two processed tables that feed the workbook, the dashboard and notebook 03 are attached to the [v1.0 release](https://github.com/pedroleite-code/olist-logistics-analysis/releases/tag/v1.0) (`olist_processed_csv.zip`, D26). Extract `orders.csv` and `order_items.csv` into `data/processed/`, set up Python (step 2) and continue with notebook 03 or step 5. The full pipeline below rebuilds the same files from the raw data.

**Prerequisites:** Python 3.15 (the notebooks were run with 3.15.2), PostgreSQL with a client such as pgAdmin, and, for the last two steps, Excel for Microsoft 365 and Power BI Desktop (Windows).

1. **Get the data.** Download the dataset from [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (free account) and extract the 9 CSV files into `data/raw/`.
2. **Set up Python.**
   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
   On macOS or Linux, activate with `source .venv/bin/activate`.
3. **Create the database.** Create an empty PostgreSQL database (for example `olist`), copy `.env.example` to `.env` and fill in `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` and `DB_NAME`. The `.env` file is ignored by Git.
4. **Run the pipeline in this order:**
   1. `sql/01_create_staging_tables.sql`: creates the staging tables.
   2. `notebooks/01_load_staging.ipynb`: empties and loads the staging tables from `data/raw/`.
   3. `sql/02_data_quality_audit.sql` (optional): the data quality audit.
   4. `sql/03_create_typed_views.sql`: typed views in the `analytics` schema.
   5. `notebooks/02_data_preparation.ipynb`: writes `data/processed/orders.csv` and `order_items.csv`.
   6. `notebooks/03_eda.ipynb`: exploratory analysis and the statistical test.
   7. `sql/04_analytical_queries.sql` (optional, any time after `sql/03`): the analytical queries Q1 to Q5b.
5. **Refresh the workbook and the dashboard (optional).** Both files already contain their data and open without a refresh. To refresh, set the Power Query parameter `DataFolder` to your local `data/processed/` folder, ending with a backslash (for example `C:\olist-logistics-analysis\data\processed\`), because the queries append the file name to it. Each file stores an absolute path from the author's machine. Then use Refresh All in Excel or Refresh in Power BI.

**Regional format.** Power BI formats chart labels with the Windows regional format. The PDF and screenshots were produced with Windows in English (United States); under a regional format that uses a decimal comma, chart labels show a comma (D25).

## Limitations and next steps

**Limitations**

- Historical data and an observational analysis: the comparisons show associations, not causes.
- Late rates by category and by seller are not adjusted for the mix of destination states (not-investigated item 9).
- Average days late falls in the last months of the series because long delays were still undelivered when the data ends; this is not an operational improvement (D10).
- The North result is exploratory (D16).
- Seller concentration: 98 of 2,970 sellers account for half of the late seller pairs, but the 20 sellers with the most late pairs have 24.61% of late pairs with 20.50% of all pairs, only slightly above their share of volume, and seller rates are not adjusted for destinations (Reconciliation rows 54–55, 59 and 62).
- Some internal names in the workbook and dashboard come from the Portuguese interface used to build them (connections, the default model diagram layout); no page or cell shows them (D23).
- Open items left uninvestigated on purpose are listed at the end of [`docs/decisions.md`](docs/decisions.md).

**Next steps (planned)**

- Predict delivery time and late-delivery risk at purchase time, using only information available when the order is placed (planned as a separate project).
- Automate the timing of the review survey and proactive delay notices from those predictions (planned as an n8n workflow).

## License

- **Code** (SQL scripts, the code in the notebooks, agent instruction files): [MIT License](LICENSE).
- **Data and data-derived content** (the workbook, the dashboard file, its PDF and screenshots, the saved outputs of the notebooks, the processed CSVs in the v1.0 release, and the figures reported in this README and in `docs/decisions.md`): [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), the license of the source data, with attribution to Olist.

## Author and contact

Pedro Leite de Souza

- LinkedIn: [linkedin.com/in/pedroleitedesouza1004](https://www.linkedin.com/in/pedroleitedesouza1004/)
- GitHub: [github.com/pedroleite-code](https://github.com/pedroleite-code)
