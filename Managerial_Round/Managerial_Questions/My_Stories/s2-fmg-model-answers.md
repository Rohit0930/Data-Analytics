# S2: FMG ARR Snowball: Model Answers for Follow-ups

Practised by voice on Sun 13 Dec 2026 (S2 catch-up). Every answer follows the same format:

> **1. Result or direct answer first** (one sentence) → **2. What I did** ("I", not "we") → **3. One number or example** → **4. Why it matters to the business**

Keep each answer to 30–60 seconds. Say the **key line** first; the rest is support.

---

## 1. Opening: tell me about the FMG project (under 2 minutes)

**Key line:** "I built FMG's ARR dashboards, and they showed that customers usually downsell before they churn, so leaders now treat downsell as an early warning."

**Model answer:**
"I built FMG's ARR dashboards, and they showed that customers usually downsell before they churn, so regional leaders now treat downsell as an early warning.

FMG is a marketing technology company that gives financial advisors and insurance professionals a platform for websites and campaign management. Its regional leaders in Canada could see total ARR, but not why it was moving. A senior colleague gathered the requirements, and I owned the build.

I turned the monthly revenue data into a star schema, wrote the DAX for ARR, NRR, GRR, ARPA, churn and year-on-year change, and built a waterfall from opening to closing ARR. Then I built a second dashboard on cross-sell: how many customers expand, how fast, and how expansion and churn change with customer tenure.

Regional heads use it to see where revenue is leaking, through churn or downsell, and where it's growing, and to decide which movement to focus on next."

**Today's slip:** opened with the company background, not the result; tripped on "wrote the DAX". Practise that line alone once.

---

## 2. The source data already classified the movements. What did you actually add?

**Key line:** "The classification told us *what* moved. I turned it into *answers*."

**Model answer:**
"The classification told us what moved. I turned it into answers. I built the data model and measures for ARR, NRR, GRR, ARPA and churn by region, product, tenure and revenue size. I added the waterfall, the cross-sell velocity view, the tenure heatmap, and an executive summary written in dynamic DAX that updates with the filters. For example, it tells a regional head in plain words that new ARR is only a small share of growth this quarter. That turned raw monthly rows into something leadership could act on."

**Today's slip:** started by explaining why star schemas are fast (not asked) and switched to "we". Don't explain modelling theory unless asked.

---

## 3. The finance head says your closing ARR doesn't match hers. What do you do first?

**Key line:** "First, I check the waterfall reconciles: opening ARR plus all the movements has to equal closing ARR."

**Model answer:**
"First, I check the waterfall reconciles: opening ARR plus new, upsell and cross-sell, minus downsell and churn, has to equal closing ARR. If it doesn't, the break is in my data, and I find the month or customer where it fails.

If it does reconcile, the gap is in definitions or filters, so I sit with her and compare line by line: the time period, region and product filters, how she defines churn and renewal, and when each dataset was last refreshed. I reconcile to one customer list, fix whichever side is wrong, and write the agreed definition on the KPI description page so it doesn't happen again."

**Today's slip:** missed the waterfall check twice (MM1 and S2) before getting it right on the third try. Filters, period and refresh were good. Say "I compare", not "we'll compare".

---

## 4. What's the difference between upsell and cross-sell? Why does cross-sell matter more?

**Key line:** "Upsell is more of the same product; cross-sell is a different product. Cross-sell matters more because customers using more products are less likely to churn."

**Model answer:**
"Upsell is an existing customer spending more on a product they already have, such as moving from a ₹100 plan to a ₹200 plan, a higher tier or more seats. Cross-sell is the same customer buying a different product they didn't have before, such as product Y on top of product X.

Both are expansion, but cross-sell matters more for retention. A customer who uses more products has more reasons to stay, so they're less likely to churn. That links straight to the downsell insight: losing products is the warning sign, and adding them is the protection."

**Today's slip:** examples were clear; missing the retention point ("less likely to churn").

---

## 5. How did you measure how fast customers expand after joining?

**Key line:** "I measured the average days from joining to first expansion, and the share of customers who expanded within 6 months, within 12 months, after 12 months, or never, by cohort year."

**Model answer:**
"I measured the average number of days from a customer joining to their first upsell or cross-sell. I also grouped customers into buckets: expanded within 6 months, within 12 months, after 12 months, or never. I showed this by cohort year, the year the customer joined, so leaders could see whether newer customers were expanding faster than older ones, and when to make an expansion offer."

**Today's slip:** described "faster or slower than average" but missed the 6 / 12 / 12+ / never buckets and the cohort year.

---

## 6. Why did you analyse customers by tenure (how long they've been with the company)?

**Key line:** "Because the right action depends on timing: tenure shows when customers are most likely to buy more and when churn risk peaks."

**Model answer:**
"Expansion, downsell and churn change a lot with tenure, so I built a heatmap of each rate by customer age bucket. It showed the expansion sweet spot, the tenure when customers are most likely to buy more, and where churn risk is highest. That tells leaders when to make an expansion offer and when to switch to retention, instead of treating every customer the same."

**Today's slip:** answered about loyalty and trust ("long-tenure customers trust us") instead of timing, and used an "80% / 20% priority" split that isn't a real figure. **Never bring in a number you can't back up.** Interviewers ask where it came from.

---

## 7. Extra follow-ups to expect (answers in `my-stories-2-fmg.md`)

| Question | Key line |
|---|---|
| What was your role vs your colleague's? | "My senior colleague gathered the requirements; I owned the model, all the DAX, both dashboards and delivery." |
| Walk me through the data model. | "A star schema: a monthly ARR fact per customer per product, with customer, product, date and program dimensions, plus customer age and revenue buckets." |
| Explain GRR and NRR. | "GRR = (opening − churn − downsell) ÷ opening, max 100%. NRR adds upsell and cross-sell; above 100% means existing customers are growing." |
| How did you find downsell comes before churn? | "I tracked each customer's first downsell and first churn by tenure; most churned customers had downsold first." |
| How did executives read it fast? | "KPI cards with year-on-year change, a dynamic DAX summary, and a KPI definitions page." |

⚠️ **67% figure:** said in MM1 ("67% of downsellers churned") but not in the saved story. Use it only after confirming it's real; if it is, add it to `my-stories-2-fmg.md` and to answer 1 here.

---

## S2 practice log

| Date | Attempt | Score | Fix next time |
|---|---|---|---|
| Sun 13 Dec 2026 | Full story by voice + 5 follow-ups (what you added, finance mismatch, upsell vs cross-sell, expansion speed, tenure) | Story ~3.5/5 | Result first; "I" not "we"; waterfall check first; retention point; expansion buckets; tenure = timing; no invented numbers |
