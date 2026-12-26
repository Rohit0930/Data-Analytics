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
