# Business Cases: Questions, Conversations and Answers

All numbers are examples for practice.

**To revise:** read the interviewer's lines, say your part out loud, then compare.

---

## Q1. What's your process when someone asks why a number moved?

### Questions to ask the interviewer

| Ask | Why it matters |
|---|---|
| Which number exactly, and is it up or down? | Orders, revenue and profit have different causes |
| Compared with what: last month, last year or target? | Seasonality can explain a month-on-month change |
| Was it sudden or gradual? | Sudden often means a data or system problem |
| Is it the whole business or one part? | Tells you where to look first |

### The conversation

> **Interviewer:** "Orders are down. Find out why."
>
> **You:** "Can I clarify a few things first? How much are they down, and compared with what?"
>
> **Interviewer:** "10%, compared with last month. From 2,000 orders to 1,800."
>
> **You:** "Is that normal for this time of year? And was the drop sudden or gradual?"
>
> **Interviewer:** "It isn't seasonal. It dropped suddenly on the 5th."
>
> **You:** "Sudden drops are often data problems, so I'd check that first. Did the data load fully, and did any tracking, filter or definition change?"
>
> **Interviewer:** "The data is correct."
>
> **You:** "Then I'd break orders into website visits times conversion rate. Which one fell?"
>
> **Interviewer:** "Visits are the same, 100,000. Conversion fell from 2% to 1.8%."
>
> **You:** "So it's a conversion problem, not a traffic problem. I'd segment it by device, region, product and customer type. Is it in one place?"
>
> **Interviewer:** "Desktop is unchanged. Mobile orders fell from 900 to 700."
>
> **You:** "That explains the full drop of 200 orders. Now I'd look for causes. Inside the company: did we change the mobile site, prices or stock around the 5th? Outside: did a competitor run an offer?"
>
> **Interviewer:** "We released a new mobile checkout on the 5th."
>
> **You:** "Then the new checkout is the likely cause. I'd confirm it by checking which checkout step people now leave at. With an average order of ₹1,500, 200 lost orders is about ₹3 lakh a month. I'd recommend going back to the old checkout, fixing the new one, and testing it on a small group before releasing it again. I'd track mobile conversion every day."

### Correct answer (say this)

"I follow six steps.

First, I clarify: which metric, compared with what, and whether it was sudden or gradual. Second, I check the data for late loads, filter changes, definition changes or one-off entries. Third, I break the number into its parts, for example revenue is customers times orders per customer times average order value. Fourth, I segment by region, product, channel and customer type to find where the change sits.

Fifth, I look at causes inside the company, such as pricing, promotions and stock, and outside, such as competitors, season and the economy. Sixth, I put a number on each cause, usually as a bridge from the old value to the new one, and recommend one action with a metric to watch."

**Remember:** Clarify → Check → Break → Segment → Inside or outside → Recommend.

---

## Q2. Sales went up 20% but profit went down 10%. Why?

### Questions to ask the interviewer

| Ask | Why it matters |
|---|---|
| Is it gross profit or net profit? | Gross points to product cost and discounts. Net also includes marketing and other running costs |
| Compared with last year or last quarter? | Both numbers must use the same period |
| The whole business, or one region or channel? | Tells you where to look first |
| Was there any one-off cost? | A write-off alone can explain it |

### The conversation

> **Interviewer:** "Sales went up 20%, but profit went down 10%. Why?"
>
> **You:** "Can I clarify a few things first? Is this gross profit or net profit?"
>
> **Interviewer:** "Net profit."
>
> **You:** "Is it compared with last year or last quarter?"
>
> **Interviewer:** "The same quarter last year."
>
> **You:** "Is it the whole business, or one region or channel?"
>
> **Interviewer:** "The whole business."
>
> **You:** "Let me use simple numbers. If revenue went from 100 to 120 and profit from 10 to 9, then costs went from 90 to 111, up about 23%. Costs grew faster than sales, and the margin fell from 10% to 7.5%. First I'd check that it's real. Was there a one-off cost, like a write-off?"
>
> **Interviewer:** "No, nothing one-off."
>
> **You:** "Then I'd build a profit bridge and split it by product and channel. Did the growth come from any particular channel?"
>
> **Interviewer:** "Most of it came from online marketplaces. Marketplace margin is 4%, and direct is 12%."
>
> **You:** "That's a strong lead, but it isn't enough alone. Extra sales at 4% would still add some profit. Did direct sales fall in the same period?"
>
> **Interviewer:** "Yes, direct sales dropped."
>
> **You:** "Then sales are moving from our 12% channel to our 4% channel. If direct fell from 75 to about 52 and marketplaces grew from 25 to about 68, profit goes from 10 to 9, which matches what we see. I'd confirm it with the actual sales by channel, and check whether the same customers are switching."
>
> **Interviewer:** "What would you recommend?"
>
> **You:** "Cut the marketplace discounts that pull our direct customers away, give people a reason to buy direct, and track profit per order by channel, not just sales."

### Does the cause explain the number?

| | Last year | This year | Margin | Profit |
|---|---:|---:|---:|---:|
| Direct | 75 | 52.5 | 12% | 9 → 6.3 |
| Marketplace | 25 | 67.5 | 4% | 1 → 2.7 |
| **Total** | **100** | **120** | | **10 → 9** |

### Correct answer (say this)

"First I'd clarify: is it gross or net profit, compared with which period, and for the whole business or one part?

Then the maths. If revenue goes from 100 to 120 and profit from 10 to 9, costs went from 90 to 111, up about 23%. So costs grew faster than sales, and the question is which costs.

I'd rule out a one-off cost and check that both periods use the same filters. Then I'd test the likely causes: heavy discounts, more low-margin products, more sales through marketplaces that take commission, higher product costs, marketing growing faster than sales, or more returns and delivery costs.

I'd build a profit bridge with volume, price, mix and each cost line, and segment it by product, channel and region. Before I name a cause, I check that it's big enough to explain the drop.

Then I'd recommend an action. For example, if discounts caused it, I'd review which promotions brought profitable customers and track margin per order."

### Follow-ups
- **What if margins didn't change in any channel?** "Then it's a mix problem. We're selling more where we earn less."
- **What if the mix didn't change either?** "Then I'd look at costs that sit outside channel margins, such as marketing and overheads."
- **Should we stop selling on marketplaces?** "No, they still make a profit. I'd fix the discounts and protect direct sales."

---

## Q3. Revenue changed. How do you split it into price, volume and mix?

### Questions to ask the interviewer

| Ask | Why it matters |
|---|---|
| Which two periods are we comparing? | Same month or quarter last year avoids seasonality |
| Do we have units and price by product for both periods? | You can't split the change without them |
| Is revenue before or after discounts and returns? | Discounts show up as a price change |
| Were any products launched or stopped? | They have no old or new price, so show them separately |

### What each part means
- **Volume:** we sold more or fewer units in total.
- **Mix:** the share of cheaper and more expensive products changed.
- **Price:** the same product now sells at a higher or lower price.

### The conversation

> **Interviewer:** "Revenue grew from ₹15,000 to ₹16,300. Split it into price, volume and mix."
>
> **You:** "Which two periods are we comparing?"
>
> **Interviewer:** "This quarter and the same quarter last year."
>
> **You:** "Good, so seasonality won't distort it. Can I see units and price by product for both periods?"
>
> **Interviewer:** "Product A went from 100 units at ₹100 to 80 units at ₹110. Product B went from 100 units at ₹50 to 150 units at ₹50."
>
> **You:** "Were any products launched or stopped, and is this after discounts?"
>
> **Interviewer:** "No launches, and yes, it's after discounts."
>
> **You:** "Then I start with volume. Units went from 200 to 230. That's 30 more, at last year's average price of ₹75, so plus ₹2,250.
>
> Next is mix. At last year's 50-50 split, we'd have sold 115 of each. We sold 35 fewer A at ₹100 and 35 more B at ₹50, so minus ₹1,750.
>
> Last is price. A went up ₹10 on 80 units, so plus ₹800.
>
> To check: 2,250 minus 1,750 plus 800 is ₹1,300, which is the full change."
>
> **Interviewer:** "So what does that tell the business?"
>
> **You:** "We sold more units, but customers are moving to the cheaper product. Without the price increase on A, growth would have been only ₹500. Next I'd check whether the price increase pushed customers from A to B, and whether it's new customers buying B or existing customers switching. I'd also compare profit, because B may earn a better margin."

### Formulas

| Part | Formula |
|---|---|
| Volume | (total units now − total units before) × last period's average price |
| Mix | for each product: (units now − total units now × its old share) × its old price, then add up |
| Price | for each product: (price now − price before) × units now, then add up |

### Correct answer (say this)

"I'd compare with the same period last year and split the change into three. Volume is the change in total units at last year's average price. Mix is the effect of selling a different combination of products. Price is each product's price change on this year's units.

Together they must add up to the total change, which is my check. Then I'd segment by region, channel, and new versus retained customers to find out why."

### Follow-ups
- **Units and prices are the same, but revenue fell. Why?** "It's mix. Customers bought more of the cheaper product and less of the expensive one. For example, A falls from 100 to 80 units and B rises from 100 to 120. Units stay at 200, but revenue drops from ₹15,000 to ₹14,000."
- **Is mix about new and retained customers?** "No, here it means the product mix. New versus retained customers is the next cut, to explain why the mix changed."
- **What about new products?** "They have no old price, so I show them as a separate bar in the bridge."
