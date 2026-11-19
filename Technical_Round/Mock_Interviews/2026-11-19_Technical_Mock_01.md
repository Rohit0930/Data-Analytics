# Technical Mock Interview 01 — 2026-11-19

**Format:** 30 minutes, real-interview style, resume-based, no feedback until the end
**Interviewer:** Claude
**Overall verdict:** Borderline. Strong hands-on breadth; answers need more structure, exact logic and senior-level "why".

## Questions asked (in order)

| # | Area | Question | Saved in |
|---|---|---|---|
| 1 | Intro | Introduce yourself and your current role | [Business Communication](../../Business_Communication/) (intro rewrite below) |
| 2 | SQL | Write the customer selection query: north region, LTV > 40k, tier, GHS enrolled; avoid duplicates | [SQL](../../SQL/Interview_Questions_From_Mocks.md) |
| 3 | Analytics | How do you prove the campaign caused the purchases, not the festival season? | [Business Questions](../../Data_Analytics_Business_Questions/Interview_Questions_From_Mocks.md) |
| 4 | SQL / ARR | Derive new, upsell, downsell, churn from customer-month ARR; catch churned customers with no row | [SQL](../../SQL/Interview_Questions_From_Mocks.md) |
| 5 | Airflow | Walk through a DAG: source, tasks, schedule, failures | [ETL & Airflow](../../ETL_Airflow/Interview_Questions_From_Mocks.md) |
| 6 | Airflow | Which tasks can run in parallel? | [ETL & Airflow](../../ETL_Airflow/Interview_Questions_From_Mocks.md) |
| 7 | Airflow | How are you alerted on failure, and how do you rerun without duplicates? | [ETL & Airflow](../../ETL_Airflow/Interview_Questions_From_Mocks.md) |
| 8 | Power BI | Hummel data model: how many fact tables, shared dimensions, why | [Power BI](../../Power_BI/Power_BI/13_Senior_Interview_Questions/Interview_Questions_From_Mocks.md) |
| 9 | Power BI | Inventory is a snapshot: how does it fit with transactions? | [Power BI](../../Power_BI/Power_BI/13_Senior_Interview_Questions/Interview_Questions_From_Mocks.md) |
| 10 | DAX | Closing stock for the month; what if the last day has no data? | [Power BI](../../Power_BI/Power_BI/13_Senior_Interview_Questions/Interview_Questions_From_Mocks.md) |
| 11 | Python | 1 crore rows to 20–30K: transformations, memory handling | [Python](../../Python/Interview_Questions_From_Mocks.md) |
| 12 | Python / modelling | Pre-aggregated distinct counts when users multi-select | [Python](../../Python/Interview_Questions_From_Mocks.md) |
| 13 | Forecasting | ARIMA vs SARIMA; meaning of p, d, q; how to choose them | [Python](../../Python/Interview_Questions_From_Mocks.md) |
| 14 | Copilot | GenAI 40% claim: what was done, and how was accuracy ensured? | [Power BI](../../Power_BI/Power_BI/13_Senior_Interview_Questions/Interview_Questions_From_Mocks.md) |
| 15 | SQL | ROW_NUMBER vs RANK vs DENSE_RANK with ties (100, 90, 80, 80, 70) | [SQL](../../SQL/Interview_Questions_From_Mocks.md) |
| 16 | Candidate Q | "What can I expect in the first 90 days?" | — |

## What went well
- Airflow: parallel across regions, sequential within a region. Senior-level thinking.
- HAVING for the LTV filter; mentioned a control group for campaign measurement.
- Copilot answer: descriptions, synonyms, business-friendly naming.
- Closing stock logic correct once clarified (value on the last date, not MAX).
- Honest about gaps ("I didn't work on that part").

## What to improve
1. **Intro** was a list of tools and domains. Use: who you are → what you do now → one impact number.
2. **Give the rules, not just the function name** (LAG without the classification logic).
3. **Campaign measurement vocabulary:** holdout group, incremental lift.
4. **"I haven't done it" must be followed by "here's how I would".**
5. **Inventory modelling:** separate snapshot fact; LASTNONBLANK for missing last days.
6. **Basics:** ARIMA p/d/q; ranking functions with ties.
7. **Delivery:** reduce "uh", "means", "different different"; pause instead of filling.

## Intro rewrite (practise aloud, under 60 seconds)
> I'm Rohit, a Senior Business Consultant at Quation with about seven years in data analytics and BI. I mostly work with SQL, Python, Power BI and Airflow, building pipelines and dashboards that business teams use for decisions. Right now I'm running campaign analytics for a retail jewellery brand, and before that I built an ARR snowball dashboard for a SaaS client and automated reporting that cut reporting time by about 40%. I've worked across retail, FMCG, tech and automobile clients, so I'm comfortable picking up a new domain quickly.

## Homework before next mock
- [ ] Rewrite and record the intro
- [ ] Explain the ARR snowball rules aloud in under 2 minutes
- [ ] Finish SQL Day 02 (ON vs WHERE) and jump ahead to Day 09–10 (ranking, LAG)

## Next mock: do not repeat the questions above. Candidate topics
Dell partner segmentation logic, Xiaomi RAS vs CPM reconciliation, ITC MMM KPIs, Bihar survey data mart, row-level security, incremental refresh, Microsoft Fabric, SQL performance and indexing, stored procedures, pandas merge pitfalls.
