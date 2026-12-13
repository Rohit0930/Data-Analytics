# System Design Mastery Guide: Data Analytics / BI (Rohit Tiwari)

**Goal:** answer *any* data system design question, including ones you've never seen, by reasoning from a small set of building blocks and patterns instead of memorizing answers.

**Core idea:** every analytics system is the same 7 layers. A new question changes only the requirements. The requirements then decide which option you pick in each layer. If you know the options and when each wins, you can design anything.

---

## PART 1: The 7-Layer Mental Model

```
[1 Sources] → [2 Ingestion] → [3 Storage/Raw] → [4 Transformation] → [5 Serving Model] → [6 Consumption/BI] → [7 Users]
                         ↑______________ [8 Cross-cutting: Orchestration · Quality · Security · Monitoring · Cost] ______________↑
```

| Layer | The question it answers | Your options |
|---|---|---|
| 1. Sources | Where does data come from? | OLTP DBs (Postgres, Oracle), SaaS/CRM APIs, files (CSV/Excel/SFTP), event streams, 3rd-party (Nielsen), surveys |
| 2. Ingestion | How does it get in? | Full extract, incremental (watermark), CDC, API pull, file drop, streaming |
| 3. Storage | Where does it land? | RDBMS staging, data lake (Parquet/Delta), lakehouse, warehouse |
| 4. Transformation | How is it cleaned and shaped? | SQL (stored procs/dbt), Python/Pandas, PySpark, Power Query, SAS |
| 5. Serving model | What shape do users query? | Star schema, aggregate tables, wide flat table, semantic model |
| 6. Consumption | How do people see it? | Power BI (Import/DirectQuery/Direct Lake), Excel, alerts, APIs, GenAI commentary |
| 7. Users | Who and how many? | Execs, analysts, finance, external partners, mobile |
| 8. Cross-cutting | How does it stay reliable? | Airflow/ADF/Fabric pipelines, DQ checks, RLS/OLS, logging, alerting, cost control |

**Rule:** in every answer, walk left to right through the layers, then cover the cross-cutting layer. That way you never forget a part.

---

## PART 2: The Universal Answer Framework (RADS-T)

Use this for every question, about 10–15 minutes in total.

### R: Requirements (2–3 min). *Never skip this. It is what separates senior from junior candidates.*
**Functional:** What decisions will this support? Which KPIs? Which slices (region, product, time)? Who are the users?
**Non-functional:**
- **Volume:** rows per day, total history, growth rate
- **Freshness:** real-time, hourly, daily, or monthly?
- **Latency:** how fast must the report load?
- **Accuracy:** finance-grade (must reconcile exactly) or directional?
- **Security:** PII? Does each user see only their own data?
- **Users:** 5 analysts or 500 sales reps?
- **Budget and existing stack:** cloud, on-prem, Fabric?

> Say: "Before I design, let me clarify a few things…" and then **state assumptions out loud** if the interviewer won't answer.

### A: Architecture (3 min)
Draw the 7 layers with specific tool choices. Give **one reason per choice**, tied to a requirement.

### D: Data model and deep dive (4 min)
- State the **grain** of each fact table. This is the most important sentence in a BI design.
- Facts and dimensions, SCD type, key KPI logic.
- Load strategy (full or incremental) and where business logic lives.

### S: Scale, failures and quality (3 min)
- What breaks at 10x volume?
- Late data, schema change, failed job, backfill, duplicates
- DQ checks and alerts, plus security

### T: Trade-offs (1–2 min)
"I chose X over Y because of Z. If the requirement changed to W, I'd switch to Y."
**Always say at least 2 trade-offs.** Interviewers score this heavily.

---

## PART 3: Building Blocks — Know When Each Wins

### Ingestion
| Option | Use when | Avoid when |
|---|---|---|
| Full refresh | Small tables (<1–5M rows), dimensions, no reliable change column | Large, growing facts |
| Incremental (watermark on `updated_at`/ID) | Large facts with a reliable timestamp | Source deletes rows or has no update timestamp |
| CDC (log-based) | Need deletes/updates captured, near-real-time, OLTP sources | Simple daily reporting; adds complexity |
| API pull | SaaS/CRM sources | Need for pagination, rate limits, retries |
| Streaming (Kafka/Event Hubs) | True seconds-level need (fraud, ops monitoring) | Most BI. Ask "who acts within 15 min?" |

### Storage
| Option | Use when |
|---|---|
| RDBMS (Postgres/Oracle/SQL Server) | Moderate volume, SQL-heavy team, structured data |
| Data lake (Parquet) | Huge, cheap storage, semi-structured, ML use |
| Lakehouse (Delta, Fabric/Databricks) | Want lake cost plus warehouse ACID/SQL, one copy for BI and ML |
| Warehouse (Fabric WH, Snowflake, Synapse) | Heavy SQL analytics, many concurrent users, governed |

### Transformation
| Option | Use when |
|---|---|
| SQL / stored procs / dbt | Set-based logic, joins, aggregations (the default) |
| Python/Pandas | Complex logic, API calls, reconciliation, fuzzy matching, ML, small or medium data |
| PySpark | Data too big for one machine |
| Power Query | Light shaping close to the report; avoid heavy logic here |
| DAX | Measures that depend on filter context (YoY, % share, running totals) |

**Rule of thumb:** *push logic as far upstream as possible.* Reusable logic belongs in SQL/the warehouse, and context-dependent logic belongs in DAX.

### Serving / Power BI storage mode
| Mode | Use when | Cost |
|---|---|---|
| Import | Default; fastest queries; data fits in memory | Data only as fresh as the last refresh |
| DirectQuery | Very large or real-time need, source is fast | Slow visuals, source load, DAX limits |
| Composite + aggregations | Large detail plus fast summaries | More modeling complexity |
| Direct Lake (Fabric) | Delta tables in OneLake; near-Import speed without a refresh copy | Fabric only; can fall back to DirectQuery |

### Orchestration
| Option | Use when |
|---|---|
| Airflow | Complex dependencies, Python-heavy, multi-system, existing team skill |
| ADF / Fabric Data Factory | Microsoft stack, low-code, many connectors |
| Cron / SQL Agent | Very simple single jobs |

---

## PART 4: The 15 Core Patterns (90% of questions are combinations of these)

1. **Incremental load with watermark.** Store `last_loaded_ts` in a control table; load `WHERE updated_at > last_ts`; upsert with MERGE; update the watermark only on success.
2. **Idempotent load / safe backfill.** Delete-then-insert by partition (date), or MERGE on the business key. Rerunning gives the same result.
3. **Late-arriving data.** Reprocess a rolling window (e.g., the last 7 days) every run, or have the event date separate from the load date.
4. **SCD Type 2.** Keep history with `valid_from`, `valid_to`, `is_current`. Use it for tiers, segments, territories, or anything where "as it was then" matters.
5. **Periodic snapshot fact.** One row per entity per period (inventory per day, ARR per customer per month). Use it for balances and states, not events.
6. **Movement / bridge analysis (ARR Snowball).** Compare an entity's value in period t vs. t-1 → classify as New / Expansion / Contraction / Churn / Reactivation. Applies to ARR, customers, inventory, headcount.
7. **Funnel / stage model.** One row per entity per stage with timestamps → conversion rates, stage durations. Applies to leads, buyer journeys, hiring.
8. **Reconciliation.** Two sources → align keys → compare counts, sums, row hashes → exceptions table with tolerance → aging plus alert.
9. **Medallion (Bronze/Silver/Gold).** Bronze holds raw as-is (replayable), Silver is cleaned and conformed, Gold is business-ready star or aggregates.
10. **Conformed dimensions.** Shared Date, Product, Customer, Region across all facts so cross-process analysis works (Hummel: sales plus returns plus inventory).
11. **Aggregation tables.** Pre-summarize detail (1 crore → 20–30K) at the grain users actually query; keep detail for drill-through.
12. **Mapping / master-data layer.** Business-editable mapping tables for messy names, regions, product hierarchies, and segmentation rules (Dell tiers).
13. **Metadata-driven pipeline.** One generic pipeline reads a config table (source, target, load type, key) and adds new sources without new code.
14. **Dynamic RLS.** Security table (user → allowed region/entity) plus `USERPRINCIPALNAME()` filter; one model serves everyone.
15. **Audit and DQ framework.** Every run logs rows in/out, duration, status; DQ checks (null, unique, referential, freshness, volume, business rules) with block-or-warn severity.

> **How to use this:** when you hear a new question, ask yourself "which 3–4 patterns is this?" For example, *"design a churn dashboard"* = snapshot fact + movement analysis + SCD2 customer + aggregation tables.

---

## PART 5: Trade-off Cheat Sheet (say these out loud in interviews)

| Decision | Choose A when | Choose B when |
|---|---|---|
| ETL vs ELT | Transform before load: limited target compute, sensitive data must be masked first | Load raw then transform in the warehouse: cloud compute is cheap, need replayability |
| Star vs flat table | Multiple facts, reuse, governed model, large data | Single small dataset, quick PoC |
| Normalized vs denormalized | OLTP writes, data integrity | Analytics reads, speed, simplicity for users |
| Import vs DirectQuery | Speed, full DAX, data fits | Huge data, near-real-time, data must not leave source |
| Batch vs streaming | Decisions made daily/weekly (most BI) | Someone acts within minutes |
| SCD1 vs SCD2 | Only current value matters, fixing errors | Historical accuracy ("tier at time of sale") |
| Calc column vs measure | Need to slice/filter by it, row-level static | Aggregation depending on filter context |
| SQL vs Python transform | Set-based joins/aggregations | Complex procedural logic, APIs, fuzzy matching |
| Build vs buy | Unique logic, cost control | Commodity need, speed to market |
| Consistency vs freshness | Finance-grade numbers | Operational monitoring |

---

## PART 6: Numbers and Limits to Know

- **Power BI Pro:** 1 GB semantic model limit, 8 scheduled refreshes/day.
- **Premium / PPU / Fabric capacity:** much larger models (PPU up to 100 GB), 48 scheduled refreshes/day, incremental refresh, XMLA endpoint, deployment pipelines.
- **VertiPaq compression:** often ~5–10x vs. raw CSV size. **Cardinality** (unique values) drives model size more than row count.
- **Visual load target:** under 3 sec per page; under 1 sec feels instant.
- **Estimation habit:** rows/day × days × bytes/row. For example, 500 stores × 2,000 SKUs × 365 days ≈ 365M rows/year. At ~100 bytes/row that's ≈ 36 GB raw/year, so you'll need aggregation, incremental refresh, or Direct Lake.
- **Your own numbers:** ~1 crore → 20–30K records (Dell), 40% reporting time reduction, 500–600 survey variables, 30+ KPIs, 6+/7+ dashboards, 5 regions.

*Check current Power BI/Fabric limits before an interview; Microsoft changes them.*

---

## PART 7: How to Crack a Question You've Never Seen

**Step 1: Restate it** in one line: "So we need X for Y users to decide Z."
**Step 2: Classify the domain:** sales, finance, marketing, subscription, operations, survey, HR? → Which KPIs are standard there?
**Step 3: Find the patterns** from Part 4 (usually 3–4).
**Step 4: Find the hardest requirement.** Usually one dominates: huge volume, real-time, finance accuracy, messy sources, or security. **Design around that one** and say so.
**Step 5: Walk RADS-T** through the 7 layers.
**Step 6: Connect it to your experience:** "I faced something similar at Dell, where I…" Evidence makes an answer believable.

### Worked example (unseen question): *"Design a dashboard for a food-delivery company to track restaurant performance."*
- **Restate:** Ops managers need daily restaurant-level performance to act on poor performers.
- **Clarify:** 50K restaurants, ~2M orders/day, daily freshness OK, city managers see only their city.
- **Patterns:** incremental load (orders) + SCD2 (restaurant attributes/city) + aggregation table (restaurant × day) + dynamic RLS (city) + DQ (volume anomaly).
- **Hardest requirement:** volume (2M/day ≈ 730M/year), which means aggregate tables and incremental refresh. Detail stays in DirectQuery for drill-through (composite model).
- **Architecture:** Orders DB → CDC/incremental → Bronze (Delta) → Silver (cleaned orders, deduped) → Gold (fact_orders, agg_restaurant_day, dim_restaurant SCD2, dim_date, dim_city) → Power BI composite model → city managers with RLS.
- **KPIs:** orders, GMV, AOV, cancellation %, avg prep time, rating, repeat customer %.
- **Failures:** late orders, so reprocess last 3 days; volume drop >30%, so alert; restaurant changes city, so SCD2.
- **Trade-offs:** daily batch over streaming, because managers act daily; aggregation over full detail Import, for speed and model size.
- **Experience link:** "Similar to how I reduced 1 crore Dell records to an analytical grain…"

---

## PART 8: 30-Day Plan (45 min/day)

### Week 1: Foundations (learn the blocks)
| Day | 45-min session |
|---|---|
| 1 | Part 1 + Part 2: memorize the 7 layers and RADS-T. Write the 10 clarifying questions from memory. |
| 2 | Part 3 Ingestion + Storage: explain each option out loud in 30 sec. |
| 3 | Part 3 Transformation + Serving + Orchestration. |
| 4 | Patterns 1–5: draw each one on paper with a tiny example table. |
| 5 | Patterns 6–10: draw the ARR snowball from scratch with sample data. |
| 6 | Patterns 11–15 + Part 5 trade-offs: say each trade-off out loud. |
| 7 | **Review test:** close the guide, rewrite all 7 layers, 15 patterns, 10 trade-offs from memory. Fill gaps. |

### Week 2: Your own projects (make your stories bulletproof)
| Day | Session |
|---|---|
| 8 | Draw the Dell Global Marketing architecture end to end; explain it in 5 min. |
| 9 | FMG ARR Snowball: data model, movement logic, edge cases (reactivation, mid-month upgrade). |
| 10 | Xiaomi reconciliation framework: keys, tolerance, exceptions table. |
| 11 | Hummel multi-fact model + Bihar survey data mart. |
| 12 | ITC MMM consolidation + Dell segmentation rules engine. |
| 13 | Fabric migration plan for your current stack. |
| 14 | **Mock:** answer 2 ★ questions from the question bank out loud, timed. Score with the rubric. |

### Week 3: Unseen questions (build the cracking skill)
Each day, do 2 new-domain questions using Part 7, at 20 min each, plus a 5-min score.
| Day | Questions |
|---|---|
| 15 | Food-delivery restaurant dashboard · Bank loan-default monitoring |
| 16 | E-commerce returns analytics · HR attrition dashboard |
| 17 | Hospital bed-occupancy (near-real-time) · Telecom churn |
| 18 | Supply-chain on-time delivery · Insurance claims reconciliation |
| 19 | Ad-tech campaign attribution · EdTech student engagement |
| 20 | Retail store-level P&L · Fintech UPI transaction monitoring |
| 21 | **Review:** which pattern did you miss most? Re-study it. |

### Week 4: Senior polish and full mocks
| Day | Session |
|---|---|
| 22 | Cost and licensing: Pro vs PPU vs Fabric capacity; how to justify cost. |
| 23 | Governance: PII, DPDP Act, data contracts, KPI ownership. |
| 24 | GenAI in BI: AI commentary, NL-to-SQL, guardrails against hallucinated numbers. |
| 25 | Performance tuning deep dive: VertiPaq, cardinality, query folding, aggregations. |
| 26 | **Full 45-min mock:** "Design an analytics platform for a SaaS company from scratch." |
| 27 | **Full mock:** an unseen domain picked at random. |
| 28 | **Full mock:** a ★ question with aggressive follow-ups. |
| 29 | Fix the weakest areas from the mocks. |
| 30 | **Final test:** 3 unseen questions in 45 min. Target a rubric score of 4+ on each. |

---

## PART 9: Self-Scoring Rubric (score 1–5 after every answer)

| Criterion | 5 = excellent |
|---|---|
| Clarified requirements | Asked 4+ sharp questions, stated assumptions |
| Structure | Clear left-to-right flow through all layers |
| Grain and data model | Stated grain explicitly; correct facts/dims/SCD |
| Hardest requirement | Identified it and designed around it |
| Failures and quality | Covered late data, backfill, DQ, alerts |
| Trade-offs | 2+ explicit trade-offs with "if X changed, I'd…" |
| Experience link | Tied to a real project with a number |
| Communication | Calm, structured, checked in with the interviewer |

**Target:** average 4+ across all criteria by Day 30.

---

## PART 10: Phrases That Signal Seniority

- "Before I design, let me clarify the decision this supports and how fresh the data needs to be."
- "The grain of this fact table is one row per ___ per ___."
- "The hardest requirement here is ___, so I'll design around that."
- "I'd keep this idempotent so a rerun or backfill never duplicates data."
- "I'd push this logic upstream into SQL so every report reuses it."
- "I chose ___ over ___ because ___; if ___ changed, I'd switch."
- "At Dell, I solved a similar problem by ___, which reduced ___ by ___."
