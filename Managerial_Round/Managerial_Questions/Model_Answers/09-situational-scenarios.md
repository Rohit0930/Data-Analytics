# 09. Situational Scenarios ("What would you do if…"): Model Answers

Answer every scenario in three parts: **immediate action → who you tell, and when → how you prevent it happening again.**

---

## 1. ★ A KPI on a live executive dashboard has been wrong for two weeks, and decisions were made on it.

**Immediate (same day):**
- Confirm the error and its size. Which KPI, which period, how far off?
- Put a visible note on the dashboard, or pause the affected visual, so no more decisions use it.

**Tell (same day, before fixing everything):**
- My manager first, then the business owner: what was wrong, the correct values (or a range if not final yet), and which decisions might be affected.
- Let the business decide whether any decision needs revisiting. That's their call, not mine.

**Fix:**
- Correct the logic, reprocess the two weeks, reconcile against the source, and confirm the new numbers in writing.

**Prevent:**
- Root-cause note: why didn't our checks catch it?
- Add a check, e.g., reconciliation against finance totals, or alerts on sudden KPI swings.

The principle: hiding or quietly fixing it destroys trust far more than the error itself.

---

## 2. ★ The client's VP asks you to bypass your manager and deliver something outside scope.

- **Don't refuse, don't secretly agree.** "Thank you, happy to help with that. Let me check how it fits with our current plan, and I'll come back today with what's possible."
- **Inform my manager immediately** with the request and my estimate of the impact.
- **Go back to the VP with options** agreed with my manager: add it to scope with a timeline, swap it for something, or treat it as a change request.

This respects the VP, protects my manager's ability to manage the account, and avoids surprises in delivery or billing. If it's tiny (minutes of work), I'd still mention it to my manager afterwards.

---

## 3. ★ You inherit 20 dashboards nobody maintains. First 30 days?

**Week 1: inventory.**
- List all 20: owner, users, usage (Power BI usage metrics), data sources, refresh status, known issues.

**Week 2: talk to users.**
- Which ones are used in real decisions? Which numbers do they distrust?

**Week 3: triage into three groups.**
- **Keep and fix:** high usage, business-critical.
- **Merge:** overlapping reports with the same KPIs defined differently.
- **Retire:** no usage in **[60–90]** days. Announce the plan first and archive, don't delete.

**Week 4: plan and quick wins.**
- Fix the top 2–3 critical issues (e.g., failing refreshes).
- Propose a roadmap: a shared semantic model, a KPI dictionary, owners for each report.

Usually 20 dashboards becomes 6–8 trusted ones.

---

## 4. A junior on your team made a mistake the client hasn't noticed yet.

- **Fix it and tell the client proactively.** The client will find it eventually, and finding it themselves damages trust much more.
- **The message to the client:** what was wrong, the corrected numbers, and what we've changed so it doesn't recur. I deliver it as the owner. I don't name the junior to the client; the team owns it.
- **With the junior:** privately, as a learning moment, not blame. Walk through why it happened and what check would have caught it.
- **Process fix:** add that check to our review list.

---

## 5. A client asks you to show numbers in a way that's technically true but misleading.

Example: cutting a chart axis to exaggerate growth, or excluding a bad region without saying so.

- **Understand why first.** Often they have a legitimate point to make, just poorly.
- **Offer an honest alternative** that still makes their point: "We can highlight growth in the core regions, and label clearly that region X is excluded and why."
- **Explain the risk:** if their leadership discovers it, it damages *their* credibility, not just ours.
- **If they insist on something truly misleading,** I'd decline and escalate to my manager. Data integrity is non-negotiable for an analyst.

---

## 6. Asked to deliver in 1 week what you estimate takes 3.

1. **Understand the driver:** why one week? A board meeting? Which part is really needed by then?
2. **Offer options:**
   - **Reduce scope:** deliver the 2–3 KPIs needed for the meeting in one week; the rest later.
   - **Add people:** if parallel work is possible (pipelines and report pages).
   - **Interim solution:** a validated manual or Excel version for the meeting while the automated version is built.
3. **Be explicit about what not to cut:** validation. A fast but wrong number is worse than nothing.
4. **Agree in writing** on what will be delivered when.

---

## 7. A stakeholder requests data they shouldn't see.

- **Check the policy and the reason.** Maybe they need a summarized view, not the raw data.
- **Don't share it on my own authority**, even if they're senior.
- **Route it to the data owner** for approval: "I'll need **[the finance head / the data owner]** to approve access to other regions' revenue."
- **Offer alternatives:** aggregated data, masked PII, or their own region only.

Security in Power BI should enforce this through RLS, so it isn't a matter of individual judgment each time.

---

## 8. Leadership wants to replace your Power BI reports with a tool you think is wrong.

- **Understand their reasons first.** Cost, a group-wide standard, a feature gap? There may be good reasons I'm not aware of.
- **Make my case with facts, once:** migration effort, user retraining, feature comparison against our actual needs, cost over 3 years.
- **Propose a fair test:** pilot one report in the new tool and compare.
- **If they decide to switch:** commit fully and make the migration succeed. My job is to give the best input, not to win the argument.

---

## 9. Your best analyst is burning out before a big deadline.

- **Talk to them now**, privately. Acknowledge it and ask what would help most.
- **Redistribute work:** move some tasks to others, or take some myself.
- **Reduce scope** with the stakeholder if needed. Protecting the person matters more than one extra page.
- **After the deadline:** time off, and a look at why the load concentrated on one person (single point of knowledge, poor planning).
- **Longer term:** cross-train so the team doesn't depend on one person.

---

## 10. Two clients need you on the same day for critical deliveries.

1. **Assess both:** which has the harder deadline or bigger business impact (e.g., a board meeting vs. an internal review)?
2. **Prepare in advance:** finish what I can for both earlier, so on the day only the presentation or final check remains.
3. **Delegate:** a trusted team member covers one, with preparation from me and me available on call.
4. **Tell my manager early** so they can help with cover or reschedule.
5. **Be transparent with clients** if a time shift is needed. Early notice is usually accepted.

---

## 11. Users love the GenAI commentary, but it contains a wrong number.

- **Immediately:** correct the commentary and tell its readers which number was wrong.
- **Root cause:** did the model compute or invent the number, or was the input wrong?
- **Fix the design:**
  - The model must never calculate. All numbers come from validated SQL/DAX outputs.
  - Add an automatic check that every number in the generated text matches an input value; block it otherwise.
  - Keep a human review before publishing.
- **Positive signal:** users love it, so it's valuable. The answer is to make it safe, not to remove it.
