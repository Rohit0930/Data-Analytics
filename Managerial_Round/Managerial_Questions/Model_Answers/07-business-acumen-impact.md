# 07. Business Acumen and Impact: Model Answers

Translate your work into money, time or decisions, and know the KPIs behind your dashboards cold. Text in **[brackets]** needs your real detail.

---

## 1. ★ How do you measure the ROI of a dashboard or analytics project?

Three types of value:

1. **Time saved (easiest to measure):** hours of manual work removed × cost per hour. Example: the 40% reporting-time reduction.
2. **Better decisions (most valuable, harder to prove):** a decision the data enabled, such as shifting campaign budget to better-performing channels, or targeting at-risk customers to reduce churn. Measure it by the outcome of that action.
3. **Risk reduced:** fewer errors in finance reporting, faster close, fewer reconciliation breaks (Xiaomi).

**Cost side:** build effort, licenses, infrastructure, maintenance.

I agree on success measures with the stakeholder **before** building, so ROI isn't argued afterwards.

---

## 2. ★ Explain ARR, NRR and GRR to a CFO in two minutes.

- **ARR (Annual Recurring Revenue):** the yearly value of active subscriptions. It's the size of the recurring business.
- **GRR (Gross Revenue Retention):** of the revenue we had from existing customers a year ago, how much we kept, counting **only losses** (churn and downgrades). It can't exceed 100%. It measures how well we keep what we have.
- **NRR (Net Revenue Retention):** the same starting customers, but **including expansion** (upsell and cross-sell). It can exceed 100%.

**Why NRR above 100% matters:** existing customers grow faster than we lose revenue. The business grows even with zero new customers, and growth is more efficient because expanding existing accounts is cheaper than acquiring new ones.

**Formulas:**
- GRR = (Starting ARR − Churn − Downsell) / Starting ARR
- NRR = (Starting ARR − Churn − Downsell + Upsell + Cross-sell) / Starting ARR

In the FMG Snowball, the bridge goes: BOP → + New → + Upsell → + Cross-sell → − Downsell → − Churn → EOP.

---

## 3. ★ An insight from your analysis that changed a business decision.

**[Pick a real one. Possible sources:]**

- **FMG:** "Cohort analysis showed churn concentrated in **[customers under 12 months / a revenue bucket / a platform]**. Leadership started **[an onboarding / retention program]** for that segment."
- **Dell:** "Segmentation showed **[Unmanaged partners with high revenue potential]** weren't being targeted. Sales launched tier-specific campaigns for them."
- **Hummel:** "Analysis showed **[slow-moving products with high inventory / high return rates in a category]**, which informed **[discounting / purchase planning]**."

Structure: **what I saw → why it mattered → what they did → the result.**

---

## 4. Which KPIs would you track for a SaaS business, FMCG brand and retailer?

**SaaS (FMG):** ARR, net new ARR, NRR, GRR, logo churn, revenue churn, ARPA, CAC and payback, LTV/CAC, expansion rate.

**FMCG (ITC):** sales volume and value, market share (Nielsen), distribution (numeric/weighted), marketing ROI, sales uplift, spend efficiency, trade spend, channel contribution.

**Retail (Hummel):** revenue, margin, sell-through, inventory turns / days of inventory, return rate, backlog, discount depth, sales per store/SKU, slow-moving stock.

---

## 5. Executive vs. operational dashboard: which metrics go where?

| | Executive | Operational |
|---|---|---|
| Question | "Are we on track, and where do I intervene?" | "What do I need to fix today?" |
| Metrics | 5–8 outcome KPIs vs. target and trend | Detailed, actionable drivers |
| Grain | Monthly/quarterly, company/region | Daily, account/SKU/campaign level |
| Design | One screen, exceptions highlighted | Filters, drill-down, lists |
| Example | FMG ARR bridge, NRR, churn | Accounts at churn risk this week |

The rule: an executive should understand the business status in 30 seconds.

---

## 6. A request for a vanity metric that doesn't drive decisions.

I ask: "If this number goes up or down, what would you do differently?"

- If there's a real action, it's not vanity. I include it.
- If not, I suggest a metric closer to the outcome. For example, instead of total impressions, show cost per qualified lead or conversion rate.
- If they still want it, I add it as a secondary metric, not the headline.

---

## 7. What makes a dashboard succeed or fail?

**Succeeds:**
- Tied to a recurring decision or meeting
- Trusted numbers that match finance
- Fast (under a few seconds) and simple
- A clear owner

**Fails:**
- Built for "visibility" with no decision behind it
- Numbers that don't reconcile, so users go back to Excel
- Too many visuals, slow, confusing
- Nobody owns it, so it goes stale

---

## 8. Explaining MMM results to a CMO who doubts them.

1. **Start with what they know:** "Your team sees TV drive sales spikes. The model quantifies how much, after removing seasonality, pricing and distribution effects."
2. **Show validation:** the model's predicted sales vs. actual sales over time.
3. **Show results as decisions:** ROI by channel, where spend is saturated, and what shifting **[10%]** of budget would do.
4. **Be honest about limits:** MMM gives directional, aggregate answers, not campaign-level precision. Suggest a test (e.g., a regional experiment) to confirm a key finding.

Doubt is reasonable. Respond with evidence and a way to test it, not with defending the model.

---

## 9. How do you think about cost: Power BI Pro vs. Fabric capacity, build vs. buy?

**Licensing (check current Microsoft pricing before an interview):**
- **Pro:** per user. Fine for small teams with moderate data.
- **PPU:** per user, with larger models and more refreshes. Good for a small group of heavy users.
- **Fabric / Premium capacity:** a fixed capacity cost. Free viewers (at qualifying capacity sizes), large models, and data engineering in one platform. Pays off with many viewers or heavy data workloads.

**Decision drivers:** number of viewers vs. creators, data size, refresh needs, whether you also need data engineering.

**Build vs. buy:** buy for commodity needs (connectors, standard tools); build where the logic is unique to the business, such as ARR movement rules or segmentation.

---

## 10. Where will GenAI change BI teams in the next two years?

- **Faster first drafts:** commentary, SQL, DAX and documentation. I've seen the time savings in my own work.
- **Natural-language querying** for business users, which only works on a clean, well-defined semantic model.
- **Shift in the analyst's role:** less report building, more defining metrics, validating, and advising.

**The risk:** confident but wrong numbers. So the semantic layer, KPI definitions and governance become *more* important, not less. Teams with a solid data foundation will benefit most.

---

## 11. Three months at a new client, no instructions. What do you look at first?

1. **Weeks 1–2: understand the business.** Meet key stakeholders. What decisions do they make, and where do they lack data or trust it least?
2. **Weeks 2–4: audit the current state.** Existing reports, usage, data sources, conflicting definitions, manual processes.
3. **Month 2: quick wins.** Fix the most painful report or automate a manual process to build trust.
4. **Month 3: a roadmap.** A prioritized plan: KPI dictionary, data model cleanup, platform improvements, ranked by impact.

The goal in 3 months: trusted numbers on the most important metrics and an agreed plan.
