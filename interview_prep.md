# Junior Data Analyst Interview Preparation

## Part 1: Five Core Technical Questions

### 1. Explain a `LEFT JOIN` vs. an `INNER JOIN`, and when using the wrong one causes silent data loss.
An `INNER JOIN` returns only rows where the join key exists in **both** tables. A `LEFT JOIN` returns **all** rows from the left table and matches rows from the right table, filling unmatched right-table columns with `NULL` (`NaN` in pandas). In analytics, using an `INNER JOIN` between `orders` and `customers` silently drops orders whose `customer_id` is missing or unmapped—understating total revenue. Always start with a `LEFT JOIN`, check row counts before and after, and inspect `NULL` join keys before filtering.

### 2. How do you handle missing data in a messy dataset?
First, diagnose *why* values are missing and quantify their share (`df.isna().sum()`). Rather than running a blind `df.dropna()`, choose one of three documented strategies:
- **Flag & Impute:** Create a boolean indicator (`amount_imputed = df["amount"].isna()`) *before* filling with the median (for skewed financial metrics) or mode/`"Unknown"` (for categories) so the missingness signal is preserved.
- **Targeted Drop:** Drop rows (`dropna(subset=[...])`) only when missingness is small, random, and affects a required primary key.
- **Domain Investigation:** Verify whether `NULL` carries business meaning (e.g., an empty `region` field representing an online order) before transforming.

### 3. When should you report the median instead of the mean?
Report the **median** whenever a numerical distribution is **skewed** or contains extreme outliers—such as order values, salaries, or delivery times—because the mean is pulled toward the long tail. For example, in our Olist e-commerce dataset, right-skewed high-ticket items pull the mean item value to **BRL 140.08**, whereas the median (**BRL 92.00**) accurately represents the typical customer purchase. Best practice is to lead with the median and interquartile range (IQR) and mention the mean when total volume matters.

### 4. What does a $p$-value mean in plain language, and what is a common misinterpretation?
A **$p$-value** is the probability of observing a difference at least as extreme as the one in our sample *assuming the null hypothesis (no real difference) is true*. If $p < 0.05$, the pattern is unlikely to be due to random chance alone. A common misinterpretation is treating $p < 0.05$ as proof of practical business importance or causation: with 100,000+ rows, tiny differences become statistically significant, so analysts must also report **effect size** (e.g., an 18% lift in basket value) and check for confounding variables.

### 5. How would you investigate a sudden 15% drop in weekly sales?
1. **Verify Data Integrity & Partial Periods:** Confirm the ETL pipeline finished and check `max(order_date)` to ensure the final week is not an incomplete partial week.
2. **Decompose the Metric:** Break revenue down into `Orders × Average Order Value (AOV)` to see whether traffic/conversion fell or basket size shrank.
3. **Segment Across Dimensions:** Slice week-over-week changes by **region/branch**, **channel** (Online vs. In-Store), **product category**, and **payment method** to isolate whether the drop is systemic or localized (e.g., a payment gateway outage or stockout in one flagship branch).
4. **Check External & Operational Drivers:** Compare against prior-year seasonality, recent pricing/promo changes, and logistics/delivery SLA spikes.

---

## Part 2: Two Behavioural Stories (STAR Method)

### Story 1: Diagnosing Data Quality & Protecting Privacy Under a Tight Deadline
- **Situation:** During my Week 6 Olist e-commerce capstone (`113,390` raw rows), I noticed raw transaction exports contained duplicate order line-items from installment payment splits alongside granular customer IDs and postal prefixes.
- **Task:** I needed to build a reproducible SQLite warehouse that prevented double-counting revenue while complying with data-minimisation and privacy standards (Kenya Data Protection Act 2019).
- **Action:** I built a modular Python cleaning pipeline (`src/cleaning.py`) that deduplicated `4,750` multi-payment split rows on `order_unique_id`, salted and SHA-256 hashed customer identifiers into `customer_key`, dropped raw zip prefixes, and logged every transformation step automatically.
- **Result:** The pipeline produced a verified, audit-ready database (`108,633` delivered items across `31,625` SKUs) with zero revenue inflation and zero exposed PII, allowing downstream SQL queries and Looker Studio dashboards to run reproducibly in one command.

### Story 2: Translating Complex Multivariate Findings for Non-Technical Decision-Makers
- **Situation:** For the Duka Electronics H1 board review, executives needed to decide H2 inventory and marketing allocations quickly on mobile devices before a board meeting.
- **Task:** Condense multi-dimensional sales data (`1,000` orders, `KES 32.76M` revenue across branches, channels, and price bands) into a single scannable visual report without technical jargon.
- **Action:** I wrote a Situation–Complication–Resolution (SCR) storyboard first, replaced rainbow bar charts with muted grey vs. single-accent highlight bars, computed insight titles directly in Python, and paired the one-page visual report with an interactive Looker Studio dashboard.
- **Result:** The report clearly highlighted that Nairobi generated **37.7%** of H1 revenue (`KES 12.34M`) driven by online Premium devices, giving leadership a clear, evidence-backed recommendation to expand coastal/capital digital fulfillment while bundling accessories in regional branches.
