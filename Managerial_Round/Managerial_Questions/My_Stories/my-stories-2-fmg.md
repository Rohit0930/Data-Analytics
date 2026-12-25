# My Answers: Questions and Answers

# Story 2: FMG ARR Snowball and Cross-Sell Dashboards

---

## Q1: Tell me about a project where your work helped leadership understand the business.

**Key line:** "I built FMG's ARR dashboards, and they showed that customers usually downsell before they churn, so leaders now treat downsell as an early warning."

**Model answer:**
"I built FMG's ARR dashboards, and they showed that customers usually downsell before they churn, so regional leaders now treat downsell as an early warning.

FMG is a marketing technology company that gives financial advisors and insurance professionals a platform for websites and campaign management. Its regional leaders in Canada wanted to see what was driving ARR each month. A senior colleague gathered the requirements, and I owned the build.

I turned the monthly revenue data into a star schema, wrote the DAX for ARR, NRR, GRR, ARPA, churn and year-on-year change, and built a waterfall from opening to closing ARR. Then I built a second dashboard on cross-sell: how many customers expand, how fast, and how expansion and churn change with customer tenure.

Regional heads use it to see where revenue is leaking, through churn or downsell, and where it's growing, and to decide which movement to focus on next."

**Slip on 13 Dec:** opened with the company background, not the result; tripped on "wrote the DAX". Practise that line alone once.

---

## Q2: What was your role, and what was your colleague's?

"My senior colleague gathered the requirements and KPIs from the client. I owned everything after that: the data model, all the DAX measures, both dashboards, and delivering them to the client."

---

## Q3: Walk me through your data model.

"It's a star schema. The fact table holds monthly ARR per customer per product, with columns for opening ARR, new, upsell, cross-sell, downsell, churn, renewal and closing ARR. The dimensions are customer, with region and market category; product, with brand, brand group and platform; date, with fiscal year and month; and program. I also added a customer age bucket and a revenue bucket, so leaders could slice everything by customer tenure and size."

---

## Q4: Explain ARR, NRR and GRR.

"ARR is the yearly value of active subscriptions.

GRR, gross revenue retention, is how much of last year's revenue from existing customers we kept, counting only losses: opening ARR minus churn and downsell, divided by opening ARR. It can't go above 100%.

NRR, net revenue retention, uses the same customers but also adds expansion: opening ARR minus churn and downsell, plus upsell and cross-sell, divided by opening ARR. Above 100% means existing customers are growing faster than we're losing revenue."

---

## Q5: How does the ARR waterfall work?

"It starts with opening ARR, adds new, upsell and cross-sell, subtracts downsell and churn, and ends at closing ARR. It shows leaders exactly what moved revenue in a period. It also works as a check: opening ARR plus all movements has to equal closing ARR, so any break in the data shows up immediately."

---

## Q6: What's the difference between upsell and cross-sell?

**Key line:** "Upsell is more of the same product; cross-sell is a different product. Cross-sell matters more because customers using more products are less likely to churn."

**Model answer:**
"Upsell is an existing customer spending more on a product they already have, such as moving from a ₹100 plan to a ₹200 plan, a higher tier or more seats. Cross-sell is the same customer buying a different product they didn't have before, such as product Y on top of product X.

Both are expansion, but cross-sell matters more for retention. A customer who uses more products has more reasons to stay, so they're less likely to churn. That links straight to the downsell insight: losing products is the warning sign, and adding them is the protection."

**Slip on 13 Dec:** examples were clear; missing the retention point ("less likely to churn").

---

## Q7: How did you find that customers downsell before they churn?

"The cross-sell dashboard tracks each customer's first downsell and first churn by customer tenure. Looking at those together, most customers who churned had downsold first. So downsell became an early warning signal, and we put it up front instead of treating it as just another movement."

---

## Q8: How did you measure cross-sell velocity?

**Key line:** "I measured the average days from joining to first expansion, and the share of customers who expanded within 6 months, within 12 months, after 12 months, or never, by cohort year."

**Model answer:**
"I measured the average number of days from a customer joining to their first upsell or cross-sell. I also grouped customers into buckets: expanded within 6 months, within 12 months, after 12 months, or never. I showed this by cohort year, the year the customer joined, so leaders could see whether newer customers were expanding faster than older ones, and when to make an expansion offer."

**Slip on 13 Dec:** described "faster or slower than average" but missed the 6 / 12 / 12+ / never buckets and the cohort year.

---

## Q9: Why did you analyse customers by tenure?

**Key line:** "Because the right action depends on timing: tenure shows when customers are most likely to buy more and when churn risk peaks."

**Model answer:**
"Expansion, downsell and churn change a lot with tenure, so I built a heatmap of each rate by customer age bucket. It showed the expansion sweet spot, the tenure when customers are most likely to buy more, and where churn risk is highest. That tells leaders when to make an expansion offer and when to switch to retention, instead of treating every customer the same."

**Slip on 13 Dec:** answered about loyalty and trust ("long-tenure customers trust us") instead of timing, and used an "80% / 20% priority" split that isn't a real figure. **Never bring in a number you can't back up.** Interviewers ask where it came from.

---

## Q10: How did you make sure executives could read the dashboards quickly?

"The executive page opens with KPI cards for ARR, customers, NRR, GRR, ARPA, churn and retention, each with year-on-year change. I also wrote dynamic DAX text measures for a short executive summary, which updates automatically with the filters. And I added a KPI description page defining every measure, so there was no confusion about what each number meant."

---

## Q11: How did regional heads use the dashboards?

"They used them to see where revenue was being lost, through churn or downsell, and where it was growing, through new customers, upsell and cross-sell, month over month and year over year. That told them which movement to focus on next, for example retention for customers starting to downsell, or expansion for customers at the tenure where they're most likely to buy more."

---

## Q12: The source data already classified the movements. What did you add?

**Key line:** "The classification told us *what* moved. I turned it into *answers*."

**Model answer:**
"The classification told us what moved. I turned it into answers. I built the data model and measures for ARR, NRR, GRR, ARPA and churn by region, product, tenure and revenue size. I added the waterfall, the cross-sell velocity view, the tenure heatmap, and an executive summary written in dynamic DAX that updates with the filters. For example, it tells a regional head in plain words that new ARR is only a small share of growth this quarter. That turned raw monthly rows into something leadership could act on."

**Slip on 13 Dec:** started by explaining why star schemas are fast (not asked) and switched to "we". Don't explain modelling theory unless asked.

---

## Q13: The finance head says your closing ARR doesn't match hers. What do you do first?

**Key line:** "First, I check the waterfall reconciles: opening ARR plus all the movements has to equal closing ARR."

**Model answer:**
"First, I check the waterfall reconciles: opening ARR plus new, upsell and cross-sell, minus downsell and churn, has to equal closing ARR. If it doesn't, the break is in my data, and I find the month or customer where it fails.

If it does reconcile, the gap is in definitions or filters, so I sit with her and compare line by line: the time period, region and product filters, how she defines churn and renewal, and when each dataset was last refreshed. I reconcile to one customer list, fix whichever side is wrong, and write the agreed definition on the KPI description page so it doesn't happen again."

**Slip on 13 Dec:** missed the waterfall check twice (MM1 and S2) before getting it right on the third try. Filters, period and refresh were good. Say "I compare", not "we'll compare".

---

⚠️ **67% figure:** said in MM1 ("67% of downsellers churned") but not in the saved story. Use it only after confirming it's real; if it is, add it to Q1 and Q7 here.

## Practice log

| Date | Attempt | Score | Fix next time |
|---|---|---|---|
| Sun 13 Dec 2026 | Full story by voice + 5 follow-ups (what you added, finance mismatch, upsell vs cross-sell, expansion speed, tenure) | Story ~3.5/5 | Result first; "I" not "we"; waterfall check first; retention point; expansion buckets; tenure = timing; no invented numbers |
