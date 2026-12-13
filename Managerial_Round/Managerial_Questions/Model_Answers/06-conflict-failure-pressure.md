# 06. Conflict, Failure and Pressure: Model Answers

Use real failures with a real cost. Own your part, never blame the client or a teammate, and end on what you changed. Text in **[brackets]** needs your real detail.

---

## 1. ★ Your biggest mistake at work. What did it cost, and what did you change?

**[Pick a real one. A strong structure:]**

- **Mistake:** "On **[project]**, I changed the logic of **[a KPI / a pipeline join]** to fix one report and didn't check which other reports used it. Two dashboards showed different **[revenue]** numbers for **[a week]**."
- **Cost:** A stakeholder noticed it before we did, and we lost some trust. We spent **[2 days]** on reconciliation and fixes.
- **What I did:** I told the stakeholder immediately, explained the cause, fixed both reports and confirmed corrected numbers.
- **What I changed:**
  1. Shared logic now lives in one place (SQL view or shared semantic model), not copied into each report.
  2. Before changing shared logic, I check what depends on it.
  3. Automated reconciliation checks compare key totals across reports.

> **Tip:** The size of the mistake matters less than the quality of the fix.

---

## 2. ★ Have you ever published a wrong number to a client or leadership?

**[If yes, answer honestly with the structure above. If not exactly, use a near-miss:]**

"Once, **[a refresh pulled incomplete source data]**, and a dashboard showed revenue down **[30%]**. A stakeholder flagged it before their review. I immediately sent a note saying the number was incorrect and to use last week's figures, found that the source extract had finished partially, reran the load and confirmed the correct number within **[hours]**.

After that, I added a **volume check**: if today's row count drops sharply versus the usual pattern, the pipeline stops and alerts us instead of publishing."

---

## 3. ★ A disagreement with your manager. How was it resolved?

**[Template:]**

- **Disagreement:** My manager wanted to **[deliver all dashboards together at the end]**. I believed we should **[release the core report first and iterate]**, because the client's requirements were still unclear.
- **How I handled it:** privately, with reasons and evidence: "On **[previous project]**, a late single delivery caused major rework."
- **Resolution:** **[We agreed on a middle path: a preview of the core report to key users, with the full launch as planned.]**
- **If they had disagreed:** I'd commit fully to their decision. Disagree, then commit.
- **Learning:** bring data, propose options, respect who makes the call.

---

## 4. A time you failed to meet a commitment.

**[Template:]**

- "I committed to **[deliver an automated reconciliation by month-end]**. I underestimated the effort to match records between two systems without a common key, and missed the date by **[a week]**."
- **What I did:** told the stakeholder **[X days]** before the deadline, delivered the manual reconciliation for that month so they weren't blocked, and finished the automation the following week.
- **Learning:** new data sources get a discovery step before I commit to a date.

---

## 5. Your most stressful project. How did you cope, and protect the team?

**[e.g., the Bihar election survey: politically important, a fixed timeline, 500–600 variables, Hindi data.]**

- **Coping:** I broke the work into a daily plan and focused on what the decision-makers needed first. Clear priorities reduce stress more than long hours.
- **Protecting the team:** I took on stakeholder pressure myself, filtered changing requests, and made sure the team had clear tasks instead of shifting ones. **[If relevant: we worked extra hours in the final week, and I made sure they had time off after.]**
- **Result:** delivered **[on time]**, with reports at Panchayat, constituency and state level.

---

## 6. Working with incomplete or messy data under a deadline.

**Bihar survey example:**
- **Problem:** responses in Hindi, inconsistent categories, missing values across 500–600 variables.
- **Approach:**
  1. Prioritized the variables needed for the key decisions.
  2. Built a translation and standardization mapping, using Python and Google Sheets, so the same answer always mapped to the same category.
  3. Documented assumptions and data limitations (like small samples at Panchayat level) and showed them in reports.
- **Result:** decision-ready reports on time, with clear caveats.
- **Principle:** be transparent about data quality. Don't hide it behind a polished chart.

---

## 7. A time you were wrong about an assumption.

**[Template:]**

"On **[the FMG ARR work]**, I assumed that a customer who stopped paying for a month had churned. Finance pointed out that some customers paused and returned, often due to billing timing. Treating them as churn overstated churn and then double-counted them as new customers.

I worked with finance to add a **reactivation** rule and a grace period. Churn numbers matched their view after that. Since then, I validate business-rule assumptions with the business owner before I build them in."

---

## 8. A peer from another team keeps missing handoffs that block your work.

1. **Talk directly first**, not via escalation: "The **[source extract]** has been late 3 times this month, and it delays the finance report. What's making it hard?" They may have their own constraints.
2. **Agree on something concrete:** a time, a format, an alert when they're delayed.
3. **Reduce dependency** where possible: e.g., detect late data automatically and notify both teams.
4. **Escalate only if it continues**, with facts, framed as a process problem, not a personal one.

---

## 9. A time you received critical feedback. How did you respond?

**[Template:]**

- **Feedback:** "My manager told me that my client presentations were too detailed. I explained the data and method, while leadership wanted the conclusion first."
- **Response:** I didn't defend it. I asked for an example and watched how my manager presented.
- **Change:** I now start with the answer and the recommendation in the first slide or minute, and keep the method as backup.
- **Result:** **[Shorter meetings, better questions from leadership; the FMG executive reviews.]**

---

## 10. Speed vs. accuracy: what did you choose and why?

It depends on the cost of being wrong.

- **Finance or leadership-facing numbers:** accuracy wins. At Xiaomi, reconciliation had to be exact, so I'd rather deliver late than deliver wrong.
- **Exploratory or directional analysis:** speed wins, with clear caveats. "This is an early read with about 90% of the data. Final numbers on Friday."

**Example:** **[A leader needed a quick campaign view for a meeting in 2 hours. I gave directional numbers, clearly labeled as preliminary, and followed up with validated numbers the next day.]**

The key is to be explicit about which one you're giving.
