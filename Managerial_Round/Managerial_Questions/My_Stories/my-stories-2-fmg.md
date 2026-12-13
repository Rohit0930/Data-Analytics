# My Answers: Questions and Answers

# Story 2: FMG ARR Snowball and Cross-Sell Dashboards

---

## Q1: Tell me about a project where your work helped leadership understand the business.

"FMG is a marketing technology company that gives financial advisors and insurance professionals a platform for websites and campaign management. Its regional leaders in Canada could see total ARR, but not why it was moving. A senior colleague gathered the requirements, and I owned the build.

The source data already split each month's revenue into new, upsell, cross-sell, downsell and churn. I turned that into a star schema, wrote the DAX for ARR, NRR, GRR, ARPA, churn and year-on-year change, and built a waterfall from opening to closing ARR. Then I built a second dashboard on cross-sell: how many customers expand, how fast they expand after joining, and how expansion and churn change with customer tenure.

The key insight: in most cases, customers downsold before they churned. So we put downsell up front as an early warning signal. Regional heads use the dashboards to see where revenue is leaking, through churn or downsell, and where it's growing, month over month and year over year, and to decide which movement to focus on next."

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

"Upsell is an existing customer spending more on a product they already have, for example a higher tier or more seats. Cross-sell is an existing customer buying a different product they didn't have before. Both are expansion, but cross-sell also increases how many products each customer uses, which usually makes them less likely to churn."

---

## Q7: How did you find that customers downsell before they churn?

"The cross-sell dashboard tracks each customer's first downsell and first churn by customer tenure. Looking at those together, most customers who churned had downsold first. So downsell became an early warning signal, and we put it up front instead of treating it as just another movement."

---

## Q8: How did you measure cross-sell velocity?

"I measured the average number of days from a customer joining to their first cross-sell or upsell, and the share of customers who expand within 6 months, within 12 months, after 12 months, or not at all. I showed it by cohort year, so leaders could see whether newer customers were expanding faster than older ones."

---

## Q9: Why did you analyse customers by tenure?

"Expansion, downsell and churn behave very differently depending on how long a customer has been with the company. So I built a view of each rate by customer age bucket, as a heatmap. It shows the expansion sweet spot, the tenure when customers are most likely to buy more, and where churn risk is highest. That tells leaders when to make an expansion offer and when to focus on retention."

---

## Q10: How did you make sure executives could read the dashboards quickly?

"The executive page opens with KPI cards for ARR, customers, NRR, GRR, ARPA, churn and retention, each with year-on-year change. I also wrote dynamic DAX text measures for a short executive summary, which updates automatically with the filters. And I added a KPI description page defining every measure, so there was no confusion about what each number meant."

---

## Q11: How did regional heads use the dashboards?

"They used them to see where revenue was being lost, through churn or downsell, and where it was growing, through new customers, upsell and cross-sell, month over month and year over year. That told them which movement to focus on next, for example retention for customers starting to downsell, or expansion for customers at the tenure where they're most likely to buy more."

---

## Q12: The source data already classified the movements. What did you add?

"The classification told us which movement each month's revenue belonged to. What it didn't give was answers. I built the model and measures that turned it into ARR, NRR, GRR, ARPA and churn by region, product, tenure and revenue size, the waterfall, the cross-sell velocity and tenure analysis, and the executive summary. That's what turned raw monthly rows into something leadership could act on."
