# System Design Questions by Domain: Rohit Tiwari

Practice in this order: Power BI → SQL → Python → Data Engineering (Airflow) → Campaign & Marketing → Survey → Retail & FMCG → **MMM last**.
Each question is system design style: clarify → architecture → grain and data model → failures and quality → trade-offs.
★ = tied directly to a project on your resume.

---

## 1. Power BI System Design (10)

1. ★ Design the Power BI architecture for the FMG ARR Snowball: dataset, fact grain, movement classification, and the DAX measures for ARR, NRR, GRR and churn.
2. ★ Hummel: design one Power BI model covering Sales, Purchase Orders, Returns, Backlog and Inventory. Which facts, which shared dimensions, and how do you handle the different grains?
3. ★ Dell: you built 6+ partner dashboards. Design the shared semantic model so all of them use one certified dataset instead of six separate ones.
4. A sales dashboard on 80M rows takes 15 seconds per page. Design it to load in under 3 seconds (aggregations, composite model, incremental refresh, cardinality).
5. Design dynamic row-level security so regional managers see only their region, national heads see everything, and finance sees margin but sales does not (RLS + OLS).
6. Design the workspace, deployment pipeline (Dev → Test → Prod), refresh schedule and access model for 150 business users across Finance and Sales.
7. Design a reusable KPI and date framework: fiscal calendar, YoY, MoM, YTD, and a KPI scorecard that every report can reuse.
8. Finance says your revenue does not match their Excel. Design the report and model so every number is traceable back to source.
9. Design an executive dashboard for a CXO that works on mobile, loads fast, and shows exceptions instead of everything.
10. Design refresh orchestration so Power BI refreshes only after the Airflow pipeline succeeds, and users are warned when data is stale.

---

## 2. SQL / Data Warehouse Design (10)

1. ★ Design the SQL layer for the ARR Snowball: the monthly customer × product snapshot table and the SQL that classifies New, Upsell, Cross-sell, Downsell, Churn and Reactivation.
2. ★ Dell Global Marketing: design the staging → conformed → aggregate tables that turned ~1 crore records from 5 regions into 20–30K analytical records.
3. Design a star schema for FMCG secondary sales (distributor → retailer) with product hierarchy, geography hierarchy and distributor dimension.
4. Design an SCD Type 2 dimension for Dell partner tiers (Managed, Unmanaged, Metal) so historic revenue stays under the tier it had at that time.
5. Design an incremental load in SQL using a watermark and MERGE, including how you handle updates and deletes.
6. Design an audit/control schema that logs every load: run ID, source, rows in, rows out, status, duration.
7. A stored procedure that took 10 minutes now takes 2 hours. Design how you would diagnose and redesign it (indexes, partitions, set-based logic, execution plans).
8. Design partitioning and indexing for a 3-year transaction table queried mostly by month and region.
9. Design a reusable KPI layer in SQL (views or tables) so Power BI, Excel and Python all get the same numbers.
10. Design de-duplication logic for campaign leads that come from multiple sources with no common ID.

---

## 3. Python in Analytics Systems (8)

1. ★ Xiaomi: design the Python reconciliation framework comparing RAS and CPM data: matching keys, tolerance rules, exceptions output, and the Power BI dashboard on top.
2. ★ Bihar survey: design the Python cleaning pipeline that translates Hindi responses, standardizes 500–600 variables, and outputs an analysis-ready dataset.
3. Python cannot load 1 crore rows into memory. Design the processing (chunking, dtypes, pushing work to SQL, Parquet).
4. Design a Python data-quality module that every pipeline calls: null, duplicate, range, referential and volume checks, with pass/warn/fail.
5. Design a Python job that pulls ad-platform data from REST APIs with pagination, rate limits, retries and incremental loads.
6. When should logic be in Python and when in SQL? Design the split for a campaign analytics pipeline.
7. Design a customer clustering pipeline in Python that reruns monthly and writes segments for Power BI.
8. Design how Python code is tested, version-controlled and deployed alongside Airflow.

---

## 4. Data Engineering / Airflow (10)

1. ★ Walk through the Airflow architecture you built at Quation and Convergytics: DAG structure, sources, dependencies, schedule and alerts.
2. ★ Design a daily DAG with 4 sources where one source arrives late 20% of the time (sensors, timeouts, partial load vs. hold).
3. ★ A DAG failed for 3 days. Design a backfill that does not create duplicates (idempotency, partition overwrite, MERGE).
4. Design a metadata-driven pipeline: one generic DAG reads a config table and adds new sources without new code.
5. Design the dependency chain: Raw ingestion → Transform → DQ checks → Power BI refresh → Email to stakeholders.
6. A source team changes a column name without notice. Design schema-change detection and handling.
7. Design alerting: what triggers an alert, who receives it, and how you avoid alert fatigue.
8. Design dev/test/prod environments and secrets management for Airflow and SQL.
9. ★ You are moving from SQL + SAS + Airflow to Microsoft Fabric. Design the target architecture (Lakehouse, medallion layers, Direct Lake) and migration plan.
10. Design a pipeline monitoring dashboard: run status, duration trend, rows loaded, failures, SLA misses.

---

## 5. Campaign & Marketing Analytics (10)

1. ★ Dell Global Marketing: design the end-to-end system that consolidates campaign data from 5 regions into one source of truth for funnel, pipeline and revenue analytics.
2. ★ Dell Channel Partners: design the segmentation and campaign targeting system (rules engine for tiers, campaign lists, response tracking, Power BI).
3. ★ Design the data model for buyer journey and funnel analysis: Lead → MQL → SQL → Opportunity → Won, with conversion rates and stage durations.
4. Design a Campaign ROI system: spend from agencies (Excel), leads from CRM, revenue from finance. How do you link spend to revenue?
5. Design multi-touch attribution data: one customer touched by email, webinar and paid ads. How do you store touches and compare first-touch, last-touch and linear?
6. Design a near-daily campaign performance dashboard pulling from Google Ads, Meta and LinkedIn APIs.
7. Design control vs. test group tracking to measure campaign uplift.
8. Design partner conversion rate and revenue contribution KPIs at partner × campaign × quarter grain.
9. Design a GenAI-assisted weekly campaign commentary built on Power BI KPIs, with guardrails against wrong numbers.
10. Different regions use different campaign naming. Design the mapping and standardization layer.

---

## 6. Survey Analytics (6)

1. ★ Design the Bihar election survey data mart: 500–600 variables, Hindi responses, analysis by Panchayat → Constituency → State.
2. Wide vs. long format for survey data: design the model that works best in Power BI.
3. Design a question/variable metadata dimension (question text, type, option codes, language) and explain why it matters.
4. Design survey weighting so results represent the population, and show it in Power BI.
5. Survey data arrives in multiple waves. Design versioning and wave-over-wave comparison.
6. Design a factory/manufacturing survey analytics PoC (from your pre-sales work) in two weeks.

---

## 7. Retail & FMCG Analytics (10)

1. ★ Hummel: design the sales, returns and inventory analytics system that flags slow-moving products and inventory risk.
2. ★ Design an FMCG primary and secondary sales system: company → distributor → retailer, with targets vs. actuals by territory.
3. Design a sell-through and stock-cover dashboard at SKU × store × week.
4. Design inventory snapshot facts vs. transaction facts. Which questions need which?
5. Design a returns analytics system: return rate by product, channel and reason, and its link to sales.
6. Design FMCG route optimization analytics (from your PoC): outlet visits, beat plans, coverage and productivity.
7. ★ Design the retail sales forecasting pipeline (ARIMA/SARIMA): monthly retraining, forecast table, accuracy tracking, Power BI view.
8. Design a store-level P&L dashboard combining sales, discounts, COGS and store costs.
9. Design a product hierarchy (Category → Sub-category → Brand → SKU) that handles SKU changes and re-mapping.
10. Design a Nielsen/market-share integration with internal sales data at different grains.

---

## 8. MMM (Do This Last) (6)

1. ★ ITC: design the data consolidation layer for MMM, combining Finance, Campaign, Media and Nielsen data at different grains.
2. ★ Design the KPI framework for 30+ MMM KPIs: Sales Uplift, Marketing ROI, Channel Contribution, Spend Efficiency.
3. Design the allocation logic for monthly spend into weekly sales periods, and how you explain it to business.
4. Design the end-to-end MMM pipeline: data prep → model → response curves → budget optimizer → Power BI.
5. Design the MMM output dashboard for a CMO: contribution by channel, ROI, and what-if budget scenarios.
6. FMCG campaign question: one dashboard for the CMO showing whether TV, digital and in-store campaigns lifted sales across 5 regions, and which channels give the best return.
