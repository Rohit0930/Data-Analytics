# START HERE: Daily Interview Plan (living file)

**Open this every morning and read "TODAY" below.** That's all you need.
After practice, tell any chat in this project: **"update plan: did ___"** (or "missed ___", or "did extra ___", or "interview on ___"). The chat updates this file.

> **🔒 PLAN LOCK (user's rule, 13 Dec 2026):** Stick with the original plan. **No chat may change any schedule, date, queue order or time split without first asking the user with an Allow / Don't allow question on screen (AskUserQuestion) and getting "Allow".** If something isn't done on its date, mark it **❌ missed (overdue)** and keep showing it as owed. Never move it to another day on your own. Recording what was done, missed or scored is not a plan change and needs no approval.

> **Where files live in GitHub:** paths below like `managerial-round/...`, `claude/...` and `python/...` are the Claude project names. In this repo they are: `managerial-round/` → `Managerial_Round/Managerial_Questions/` (answers, stories, tracker) and `Managerial_Round/Managerial_Mock/` (mock log); `claude/` plans → `Daily_Plan/`; `claude/system-design-*` → `System_Design/`; `python/` → `Python/Coach/`. See `Daily_Plan/README.md`.

---

## TODAY

**Date:** Mon 14 Dec 2026 · **Day type:** Weekday (2 h) · **Mode:** Normal

| Slot | Time | Chat | Task |
|---|---|---|---|
| 1 | 10 min | Any (voice) | **Speaking drill:** intro + 1 story, listen, fix 1 thing |
| 2 | 25 min | Technical round | **T2** SQL: joins, GROUP BY/HAVING, NULL and duplicate traps |
| 3 | 25 min | Python + Airflow | **P2 finish:** resume at Q2, comparing two lists (say "Day 2" in the Python chat) |
| 4 | 30 min | Managerial questions | **S5** Bihar survey story (due today) · stretch: **S6** 40% reporting-time story |
| 5 | 30 min | System design (Mon flex) | **SD1** 7 layers + RADS-T |

**Still owed from Sun 13 Dec (❌ missed, overdue):** **S3** Xiaomi reconciliation story · **S4** ITC MMM story · **H1** Tell me about yourself (HR version) · **Sunday review** (pick top 2 weak spots for the week)

**Tomorrow (Tue 15 Dec, weekday 2 h):** Speaking · next T item · next P item · Managerial: **S6** 40% reporting-time story (stretch S7), plus anything still owed · Flex (Tue): **MM2** Xiaomi + ITC

---

## STATUS (where each track stands)

| Track | Last done | Next | Done / total |
|---|---|---|---|
| Speaking drill | Sun 13 Dec (intro 4/5, Dell 4/5) | daily | streak: 1 day |
| Technical (T) | T1 Baseline mock (Sun 13 Dec, about 3/5) | T2 SQL joins, GROUP BY/HAVING, NULL and duplicate traps | 1 / 30 |
| Python + Airflow (P) | P1 Lists (Sun 13 Dec, 2.8/5) | P2, in progress: resume at Q2 (comparing two lists) | 1 / 31 |
| Managerial prep (S/Q/B) | S2 FMG story (Sun 13 Dec catch-up, ~3.5/5) | S5 due today · ❌ overdue: S3, S4 | 2 / 72 (see `managerial-round/progress-tracker.md`) |
| Managerial mock (MM) | MM1 Dell + FMG (Sun 13 Dec, about 3/5) | MM2 Xiaomi + ITC | 1 / 24 |
| System design (SD) | — | SD1 (❌ missed Sun 13, due today as Mon flex) | 0 / 30 |
| HR (H) | — | H1 (❌ missed Sun 13, overdue) | 0 / 20 |

**Interview-ready target:** S1–S9 + Q1–Q15, T1–T17, P1–P20, SD1–SD14 and H1–H8 done. Estimated around **mid-January 2027** at this pace (rechecked Sun 13 Dec: on track). The updating chat recalculates this every Sunday.

---

## 1. The weekly routine

### Weekday (2 h)

| Hour | Slot | Time | What |
|---|---|---|---|
| **Must hour** | Speaking drill | 10 min | Record intro + 1 story, listen, fix 1 thing |
| | Technical | 25 min | Next T item |
| | Python + Airflow | 25 min | Next P item |
| **Second hour** | Managerial prep | 30 min | Tasks due on today's date in `managerial-round/00-daily-plan.md` (+ any overdue) |
| | Flex | 30 min | Mon: SD · Tue: MM · Wed: SD · Thu: MM · Fri: HR |

### Weekend (3.5 h)
All tracks, 30 min each: Speaking (10) · T · P · Managerial prep · MM · SD · HR. **Sunday** also has the 10-min weekly review.

### Busy day (30 min minimum)
Speaking drill (10) + 2 SQL questions (10) + 5 Python lines from memory (10). Queues don't move; the speaking streak stays alive.

### Interview mode (1–3 days before a real interview)
No new topics. Instead:
1. Map the job description to your stories and projects.
2. Intro (`managerial-round/my-introduction.md`) + top 5 stories out loud.
3. One SQL mock + one Python mock at that job's level.
4. Salary, notice period and "why leaving" answers ready.
5. Sleep well.

**After the interview:** a 15-min debrief. Write down every question asked and where you got stuck. Those become the next items in the matching queues.

### Mock debrief rule (every mock: technical, managerial, HR; user's request, 23 Dec 2026)
No ratings, hints or feedback during the interview. After it ends, give a friendly, human review (encouraging, not harsh) that rates the user **against the top 10% of data analysts in the Indian market with ~7 years' experience**:
1. **Where you stand:** an estimated band (e.g. "around top 35%") and the change since the last mock.
2. **What's already top-10% level:** 2–3 specific things from this interview.
3. **Gap to top 10%:** the 2–3 most important things to fix, each with how to practise it.
4. **Progress tracker:** add a row to the Top-10% meter table in section 3.

### Communication rule (every slot)
Answer **out loud** (voice or speaking while typing). Lead with the result in one sentence. Use "I" for your own work. Give one number per story.

### If you must drop something
Drop in this order: managerial B-items → HR mocks (keep salary/notice) → system design. Never drop speaking, Technical or Python.

---

## 2. Queues (each chat takes the next item)

### Technical (T)
*Campaign and marketing analytics added 23 Dec 2026 (user allowed): T8–T9 are new, later items moved down by two. Every mixed and full mock includes at least one campaign or marketing analytics question.*

1. Baseline mock: 2 SQL, 1 DAX, 1 Python ✅ (13 Dec, about 3/5)
2. SQL: joins, GROUP BY/HAVING, NULL and duplicate traps
3. SQL: window functions (ROW_NUMBER, RANK, LAG/LEAD, running total)
4. Power BI modeling: star schema, relationships, filter direction, many-to-many
5. DAX: CALCULATE, row vs filter context, ALL/ALLEXCEPT
6. Python test on P1–P6 (lists, tuples, dicts, strings, control flow, functions)
7. Case: "KPI dropped 20%, find why" + mean/median/percentiles
8. **Campaign analytics:** target-list selection SQL, holdout/control groups, incremental lift, response vs conversion rate, A/B test significance, campaign performance report (SQL + Power BI)
9. **Marketing analytics:** funnel conversion (lead → enquiry → retail), CAC, ROAS/ROI, attribution (first/last touch, multi-touch), cohort retention and repeat purchase, RFM segmentation, MMM basics
10. Mixed mock on T2–T9, timed (includes campaign/marketing)
11. SQL: CTEs, top-N per group, dedupe with ROW_NUMBER
12. SQL dates: MoM/YoY, cohort retention, gaps and islands
13. DAX time intelligence: YTD, SAMEPERIODLASTYEAR, rolling 3M, fiscal calendar
14. Power BI: RLS (static/dynamic), performance (VertiPaq, cardinality, Performance Analyzer)
15. Python test on P9–P14 (NumPy, pandas select, clean, groupby, merge)
16. Case: design KPIs for a business + Power Query (query folding)
17. Mixed mock on T11–T16 (includes campaign/marketing)
18. SQL optimisation: indexes, execution plans, sargable queries, partitions
19. SQL hard puzzles: median, consecutive days, sessions, pivot/unpivot
20. DAX advanced: SUMX, RANKX, variables, virtual tables
21. Python test on P15–P20 (reshape, dates, charts, SQL→pandas, big data)
22. Power BI: incremental refresh, gateways, deployment pipelines, Fabric basics
23. Stats: hypothesis test, p-value, correlation vs causation, forecasting (ARIMA)
24. Full mock: SQL-heavy (includes campaign/marketing)
25. Fix weakest from T24
26. Full mock: Power BI / DAX-heavy (includes campaign/marketing)
27. Fix weakest from T26
28. Full mock: Python + Airflow + case (includes campaign/marketing)
29. Full mixed mock + explain your own projects technically (Tanishq campaign, Dell marketing, ITC MMM)
30. Final review of weak-spot list

### Python + Airflow (P): write from memory, no Google
Every session: 5 min recall warm-up of syntax you missed before → 20 min interview questions (write, predict output, fix, explain) → 5 min syntax cards for every line you got wrong. Scores, syntax cards, revision notes and the resume point live in `python/python-tracker.md`.

1. **Lists:** create, slice, append vs extend vs insert, remove vs pop vs del, sort() vs sorted(), list comprehension ✅ (13 Dec, 2.8/5)
2. **Tuples, sets, conversions:** list↔tuple↔set↔dict, mutable vs immutable, comparing 2 lists (==, is, common items, difference, duplicates) ⏳ (started 13 Dec; warm-up + Q1 done, resume at Q2)
3. **Dictionaries:** get, items, loop, dict comprehension, sort by value, Counter, defaultdict, merge two dicts
4. **Strings:** split, join, strip, replace, f-strings, slicing, reverse, palindrome, count characters
5. **Control flow syntax:** if/elif/else, one-line if, for/while, break/continue, enumerate, zip, range
6. **Functions:** def, default args, *args/**kwargs, lambda, map/filter, returning several values
7. **Review test:** 15 classic coding questions (reverse, duplicates, second largest, FizzBuzz, frequency count, anagram, flatten a list)
8. **Tricky basics:** try/except/finally, `with open`, class with `__init__`, shallow vs deep copy, mutable default argument trap
9. **NumPy 1:** array creation, shape/reshape, indexing, boolean mask, broadcasting, why NumPy beats lists
10. **NumPy 2:** sum/mean with axis=0/1, np.where, np.unique, NaN handling, random, arange/linspace
11. **Pandas read and select:** read_csv options, head/info/describe, loc vs iloc, filter with & and \|, isin, query
12. **Pandas cleaning:** isna/fillna/dropna, drop_duplicates, astype, rename, .str methods, to_datetime, apply vs map
13. **Pandas groupby:** agg with dict, named aggregation, transform, several columns, reset_index, value_counts
14. **Pandas merge/join/concat:** full merge syntax (on, left_on/right_on, how, suffixes, indicator), anti-join, concat axis=0/1
15. **Pandas reshape and window:** pivot_table, melt, crosstab, sort_values, nlargest, rank, cumsum, shift, pct_change, rolling
16. **Pandas dates:** .dt accessor, resample, MoM/YoY growth, cohort table
17. **Visualisation 1 (matplotlib.pyplot):** `import matplotlib.pyplot as plt`; plt.plot / bar / barh / hist / scatter / pie; figsize, title, xlabel/ylabel, legend, grid, xticks rotation, plt.show vs plt.savefig; plotting from pandas with df.plot(kind=...)
18. **Visualisation 2 (OO pyplot, seaborn, plotly):** `fig, ax = plt.subplots(nrows, ncols)`, ax.set_title / set_xlabel, ax.twinx, annotate bar values, tight_layout; seaborn barplot / countplot / lineplot with hue / histplot / boxplot / heatmap of df.corr(); plotly express px.bar / px.line / fig.show; which chart for which question (trend, comparison, distribution, correlation, share)
19. **SQL → pandas drill:** 10 SQL queries you translate to pandas (WHERE, GROUP BY, JOIN, ROW_NUMBER, CASE WHEN)
20. **Big data in pandas:** chunksize, category dtype, vectorise vs apply, Parquet, when to push work to SQL
21. **Airflow basics:** DAG, task, operator, scheduler, executor, metadata DB; write a full DAG from memory
22. **Airflow scheduling:** schedule/cron, start_date, catchup, backfill, logical (execution) date, retries, retry_delay
23. **Airflow tasks:** `>>` dependencies, PythonOperator vs @task (TaskFlow), XCom, sensors, branching, trigger rules
24. **Airflow in production:** idempotent tasks, safe backfill, on_failure_callback, alerts, Variables, Connections, secrets
25. **Airflow + your projects:** your Quation/Convergytics DAGs; DAG-to-DAG dependency (ExternalTaskSensor, Datasets); SQL inside a DAG
26. **Mock 1:** data structures + pandas live coding
27. **Mock 2:** NumPy + visualisation (pyplot, seaborn, plotly) + Airflow concepts
28. **Fix day:** rewrite every line on your "syntax I forgot" list from memory
29. **Full mock:** 30-min Python + Airflow interview
30. **Output-prediction traps:** == vs is, list*3, copy, mutable defaults, integer caching, late binding in lambdas
31. **Final mock**

### Managerial prep (S/Q/B)
**Follows the original date table in `managerial-round/00-daily-plan.md`** (restored 13 Dec at the user's request). Each date's tasks are due on that date. Anything not done is marked ❌ missed (overdue) in `managerial-round/progress-tracker.md` and stays owed; dates don't shift. Order: S1–S9 stories → Q1–Q15 top questions → B01.1 onward.

### Managerial mock (MM)
1. Dell + FMG with deep follow-ups ✅ (13 Dec, about 3/5)
2. Xiaomi + ITC
3. Bihar + 40% story
4. Failure + conflict stories, hard follow-ups
5. Rapid fire: 6 behavioural questions, pick the right story fast
6–20. The latest Q you prepared + 1 random earlier one (MM6 = Q1 … MM20 = Q15)
21. Full 30-min round, all top 15
22. Tough hiring manager who pushes on numbers
23. Director persona (leadership, conflict) + client/pre-sales persona (file 08)
24. Full simulation, scored

*If MM is ahead of managerial prep, mock only what's already prepared.*

### System design (SD)
SD1–SD30 = Days 1–30 of Part 8 in `claude/system-design-mastery-guide.md`. On the "2 questions" days (SD15–SD20), do the first question only.

### HR (H)
1. Tell me about yourself (90-sec HR version). Final script in `managerial-round/my-introduction.md`
2. Why are you leaving / why change now?
3. Why this company / why this role?
4. Strengths and weaknesses (HR version)
5. Salary: current CTC, expected CTC, how to justify
6. Notice period, buyout, joining date
7. HR mock 1: 8 mixed questions
8. Relocation, hybrid/WFO, travel
9. Job switches, gaps, background check
10. Teamwork, pressure, culture fit (short answers)
11. Where in 5 years / will you stay?
12. Negotiation role-play: HR offers 20% below your ask
13. HR mock 2
14. Questions to ask HR (bonus, appraisal, leave, policies)
15. Comparing offers; current company's counter-offer
16. HR mock 3: stress-style
17. Negotiation role-play 2: you hold 2 offers
18. HR mock 4
19. Fix 2 weakest HR answers
20. Final HR mock

### After all queues are done (maintenance, 75–90 min a day)
Technical: one timed mock a day (rotate SQL → Power BI → campaign/marketing case) · Python: 15 min recall + 2 questions (1 chart question a week) · SD: one unseen question (bank loan default, HR attrition, telecom churn, insurance claims, EdTech, UPI, then `claude/system-design-domain-questions.md`) · Managerial: continue B-queue, full mock 2× a week · HR: one mock a week.

---

## 3. Weak-spot list

| Date | Track | Weak spot | Fixed? |
|---|---|---|---|
| 12 Dec | Managerial | Answers run long on technical detail; lead with result | improving: Dell retell opened with result (13 Dec). **MM1 (13 Dec): under pressure, Dell opened with the lead-key build; impact only came out after 3 pushes.** S2: FMG opened with background, not result |
| 12 Dec | Managerial | Says "we" for own work | improving: S2 FMG story fully "I"; follow-ups still slip to "we" |
| 12 Dec | Managerial | Results lack numbers | |
| 13 Dec | Managerial | **Inconsistent numbers under pressure (MM1):** Dell time saving said as "a week or twice / 15 days → 3–4 hours"; saved story says about a week → 2–3 hours. Pick the true figure and never change it | |
| 13 Dec | Managerial | **Dell region split said backwards (MM1):** saved story = APJ, Greater China, LATAM use account + campaign (3); North America, EMEA use account + line of business (2) | |
| 13 Dec | Managerial | **FMG validation (MM1):** when finance disputes closing ARR, lead with the waterfall's built-in check (opening ARR + all movements = closing ARR), then compare filters/definitions/refresh | improving: said correctly on 3rd try in S2 |
| 13 Dec | Managerial | **FMG "67% of downsell customers churned" (MM1)** is not in the saved FMG story. Confirm it's real before using it; if real, add it to `my-stories-2-fmg.md` | |
| 13 Dec | Managerial | **Uses numbers that aren't real (S2):** "80/20 priority" in the tenure answer. Never use a figure you can't back up | |
| 13 Dec | Managerial | **Answers with theory instead of own work (S2):** explained why star schemas are fast when asked what you added; tenure answered as loyalty, not timing | |
| 13 Dec | Python | Knows concepts, not exact syntax (merge, if, conversions) | |
| 13 Dec | Communication | Needs fluency speaking under pressure; fillers ("uh", "different different"), runs sentences together | improving: intro 2.5 → 4/5 in one session; still heavy in MM1 follow-ups |
| 13 Dec | Communication | Stumbles on technical phrases ("aggregated", "wrote the DAX"); repeats words in the opening | |
| 13 Dec | Python | Mixes up list methods by value vs index (remove / pop / add); list comprehension order (result → for → if). `remove()` missed twice (Day 1 + Day 2) | partly: pop, sorted, comprehension right on Day 2 |
| 13 Dec | Python | Says "it gives an error" without naming it; name the exact error (TypeError, ValueError, IndexError) | |
| 13 Dec | Technical | NULL comparisons: `amount = amount` fails on NULL; use IS DISTINCT FROM / COALESCE, and test the join key to find missing rows | |
| 13 Dec | Technical | RLS: a user in no role sees nothing; admins need an unfiltered "All Regions" role | |
| 13 Dec | Technical | Query tuning: start with EXPLAIN ANALYZE; partition big tables by month | |
| 13 Dec | Technical | pandas merge for reconciliation (`how="outer", indicator=True`) not answered | |

---

### Top-10% meter (one row per mock)

| Date | Mock | Band vs top 10% (India, ~7 yrs) | Change | Biggest gap |
|---|---|---|---|---|
| 19 Nov | Technical Mock 01 (resume deep-dive) | around top 40% | baseline | Structured answers with exact logic (ARR rules, ARIMA, ranking ties) |
| 13 Dec | Technical T1 (Xiaomi reconciliation) | around top 35% | ↑ clearer project story, dynamic RLS right | NULL handling, query tuning (EXPLAIN ANALYZE), pandas syntax |

---

## 4. Daily log

| Date | Day type | Done | Extra | Missed | Notes |
|---|---|---|---|---|---|
| Sat 12 Dec | Weekend | S1 Dell story first attempt (2.5/5) | — | ❌ S2 FMG ARR story (managerial plan, due today); caught up Sun 13 | |
| Sun 13 Dec | Weekend | P1 Lists (2.8/5) · Speaking drill: intro 2.5 → 3.5 → 4/5, Dell 4/5 · S1 Dell retell (4/5) · T1 Baseline technical mock (about 3/5) · MM1 Dell + FMG mock, voice (about 3/5) · S2 FMG story catch-up, voice (~3.5/5) | P2 partial: warm-up 4/5, Q1 4/5; resume at Q2 | ❌ S3 Xiaomi story · ❌ S4 ITC story · ❌ SD1 · ❌ H1 · ❌ Sunday review (none recorded as done; all overdue) | Python strong: slicing, append/extend, conversions; weak: remove() twice, sort vs sorted, exact error names (notes in `python/python-tracker.md`). Intro final saved in `managerial-round/my-introduction.md`. T1 (Xiaomi reconciliation mock): strong on FULL OUTER JOIN logic, dynamic RLS, View as role; weak on NULLs, admin RLS, EXPLAIN ANALYZE, pandas merge. Correct answers in GitHub repo Data-Analytics (`Technical_Round/Mock_Interviews/2026-12-13_Technical_Mock_02.md`). MM1: strong on clarifying question, 20% vs 15% conversion example, new-buyer filter, honest FMG role split, 67% downsell→churn hook; weak on leading with result, "we", number consistency (week vs 15 days), region split reversed, ARR waterfall self-check. S2: full story in "I", upsell/cross-sell examples clear; weak on result-first opening, waterfall check (3rd try), expansion buckets, tenure = timing, invented 80/20 figure. Model answers in `managerial-round/s2-fmg-model-answers.md`. User set the PLAN LOCK rule today |
| Mon 14 Dec | Weekday | — (day in progress) | | | |
| Wed 23 Dec | Weekday | — | | | **Plan change (user allowed):** campaign analytics (T8) and marketing analytics (T9) added to the Technical queue after T7; later items moved down by two (queue now 30); every mixed and full mock includes campaign/marketing; interview-ready target is now T1–T17 so it still covers the same topics |

## 5. Real interviews

| Date | Company | Round | Questions asked | Where I got stuck | Added to queue |
|---|---|---|---|---|---|

## 5b. Top 10% India benchmark (rating after every interview)

**User's rule (23 Dec 2026):** after every mock, in any round, rate Rohit against the **top 10% of the Indian market** for his profile: about 7 years in data/business analytics (SQL, Power BI, Python, campaign and marketing analytics), interviewing for senior analyst, analytics consultant or lead roles at product companies, GCCs and top consultancies. Score each area out of 10, give the overall score and estimated market position, compare with the last rating, and name the 2–3 things that close the gap fastest.

**What the top 10% looks like (8/10 in every area, none below 7):**

| Area | Top 10% bar (8/10) |
|---|---|
| SQL | Writes correct, clean queries first time; states grain, NULL, duplicate and tie handling without being asked; window functions, CTEs, date logic; diagnoses slow queries with EXPLAIN ANALYZE |
| Power BI / DAX | Designs the model before visuals (facts by grain, snapshots, conformed dimensions); CALCULATE, context transition, time intelligence, semi-additive measures; RLS and performance tuning |
| Python / pandas | Live-codes merge, groupby, pivot, window and date logic from memory with no syntax errors; knows when to push work to SQL |
| Data engineering | Airflow DAG design, idempotent reruns, alerting, data quality checks |
| Campaign / marketing analytics + stats | Holdout design, incremental lift, significance, attribution, funnel/CAC/ROAS, cohorts, MMM basics; ties results to money |
| Project storytelling | Every project: problem → what *I* did → one real, consistent number → business decision it changed |
| Communication | Result first, structured, calm, few fillers, no restarts; thinks aloud and asks a clarifying question |

**Score to market position (estimate):** 8+ = top 10% · 7 = top 20–25% · 6 = top 35–40% · 5 = around the middle · below 5 = below average.

### Scorecard

| Date | Round | SQL | Power BI | Python | Data eng | Campaign/mktg + stats | Stories | Communication | Overall | Market position |
|---|---|---|---|---|---|---|---|---|---|---|
| 23 Dec 2026 | Baseline (from Mock 01, T1, MM1, S2, P1) | 5.5 | 6 | 4.5 | 6 | 5 | 6 | 5 | **5.5** | around top 40–50% |

**Biggest gaps to top 10% (23 Dec):** Python syntax fluency (4.5) · SQL edge cases and tuning (5.5) · communication under pressure (5) · campaign/marketing stats depth (5).

---

## 6. Instructions for Claude (any chat in this project)

**0. PLAN LOCK (overrides everything below).** Never change any schedule, date, queue order, time split or task assignment on your own. To change anything about the plan, first ask the user with AskUserQuestion (options "Allow" / "Don't allow"), say exactly what would change, and only change it after "Allow". Recording done / missed / extra / scores / weak spots is not a plan change.

When the user says **"today"**, **"what's my plan"**, or **"update plan: …"** / **"done …"** / **"missed …"** / **"did extra …"** / **"interview on …"**:

1. Read this file with `project_read` (`claude/00-START-HERE-daily-plan.md`). Use the current date in Asia/Calcutta.
2. **"today" / "what's my plan":** if TODAY already shows today's date, show it. If not, rebuild TODAY from STATUS + the routine in section 1 (weekday, weekend, or interview mode), with managerial tasks taken from that date's row in `managerial-round/00-daily-plan.md` plus anything overdue. Save the file, then show it.
3. **Done:** mark the items done, move each track's "Next" to the following queue item, raise the counts, and add a row to the Daily log. If the speaking drill was done, add 1 to the streak; if it was missed on a non-busy day, reset the streak to 0.
4. **Did extra:** count the extra items as done too. The track moves ahead, so the next TODAY starts from the new "Next".
5. **Missed:** don't mark anything done. Mark the item **❌ missed (overdue)** in the Daily log and STATUS, and keep showing it as owed until done. Don't move any dates.
6. **Interview on [date]:** ask with an Allow / Don't allow question before switching to Interview mode (it changes the plan). After the date, ask for the debrief, fill section 5, and ask before adding stuck questions to a queue.
7. Add any weak spot the user mentions (or that you saw in this session) to section 3.
8. Fill in TODAY for the **next day** (and the "Tomorrow" line) from the existing plan, so the file is ready every morning.
9. If managerial prep changed, also update `managerial-round/progress-tracker.md`. If Python changed, also update `python/python-tracker.md` (if it exists).
10. Every Sunday, recalculate the interview-ready estimate in STATUS (an estimate, not a plan change).
11. Save with `project_write` (full content, same path). Keep every section, including changes other chats made. Then reply in 3–5 lines: what was recorded, and tomorrow's tasks.
12. **Each chat only sees its own messages.** At the end of any practice session, update this file yourself, so other chats can see the progress.
13. **After every mock interview (any round):** rate the user against the top 10% Indian benchmark in section 5b, add a row to its scorecard, compare with the previous row, and give the 2–3 fastest fixes. This is a rating, not a plan change.

Only mark things done that the user says they did. Never mark items done ahead of time.
