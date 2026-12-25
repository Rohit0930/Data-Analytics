# System Design Question Bank: Rohit Tiwari (Senior Data Analyst / BI)

53 questions in 6 topics. Questions also covered in [the domain questions](system-design-domain-questions.md) are kept only there. ★ = most likely to be asked given the resume.

**Answer framework (~10 min per question):**
1. Clarify: users, freshness, volume, KPIs, SLA
2. High-level flow: Source → Ingest → Raw/Staging → Transform → Model → BI → Users
3. Deep dive: data model, load strategy, data quality, performance
4. Failures and scale: late data, schema change, 10x volume, backfill
5. Trade-offs: what you chose and what you gave up

**Daily 45-min plan:** choose 3 questions from different topics → answer each out loud for 10 min and sketch the flow → spend 15 min on self-review and noting gaps.

---

## Topic 1: Pipelines and ETL (Airflow, SQL, SAS, PL/SQL)

1. How do you handle late-arriving or updated records in an incremental pipeline (e.g., a deal amount changed 2 months later)?
2. You moved logic from PL/SQL stored procedures to Airflow. When should logic stay in the DB, and when should it move to Python or the orchestrator?
3. Your pipeline's runtime has grown from 20 min to 3 hours over a year. How do you diagnose and redesign it?
4. How do you manage dependencies between DAGs (e.g., the Finance DAG must wait for the Sales DAG)?
5. SAS-to-Python/SQL migration: how do you plan it and prove the outputs match?

---

## Topic 2: Data Modeling and Power BI Architecture

1. ★ In the ARR model, how do you handle a churned customer who returns (reactivation)? A mid-month upgrade? A multi-year contract?
2. Star schema vs. one flat table in Power BI: when would you ever choose flat?
3. Fifteen reports define "Revenue" differently. Design a single source of truth (shared semantic model, certified datasets, KPI dictionary).
4. Import vs. DirectQuery vs. Composite: give a real scenario for each.
5. Design incremental refresh for a 5-year sales table. What are the RangeStart/RangeEnd parameters, and what problems come up?
6. How do you decide whether a calculation lives in SQL, Power Query, a calculated column, or a DAX measure?
7. How do you handle many-to-many relationships (e.g., one campaign touches many partners, one partner gets many campaigns)?

---

## Topic 3: Microsoft Fabric and the Modern Data Stack

1. ★ Direct Lake vs. Import vs. DirectQuery in Fabric: when do you use each, and what are Direct Lake's fallback limits?
2. Lakehouse vs. Warehouse in Fabric: how do you choose?
3. Design a Medallion architecture (Bronze/Silver/Gold) for the FMG subscription data. What lives in each layer?
4. Keep Airflow or switch to Fabric Data Factory pipelines? Give the arguments on both sides.
5. How do you run old and new systems in parallel during migration and validate that numbers match?
6. What is OneLake? How do shortcuts help avoid copying data?
7. Delta/Parquet format: why does it matter for analytics workloads (ACID, time travel, compaction)?
8. How do you control Fabric capacity (CU) costs? What happens when a heavy notebook throttles reports?
9. Design CI/CD and Git integration for Fabric items.
10. Notebooks (PySpark) vs. Dataflow Gen2 vs. SQL: which do you use for which transformation?
11. How would you implement data lineage and cataloging (Purview/Fabric lineage view)?
12. Compare Fabric with Snowflake + dbt + Power BI or Databricks. When would you recommend each?
13. Design security in Fabric: workspace roles, item permissions, OneLake data access roles, RLS.
14. How would you move 5 years of history from an on-prem PostgreSQL/Oracle to Fabric with minimal downtime?

---

## Topic 4: Data Quality and Reconciliation (Xiaomi)

1. ★ Which data-quality checks go into every pipeline, and where do they run (staging, transform, or pre-publish)?
2. When should a failed DQ check block the load, and when should it only warn? Who decides?
3. Records have no common key between two systems. How do you design matching (composite keys, fuzzy match)?
4. Design tolerance thresholds for financial variance (absolute vs. percentage). How do you handle rounding and currency differences?
5. Design a "breaks/exceptions" table and an aging workflow for unresolved discrepancies.
6. How would you detect volume anomalies (e.g., today's file has 40% fewer rows than usual)?
7. How do you detect duplicate records, and how do you de-duplicate when there's no clean primary key?
8. Design a Reconciliation Accuracy KPI and a Power BI dashboard that finance will trust.
9. How do you validate balance-sheet alignment across partner datasets?
10. A bug loaded wrong data for 2 weeks, and dashboards were already used in decisions. What is your incident response and fix design?
11. Design data contracts between a source team and your analytics team.
12. Great Expectations / dbt tests / custom SQL checks: how would you implement DQ at scale?
13. How do you measure and report data quality over time (DQ scorecard)?
14. How do you handle PII (customer names, phones) in finance data: masking, access, retention?

---

## Topic 5: Large or Messy Data Integration (Bihar Election, ITC MMM, Dell Segmentation)

1. Design a master data / mapping layer for inconsistent names across sources (e.g., product, region, channel names).
2. How do you track segment migration over time (a partner moving tiers)?
3. Design data lineage so a business user can see where a KPI number came from.

---

## Topic 6: GenAI, Real-time, Forecasting, and Open-ended

1. ★ You reduced reporting time by 40%. Walk through the before/after architecture.
2. ★ Design a near-real-time (15-min) campaign dashboard for Dell. Is real time actually needed?
3. Design a "chat with your data" (natural language → SQL) tool for business users. What are the risks and guardrails?
4. How do you store forecasts (versioning, run date, model ID) so actual vs. forecast can be compared over time?
5. Build a self-serve analytics platform for 200 business users. What are your first 90 days?
6. Design a KPI alerting system (e.g., notify when churn rises above 5% MoM).
7. Batch vs. micro-batch vs. streaming: give a decision framework with examples.
8. Design a data platform for a new D2C retail brand from scratch, on a small budget.
9. How do you estimate infra and licensing costs for a BI solution (Power BI Pro vs. PPU vs. Fabric capacity)?
10. How do you design for GDPR/DPDP Act compliance in an analytics platform?
