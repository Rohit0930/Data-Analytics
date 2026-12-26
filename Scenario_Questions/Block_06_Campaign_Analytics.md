# Block 6: Campaign Analytics

**To revise:** cover the correct answer, say yours out loud, then compare. All numbers are examples for practice. SQL is written for PostgreSQL.

---

## SC17. Marketing wants to bring back customers who haven't bought recently. How do you build the target list?

### Correct answer (say this)

"First I agree the goal with marketing: who counts as inactive, the channel, the offer, the budget and how we'll measure success.

Then I start with all customers who fit and remove people step by step: no permission to contact, no valid phone or email, bought recently, contacted recently, or with an open complaint. I share the count after each step, so marketing can see how the list got smaller.

Before sending, I randomly keep about 10% aside as a control group. They're eligible but don't get the message. Later, the difference between the two groups shows what the campaign really added."

**Remember:** agree the goal → start wide → remove step by step → share the counts → keep a random control group.

### Questions to ask marketing

| Ask | Why it matters |
|---|---|
| What's the goal: bring back old customers, or sell more to active ones? | It decides who goes on the list |
| How many days without buying counts as inactive? | "Recently" means different things for different products |
| Which channel, offer and product? | The channel decides whose permission we need |
| What's the budget, or the maximum number of messages? | If the list is too big, we choose the most valuable customers |
| How will we measure success, and over how many days? | Agree it before sending, not after |

### Who to remove
1. No permission to contact on that channel
2. Missing or invalid phone or email
3. Bought recently
4. Contacted recently, so they don't get too many messages
5. Open complaint, or known fraud or test accounts

### The count after each step

| Step | Customers left |
|---|---:|
| Bought in the last 12 months | 1,00,000 |
| Have permission and a valid phone | 80,000 |
| No purchase in the last 60 days | 35,000 |
| Not contacted in the last 14 days | 30,000 |
| **Control group (10%, not contacted)** | **3,000** |
| **Final target list** | **27,000** |

### SQL

```sql
WITH base AS (
    SELECT c.customer_id,
           MAX(o.order_date) AS last_order,
           SUM(o.amount)     AS spend_12m
    FROM customers c
    JOIN orders o ON o.customer_id = c.customer_id
    WHERE o.order_date >= DATE '2025-12-26'             -- bought in the last 12 months
      AND c.sms_opt_in = TRUE
      AND c.phone IS NOT NULL
    GROUP BY c.customer_id
),
eligible AS (
    SELECT b.*
    FROM base b
    WHERE b.last_order < DATE '2026-10-27'              -- no purchase for 60 days
      AND NOT EXISTS (                                  -- not contacted in 14 days
          SELECT 1
          FROM contacts k
          WHERE k.customer_id = b.customer_id
            AND k.contact_date >= DATE '2026-12-12')
)
SELECT customer_id, spend_12m,
       CASE WHEN ROW_NUMBER() OVER (
                     ORDER BY MD5(CAST(customer_id AS TEXT) || 'festive26'))
                 <= 0.10 * COUNT(*) OVER ()
            THEN 'control' ELSE 'target' END AS test_group
FROM eligible;
```

**Why each part**
- **`NOT EXISTS`, not `NOT IN`:** if the contacts table has one NULL customer ID, `NOT IN` returns no rows at all.
- **`MD5`:** it mixes the customer IDs, so the split looks random but stays the same every time you run it.
- **`'festive26'`:** a different name for each campaign, so the same people aren't always in the control group.

### The conversation

> **Interviewer:** "Marketing wants a festive campaign to bring back customers who haven't bought recently. How would you build the list?"
>
> **You:** "How many days without buying counts as inactive, which channel are we using, and what's the budget?"
>
> **Interviewer:** "60 days, SMS, and we can send up to 30,000."
>
> **You:** "Then I'd start with customers who bought in the last 12 months and remove those without SMS permission or a valid phone, those who bought in the last 60 days, and those we contacted in the last 14 days. I'd share the count after each step."
>
> **Interviewer:** "The list is 30,000. Can we send to everyone?"
>
> **You:** "I'd keep 10% aside, chosen at random, as a control group. Without it, we can't tell who would have bought anyway."
>
> **Interviewer:** "Marketing says that loses 3,000 customers' sales."
>
> **You:** "It's a small cost. We only lose the extra sales the message would have brought from those 3,000. In return, we learn whether the campaign makes money before we spend more on it."
>
> **Interviewer:** "Why not use the customers you removed as the control group?"
>
> **You:** "Because they're different people. For example, some bought recently. The control group must be eligible in the same way as the target group, so the only difference is the message."

### Follow-ups
- **What if the list is too big for the budget?** "I'd rank by expected value, such as past spend and how likely they are to come back, and take the top of the list. I'd still choose the control group at random from that same group."
- **What if marketing's rule leaves out valuable customers?** "I'd check who each step removes and what they're worth. If a rule drops many high-value customers, I'd show marketing the number and suggest another way to reach them."

---

## SC18. Marketing says the campaign made ₹1 crore. How do you check its real impact?

### Correct answer (say this)

"₹1 crore is the total revenue from everyone we messaged. Some of them would have bought anyway, and the control group shows how many.

The target group converted at 5% and the control group at 4%, so the campaign added 1 percentage point. On 80,000 customers, that's 800 extra buyers, not 4,000.

At ₹2,500 per order, the real extra revenue is ₹20 lakh. With a 40% margin that's ₹8 lakh of profit, and the campaign cost ₹5 lakh. So it did make money, about ₹3 lakh, but far less than marketing claimed."

**Remember:** target rate − control rate → × target customers → × order value → × margin → − cost.

### Step by step

| Step | Calculation | Result |
|---|---|---:|
| Target conversion | 4,000 ÷ 80,000 | 5% |
| Control conversion | 800 ÷ 20,000 | 4% |
| Lift | 5% − 4% | 1 percentage point |
| Extra buyers | 80,000 × 1% | 800 |
| Extra revenue | 800 × ₹2,500 | ₹20 lakh |
| Extra profit | ₹20 lakh × 40% | ₹8 lakh |
| Campaign cost | | ₹5 lakh |
| **Net profit** | ₹8 lakh − ₹5 lakh | **₹3 lakh** |
| **ROI** | ₹3 lakh ÷ ₹5 lakh | **60%** |

**Percentage points or percent?** The lift is 1 percentage **point**. Compared with the control's 4%, that's a 25% increase. Say which one you mean.

### SQL

```sql
WITH buyers AS (                                    -- one row per buyer
    SELECT DISTINCT customer_id
    FROM orders
    WHERE order_date BETWEEN DATE '2026-12-01' AND DATE '2026-12-14'
),
g AS (
    SELECT a.test_group,
           COUNT(*)                                 AS customers,
           COUNT(b.customer_id)                     AS buyers,
           1.0 * COUNT(b.customer_id) / COUNT(*)    AS conv_rate
    FROM campaign_audience a
    LEFT JOIN buyers b ON b.customer_id = a.customer_id
    GROUP BY a.test_group
)
SELECT ROUND(100 * t.conv_rate, 2)                             AS target_pct,
       ROUND(100 * c.conv_rate, 2)                             AS control_pct,
       ROUND(100 * (t.conv_rate - c.conv_rate), 2)             AS lift_points,
       ROUND((t.conv_rate - c.conv_rate) * t.customers)        AS extra_buyers
FROM g t
JOIN g c ON c.test_group = 'control'
WHERE t.test_group = 'target';
```

**Why LEFT JOIN?** It keeps the customers who didn't buy. Without them, both groups would show 100% conversion.

### The conversation

> **Interviewer:** "We messaged 80,000 customers and 4,000 bought at ₹2,500 each, so the campaign made ₹1 crore. Do you agree?"
>
> **You:** "That's the total, not what the campaign added. Did we keep a control group, and was it chosen at random?"
>
> **Interviewer:** "Yes, 20,000 customers at random. 800 of them bought."
>
> **You:** "So 4% buy without any message, against 5% with it. The campaign added 1 point, or 800 buyers. That's ₹20 lakh of extra revenue."
>
> **Interviewer:** "Was it worth the ₹5 lakh?"
>
> **You:** "What margin do we make?"
>
> **Interviewer:** "40%."
>
> **You:** "Then we earned ₹8 lakh of extra profit for ₹5 lakh. That's ₹3 lakh net, a 60% return. We needed 500 extra buyers to cover the cost, and we got about 800."
>
> **Interviewer:** "Could the 1 point be luck?"
>
> **You:** "With groups this large, it's very unlikely. The real lift is probably between 0.7 and 1.3 points, and even the low end covers the cost."
>
> **Interviewer:** "How would you tell marketing?"
>
> **You:** "I'd start with the good news: the campaign made money. Then I'd explain that ₹20 lakh is the part we can credit to it, and suggest using that number to compare campaigns."

### Follow-ups
- **Should you count only customers who opened the message?** "No. People who open messages are already more interested. I count everyone in the target group and compare them with everyone in the control group."
- **What if there was no control group?** "Then I can only estimate. I'd compare with similar customers who weren't messaged, before and after the campaign, say clearly that it's an estimate, and ask for a control group next time."
- **What could make the result wrong?** "The control group got another campaign, sales were counted for too few days, or customers simply bought earlier than planned. I'd check sales in the weeks after too."

---

## SC19. Message A converted at 5.0% and B at 5.5%. Should we send B to everyone?

### Correct answer (say this)

"B got 550 buyers and A got 500, from 10,000 customers each. That's 50 more, but I'd check whether the gap could be luck before calling B the winner.

A significance test gives a p-value of about 0.11. That's above the usual 0.05, so the result isn't proven. To detect a gap this small reliably, we'd need about 31,000 customers in each group.

I'd recommend running the test at that size. If marketing has to send now and both messages cost the same, choosing B is reasonable, but I'd report it as 'looks better', not 'proven better'."

**Remember:** gap → could it be luck? → p-value → sample size → recommend.

### Why the gap could be luck

Toss a fair coin 10 times and you may get 6 heads. That doesn't prove the coin is unfair. In the same way, two identical messages rarely give exactly the same number of buyers.

| | A | B |
|---|---:|---:|
| Customers | 10,000 | 10,000 |
| Buyers | 500 | 550 |
| Conversion | 5.0% | 5.5% |

- **p-value 0.11:** if A and B were really equal, we'd still see a gap this big about 11 times in 100.
- **Likely range for the real gap:** from −0.1 to +1.1 points. It includes zero, so B may not be better at all.

### p-value in simple words

**The p-value is how often luck alone would give a gap this big.**

Send the exact same message to two groups of 10,000, and they still won't get the same number of buyers. In about 11 of 100 repeats, the gap is 50 or more, just by luck. That's the p-value of 0.11.

| p-value | Luck does this | Decision |
|---|---|---|
| 0.11 (gap of 50) | 11 times in 100 | Could be luck, so not proven |
| 0.002 (gap of 100) | 2 times in 1,000 | Hard to blame luck, so B is better |

**Easy rule:** small p, trust the gap. Big p, it could be luck. The usual limit is 0.05.

### Python

```python
from statsmodels.stats.proportion import proportions_ztest, proportion_effectsize
from statsmodels.stats.power import NormalIndPower

# Is the gap real?
buyers = [550, 500]          # B, A
customers = [10_000, 10_000]
z, p = proportions_ztest(buyers, customers)
print(round(z, 2), round(p, 3))          # 1.59 0.113

# How many customers do we need in each group?
effect = proportion_effectsize(0.055, 0.050)
n = NormalIndPower().solve_power(effect, alpha=0.05, power=0.80)
print(round(n))                          # about 31,000
```

### The conversation

> **Interviewer:** "Message A converted at 5.0% and B at 5.5%, with 10,000 customers each. Marketing wants to send B to everyone. What do you say?"
>
> **You:** "Were customers split at random, and did both messages go out at the same time?"
>
> **Interviewer:** "Yes to both."
>
> **You:** "Then it's a fair test. B got 50 more buyers. The p-value is about 0.11, so a gap this big could easily be luck. I wouldn't call B the winner yet."
>
> **Interviewer:** "Marketing says 10% more buyers is obviously better."
>
> **You:** "It may be. But the real gap could be anywhere from slightly negative to about 1.1 points. If we repeated the test, A could win."
>
> **Interviewer:** "So what do we do?"
>
> **You:** "Test about 31,000 customers per message, and decide the size before starting. I'd also compare revenue and margin per customer, because B could be bringing smaller orders."
>
> **Interviewer:** "We have to send today."
>
> **You:** "If they cost the same and have the same offer, send B. The risk is low. I'd keep a part of the list on A, so we keep learning."

### Follow-ups
- **Can we stop the test as soon as p goes below 0.05?** "No. If I check every day and stop at the first good result, I'll often pick a false winner. I fix the sample size first."
- **What if p is 0.01, but B costs more?** "Then B is really better at converting, but I still check whether the extra profit covers the extra cost."
- **Does p = 0.11 mean there's an 89% chance B is better?** "No. It tells me how often I'd see a gap this big if there were no real difference."
- **Could one bulk order cause the gap?** "Not in conversion, because each customer counts once. It could affect revenue, so I'd check that separately."

---

## SC20. You ran several campaigns. Which ones do you scale, fix, question or stop?

### Correct answer (say this)

"I don't rank campaigns by total revenue, because that includes people who would have bought anyway. I compare the extra buyers against the control group, and the net profit after cost.

If a campaign brings extra buyers and makes money, I scale it in steps. If it brings extra buyers but loses money, I fix the offer. If revenue is high but there are no extra buyers, I question it. If it brings no extra buyers and loses money, I stop it."

**Remember:** extra buyers first, profit second, total revenue last.

### The decision

| | Makes money | Loses money or breaks even |
|---|---|---|
| **Brings extra buyers** | **Scale** in steps | **Fix** the offer or the audience |
| **No extra buyers** | **Question** it: they may buy anyway | **Stop**, or question it if revenue is large |

### Example

| Campaign | Extra buyers compared with control | Total revenue | Net profit | Decision | Why |
|---|---:|---:|---:|---|---|
| Win-back SMS | High | ₹20 lakh | +₹6 lakh | **Scale** | It brings buyers and makes money |
| 40% off sale | High | ₹60 lakh | −₹2 lakh | **Fix** | The discount is too deep, so each extra sale earns too little |
| Loyal customer email | Almost zero | ₹90 lakh | About zero | **Question** | Loyal customers buy without the email |
| Weekly newsletter | Almost zero | ₹5 lakh | −₹1 lakh | **Stop** | No extra buyers, and it loses money |

### How to fix the 40% off sale
- Test a smaller discount, for example 20%, against 40%
- Leave out low-margin products
- Add a minimum order value
- Don't send it to people who already buy at full price

### How to scale safely
1. Increase by 20–30%, not 3 times at once.
2. Keep a control group every time.
3. Check that the new customers respond as well as the first ones did. The best ones usually respond first.

### The conversation

> **Interviewer:** "The loyal customer email made ₹90 lakh, the most of all four. Shouldn't we scale it?"
>
> **You:** "Did the control group buy at the same rate?"
>
> **Interviewer:** "Yes, almost the same."
>
> **You:** "Then the email isn't causing the ₹90 lakh. Those customers would have bought anyway, so sending more won't bring more sales."
>
> **Interviewer:** "So do we stop it?"
>
> **You:** "Not yet. I'd test it with a different goal, such as a new product or a bigger basket. If it still adds nothing, I'd stop it."
>
> **Interviewer:** "The sale brought many extra buyers but lost ₹2 lakh. What now?"
>
> **You:** "The demand is there, but the discount is too deep. I'd test 20% against 40%, and leave out low-margin products. I'd also check whether the new buyers come back at full price, because that could make up the loss."
>
> **Interviewer:** "And the win-back SMS?"
>
> **You:** "I'd increase it by 20 to 30%, keep a control group, and check that profit per customer stays the same."

### Follow-ups
- **How do you compare campaigns of different sizes fairly?** "Extra profit per 1,000 customers contacted, over the same number of days after sending."
- **How do you compare a festive campaign with a normal week?** "I don't compare total sales. I compare each one with its own control group, because the festival affects both groups."
- **Is a loss always a reason to stop?** "Not if it brings new customers who buy again. I'd check their profit over the next few months first."
