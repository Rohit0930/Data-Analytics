# Python & Airflow — Questions from Mock Interviews

Questions actually asked in mock interviews, with a model answer and how I answered. Newest at the bottom.

---

## Q1. Reducing 1 crore rows to 20–30K in pandas (Mock 01, 2026-11-19)
**Question:** What were the transformations, and how did you handle memory?

**My answer:** Aggregated to the dimensions the dashboard needed; built in pandas as a POC, then moved to SQL. Memory: process one aggregation at a time.

**Model answer:**
- Steps: standardise columns across 5 regions → clean and deduplicate → map to common campaign/lead definitions → aggregate to region × campaign × month.
- Memory techniques:
  - `usecols=` to load only needed columns; `dtype=` with `category` for repeated text, smaller int/float types.
  - `chunksize=` to read in chunks and aggregate each chunk, then combine.
  - Parquet instead of CSV.
  - Best option at this size: push the aggregation down to SQL, which is what we did in production.

```python
parts = []
for chunk in pd.read_csv("campaign.csv", usecols=cols, dtype=dtypes, chunksize=1_000_000):
    parts.append(chunk.groupby(["region", "campaign", "month"], observed=True)
                      .agg(leads=("lead_id", "nunique"), revenue=("revenue", "sum")))
result = pd.concat(parts).groupby(level=[0, 1, 2]).sum()
```
- Careful: summing per-chunk `nunique` is only correct if a lead can't appear in two chunks. Deduplicate first or sort by lead.

---

## Q2. Pre-aggregated distinct counts (Mock 01, 2026-11-19)
**Question:** If distinct lead counts are pre-calculated per campaign, what happens when a user selects two campaigns in Power BI?

**My answer:** Lead is defined as campaign + account, so it is unique per campaign and summing is safe. Valid.

**Model answer:**
- Distinct counts are **non-additive**: if one account appears in two campaigns, summing double-counts.
- Safe when the key is unique per row (as here). Otherwise keep lead-level detail and use `DISTINCTCOUNT` in DAX, or pre-aggregate at the lowest grain users can slice.
- Good answer to give: "I designed the key so that sums stay correct, and I validated totals against the source."

---

## Q3. ARIMA vs SARIMA (Mock 01, 2026-11-19)
**Question:** When would you use SARIMA, what do the parameters mean, and how did you choose them?

**My answer:** SARIMA for seasonality, correct. Parameters unclear ("PQR").

**Model answer:**
- ARIMA(**p, d, q**):
  - **p**: autoregressive order, how many past values are used.
  - **d**: differencing, how many times the series is differenced to make it stationary.
  - **q**: moving-average order, how many past forecast errors are used.
- SARIMA(p, d, q)(**P, D, Q, s**) adds seasonal versions; `s` is the season length (12 for monthly data with yearly pattern).
- Choosing values:
  - ADF test for stationarity → set d.
  - ACF plot → q; PACF plot → p.
  - Or `auto_arima` and compare AIC; validate on a hold-out period with MAPE/RMSE.

---

## Q4. Airflow: Walk me through a pipeline you built (Mock 01, 2026-11-19)
**Question:** Source, DAG tasks, schedule, and what happens on failure.

**My answer:** Dell EMEA: 5 regions × ~5 stored procedures, weekly Monday 9 a.m., SQL and DAG code in GitHub, Airflow runs them in sequence, failures checked in the UI. Good story, but structure it.

**Model answer structure:** Source → Tasks → Dependencies → Schedule → Monitoring → Recovery → Outcome.
> Source was PostgreSQL. The DAG had 25 stored-procedure tasks, 5 per region, plus a final aggregation task. Regions ran in parallel; procedures within a region ran in sequence. It ran every Monday at 9 a.m. on a schedule. Failures triggered retries and an email alert, and every procedure was rerunnable for the same week without duplicating data. The output fed the Dell marketing dashboard.

---

## Q5. Airflow: Parallel vs sequential tasks (Mock 01, 2026-11-19)
**My answer:** Regions independent so parallel; procedures within a region dependent. Correct.

**Model answer:**
```python
with DAG("dell_weekly", schedule="0 9 * * 1", catchup=False) as dag:
    aggregate = PostgresOperator(task_id="aggregate_all", sql="CALL agg_all();")
    for region in ["emea", "apj", "na", "latam", "anz"]:
        steps = [PostgresOperator(task_id=f"{region}_step{i}",
                                  sql=f"CALL {region}_step{i}();")
                 for i in range(1, 6)]
        chain(*steps)
        steps[-1] >> aggregate
```
- `chain` keeps each region sequential; the five chains run in parallel.
- The aggregation waits for all five regions.

---

## Q6. Airflow: Alerting and safe reruns (Mock 01, 2026-11-19)
**Question:** A task fails at 9:20 and the dashboard is due at 11. How do you find out without checking the UI, and how do you rerun without duplicate data?

**My answer:** Hadn't done alerting; suggested Power Automate email. Reruns via drop-and-recreate tables.

**Model answer:**
- **Alerting:** `retries=2`, `retry_delay=5 min` in default_args first, since many failures are temporary. Then `email_on_failure=True` or an `on_failure_callback` posting to Teams/Slack. An SLA on the DAG flags if it hasn't finished by a set time.
- **Recovery:** Clear only the failed task (and its downstream) in Airflow, not the whole DAG.
- **Idempotency** (same result however many times it runs):
  - Full refresh: TRUNCATE + INSERT, fine for small tables.
  - Incremental: `DELETE WHERE week = <run week>` then INSERT, or `MERGE`/`INSERT ... ON CONFLICT`.
  - Use the run's logical date (`{{ ds }}`) instead of `CURRENT_DATE` so a rerun loads the same week.
- Senior point: also add data quality checks (row counts, null checks) as tasks, so the pipeline fails loudly instead of loading bad data.

---

## Q7. Explain the Xiaomi reconciliation project (Mock 02, 2026-12-13)
**Question:** Walk me through the financial reconciliation work: what were you reconciling, where did the data come from, and how did you build the matching?

**Correct answer (aim for about 90 seconds, Problem → Solution → Result):**
> "Xiaomi's finance team had to reconcile their own sales data, from their RAS system, against the files sent by each sales partner, to agree what each side owed. It was done manually in Excel with VLOOKUPs, took days every month, and errors were hard to trace.
> I built a Python pipeline. Partners' Excel or CSV files go into a standard template; Python validates and cleans them, standardises order IDs, SKUs and region names, and loads them to PostgreSQL. SQL then matches both sides at order level with a full outer join and labels every order as matched, matched within tolerance, amount mismatch, only in RAS, or only in the partner file.
> Power BI shows the result by region, state and city, and finance can drill down to the exact orders and SKUs causing a gap. Row-level security limits each regional manager to their region.
> The result: [add your real number, e.g. reconciliation time went from 3 days to a few hours], and finance spends time on exceptions instead of matching."

- Say what *you* did ("I built", "I designed"), not "we".
- Have one number ready.

---

## Q8. The same reconciliation in pandas (Mock 02, 2026-12-13)
**Question:** How would you compare RAS and partner data in pandas, and find the rows that came from only one side?

**Correct answer:**
```python
import numpy as np
import pandas as pd

# 1. Clean the key on both sides so they match
for df in (ras, partner):
    df["order_id"] = df["order_id"].astype(str).str.strip().str.upper()

# 2. Check the key is unique on each side (or aggregate first)
partner = partner.groupby("order_id", as_index=False)["amount"].sum()

# 3. Full outer merge with indicator
recon = ras.merge(partner, on="order_id", how="outer",
                  suffixes=("_ras", "_partner"), indicator=True,
                  validate="one_to_one")

# 4. Label each row
diff = (recon["amount_ras"].fillna(0) - recon["amount_partner"].fillna(0)).abs()
recon["status"] = np.select(
    [recon["_merge"] == "left_only",
     recon["_merge"] == "right_only",
     diff <= 1],
    ["Only in RAS", "Only in partner", "Matched"],
    default="Amount mismatch",
)

# 5. Summary for finance
summary = recon.groupby(["region", "status"]).agg(
    orders=("order_id", "count"), difference=("amount_ras", "sum"))
```
- `how="outer"` is pandas' full outer join.
- `indicator=True` adds a `_merge` column: `left_only`, `right_only` or `both`. That is how you find rows from only one side.
- `validate="one_to_one"` makes pandas raise an error if order_id is duplicated, instead of silently multiplying rows.
- Clean the key first (type, spaces, case), or matching orders won't join.
