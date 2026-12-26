# System Design: Worked Answers

Full answers with the interviewer conversation. Questions without a worked answer yet are in the [question bank](system-design-question-bank.md) and [domain questions](system-design-domain-questions.md).

**To revise:** read the question, sketch the 7 layers on paper, say your answer out loud, then compare.

## The method: RADS-T

| Step | Meaning | What to do |
|---|---|---|
| **R** | Requirements | Ask questions before designing anything |
| **A** | Architecture | Go through the 7 layers |
| **D** | Data model | Facts, dimensions, and what one row means |
| **S** | Scale and failures | Large data, late files, failed jobs, checks |
| **T** | Trade-offs | "I chose X over Y because..." |

**The 7 layers as a journey:** source → bring in → store → clean → model → show → decide.

---

## 1. Design a sales dashboard for a retail company with 500 stores

### R: questions to ask first

| Ask | Interviewer's answer |
|---|---|
| Who uses it, and what will they decide with it? | CEO, 20 regional managers, 500 store managers |
| Are the KPIs decided, or do we need to explore? | Sales, target, margin, number of bills, average bill value |
| How fresh must it be? | Daily, ready by 8 am |
| How much data, and how many years? | 10 lakh sales rows a day, 3 years |
| Who can see what? | Each store manager sees only their own store |
| Which systems does it come from? | Billing database, and targets in Excel |

**Do the size out loud:** 10 lakh rows a day is about 36 crore a year, so more than 100 crore in 3 years. **That's the hardest part**, so the design is built around it.

### A: the 7 layers

| Layer | Choice | Why |
|---|---|---|
| 1. Sources | Billing database, target Excel file | Given |
| 2. Ingestion | Only new and changed rows each night, plus the last 3 days again | 100 crore rows are too many to reload, and some bills arrive late |
| 3. Storage | Database or lakehouse, split by date | Fast to load and query one day |
| 4. Transformation | SQL: clean, then build a daily summary | Every report uses the same logic |
| 5. Data model | Star schema on the summary table | Simple and fast |
| 6. Reporting | Power BI: summary for all pages, detail only on drill-through | Pages load quickly |
| 7. Users | CEO, regions and stores, each with their own view | Different decisions |

**Across all layers:** Airflow for the schedule, data checks, alerts and security.

### D: the data model

| Table | Type | One row means |
|---|---|---|
| Sales summary | Fact | One store, one product category, one day |
| Sales detail | Fact | One product on one bill |
| Targets | Fact | One store in one month |
| Date, Store, Product category | Dimensions | One date, store or category |

**How much the summary helps:** 500 stores × 20 categories × 1,095 days is about 1.1 crore rows, instead of more than 100 crore.

**Careful with number of bills:** one bill can include several categories, so adding up bills by category counts it more than once. Keep a separate store-and-day count of bills for this KPI and for average bill value.

### Security

One table holds each person's email and the stores they can see. A regional manager has one row per store in the region.

```dax
-- Role filter on the Store table
Store[StoreCode]
    IN CALCULATETABLE (
        VALUES ( UserAccess[StoreCode] ),
        UserAccess[Email] = USERPRINCIPALNAME ()
    )
```

- One role works for all store and regional managers. No role per store.
- The CEO uses a separate role without a filter.
- Once roles exist, a viewer who isn't in any role can't see the data, so check every user is added.
- Test with "View as" before going live.

### S: scale and failures

| Problem | What happens |
|---|---|
| A store sends its file late | The last 3 days are loaded again every night |
| The job fails | Airflow retries, then alerts the team. The report shows "Data as of yesterday" |
| The job runs twice | Each run deletes that day and loads it again, so there are no duplicates |
| Wrong data | Check row counts, missing stores and unusual totals **before** refreshing Power BI |

**Ready by 8 am:** load at 4 am → checks → summary → Power BI refresh by 6 am. That leaves two hours to fix a problem.

### T: trade-offs
- **Daily instead of real time:** managers act once a day, and real time costs much more.
- **Summary table instead of full detail in Power BI:** pages are fast, but detail pages are slower because they read the database.
- **If managers needed hourly numbers,** I'd add a small table with only today's sales, and keep the rest daily.

### Correct answer (say this)

"First I'd ask who uses it, which KPIs, how fresh, how much data, and who can see what.

With 10 lakh rows a day, volume is the hardest part. So I'd load only new and changed rows each night, and build a daily summary by store and category. Power BI uses the summary for all main pages, and goes to the detail only on drill-through.

The model is a star schema with sales and targets as facts, and date, store and category as dimensions. For security, I'd use one access table and row-level security, so each manager sees only their stores.

Airflow runs the load at 4 am, checks the data, refreshes Power BI by 6, and alerts us if anything fails. I chose daily over real time because managers act once a day. If that changed, I'd add a small table for today's sales."

### Follow-ups
- **What if the data grows 10 times?** "The summary stays almost the same size, because it depends on stores, categories and days. The nightly load gets bigger, so I'd check the partitions and loading time."
- **A store manager moves to another store. What do you change?** "One row in the access table. No change in the report."
- **How do you know the numbers are right?** "I compare daily totals by store with the billing system, and show the last update time on the report."
