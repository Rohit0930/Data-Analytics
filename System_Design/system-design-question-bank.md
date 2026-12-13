# System Design Question Bank: Rohit Tiwari (Senior Data Analyst / BI)

90 questions: 6 topics × 15. ★ = most likely to be asked given the resume.

**Answer framework (~10 min per question):**
1. Clarify: users, freshness, volume, KPIs, SLA
2. High-level flow: Source → Ingest → Raw/Staging → Transform → Model → BI → Users
3. Deep dive: data model, load strategy, data quality, performance
4. Failures and scale: late data, schema change, 10x volume, backfill
5. Trade-offs: what you chose and what you gave up

**Daily 45-min plan:** choose 3 questions from different topics → answer each out loud for 10 min and sketch the flow → spend 15 min on self-review and noting gaps.

---

## Topic 1: Pipelines and ETL (Airflow, SQL, SAS, PL/SQL)

1. ★ Walk through your Dell Global Marketing pipeline: how did ~1 crore records from 5 regions become 20–30K analytical records? Where did the aggregation happen, and at what grain?
2. ★ Design a daily Airflow DAG with 4 sources where one source arrives late about 20% of the time. How do you handle it?
3. ★ A job failed for 3 days. How do you backfill without creating duplicates? What makes a task idempotent?
4. The source team renames a column without notice. What breaks, and how do you design pipelines to survive schema changes?
5. Full refresh vs. incremental load: how do you decide? Design an incremental load using a watermark column.
6. How do you handle late-arriving or updated records in an incremental pipeline (e.g., a deal amount changed 2 months later)?
7. You moved logic from PL/SQL stored procedures to Airflow. When should logic stay in the DB, and when should it move to Python or the orchestrator?
8. Design an audit/control table framework that logs every pipeline run (rows in, rows out, status, duration).
9. Your pipeline's runtime has grown from 20 min to 3 hours over a year. How do you diagnose and redesign it?
10. How do you manage dependencies between DAGs (e.g., the Finance DAG must wait for the Sales DAG)?
11. Design alerting and on-call: who gets notified, when, and how do you avoid alert fatigue?
12. How do you manage dev/test/prod environments for SQL and Airflow code? How do deployments happen?
13. How do you handle secrets and credentials (DB passwords, API keys) in pipelines?
14. Design a pipeline that pulls data from a REST API with rate limits and pagination.
15. SAS-to-Python/SQL migration: how do you plan it and prove the outputs match?

---

## Topic 2: Data Modeling and Power BI Architecture

1. ★ Design the data model for the FMG ARR Snowball (BOP → New → Upsell → Cross-sell → Downsell → Churn → EOP). What is the grain, and how is each movement classified?
2. ★ In the ARR model, how do you handle a churned customer who returns (reactivation)? A mid-month upgrade? A multi-year contract?
3. ★ A report on 50M+ rows is slow. Design it to load in under 3 seconds.
4. ★ Finance and Sales use one dataset but must see different data. Design static vs. dynamic RLS, and explain how you test it.
5. Hummel: Sales, POs, Returns, Backlog, and Inventory are at different grains. How do you model them together?
6. Star schema vs. one flat table in Power BI: when would you ever choose flat?
7. Fifteen reports define "Revenue" differently. Design a single source of truth (shared semantic model, certified datasets, KPI dictionary).
8. How do you design a Slowly Changing Dimension (Type 1 vs. Type 2) for customer segment or partner tier changes (e.g., Dell Managed → Unmanaged)?
9. Import vs. DirectQuery vs. Composite: give a real scenario for each.
10. Design incremental refresh for a 5-year sales table. What are the RangeStart/RangeEnd parameters, and what problems come up?
11. How do you decide whether a calculation lives in SQL, Power Query, a calculated column, or a DAX measure?
12. Design a date/fiscal calendar table supporting fiscal periods, YoY, MoM, and 4-4-5 calendars.
13. How do you handle many-to-many relationships (e.g., one campaign touches many partners, one partner gets many campaigns)?
14. Design Power BI workspace, deployment pipeline (Dev → Test → Prod), and access governance for 100+ users.
15. A stakeholder says "your dashboard number doesn't match Finance's Excel." How do you design for traceability and reconciliation?

---

## Topic 3: Microsoft Fabric and the Modern Data Stack

1. ★ Migrate the current SQL + Airflow + Power BI setup to Microsoft Fabric. What is the target architecture and the migration plan?
2. ★ Direct Lake vs. Import vs. DirectQuery in Fabric: when do you use each, and what are Direct Lake's fallback limits?
3. Lakehouse vs. Warehouse in Fabric: how do you choose?
4. Design a Medallion architecture (Bronze/Silver/Gold) for the FMG subscription data. What lives in each layer?
5. Keep Airflow or switch to Fabric Data Factory pipelines? Give the arguments on both sides.
6. How do you run old and new systems in parallel during migration and validate that numbers match?
7. What is OneLake? How do shortcuts help avoid copying data?
8. Delta/Parquet format: why does it matter for analytics workloads (ACID, time travel, compaction)?
9. How do you control Fabric capacity (CU) costs? What happens when a heavy notebook throttles reports?
10. Design CI/CD and Git integration for Fabric items.
11. Notebooks (PySpark) vs. Dataflow Gen2 vs. SQL: which do you use for which transformation?
12. How would you implement data lineage and cataloging (Purview/Fabric lineage view)?
13. Compare Fabric with Snowflake + dbt + Power BI or Databricks. When would you recommend each?
14. Design security in Fabric: workspace roles, item permissions, OneLake data access roles, RLS.
15. How would you move 5 years of history from an on-prem PostgreSQL/Oracle to Fabric with minimal downtime?

---

## Topic 4: Data Quality and Reconciliation (Xiaomi)

1. ★ Design an automated daily reconciliation framework between two financial systems (RAS vs. CPM).
2. ★ Which data-quality checks go into every pipeline, and where do they run (staging, transform, or pre-publish)?
3. When should a failed DQ check block the load, and when should it only warn? Who decides?
4. Records have no common key between two systems. How do you design matching (composite keys, fuzzy match)?
5. Design tolerance thresholds for financial variance (absolute vs. percentage). How do you handle rounding and currency differences?
6. Design a "breaks/exceptions" table and an aging workflow for unresolved discrepancies.
7. How would you detect volume anomalies (e.g., today's file has 40% fewer rows than usual)?
8. How do you detect duplicate records, and how do you de-duplicate when there's no clean primary key?
9. Design a Reconciliation Accuracy KPI and a Power BI dashboard that finance will trust.
10. How do you validate balance-sheet alignment across partner datasets?
11. A bug loaded wrong data for 2 weeks, and dashboards were already used in decisions. What is your incident response and fix design?
12. Design data contracts between a source team and your analytics team.
13. Great Expectations / dbt tests / custom SQL checks: how would you implement DQ at scale?
14. How do you measure and report data quality over time (DQ scorecard)?
15. How do you handle PII (customer names, phones) in finance data: masking, access, retention?

---

## Topic 5: Large or Messy Data Integration (Bihar Election, ITC MMM, Dell Segmentation)

1. ★ Design a data mart for a 500–600-variable survey so analysts can slice by Panchayat → Constituency → State.
2. ★ ITC MMM: Finance, Media, Campaign, and Nielsen data are at different grains (weekly/monthly, region/national). Design the consolidation layer.
3. ★ Dell partner segmentation (Managed/Unmanaged/Metal): design a rules engine that is easy for business users to change.
4. Wide vs. long (unpivoted) format for survey data: what are the trade-offs for storage, Power BI, and analysis?
5. Hindi survey responses: design the translation and standardization layer. How do you ensure consistency?
6. How do you handle survey weights and sample bias in the model and in dashboards?
7. Design a master data / mapping layer for inconsistent names across sources (e.g., product, region, channel names).
8. How do you allocate monthly spend to weekly sales data (allocation logic, and how you explain it)?
9. Design a KPI dictionary for 30+ marketing KPIs (Sales Uplift, ROI, Channel Contribution, Spend Efficiency).
10. Survey data arrives in waves over 3 months. How do you design incremental ingestion and versioning?
11. Design a customer clustering pipeline (features → clustering → segment table → Power BI) that reruns monthly.
12. How do you track segment migration over time (a partner moving tiers)?
13. Design a funnel/buyer-journey model (lead → MQL → SQL → opportunity → won) from multiple CRM/marketing sources.
14. How do you handle 1 crore+ rows in Python when memory is limited (chunking, dtype optimization, pushing work to SQL)?
15. Design data lineage so a business user can see where a KPI number came from.

---

## Topic 6: GenAI, Real-time, Forecasting, and Open-ended

1. ★ Design an "AI insight" feature that writes monthly commentary on a dashboard. How do you prevent hallucinated numbers?
2. ★ You reduced reporting time by 40%. Walk through the before/after architecture.
3. ★ Design a near-real-time (15-min) campaign dashboard for Dell. Is real time actually needed?
4. Design a "chat with your data" (natural language → SQL) tool for business users. What are the risks and guardrails?
5. Design a demand-forecasting pipeline (ARIMA/SARIMA) that retrains monthly and feeds Power BI with accuracy tracking.
6. How do you store forecasts (versioning, run date, model ID) so actual vs. forecast can be compared over time?
7. Build a self-serve analytics platform for 200 business users. What are your first 90 days?
8. Design a KPI alerting system (e.g., notify when churn rises above 5% MoM).
9. Batch vs. micro-batch vs. streaming: give a decision framework with examples.
10. Design a data platform for a new D2C retail brand from scratch, on a small budget.
11. How do you estimate infra and licensing costs for a BI solution (Power BI Pro vs. PPU vs. Fabric capacity)?
12. Design an executive dashboard that loads fast for a CXO on mobile.
13. How do you design for GDPR/DPDP Act compliance in an analytics platform?
14. A pre-sales PoC must be built in 2 weeks for an FMCG route-optimization use case. What design do you propose?
15. Design an MMM pipeline end to end: data prep → model → response curves → budget optimizer → dashboard.
