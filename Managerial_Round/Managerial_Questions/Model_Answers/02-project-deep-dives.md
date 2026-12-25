# 02. Project Deep Dives: Model Answers

Managers probe the business side: who used it, what changed, and what *you* decided. Text in **[brackets]** needs your real detail.

---

## 1. ★ Pick the project you're proudest of. What decision did your work change?

**Answer:** [Dell story, Q1](../My_Stories/my-stories-1-dell.md). If they want a second project, use [FMG story, Q1](../My_Stories/my-stories-2-fmg.md).

---

## 2. ★ "Reduced reporting time by 40%." 40% of what? How did you measure it?

"That's from a reconciliation project for a client's finance team. By hand, each reconciliation took them about five working days. They took one file from the partner and one from their own database, ran VLOOKUPs, and compared the two using different filters and aggregations.

I automated the matching in Python. The script takes both datasets as input, applies the same filters and aggregations, and shows which values are missing or don't match.

The first time, it took three days, including building the code. Two days saved out of five is the 40%. After that the code was ready, so each repeat run took one to two hours."

**If they ask "why claim only 40%?":** "Because that's the saving on the first delivery, with the build time included. On repeat runs the saving is much bigger."

> **Tip:** Don't name the client here; say "a reconciliation project".

---

## 3. ★ Dell: how did you get 5 regions to agree on one definition of a lead or campaign?

**Answer:** [Dell story, Q2](../My_Stories/my-stories-1-dell.md).

---

## 4. ★ Dell segmentation got client recognition. What did they value, and what was your role?

**What the client valued:** Partners were being treated the same regardless of value. The segmentation classified EMEA partners into Managed, Unmanaged and Metal tiers using business rules and revenue across CSG, Storage and Server. That let sales run **tier-specific campaigns and communication**, which the client could act on immediately.

**My role:** **[Be precise: e.g., I translated the business rules into SQL logic, built the Airflow pipeline that refreshed tiers, and built the 6+ Power BI dashboards tracking partner conversion, campaign ROI and segment performance.]**

**The team's role:** **[e.g., the lead owned the client relationship and rule design discussions.]**

> **Tip:** Managers check whether you separate "I" from "we." Being precise here builds trust.

---

## 5. FMG ARR Snowball: who used it, and what decision did it enable?

**Answer:** [FMG story, Q1 and Q11](../My_Stories/my-stories-2-fmg.md).

---

## 6. Xiaomi: how did you earn finance's trust in your numbers?

**Answer:** [Reconciliation story, Q1 and Q11](../My_Stories/my-stories-3-xiaomi.md).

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
