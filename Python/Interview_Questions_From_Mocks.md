# Python — Questions from Mock Interviews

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
