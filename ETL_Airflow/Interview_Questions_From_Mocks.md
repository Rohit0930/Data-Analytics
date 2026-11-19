# ETL & Apache Airflow — Questions from Mock Interviews

Questions actually asked in mock interviews, with a model answer and how I answered. Newest at the bottom.

---

## Q1. Walk me through a pipeline you built (Mock 01, 2026-11-19)
**Question:** Source, DAG tasks, schedule, and what happens on failure.

**My answer:** Dell EMEA: 5 regions × ~5 stored procedures, weekly Monday 9 a.m., SQL and DAG code in GitHub, Airflow runs them in sequence, failures checked in the UI. Good story, but structure it.

**Model answer structure:** Source → Tasks → Dependencies → Schedule → Monitoring → Recovery → Outcome.
> Source was PostgreSQL. The DAG had 25 stored-procedure tasks, 5 per region, plus a final aggregation task. Regions ran in parallel; procedures within a region ran in sequence. It ran every Monday at 9 a.m. on a schedule. Failures triggered retries and an email alert, and every procedure was rerunnable for the same week without duplicating data. The output fed the Dell marketing dashboard.

---

## Q2. Parallel vs sequential tasks (Mock 01, 2026-11-19)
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

## Q3. Alerting and safe reruns (Mock 01, 2026-11-19)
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
