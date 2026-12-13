# 02. Project Deep Dives: Model Answers

Managers probe the business side: who used it, what changed, and what *you* decided. Text in **[brackets]** needs your real detail.

---

## 1. ★ Pick the project you're proudest of. What decision did your work change?

**FMG ARR Snowball.**

- **Situation:** FMG, a MarTech SaaS company, tracked revenue as a single number. Leadership could see ARR going up or down but not *why*.
- **Task:** Build an executive view of subscription revenue movements.
- **Action:** I designed a monthly customer-level snapshot and classified every change versus the previous month as New, Upsell, Cross-sell, Downsell or Churn, flowing from BOP to EOP. I built DAX KPIs for ARR, NRR, GRR, churn, ARPA and YoY, with cuts by region, platform, brand, revenue bucket and customer age.
- **Result:** Leadership could see that **[e.g., growth was driven by upsell in existing accounts while churn was concentrated in small, young customers]**. That led to **[a retention focus on that segment / a change in sales priorities]**.
- **Why proud:** It changed the conversation from "what was revenue" to "where is revenue coming from and leaking," which is a decision tool, not a report.

---

## 2. ★ "Reduced reporting time by 40%." 40% of what? How did you measure it?

The baseline was the effort to produce the **[monthly/weekly]** reporting pack: pulling data from **[sources]**, cleaning it in Excel, refreshing reports, and writing commentary. That took about **[X hours/days]** per cycle across **[N]** people.

I changed three things:
1. **Automated ETL:** SQL/SAS logic orchestrated in Airflow replaced manual extracts and Excel steps.
2. **Refresh automation:** Power BI datasets refreshed on schedule after the pipeline succeeded.
3. **GenAI commentary:** a first draft of insight text generated from computed KPIs, then reviewed by an analyst.

I measured it by comparing time logs per cycle before and after: from **[X]** to **[0.6X]** hours. The time freed went into deeper analysis for stakeholders instead of preparation.

> **Tip:** Know your baseline numbers cold. This is the most likely follow-up on your resume.

---

## 3. ★ Dell: how did you get 5 regions to agree on one definition of a lead or campaign?

The data problem was really an alignment problem.

1. **Mapped the differences first.** I documented how each region defined lead, MQL, campaign and attributed revenue, and showed side by side where numbers diverged.
2. **Proposed a global standard** with the global marketing owner as the decision-maker, not me. Regions could keep local fields, but global reporting used one definition.
3. **Built mapping tables** so each region's campaign types and stages mapped to the global taxonomy. Changes were config, not code.
4. **Ran parallel reports** for **[a cycle]** so regions could reconcile old vs. new numbers before we switched.

**Result:** One global dashboard everyone trusted. **Learning:** get a business owner to make the definition call. An analyst can propose but shouldn't arbitrate.

---

## 4. ★ Dell segmentation got client recognition. What did they value, and what was your role?

**What the client valued:** Partners were being treated the same regardless of value. The segmentation classified EMEA partners into Managed, Unmanaged and Metal tiers using business rules and revenue across CSG, Storage and Server. That let sales run **tier-specific campaigns and communication**, which the client could act on immediately.

**My role:** **[Be precise: e.g., I translated the business rules into SQL logic, built the Airflow pipeline that refreshed tiers, and built the 6+ Power BI dashboards tracking partner conversion, campaign ROI and segment performance.]**

**The team's role:** **[e.g., the lead owned the client relationship and rule design discussions.]**

> **Tip:** Managers check whether you separate "I" from "we." Being precise here builds trust.

---

## 5. FMG ARR Snowball: who used it, and what decision did it enable?

**Users:** **[CFO / VP Finance / revenue leadership / regional heads]**, in monthly business reviews.

**Before:** They knew ending ARR but not its composition. A flat month could hide strong new sales masking heavy churn.

**After:** They could see each movement and segment it. For example, **[churn concentrated in a revenue bucket / region / young customers]**. That informed **[retention programs, account management focus, pricing review]**.

**My contribution beyond the build:** I defined the movement rules with finance, including edge cases like reactivated customers and mid-period upgrades, so the numbers matched their books.

---

## 6. Xiaomi: how did you earn finance's trust in your numbers?

Finance trusts a tool only when they can trace every number back.

1. **Reconciled against their own numbers first.** Before replacing anything, I ran our RAS vs. CPM comparison in parallel with their manual process and showed matching results.
2. **Made breaks visible, not hidden.** Every discrepancy went to an exceptions list with the amount, reason and status, instead of being silently adjusted.
3. **Agreed tolerances with them.** Finance set the thresholds for rounding and currency differences.
4. **Drill-down to source.** The Power BI dashboard tracked variance and reconciliation accuracy and let users drill from a summary to individual records.

**Result:** **[Manual reconciliation effort fell / they adopted it as the standard]**. **Learning:** with finance users, transparency beats polish.

---

## 7. ITC MMM: where did Marketing, Finance and Distribution disagree on KPIs?

The typical disagreements were:
- **Spend:** Marketing counted planned or committed spend; Finance counted booked spend.
- **Sales uplift baseline:** what sales would have been without the campaign.
- **Granularity:** Nielsen data was at one regional/time grain, finance at another.

**How it was resolved:** I documented each KPI with a definition, formula, source, grain and owner, and held working sessions where each team signed off. Where they disagreed, we agreed on **one primary definition with the owner team deciding**, and showed alternate views where useful. That KPI dictionary of 30+ KPIs became the base for the 7+ dashboards.

**Learning:** a written KPI dictionary with named owners prevents the same argument from repeating every month.

---

## 8. Bihar survey: what were the hardest calls on scope and accuracy?

1. **Scope:** With 500–600 variables, we couldn't treat every question equally. I prioritized the variables tied to the decision (voter issues and preferences by MLC, MLA, MP, CM and PM, at Panchayat, constituency and state level) and kept the rest available but secondary.
2. **Translation consistency:** Hindi responses had to become standardized English categories. I built a mapping approach so the same answer always mapped to the same category, and spot-checked it manually.
3. **Small samples:** At Panchayat level, some groups had very few responses. I made sure reports **[flagged low sample sizes / aggregated up]** so nobody drew strong conclusions from 10 responses.
4. **Sensitivity:** political data needed careful access control and neutral presentation.

**Learning:** in decision-critical analysis, telling users what the data *can't* say is as important as what it can.

---

## 9. "GenAI-enabled insight generation": what did it do, and how did you prevent wrong numbers?

**What it did:** It generated first-draft commentary for recurring reports, for example "ARR grew X% MoM, driven mainly by upsell in region Y."

**Guardrails:**
1. **The model never calculates numbers.** All figures were computed in SQL/DAX and passed in as structured inputs; the model only wrote sentences around them.
2. **Validation:** generated text was checked so every number in it matched the input values.
3. **Human review:** an analyst approved the commentary before it reached stakeholders.

**Adoption:** **[e.g., used every cycle by the team; cut commentary writing from X hours to Y]**.

> **Tip:** Interviewers are skeptical of GenAI claims. "The model doesn't calculate; it narrates validated numbers" is the key sentence.

---

## 10. Fabric expansion: was it your proposal? How did you build the business case?

**[Be honest about whether you proposed it or were assigned it.]**

The case was built around:
1. **Pain today:** data copied between SQL, Airflow and Power BI; long refreshes; several tools to maintain.
2. **Fabric benefits:** one platform (OneLake), Direct Lake for fast reports without full refresh copies, built-in pipelines and governance.
3. **Cost:** compared current licensing and infrastructure against Fabric capacity.
4. **Risk control:** a phased migration starting with **[one domain]**, parallel runs, and matched numbers before switching.

---

## 11. Which project went worst, and what would you do differently?

**[Pick a real one. Structure:]**

- **What went wrong:** e.g., "On **[project]**, we started building dashboards before KPI definitions were signed off. Two weeks before go-live, finance challenged the revenue definition, and we had to rework the model."
- **Impact:** **[a delay of X weeks, rework, a strained relationship]**.
- **What I did:** owned it with the client, re-planned, and delivered **[outcome]**.
- **What I do differently now:** a KPI sign-off is a gate before build. No sign-off, no dashboard. This later helped on ITC, where I created the KPI dictionary first.

---

## 12. Which of your dashboards are still used, and which died? Why?

**Still used:** the ones tied to a **recurring decision or meeting**, like **[the Dell campaign performance / FMG ARR review]**. They have a clear owner and a rhythm.

**Died:** **[e.g., an exploratory deep-dive dashboard]** built for a one-time question. Once the question was answered, nobody needed it.

**What I learned:** before building, I ask "which meeting or decision will this be used in, and who owns it?" If there's no answer, it may be a one-off analysis, not a dashboard. I also track usage metrics after go-live and retire unused reports.
