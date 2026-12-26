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

---

## Q4. Revenue dropped 15% last month. How would you investigate?

### Questions to ask the interviewer

| Ask | Why it matters |
|---|---|
| Compared with which period? | Against the previous month, seasonality alone can explain it |
| Is it the whole business, or one region, product or channel? | Tells you where to look first |
| Did all the sales data load, and is revenue defined the same way? | A missing file or a change from gross to net can look like a drop |
| Was there a one-off large order last year? | It makes this year look worse than it is |
| Did prices, stores, platforms or promotions change? | These are the main causes inside the company |

**Careful:** don't ask about a write-off here. A write-off is a cost, so it lowers profit, not revenue.

### The conversation

> **Interviewer:** "Revenue dropped 15% last month. How would you investigate?"
>
> **You:** "Can I clarify a few things first? Which period is it compared with?"
>
> **Interviewer:** "The same month last year. Revenue went from ₹10 crore to ₹8.5 crore."
>
> **You:** "Good, so seasonality is mostly ruled out. Is the drop across the whole business, or in one region, product or channel?"
>
> **Interviewer:** "I only have the total. You tell me where it is."
>
> **You:** "Then I'd first check the drop is real. Did all the sales data load for both months, is revenue defined the same way, and was there any one-off large order last year?"
>
> **Interviewer:** "All the data loaded, the definition is the same, and there was no bulk order."
>
> **You:** "Next I'd break revenue into its parts: customers, times orders per customer, times average order value. Can I see those three?"
>
> **Interviewer:** "Customers went from 50,000 to 42,500. Orders per customer stayed at 2, and average order value stayed at ₹1,000."
>
> **You:** "Then customers explain the full drop. They fell by 7,500, or 15%, and the other two didn't change. Can I see customers by platform, by region, and by new versus returning?"
>
> **Interviewer:** "We're selling on the same platforms, and every region is down by a similar amount. New customers went from 20,000 to 13,000. Returning customers went from 30,000 to 29,500."
>
> **You:** "So the problem is new customers. They fell 35%, and that's 7,000 of the 7,500 lost, about 93% of the drop. Now I'd look for causes. Inside the company: did prices or stores change, or did we stop or cut any promotion? Outside: did a competitor launch a big offer, or did demand fall?"
>
> **Interviewer:** "Prices and stores are the same, and nothing changed in the market. We didn't stop promotions, but we cut the paid ads budget from ₹60 lakh to ₹25 lakh a month."
>
> **You:** "Can I see new customers by source?"
>
> **Interviewer:** "Paid ads fell from 12,000 to 5,500. Organic search fell from 5,000 to 4,700, and referrals from 3,000 to 2,800."
>
> **You:** "Then the ad cut looks like the main cause. We lost 6,500 customers from paid ads. At 2 orders of ₹1,000 each, that's ₹1.3 crore, about 87% of the ₹1.5 crore drop. What margin do we earn on each sale?"
>
> **Interviewer:** "40%."
>
> **You:** "Then we lost about ₹52 lakh of profit to save ₹35 lakh of ad spend. The cut cost us about ₹17 lakh a month more than it saved."
>
> **Interviewer:** "So what would you recommend?"
>
> **You:** "First I'd confirm that new customers fell right after the budget was cut. Then I'd bring the budget back in steps, starting with the best-performing ads, and leave a few regions unchanged to compare. I'd track new customers, cost per new customer and profit every week."

### The numbers

| | Last year | This year | Change |
|---|---:|---:|---:|
| Customers | 50,000 | 42,500 | −7,500 |
| Orders per customer | 2 | 2 | 0 |
| Average order value | ₹1,000 | ₹1,000 | 0 |
| **Revenue** | **₹10 crore** | **₹8.5 crore** | **−₹1.5 crore** |

| Customers | Last year | This year | Change |
|---|---:|---:|---:|
| New, from paid ads | 12,000 | 5,500 | −6,500 |
| New, from organic search | 5,000 | 4,700 | −300 |
| New, from referrals | 3,000 | 2,800 | −200 |
| Returning | 30,000 | 29,500 | −500 |
| **Total** | **50,000** | **42,500** | **−7,500** |

| Was the ad cut worth it? | Amount per month |
|---|---:|
| Profit lost: ₹1.3 crore × 40% | ₹52 lakh |
| Ad spend saved | ₹35 lakh |
| **Net effect** | **−₹17 lakh** |

### Correct answer (say this)

"I'd clarify the period and scope, then check that the data is complete and defined the same way. Next I'd break revenue into customers, orders per customer and average order value to see which part fell.

Then I'd segment that part by region, channel, product, and new versus returning customers. Once I know where the drop is, I'd test causes inside and outside the company, put a rupee value on each one, and recommend an action with a metric to track."

### Follow-ups
- **What if the margin were only 20%?** "Then the lost profit is ₹26 lakh, less than the ₹35 lakh saved, so the cut would be the right decision. The break-even margin is about 27%."
- **How do you know the ad cut caused it?** "The timing and the source both point to it, but that isn't proof. I'd bring the budget back in some regions only, and compare them with the others."
- **What about the other ₹20 lakh?** "It comes from small falls in organic, referral and returning customers. I'd watch them, but they aren't the priority."

---

## Q5. The number of orders is up, but revenue is flat. What's happening?

### Questions to ask the interviewer

| Ask | Why it matters |
|---|---|
| Are both numbers for the same period, and compared with what? | Different periods can create a false gap |
| Is it all of India and all channels, or one part? | Tells you where to look first |
| Is the data correct, for example no duplicate or cancelled orders? | These raise the order count without adding revenue |
| Did discounts, products or delivery rules change? | These change how much people spend per order |

### Break it down

- **Revenue = orders × average order value.** Orders are up and revenue is flat, so average order value must have fallen.
- **Average order value = items per order × average price per item.**

| Reason | Which number falls |
|---|---|
| Discounts: same products at a lower price | Average price per item |
| Product mix: customers buy cheaper products | Average price per item |
| Basket size: fewer items in each order | Items per order |

**Careful:** the number of customers isn't the reason. Orders = customers × orders per customer, so customers are already counted inside orders.

### The conversation

> **Interviewer:** "The number of orders is up, but revenue is flat. What's happening?"
>
> **You:** "Are both numbers for the same period, and is it all of India or one region or channel?"
>
> **Interviewer:** "The same quarter last year, all of India, all channels. The data is correct."
>
> **You:** "Revenue is orders times average order value. If orders went up and revenue didn't move, average order value must have fallen. Can I see the numbers?"
>
> **Interviewer:** "Orders went from 1,00,000 to 1,20,000. Average order value went from ₹1,200 to ₹1,000. Revenue is ₹12 crore in both."
>
> **You:** "An order's value falls for three reasons: discounts, cheaper products or fewer items per order. Can I see items per order and average price per item? And did discounts change?"
>
> **Interviewer:** "Discounts are the same. Average price per item is still ₹400. Items per order fell from 3 to 2.5."
>
> **You:** "So it's basket size. Items per order fell about 17%, and price didn't change, so it isn't discounts or product mix. Did we change the free delivery limit, or anything else at checkout?"
>
> **Interviewer:** "Yes. We lowered the free delivery limit from ₹999 to ₹499."
>
> **You:** "That fits. Customers don't need to fill their cart any more, so they place smaller orders more often. Total items sold are 3,00,000 in both periods, so we're sending the same items in 20,000 more deliveries. What does each delivery cost us?"
>
> **Interviewer:** "₹60."
>
> **You:** "Then we spent about ₹12 lakh more on delivery and earned no extra revenue. If product margins are the same, profit is down by about ₹12 lakh this quarter."
>
> **Interviewer:** "So what would you recommend?"
>
> **You:** "I'd test a higher limit, for example ₹799, in a few cities and compare them with cities that stay at ₹499. I'd track orders, items per order, delivery cost and profit per order. Before changing it everywhere, I'd also check whether the lower limit brought in new customers who keep buying, because that could be worth the extra cost."

### The numbers

| | Last year | This year | Change |
|---|---:|---:|---:|
| Orders | 1,00,000 | 1,20,000 | +20% |
| Items per order | 3 | 2.5 | −17% |
| Average price per item | ₹400 | ₹400 | 0% |
| Average order value | ₹1,200 | ₹1,000 | −17% |
| **Revenue** | **₹12 crore** | **₹12 crore** | **0%** |
| **Total items** | **3,00,000** | **3,00,000** | **0%** |
| Delivery cost at ₹60 | ₹60 lakh | ₹72 lakh | +₹12 lakh |

### Correct answer (say this)

"If orders are up and revenue is flat, average order value fell. I'd check three reasons: more discounts, customers buying cheaper products, or fewer items per order.

I'd split average order value into items per order and average price per item, and segment it by product, channel and customer type. Then I'd look for what changed, such as a promotion, a new low-price product or a lower free delivery limit.

Whether it's a problem depends on profit. More orders also mean more delivery and handling cost, so I'd compare the extra profit with the extra cost before recommending anything."

### Follow-ups
- **When is the lower limit a good decision?** "When the extra profit is more than the extra delivery cost. At a 40% margin, we'd need about ₹30 lakh of extra revenue, or 2.5%, to cover ₹12 lakh."
- **What if average price per item had fallen instead?** "Then I'd check discounts first, and if they didn't change, product mix."
- **How do you know the delivery limit caused it?** "I'd check that basket size fell right after the change, and that more orders now fall between ₹499 and ₹999. The city test would confirm it."

---

## Q6. Website traffic is up 30%, but sales are flat. Why?

### Questions to ask the interviewer

| Ask | Why it matters |
|---|---|
| Compared with which period? | The same month last year avoids seasonality |
| Is it all channels and regions, or one? | Tells you where to look first |
| Is the traffic real? | Bots or a tracking change can raise visits with no buyers |
| Did we launch a new campaign? | It can bring visitors who don't want to buy |
| Did the website or checkout change? | It can make buying harder |

### Break it down

**Sales = traffic × conversion rate × average order value.** Traffic is up and sales are flat, so conversion rate or average order value must have fallen.

| If conversion fell, there are two main reasons | What to ask for |
|---|---|
| A. The visitors changed: the extra people don't want to buy | Visits and orders by traffic source |
| B. The website changed: buying got harder | Drop-off at each step: product page → cart → checkout → payment |

### The conversation

> **Interviewer:** "Website traffic is up 30%, but sales are flat. Why?"
>
> **You:** "Compared with which period, and is it all channels and regions?"
>
> **Interviewer:** "This month against the same month last year, for the whole website and all regions."
>
> **You:** "Is the traffic real? Any bots or tracking changes?"
>
> **Interviewer:** "We checked. The visits are real."
>
> **You:** "Sales are traffic times conversion rate times average order value. So conversion or order value must have fallen. Can I see them?"
>
> **Interviewer:** "Visits went from 10,00,000 to 13,00,000. Orders stayed at 20,000 and average order value stayed at ₹1,000. Conversion fell from 2% to 1.54%."
>
> **You:** "So it's conversion. Either the visitors changed or the website did. Did the website or checkout change, and did we launch a new campaign?"
>
> **Interviewer:** "The website is the same, and the drop-off at each step is normal. Marketing launched new Instagram campaigns for ₹15 lakh."
>
> **You:** "Can I see visits and orders by source?"
>
> **Interviewer:** "Google search and direct are unchanged. Instagram visits went from 2,00,000 to 5,00,000, but its orders stayed at 2,000."
>
> **You:** "So all 3,00,000 extra visits came from Instagram and brought no extra orders. Its conversion fell from 1% to 0.4%. Can I see Instagram by campaign, with visits, orders and spend? And how much profit do we earn per order?"
>
> **Interviewer:** "We earn ₹400 per order before ad cost. Regular ads: 1,500 orders for ₹4 lakh. New product ads: 400 orders for ₹3 lakh. New giveaway contest: 2,50,000 visits, 100 orders, ₹12 lakh."
>
> **You:** "Then I compare cost per order with ₹400. Regular ads cost ₹267, so they make money. Product ads cost ₹750, so they lose money on the first order. The giveaway costs ₹12,000 per order. People came for the prize, not to buy."
>
> **Interviewer:** "So what would you recommend?"
>
> **You:** "Stop the giveaway. Keep the regular ads, but find out why their orders fell from 2,000 to 1,500, because the new campaigns may be taking the same buyers. For product ads, run a small test and check repeat purchases, because they pay back only if a customer orders about twice. I'd also check the next 30 days, since some people see an ad today and buy later."

### The numbers

| Source | Visits last year | Visits this year | Orders last year | Orders this year |
|---|---:|---:|---:|---:|
| Google search | 5,00,000 | 5,00,000 | 12,000 | 12,000 |
| Direct and email | 3,00,000 | 3,00,000 | 6,000 | 6,000 |
| Instagram | 2,00,000 | 5,00,000 | 2,000 | 2,000 |
| **Total** | **10,00,000** | **13,00,000** | **20,000** | **20,000** |

| Instagram campaign | Visits | Orders | Spend | Cost per order | Profit after ads | Decision |
|---|---:|---:|---:|---:|---:|---|
| Regular ads | 2,00,000 | 1,500 | ₹4 lakh | ₹267 | +₹2 lakh | Keep; find out why orders fell |
| New: product ads | 50,000 | 400 | ₹3 lakh | ₹750 | −₹1.4 lakh | Test more |
| New: giveaway | 2,50,000 | 100 | ₹12 lakh | ₹12,000 | −₹11.6 lakh | Stop |

**Cost per order = spend ÷ orders.** Compare it with the profit earned per order.

### Correct answer (say this)

"If traffic is up and sales are flat, conversion rate or average order value fell. I'd first check that the traffic is real and not bots.

Then I'd look at visits and orders by source, because a new campaign often brings people who don't want to buy. I'd also check each step from product page to payment, in case a website change or a stock problem made buying harder.

If a campaign is the cause, I'd compare its cost per order with the profit per order, and include repeat purchases before deciding. Then I'd move the budget to the campaigns that bring buyers, not just visitors."

### Follow-ups
- **What if the drop is the same for every source?** "Then it's probably the website, not the visitors. I'd check each checkout step, page speed, prices and stock."
- **Marketing says the giveaway built awareness. Do you agree?** "Maybe, so I'd test it. If it worked, brand searches, direct visits or later purchases should rise. If none of them do, it didn't pay off."
- **Why not scale the regular ads now?** "The extra spend usually brings weaker results. I'd raise it in steps and check that cost per order stays below ₹400."

---

## Q7. Marketing spend went up 50%, but leads went up only 10%. How would you analyse it?

### Questions to ask the interviewer

| Ask | Why it matters |
|---|---|
| Compared with which period? | The same quarter last year avoids seasonality |
| Is it all channels and regions, or one? | Tells you where to look first |
| When did the campaigns run, and how long do leads take to arrive? | Leads can come weeks after the spend |
| Is a lead defined the same way in both periods? | A stricter definition lowers the count |
| How many leads became customers? | More leads isn't the goal; profitable customers are |

### Formulas

| Formula | What it tells you |
|---|---|
| Cost per lead = spend ÷ leads | The average cost |
| Cost per **extra** lead = extra spend ÷ extra leads | Whether the new money worked |
| Cost per customer = spend ÷ **customers** | Whether the channel is profitable |
| Cost per **extra** customer = cost per extra lead ÷ conversion rate | Whether to spend more there |

### The conversation

> **Interviewer:** "Marketing spend went up 50%, but leads went up only 10%. How would you analyse it?"
>
> **You:** "Which period are we comparing with, and is it all channels and regions?"
>
> **Interviewer:** "This quarter against the same quarter last year, everything included."
>
> **You:** "When did the campaigns run? If they started late, some leads may not have arrived yet. And is a lead counted the same way in both years?"
>
> **Interviewer:** "They ran all quarter, leads come within a week, and the definition is the same."
>
> **You:** "Then cost per lead went up. Can I see spend and leads for both years?"
>
> **Interviewer:** "Spend went from ₹40 lakh to ₹60 lakh. Leads went from 10,000 to 11,000."
>
> **You:** "So average cost per lead rose from ₹400 to ₹545. But the extra ₹20 lakh brought only 1,000 extra leads, so each extra lead cost ₹2,000. Can I see it by channel?"
>
> **Interviewer:** "Google search went from ₹20 to ₹22 lakh, and 5,000 to 5,400 leads. Facebook went from ₹12 to ₹28 lakh, and 4,000 to 4,500 leads. LinkedIn went from ₹8 to ₹10 lakh, and 1,000 to 1,100 leads."
>
> **You:** "Each extra lead cost ₹500 on Google, ₹2,000 on LinkedIn and ₹3,200 on Facebook. Facebook took ₹16 lakh of the extra ₹20 lakh and brought only 500 leads. Before moving money, how many leads became customers in each channel, and what do we earn per customer?"
>
> **Interviewer:** "Google 540, Facebook 90, LinkedIn 220. We earn ₹10,000 per customer before ad cost. Conversion for Google and LinkedIn is the same as last year, but Facebook had 160 customers last year."
>
> **You:** "Then cost per customer is about ₹4,100 on Google, ₹4,500 on LinkedIn and ₹31,100 on Facebook. Google and LinkedIn make money. Facebook loses about ₹21,000 on each customer, and it brought fewer customers after we more than doubled the spend."
>
> **Interviewer:** "So what would you recommend?"
>
> **You:** "Bring Facebook back to last year's ₹12 lakh, when it made a small profit, and check what changed in its audience and ads. Move part of the saving to Google in steps, because an extra customer there costs about ₹5,000. Keep LinkedIn at its current level. It's profitable on average, but an extra customer already costs about ₹10,000, which is all we earn from one. I'd track cost per customer by channel each week."

### The numbers

| Channel | Extra spend | Extra leads | Cost per lead last year | Cost per extra lead |
|---|---:|---:|---:|---:|
| Google search | ₹2 lakh | 400 | ₹400 | ₹500 |
| Facebook | ₹16 lakh | 500 | ₹300 | ₹3,200 |
| LinkedIn | ₹2 lakh | 100 | ₹800 | ₹2,000 |

| Channel, this year | Spend | Customers | Cost per customer | Profit after ads | Cost per extra customer | Decision |
|---|---:|---:|---:|---:|---:|---|
| Google search | ₹22 lakh | 540 | ₹4,074 | +₹32 lakh | ₹5,000 | Scale in steps |
| Facebook | ₹28 lakh | 90 | ₹31,111 | −₹19 lakh | Customers fell | Cut back to ₹12 lakh |
| LinkedIn | ₹10 lakh | 220 | ₹4,545 | +₹12 lakh | ₹10,000 | Keep, don't add |

| Whole business | Last year | This year |
|---|---:|---:|
| Customers | 860 | 850 |
| Profit after ads | ₹46 lakh | ₹25 lakh |

**The headline:** we spent ₹20 lakh more, got 10 fewer customers, and earned ₹21 lakh less.

### Correct answer (say this)

"Cost per lead went up sharply. I'd break spend and leads down by channel and look at the cost of each extra lead, because the average hides how the new money performed. Usually one or two channels are saturated, so each extra rupee brings fewer leads.

Then I'd check quality: how many leads became customers, and cost per customer compared with the profit per customer.

I'd move budget in steps from the saturated channel to the one where an extra customer still costs much less than we earn, and track cost per customer every week."

### Follow-ups
- **LinkedIn has expensive leads. Is it a bad channel?** "No. Its leads cost more, but 20% become customers, so cost per customer is close to Google's."
- **Then why not put more money in LinkedIn?** "Because the last money we added brought customers at about ₹10,000 each, and we earn ₹10,000. More spend there would add no profit."
- **Would you stop Facebook completely?** "No. At ₹12 lakh last year it brought 160 customers and made about ₹4 lakh. The problem is the extra spend."

---

## Q8. A campaign generated a lot of leads but very little revenue. What would you look at?

### Questions to ask the interviewer

| Ask | Why it matters |
|---|---|
| How old are the leads, and how long does a sale normally take? | A young campaign always looks bad, because leads need time to convert |
| Is it one region or all regions? | Tells you where to look first |
| Which campaign are we comparing it with? | "Very little" needs a normal campaign as a reference, at the same age |
| How is a lead defined? | A filled form is much weaker than a request for a call |

### Break it down

**Lead → qualified → followed up by sales → opportunity → won → revenue**

For each stage: **this stage ÷ the stage before it**. Then compare with a normal campaign to find the leak.

| Where it drops | What it usually means |
|---|---|
| Lead → qualified | Marketing reached the wrong people |
| Qualified → followed up | Sales is too slow or doesn't have enough people |
| Followed up → opportunity | Weak need, or a weak first call |
| Opportunity → won | Price, competitor or product fit |
| Won → revenue | Small customers or heavy discounts |

### The conversation

> **Interviewer:** "A campaign generated a lot of leads but very little revenue. What would you look at?"
>
> **You:** "Is it one region or all of them? And how old are the leads, compared with how long a sale normally takes?"
>
> **Interviewer:** "All regions. The leads are 3 months old, and a sale takes about 2 months."
>
> **You:** "So they've had enough time. I'd follow the funnel from lead to revenue and compare it with a normal campaign. Can I see the count at each stage for both?"
>
> **Interviewer:** "This campaign: 10,000 leads, 4,000 qualified, 1,600 followed up, 400 opportunities, 80 won, ₹40 lakh. The usual campaign: 4,000 leads, 1,600 qualified, 1,440 followed up, 360 opportunities, 72 won, ₹36 lakh."
>
> **You:** "Qualification is 40% in both, so lead quality is the same. Opportunities and wins also convert at the same rate. The leak is follow-up: sales followed up 40% of qualified leads, against 90% normally. How many salespeople do we have, and how many leads can each one handle?"
>
> **Interviewer:** "16 salespeople, about 100 leads each."
>
> **You:** "That's 1,600, exactly the number followed up. So sales was full, and 2,400 qualified leads were never contacted. The campaign brought more leads than the team could handle."
>
> **Interviewer:** "What did that cost us?"
>
> **You:** "At the usual 90%, we'd have followed up 3,600 leads. At the same conversion rates, that's 900 opportunities, 180 sales and ₹90 lakh. We got ₹40 lakh, so about ₹50 lakh was missed."
>
> **Interviewer:** "So what would you recommend?"
>
> **You:** "Now: call the 2,400 leads that weren't contacted, starting with the most valuable. They're older, so I'd expect fewer to convert. Next time: plan campaign size with sales capacity, release leads in batches, and score them so the best ones are called first. I'd track the share of leads followed up and the time to first call."

### The numbers

| Stage | This campaign | % of previous | Usual campaign | % of previous |
|---|---:|---:|---:|---:|
| Leads | 10,000 | – | 4,000 | – |
| Qualified | 4,000 | 40% | 1,600 | 40% |
| **Followed up** | **1,600** | **40%** | **1,440** | **90%** |
| Opportunities | 400 | 25% | 360 | 25% |
| Won | 80 | 20% | 72 | 20% |
| Revenue at ₹50,000 per sale | ₹40 lakh | | ₹36 lakh | |

### Correct answer (say this)

"First I'd check the leads are old enough to have converted. Then I'd follow the funnel from lead to qualified, followed up, opportunity, won and revenue, and compare each conversion rate with a normal campaign to find the leak.

If few leads qualify, marketing targeted the wrong people. If good leads aren't followed up, it's sales speed or capacity. If opportunities don't close, I'd look at price, competitors and fit.

Then I'd put a revenue value on the leak and recommend a fix for that stage, instead of blaming the whole campaign."

### Follow-ups
- **Is it a marketing problem or a sales problem?** "Here it's a planning problem between the two. Marketing brought good leads, but nobody checked whether sales could handle them."
- **What if only 10% of leads had qualified?** "Then I'd look at targeting: the audience, the message and the channel."
- **What if everything converts normally but revenue is still low?** "Then the customers are small or heavily discounted. I'd check revenue per customer."
