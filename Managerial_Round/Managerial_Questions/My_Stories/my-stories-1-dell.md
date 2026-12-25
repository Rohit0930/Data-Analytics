# My Answers: Questions and Answers

# Story 1: Dell Global Marketing Dashboard

---

## Q1: Tell me about the project you're proudest of. What was the business problem, and what decision did your work change?

"The project I'm proudest of is the global marketing dashboard for Dell. Five regions, North America, EMEA, APJ, Greater China and LATAM, each reported quarterly campaign performance in their own way. Some used Excel, some Tableau, some Power BI. So global leadership had no single view and couldn't compare regions.

I owned three things.

First, I didn't force one definition on every region. I worked with the regional teams to agree one common lead funnel, from raw lead to converted revenue, with two lead definitions underneath it: account plus campaign for APJ, Greater China and LATAM, and account plus line of business for North America and EMEA. Every region then went through the same qualification filters: geography, rep coverage, purchase-based business rules, open opportunities, compliance exclusions and rep capacity.

Second, I started it as a proof of concept, using CSV extracts covering five quarters of data from all five regions, about one crore rows, and built the aggregation in Python. I brought it down to around 20 to 30 thousand records, at the grain leaders actually needed, without losing any KPI. Once leadership saw the value, it became a full project. We got direct database access, and I moved the pipeline to SQL, orchestrated in Airflow, so it refreshed automatically every quarter.

Third, I built the Power BI layer: conversion rate, revenue per lead, and quarter-on-quarter and year-on-year trends, by region, sub-region, line of business and campaign type.

The result: five separate reports became one single source of truth. Before this, consolidating all five regions' data and building the leadership presentation took about a week every quarter. After the dashboard went live, it took two to three hours, because everything was on one page and the team just exported the updated views into the deck. Leaders also used it to see which campaigns and regions were underperforming and to plan the next quarter's campaigns.

What I learned is that alignment doesn't mean forcing one rule on everyone. Respecting real regional differences inside one common framework is what got all five regions to trust the numbers."

---

## Q2: Five regions all had their own way of reporting. How did you get them to agree?

"I didn't try to force a single lead definition, because the regions genuinely worked differently. APJ, Greater China and LATAM tracked leads at account plus campaign level, while North America and EMEA tracked them at account plus line of business. So I kept those two definitions and agreed one common funnel on top of them, with the same qualification filters for every region: geography, rep coverage, purchase-based business rules, open opportunities, compliance exclusions and rep capacity. That way every region recognised its own numbers, and leadership could still compare all five on the same funnel."

---

## Q3: Why did you aggregate one crore rows down to 20–30 thousand? Didn't you lose detail?

"At first, I loaded the raw CSV data straight into Power BI. With one crore rows, the dashboard was slow: every click took five to ten seconds to respond. Leaders needed performance by region, sub-region, line of business, campaign type and quarter, not individual leads. So I aggregated to exactly that level in a Python pipeline, making sure every business KPI could still be calculated. Nothing the business tracked was lost, and the dashboard became fast."

---

## Q4: Walk me through your data model.

"I modelled it as a star schema, with facts for the numbers and shared dimensions for how leaders slice them.

The dimensions were customer, with account, location, region, sub-region and buyer status; campaign, with campaign type; line of business; and quarter.

There were two main facts. The target fact had one row per account per quarter, at campaign or line-of-business level depending on the region's lead definition, with zero-or-one flags for each funnel step: geography, rep coverage, business rule, open opportunity, exclusions, rep capacity and finally targeted. The revenue fact had what each customer purchased, by line of business and quarter.

Because both facts shared the customer and quarter dimensions, I could link who was targeted to who actually bought, which gave conversion rate and revenue per lead. Then the Python pipeline built an aggregated fact at the grain leaders used, with counts at each funnel stage and total revenue. That's what took one crore rows down to 20 to 30 thousand."

---

## Q5: How did the proof of concept become a permanent project?

"I built the first version from CSV extracts and showed leadership all five regions on one page. Once they saw the value, it became a permanent project, we got direct database access, and I moved the pipeline to SQL and Airflow so it refreshed automatically."

---

## Q6: How did you measure the time saving?

"By comparing the quarterly preparation time with the regional teams before and after. It went from about a week to two to three hours per quarter."

---

## Q7: Did you track opportunities or pipeline?

"Yes. I designed and built the full funnel, from raw lead to opportunity to won revenue. Revenue only tells you what has already closed, so in the first build I added an opportunity view showing which open opportunities came from each campaign, when they were expected to close, and how reps were following up. The final release focused on targeting, conversion and revenue, but I built the opportunity logic myself, so I can walk you through exactly how it works."

---

## Q8: Why wasn't the opportunity view in the final release?

"The final release was scoped to targeting, conversion and revenue, so the numbers leadership relied on every quarter were clean and trusted first. Pipeline was kept for a later phase. I'd already built and documented the opportunity logic, so it could be added without starting again."

---

## Q9: Did you agree with that decision?

"Yes, I understood it. Getting trusted revenue numbers in front of leadership first was the right priority. Opportunity data changes constantly and needs more validation, so adding it later, on top of a stable foundation, made sense."

---

## Q10: How do you link an opportunity back to a campaign if the customer touched several campaigns?

"Through the campaign ID, using position-based attribution, also called U-shaped. The first campaign touch gets 40% of the credit, the last touch gets 40%, and the remaining 20% is shared across the touches in between. For B2B, where deals involve several campaigns over months, that's fairer than giving all the credit to one touch."

---

## Q11: Why position-based attribution and not first-touch or last-touch?

"First-touch only rewards the campaign that created interest, and last-touch only rewards the one that closed it. Both ignore the campaigns that nurtured the deal in between. Position-based gives most credit to the two moments that matter most, creating interest and closing, while still recognising the middle touches."

---

## Q12: Why a quarterly snapshot of opportunities instead of the current opportunity table?

"Opportunities keep changing: stage, amount and expected close date. If you only keep the current table, you lose that history. The business reviews performance quarterly, so I'd snapshot opportunities at each quarter end. That shows how the pipeline moved, which deals progressed, and which close dates slipped."

---

## Q13: How do you calculate pipeline coverage?

"I look at two numbers. Coverage is open pipeline divided by target. Weighted pipeline is pipeline multiplied by the historical win rate.

For example, if the target is 20 crore and open pipeline is 100 crore, coverage is 5x. If historically 20% of pipeline converts, weighted pipeline is 20 crore, which exactly meets the target. So we're on track, but with no buffer. I'd want weighted pipeline about 20% above target."

---

## Q14: How do you calculate win rate?

"Win rate is won opportunities divided by all closed opportunities, won plus lost, for a period. I'd calculate it both by count and by value, because winning many small deals is different from winning a few large ones. I'd also cut it by campaign type and region, so leaders see which campaigns create pipeline that actually closes."

---

## Q15: What if an opportunity's close date keeps slipping?

"That's exactly why I'd use quarterly snapshots. I'd compare each opportunity's expected close quarter across snapshots and flag any that slipped two or more times. I'd also stop counting them at full value in forward pipeline, because repeated slipping usually means a lower chance of closing. Then I'd report a slippage rate by campaign and region, so sales leaders know which pipeline is real."

---

## Q16: How would sales and marketing leaders use opportunity data?

"Two ways. First, to see which campaigns create real pipeline, not just leads. A campaign can generate many leads that never become opportunities, while another generates fewer leads but strong pipeline, so leaders can shift budget towards the second kind.

Second, to check rep follow-up: how many opportunities each rep created from targeted leads, and how those opportunities progressed through the stages. That tells leaders whether good leads are going cold because of slow follow-up, not bad campaigns."

---

## Q17: You showed customers in high, medium and low revenue buckets. Why?

"I grouped converted customers into high, medium and low buckets based on their purchase value that quarter. Total revenue can hide a lot. One campaign might convert many customers who are all small, while another converts fewer but high-value accounts. The buckets let leaders see revenue quality, not just volume, so they could focus on campaigns that brought in high-value customers and rethink the ones that only added low-value conversions."

---

## Q18: What would you do differently?

"At first, I loaded all the raw data straight into Power BI, and every click took five to ten seconds. I then redesigned it as a star schema, aggregated in Python to the grain leaders needed, and the dashboard became fast. If I did it again, I'd design the data model and the grain first, before loading anything into Power BI, instead of finding the problem after the first build."

---

## Q19: How did you check the aggregated data was correct?

"I calculated the same KPIs in SQL directly from the source data and compared them with the numbers in Power BI at the same reporting level. That showed whether the transformations and the report calculations agreed. I designed the aggregation around the KPIs and dimensions leaders used, so rows were grouped, not dropped."
