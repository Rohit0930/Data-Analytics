# 04. Team Leadership and People Management: Model Answers

Your resume doesn't state a team size, so expect probing here. Be honest: informal leadership is fine if you describe it clearly. Text in **[brackets]** needs your real detail.

---

## 1. ★ Have you led a team? How many people, and what authority?

Be precise and honest. Example:

"I don't have formal people-management responsibility yet, meaning no appraisals or hiring decisions. But on **[FMG / Xiaomi]**, I lead the delivery of **[2–4]** analysts. I break the work into tasks, assign it, review their SQL, DAX and dashboards before anything goes to the client, and I'm the escalation point for technical issues. I also onboard new joiners onto the account. Formal people management is the step I'm looking for in this role."

> **Tip:** Overclaiming here gets caught in the follow-ups. Clear and honest scores higher.

---

## 2. ★ How do you delegate? Give an example where it went wrong.

**How I delegate:**
1. Match the task to the person's level plus a small stretch.
2. Explain the *why* and the expected output, not just the task.
3. Agree on a checkpoint early, not only at the end.
4. Review and give feedback, then gradually reduce the review.

**When it went wrong:** **[Template]** "I gave a junior analyst a DAX measure for **[YoY revenue]** with only a short brief. I checked only at the end, and the logic used calendar year instead of fiscal year. We caught it in my review, but it cost two days of rework close to delivery. Now I add a midpoint check and give a sample expected output with the brief."

---

## 3. ★ A team member is consistently underperforming. What do you do?

1. **Check my side first.** Were expectations clear? Do they have the skills and context?
2. **Private, specific conversation:** "In the last two deliverables, X and Y had errors. What's getting in the way?" Listen. There could be a skill gap, workload, or a personal issue.
3. **Agree on a plan:** specific goals, support (pairing, training), and a review date in 2–4 weeks.
4. **Follow up and recognize improvement.**
5. **If nothing changes:** document it and involve my manager or HR. That's fair to the person and the team.

The key is to address it early. Waiting makes it harder for everyone.

---

## 4. How do you review a junior's SQL, DAX or dashboard?

**SQL / pipeline:**
- Correct grain and joins (no duplicates from many-to-many joins)
- Row counts and totals reconciled against the source
- Rerun-safe (no duplicates if it runs twice)
- Readability and comments

**DAX / model:**
- Measure logic tested against a known number
- Filter context behavior (totals, slicers)
- Performance: no unnecessary calculated columns

**Dashboard:**
- Does it answer the stated question in 5 seconds?
- Consistent definitions and labels, correct number formats
- Works with RLS for different users

I explain *why* something should change, so they learn the principle, not just the fix.

---

## 5. Tell me about someone you mentored.

**[Template:]**

- **Who:** A junior analyst who joined **[the FMG / Dell]** team with SQL basics but no Power BI modeling experience.
- **What I did:** Paired with them on the first model, explained star schema and grain using our real data, then gave them progressively larger pieces: a measure, then a page, then a full report with my review.
- **Result:** In **[3 months]**, they owned **[a full dashboard / the monthly refresh]** independently, and **[were appreciated by the client / promoted]**.
- **What I learned:** teaching made me clearer in my own explanations.

---

## 6. Two team members are in conflict over approach or credit. How do you handle it?

**Approach conflict:** bring both together, make the decision criteria explicit (performance, maintainability, deadline), and pick based on data. If it's a close call, I decide and explain why, so it's not personal.

**Credit conflict:** talk to each privately first, then make contributions visible: in status reports and client presentations, I name who did what. Credit conflicts often come from invisible work, so I fix the visibility.

---

## 7. How do you keep a team motivated on repetitive work?

1. **Automate it.** Repetitive work is usually a sign it should be automated. That's how the 40% reporting-time reduction started.
2. **Rotate** routine tasks so no one is stuck on them.
3. **Connect work to impact:** share when a report led to a business decision.
4. **Give growth work alongside:** e.g., let the person who runs the monthly reconciliation design its automation.

---

## 8. A strong performer wants to leave. How do you respond?

1. **Have an honest conversation:** what's driving it? Growth, money, work type, manager?
2. **If I can address it** (new responsibilities, a different project, a promotion case), act quickly and concretely, not with vague promises.
3. **If I can't**, support them professionally and ensure a good handover. People who leave well often come back or refer others.

**Prevention:** regular career conversations, so this isn't the first time we talk about their goals.

---

## 9. How do you onboard a new analyst onto a complex client like Dell or FMG?

- **Week 1:** business context first: the client's model, key KPIs (e.g., ARR, NRR, churn), stakeholders. Then a walkthrough of the data model and pipelines.
- **Week 2:** a small, real task with close review, such as a new measure or a data check.
- **Weeks 3–4:** own a piece of a deliverable; join a client call.
- **Supporting material:** a KPI dictionary, data dictionary, pipeline docs and a "known issues" list.

Goal: productive in 2 weeks, independent on routine work in 4–6.

---

## 10. How do you balance hands-on work with coaching?

My rule: I stay hands-on in **design and review**: the data model, KPI logic and anything finance-critical. I delegate **build** work with checkpoints.

Under deadline pressure, my instinct is to do it myself. I've learned that it creates a bottleneck. Now I take the risky or novel pieces myself and give well-defined pieces to others. As the team grows, my share of hands-on work should shrink.

---

## 11. Best Team Award (2022-23): what did you contribute beyond your own tasks?

**[Fill in specifics. Possible angles:]**
- Built reusable pipeline or reporting templates the team used across clients.
- Helped teammates unblock technical issues in Airflow, SQL or Power BI.
- Took on extra delivery during **[a crunch period]**.
- Contributed to the Dell work that earned client recognition.

---

## 12. How do you give tough feedback? Give an example.

I use **situation, behavior, impact, ask**, privately and soon after the event.

**Example:** "In yesterday's client call **(situation)**, you shared numbers that hadn't been validated **(behavior)**. The client noticed a mismatch, and we had to walk it back, which hurts our credibility **(impact)**. Going forward, let's agree that numbers shared with the client go through a check first. How can I help make that easy? **(ask)**"

Then I follow up to recognize when it improves.

---

## 13. How would you build a BI team from scratch?

**Hiring order:**
1. **Analytics engineer / data engineer:** a reliable pipeline and model come first.
2. **BI developer / analyst:** dashboards and semantic models.
3. **Business analyst:** requirements and stakeholder liaison.
4. Later: a data quality / governance owner, and ML/advanced analytics if needed.

**Skills I look for:** strong SQL, data modeling, business curiosity and communication. Tools can be taught.

**Ways of working:** a KPI dictionary, code review, version control, a shared semantic model, and a clear intake process for requests.

---

## 14. How do you set and measure goals for analysts?

A mix of:
- **Delivery:** on-time, quality deliverables (few rework cycles, no client-found errors).
- **Stakeholder impact:** feedback from the people they serve.
- **Growth:** one skill goal per quarter (e.g., DAX optimization, Fabric).
- **Contribution:** automation, documentation or helping others.

Goals are reviewed monthly in 1:1s, not only at appraisal time.
