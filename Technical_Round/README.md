# Technical Round — Mock Interviews

Daily 30-minute technical mock interviews based on my resume, run like a real panel: no hints during the interview, full debrief at the end.

## Topics covered
- SQL (PostgreSQL), Power BI / DAX, Python (pandas, Airflow)
- **Campaign analytics:** target-list selection, holdout/control groups, incremental lift, response vs conversion, A/B test significance, campaign performance reporting
- **Marketing analytics:** funnel conversion (lead → enquiry → retail), CAC, ROAS/ROI, attribution, cohort retention, RFM segmentation, MMM basics
- Every mixed and full mock includes at least one campaign or marketing analytics question (added 23 Dec 2026)

## Debrief format (after the interview, never during)
Friendly and human, not harsh. Rated against the **top 10% of data analysts in India with ~7 years' experience**:
1. Where I stand (band, e.g. "around top 35%") and change since last mock
2. What's already top-10% level
3. The 2–3 gaps to close, with how to practise each
4. A row added to the Top-10% meter in `Daily_Plan/00-START-HERE-daily-plan.md`

## After every mock
1. Save the full log and debrief in `Mock_Interviews/YYYY-MM-DD_Technical_Mock_NN.md`.
2. Add each question, my answer and the model answer to the matching topic file:
   The technical skill folders are **SQL, Power BI and Python** only:
   - SQL, including business logic like ARR and campaign/marketing analytics (lift, funnel, CAC, ROAS, attribution) → [SQL/Interview_Questions_From_Mocks.md](../SQL/Interview_Questions_From_Mocks.md)
   - Power BI, DAX, data modelling, Copilot → [Power_BI/.../Interview_Questions_From_Mocks.md](../Power_BI/Power_BI/13_Senior_Interview_Questions/Interview_Questions_From_Mocks.md)
   - Python, pandas, forecasting, Airflow → [Python/Interview_Questions_From_Mocks.md](../Python/Interview_Questions_From_Mocks.md)
3. Update the log below so questions are never repeated.

## Mock log
| # | Date | Focus | Verdict | Top fix |
|---:|---|---|---|---|
| 01 | 2026-11-19 | Resume deep-dive: SQL, ARR, Airflow, Power BI, Python, Copilot | Borderline | Structured answers with exact logic |
| 02 | 2026-12-13 | Xiaomi reconciliation: SQL, tolerance, RLS, performance, pandas | Improving | NULL handling and EXPLAIN ANALYZE |

## Already asked (do not repeat)
- Intro / current role
- Tanishq campaign selection query (WHERE vs HAVING)
- Campaign effectiveness vs festival season
- ARR movement classification with LAG and missing churn rows
- Airflow DAG walkthrough, parallel tasks, alerting, idempotent reruns
- Hummel data model, inventory snapshot, closing stock DAX
- 1 crore rows in pandas, pre-aggregated distinct counts
- ARIMA vs SARIMA
- Copilot accuracy and the 40% claim
- ROW_NUMBER vs RANK vs DENSE_RANK
- Xiaomi reconciliation project walkthrough
- Reconciliation query: FULL OUTER JOIN, labels, NULL amounts
- Amount tolerance (10,000 vs 9,999.50)
- Dynamic RLS, head of finance seeing everything, testing RLS
- Slow query on 50 million rows: EXPLAIN ANALYZE, indexes, partitioning
- Reconciliation in pandas (merge with indicator)
