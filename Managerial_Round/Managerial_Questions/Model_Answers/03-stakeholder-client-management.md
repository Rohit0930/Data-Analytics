# 03. Stakeholder and Client Management: Model Answers

The core message: you can say no, explain clearly and keep the relationship strong. Text in **[brackets]** needs your real detail.

---

## 1. ★ Tell me about a difficult stakeholder. How did you handle it?

**[Use a real example. Template:]**

- **Situation:** On **[project]**, a **[finance/sales head]** challenged every number in our reports and escalated issues to my manager instead of raising them with me.
- **What I understood:** The real issue was trust. Earlier, a different vendor's report had given them a wrong number in front of their leadership.
- **Action:**
  1. I set up a short weekly call so concerns came to me directly.
  2. I reconciled our key numbers against their own Excel and walked them through every difference.
  3. I gave them a validation view where they could see the source records behind each KPI.
- **Result:** Escalations stopped, and **[they became the person who championed the dashboard internally]**.
- **Learning:** A "difficult" stakeholder is usually a stakeholder with an unmet need, most often confidence.

---

## 2. ★ "Your number doesn't match Finance's Excel," said in front of their VP. What do you do?

**In the meeting:**
- Stay calm and don't argue or guess. "Thanks for flagging. Let me confirm the definitions behind both numbers, and I'll come back with a reconciliation by **[time]**."
- If the numbers feed a decision being made right now, say clearly which number to use until it's resolved.

**After the meeting:**
1. Compare definitions first. Most mismatches are filters, date cut-offs, currency or which revenue type is counted, not bugs.
2. Reconcile line by line and document the difference.
3. If it's our error: fix it, tell the stakeholder exactly what changed, and check if other reports are affected.
4. If it's a definition difference: agree with the owner which definition is official and label it on the dashboard.

**Prevention:** a KPI dictionary and a reconciliation check against finance totals in the pipeline. I did this for Xiaomi.

---

## 3. ★ How do you handle a client who keeps changing requirements?

First, I separate **real learning** from **churn**. Some changes are healthy: the client sees a first version and understands their need better.

1. **Short cycles:** show a working version early, so changes happen in week 1, not week 6.
2. **Make impact visible:** "We can add this. It moves delivery by 3 days, or we swap it for X." The client chooses; I don't silently absorb it.
3. **A change log:** every change is noted with the requester and impact.
4. **Find the root cause:** if changes keep coming, the decision-maker may not be in the room. I ask to include them.

**Example:** **[On project X, I froze scope per sprint and kept a backlog for new requests, which stopped mid-sprint changes without saying no.]**

---

## 4. How do you turn "we need a dashboard" into clear requirements?

I ask questions in this order:
1. **Decision:** "What decision will you make with this? What happens if the number goes up or down?"
2. **Users:** who looks at it, how often, and in which meeting?
3. **KPIs:** which 5–8 numbers matter most, and exactly how is each defined?
4. **Slices:** by region, product, channel, time?
5. **Freshness and accuracy:** daily, monthly? Must it match finance exactly?
6. **Access:** who should see what?

Then I write a one-page requirements note, or a quick mockup, and get sign-off before building. On ITC, this became the 30+ KPI dictionary.

**Short spoken version (45–60 seconds):** "First I clarify the business problem and the decision the dashboard should support. Next, I agree the success metrics and KPI definitions. Then I review the data sources and flag any gaps. After that I share a wireframe, test a prototype on sample data, and start building once the stakeholder signs off."

---

## 5. Tell me about a time you pushed back on a senior stakeholder.

**[Template example:]**

- **Situation:** A **[senior leader]** asked for a real-time campaign dashboard.
- **Pushback:** I asked who would act on the data within minutes. Campaign decisions were made weekly. Real time would have meant much higher cost and complexity, and less stable numbers.
- **How I said it:** "I can build real time, but here is what it costs and what you'd gain. A daily refresh gives you the same decisions at a fraction of the effort. Can we start there and revisit if a real-time need appears?"
- **Result:** They agreed on **[daily/hourly]** refresh. **[Delivered faster / saved cost.]**
- **Learning:** Push back with options and trade-offs, not with "no."

---

## 6. Sales and Finance want conflicting definitions of revenue. How do you resolve it?

1. **Understand both.** Usually both are valid for their purpose. Sales wants booked revenue to track performance; Finance wants recognized revenue for accounting.
2. **Don't arbitrate personally.** I take it to the business owner who has authority, often finance or a common leader.
3. **Name them differently:** "Booked Revenue" and "Recognized Revenue," each clearly defined, instead of two numbers both called "Revenue."
4. **Document it** in the KPI dictionary, with an owner.

This kind of definition work was central to the Dell single source of truth and the ITC KPI framework.

**Follow-up: what if they still disagree?** "I'd show both calculations side by side, with the rules, the sources and how each one affects decisions. If both are valid, we keep two clearly named metrics. If the business needs one, I take my recommendation to the metric owner for the final decision, document it and get sign-off before publishing. I never pick the version just because it looks better."

---

## 7. How do you explain a delay or data issue to a non-technical leader?

I use a simple structure: **impact, cause, plan, ask.**

"The **[report]** will be 2 days late. The source system changed a field format, so the data didn't load correctly. We've fixed the load and are re-validating the numbers. You'll have it by Thursday. Until then, please use last week's figures, which are unaffected."

I avoid jargon, I tell them early (not on the due date), and I always give a new date I'm confident in.

---

## 8. How do you drive adoption after go-live? How do you know it's used?

**Before launch:** involve key users in design and UAT so they feel ownership.

**At launch:** a short walkthrough session, a one-page guide, and linking the dashboard to the meeting where it's used.

**After launch:**
- Track **usage metrics** in Power BI (views, unique users) weekly for the first month.
- Follow up with users who aren't using it to learn why.
- Retire old Excel versions so there's one source.

**Signal of success:** the dashboard is shown in the leadership meeting, and people ask questions *about the business*, not about the numbers.

---

## 9. A client asks for something you think is the wrong solution. Do you build it?

I raise my concern once, clearly, with reasons and an alternative. Then it's their decision.

"I can build this as asked. My concern is **[e.g., a 40-tab flat Excel export will be hard to maintain and slow]**. An alternative is **[a filtered Power BI view with export]**. Which do you prefer?"

If they still want their version and it's not harmful or misleading, I build it well. I document the decision. If it's misleading or breaks data governance, I escalate rather than build.

---

## 10. How do you manage stakeholders across time zones (e.g., Dell EMEA)?

- **Fixed overlap slots:** a regular call in the overlapping window, usually my afternoon / their morning.
- **Written updates:** a short weekly status email so nobody depends on a call.
- **Async by default:** clear tickets and documentation so work moves without meetings.
- **Plan handoffs:** schedule refreshes and deliveries so data is ready at the start of their day.

---

## 11. Tell me about a time you delivered bad news to a client.

**[Template:]**

- **Situation:** During **[project]**, we found that **[a data source had missing records for 3 weeks / the timeline wouldn't hold]**.
- **Action:** I told the client the same day I confirmed it, not at the deadline. I explained the impact, what we were doing, and gave a realistic new date. I came with a mitigation: **[partial delivery / a workaround]**.
- **Result:** The client appreciated the early warning, and **[the relationship held / we got an extension]**.
- **Learning:** Bad news gets worse with age. Early and with a plan is always better.

---

## 12. How do you build credibility with a new client in the first 30 days?

1. **Learn the business before the data:** their KPIs, what leadership worries about, and how they make decisions.
2. **Deliver a quick, visible win** in the first 2–3 weeks: fix a broken report or automate a painful manual task.
3. **Be precise about commitments:** small promises, always kept.
4. **Ask good questions:** smart questions build more credibility early than fast answers.
5. **Show you understand their numbers:** reconcile one key figure against their own reports.
