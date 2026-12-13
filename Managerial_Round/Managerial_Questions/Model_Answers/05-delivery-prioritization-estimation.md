# 05. Delivery, Prioritization and Estimation: Model Answers

Show a repeatable way of planning, not heroics. Text in **[brackets]** needs your real detail.

---

## 1. ★ Five urgent requests, three stakeholders, capacity for two. How do you prioritize?

1. **Clarify each request:** what decision depends on it, and what is the real deadline? "Urgent" often means "I'd like it soon."
2. **Score on impact and urgency:** business impact (revenue, leadership decision, compliance) vs. time sensitivity. Quick wins with high impact go first.
3. **Look for overlap:** two requests often need the same data or a small variation of an existing report.
4. **Make the trade-off visible:** I share the proposed order with stakeholders, or with my manager when stakeholders conflict. "I can deliver A and B this week; C moves to next Tuesday."
5. **Don't silently overcommit.** Saying yes to all five and delivering three late is worse than being clear.

**Example:** **[At Quation, I handled month-end requests by prioritizing finance-close items first, then leadership reviews, then ad hoc analyses.]**

---

## 2. ★ How do you estimate effort? How accurate have you been?

I break the work down by layer:
- **Data:** source access, understanding, cleaning (usually the biggest and most underestimated part).
- **Pipeline/model:** transformations, joins, data model.
- **Report:** pages, measures, formatting.
- **Testing and UAT:** reconciliation and stakeholder review.
- **Buffer:** 20–30% for unknowns, more if the data source is new.

I estimate each piece, compare with similar past work, and give a range, not a single date, when uncertainty is high.

**Accuracy:** My estimates for known sources are usually close. Early in my career, I underestimated data cleaning on new sources. **[On the Bihar survey, translation and standardization took longer than planned.]** Now I add a discovery step before committing to a date on new data.

---

## 3. ★ A project was going to miss its deadline. What did you do, and when did you tell the client?

**[Template:]**

- **Situation:** On **[project]**, two weeks before go-live, we found **[source data issues / an unplanned requirement]**.
- **When I told them:** as soon as I was confident about the impact, within **[a day or two]**, not at the deadline.
- **What I offered:** options, not just bad news:
  1. Deliver core KPIs on the original date and the rest a week later.
  2. Deliver everything on a new date.
  3. Add a resource to hold the date, if possible.
- **Result:** The client picked **[option 1]**, the core went live on time, and **[the rest followed]**.
- **Learning:** I now track risks weekly so I see slips earlier.

---

## 4. How do you run a BI project end to end?

1. **Discovery:** stakeholders, decisions, KPIs, data sources, access.
2. **Design:** KPI dictionary, data model (grain, facts, dimensions), wireframe. Sign-off gate.
3. **Build:** pipelines (SQL/Airflow), model, measures, report pages, in short iterations with demos.
4. **Test:** reconcile key numbers against the source of truth, test RLS, test performance.
5. **UAT:** key users test with real scenarios; fix issues.
6. **Go-live:** schedule refresh, monitoring, user walkthrough.
7. **Handover and hypercare:** documentation, support for 2–4 weeks, and usage tracking.

---

## 5. How do you handle scope creep without damaging the relationship?

- **Welcome the idea, make the cost visible:** "Good idea. It adds about 3 days. Do we add it now and move the date, swap it for something else, or put it in phase 2?"
- **Keep a backlog**, so the request is captured, not refused.
- **Agree on a baseline scope** in writing at the start, so there's a reference point.

People don't mind "not now" if they see their request is valued and has a place.

---

## 6. How do you ensure quality before something reaches a client?

A checklist I apply to every delivery:
1. **Reconciliation:** key totals match the source or finance figures.
2. **Row counts and duplicates** checked after each transformation.
3. **Measure tests:** spot-check KPIs against manual calculations.
4. **Edge cases:** empty periods, new customers, filters, totals.
5. **Security:** RLS tested with different user roles.
6. **Peer review:** someone else checks it.
7. **Visual check:** labels, formats, consistent definitions.

For recurring pipelines, automated data-quality checks run every time.

---

## 7. What does "done" mean for a dashboard?

Done is not "built." Done means:
- Numbers reconciled and signed off by the business owner.
- UAT passed with real users.
- Refresh scheduled, monitored and documented.
- Access and RLS set up.
- Users trained and the old version retired.
- Usage tracked after launch.

---

## 8. How do you manage multiple clients or projects at once?

- **One visible plan:** all commitments in one tracker with dates.
- **Weekly planning:** fix priorities on Monday; protect focus time for deep work.
- **Batch similar work:** e.g., all reviews in one block.
- **Communicate early** when commitments collide, so my manager can rebalance.
- **Reuse:** templates and shared components across clients save time.

---

## 9. Agile or waterfall for BI work?

**[Describe what you've used.]** In practice, BI works best as **agile with a few gates**:
- Short sprints with demos, because users only know what they want once they see it.
- But **gates** for KPI definition sign-off and data validation before go-live, because those are expensive to change late.

I've used **[2-week sprints with Jira / Azure DevOps]**.

---

## 10. How do you document your work so someone else can maintain it?

- **KPI dictionary:** definition, formula, source, owner.
- **Data dictionary and model diagram:** tables, grain, relationships.
- **Pipeline docs:** schedule, dependencies, how to rerun or backfill, known issues.
- **Code:** in version control with comments.
- **Runbook:** "If this fails, do this."

Test: could a new analyst fix a failed refresh without calling me?

---

## 11. A production pipeline breaks on the morning of a leadership review. First hour?

1. **Minutes 0–10: assess the impact.** Which reports are affected? Is the data stale or wrong? Stale is safer than wrong.
2. **Minutes 10–15: communicate.** Tell the report owner: "Today's numbers are delayed. Last refresh was yesterday. ETA in 1 hour." If needed, they can present with yesterday's data.
3. **Minutes 15–45: diagnose and fix.** Check logs (Airflow task, source, credentials, schema change). Fix and rerun safely so there are no duplicates.
4. **Minutes 45–60: validate** key numbers, then confirm that data is ready.
5. **Afterwards:** a short root-cause note and a preventive fix (alert, check, retry).

The principle: never let leadership present wrong numbers. Late numbers are better.

---

## 12. How do you decide what to automate?

I automate when a task is:
- **Repeated often** (weekly or monthly),
- **Rule-based** (same steps each time),
- **Error-prone when done manually**, or
- **Time-consuming** enough that saved time is meaningful.

I leave manual: one-off analyses, tasks still changing every cycle, and judgment-heavy work.

**Example:** monthly report preparation was repeated, rule-based and slow, so we automated it. That was the main driver of the 40% reduction.
