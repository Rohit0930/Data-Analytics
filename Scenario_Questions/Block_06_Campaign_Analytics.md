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
