# Block 1: Customer Behaviour and Retention

Practised 25 Dec 2026. Example numbers are made up for practice.

| # | Scenario | First try | Fix next time |
|---|---|---|---|
| SC1 | New customers up, repeat purchases down | 3/5, then 4/5 | Say the mix effect early; end with a recommendation |
| SC9 | Who is likely to stop buying? | 3/5 | Give a clear rule, rank by value, back-test it |
| SC4 | Retention % in DAX | 3/5 | Numerator = active in **both** months |
| SC13 | Cohort retention table in SQL | 3/5 | Compare with the cohort month, not with LAG; learn FIRST_VALUE |

---

## SC1. Customer acquisition is increasing but repeat purchases are declining. Why?

**Type 1:** this number changed, why?

**Say first:** "I'd check whether repeat behaviour really got worse, or whether many new customers are just diluting the rate."

1. **Clarify:** compared with last month, quarter or year? Is it the repeat rate or the repeat count?
2. **Check the data:** late refresh, missing table, wrong filter, duplicate customer IDs.
3. **Break it down (mix effect):** new customers haven't had time to buy again, so they grow the denominator while the numerator stays the same.
4. **Compare like with like:** each cohort's 90-day repeat rate.
5. **Segment:** channel, first product, discount on the first order.
6. **Find the cause:** for example, people who came only for a big discount.
7. **Recommend:** move budget to channels with better repeat rates; send a second-purchase offer.

**Mix effect in numbers:** 30 repeat buyers out of 100 customers is 30%. Add 100 brand-new customers and it's 30 out of 200, or 15%. Nobody's behaviour changed.

**Follow-up: every cohort's 90-day repeat rate is the same as last year. What does that mean?**
"The denominator grew with new customers and the numerator stayed the same, so the rate dropped. Behaviour didn't change."

---

## SC9. Which customers are likely to stop buying, and how would you present it?

**Type 2:** find who's at risk.

**Say first:** "I'd compare each customer's silence with their own normal gap between purchases, then rank them by value."

1. **Define** "stopped", for example no purchase in 90 days.
2. **Signals:** longer gaps, falling spend, fewer categories, returns or complaints.
3. **Rule:** silent for more than twice their own usual gap, with at least 3 purchases.
4. **Test:** apply the rule to data from 6 months ago. Did the flagged customers stop more often than the others?
5. **Rank** by customer value.
6. **Act:** one headline ("800 customers worth ₹40 lakh are at risk"), a short list, one action per group.

**Remember:** use the gap per customer, not an average for everyone. Weekly buyer, silent 4 weeks: flag. Yearly buyer, silent 4 weeks: normal.

---

## SC4. Retention % in DAX: this month compared with last month

**Type 3:** build or fix this.

**Say first:** "Customers active in both months, divided by customers active last month."

```dax
Retention % =
VAR CurrentCust = VALUES ( Sales[CustomerKey] )
VAR PreviousCust =
    CALCULATETABLE ( VALUES ( Sales[CustomerKey] ), PREVIOUSMONTH ( 'Date'[Date] ) )
VAR Retained = COUNTROWS ( INTERSECT ( CurrentCust, PreviousCust ) )
VAR PrevCount = COUNTROWS ( PreviousCust )
RETURN
    DIVIDE ( Retained, PrevCount )
```

**Memory hook, V-C-I-D:** VALUES → CALCULATETABLE → INTERSECT → DIVIDE.

**Common mistake:** this month's customers ÷ last month's customers. That counts new customers too and can go above 100%.

**Example:** 100 customers last month. 70 came back and 50 new ones joined. Retention is 70%, not 120%.

**Edge cases:** the current month isn't finished, so it looks low. The model needs a marked date table with continuous dates.

**Follow-ups**
- **CALCULATE or CALCULATETABLE?** CALCULATE returns one value. CALCULATETABLE returns a table. INTERSECT needs tables.
- **What does VALUES return?** A one-column table of unique values. With exactly one row, it can act as a single value.
- **VALUES or DISTINCT?** VALUES includes the blank row for keys missing from the dimension. DISTINCT doesn't. If the counts differ, fix the data.

---

## SC13. Build a monthly cohort retention table in SQL

**Type 3:** build or fix this.

**Say first:** "I find each customer's first purchase month, count the months from there to each later purchase, and divide by the cohort's starting size."

**Grain:** one row per cohort month and month number.

```sql
WITH first_buy AS (                 -- 1. each customer's cohort
    SELECT customer_id,
           DATE_TRUNC('month', MIN(order_date)) AS cohort_month
    FROM orders
    GROUP BY customer_id
),
activity AS (                       -- 2. months since the first purchase
    SELECT DISTINCT
           f.cohort_month,
           o.customer_id,
           (EXTRACT(YEAR  FROM o.order_date) - EXTRACT(YEAR  FROM f.cohort_month)) * 12
         + (EXTRACT(MONTH FROM o.order_date) - EXTRACT(MONTH FROM f.cohort_month)) AS month_no
    FROM orders o
    JOIN first_buy f ON f.customer_id = o.customer_id
),
counts AS (                         -- 3. customers per cohort and month
    SELECT cohort_month, month_no, COUNT(*) AS customers
    FROM activity
    GROUP BY cohort_month, month_no
)
SELECT cohort_month, month_no, customers,
       ROUND(100.0 * customers
             / FIRST_VALUE(customers) OVER (
                   PARTITION BY cohort_month ORDER BY month_no), 1) AS retention_pct
FROM counts
ORDER BY cohort_month, month_no;
```

**Example:** 4 customers first bought in January. 2 bought again in February and 1 in March.

| cohort_month | month_no | customers | retention_pct |
|---|---:|---:|---:|
| January | 0 | 4 | 100.0 |
| January | 1 | 2 | 50.0 |
| January | 2 | 1 | 25.0 |

**Why each part**
- `MIN(order_date)` finds the first purchase. `DATE_TRUNC` turns 14 January into 1 January.
- `DISTINCT` counts a customer once a month, even with five orders.
- The year part matters: December to February is 1 × 12 − 10 = 2 months.
- **Not LAG:** LAG compares with the *previous* purchase. Here every purchase is compared with the *first* month.
- `FIRST_VALUE` copies the month 0 count onto every row of the cohort, so we can divide by it.

**If I forget FIRST_VALUE:** put the month 0 counts in their own CTE and join them on `cohort_month`.

**Edge cases:** newer cohorts have fewer months, so leave future months blank, not zero. The current month is incomplete.

**Check it:** month 0 is always 100%. The month 0 customers across all cohorts add up to the total number of unique customers.

**How to read it:** down a column, are newer cohorts better or worse? Across a row, where do customers drop off?
