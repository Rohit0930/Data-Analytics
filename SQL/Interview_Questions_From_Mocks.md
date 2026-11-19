# SQL — Questions from Mock Interviews

Questions actually asked in mock interviews, with a model answer and how I answered. Newest at the bottom.

---

## Q1. Campaign customer selection (Mock 01, 2026-11-19)
**Question:** Select customers from the north region with lifetime value above 40k, in a particular tier, and enrolled in GHS. How do you avoid a customer appearing twice?

**My answer:** Filter dimensions, aggregate value per customer, filter with HAVING. Correct, but no query written.

**Model answer:**
```sql
SELECT c.customer_id,
       SUM(t.amount) AS lifetime_value
FROM customers c
JOIN transactions t
  ON t.customer_id = c.customer_id
WHERE c.region = 'North'
  AND c.tier = 'Purple'
  AND c.ghs_enrolled = TRUE
GROUP BY c.customer_id
HAVING SUM(t.amount) > 40000;
```
- WHERE filters rows before grouping; HAVING filters groups after aggregation, so the 40k check must be in HAVING.
- GROUP BY customer_id guarantees one row per customer.
- Check that `customers` is unique on customer_id; a duplicate customer row would double the LTV (join fanout).

---

## Q2. ARR movement classification (Mock 01, 2026-11-19)
**Question:** You only have customer ID, month and ARR. Classify each customer-month as new, upsell, downsell or churn. Churned customers have no row in the current month; how do you still catch them?

**My answer:** Mentioned LAG, but did not give the rules or the missing-row fix.

**Model answer:**
```sql
WITH months AS (
    SELECT DISTINCT month FROM arr
),
grid AS (                      -- every customer x every month
    SELECT c.customer_id, m.month
    FROM (SELECT DISTINCT customer_id FROM arr) c
    CROSS JOIN months m
),
filled AS (
    SELECT g.customer_id, g.month,
           COALESCE(a.arr, 0) AS arr
    FROM grid g
    LEFT JOIN arr a
      ON a.customer_id = g.customer_id AND a.month = g.month
),
movement AS (
    SELECT customer_id, month, arr,
           LAG(arr, 1, 0) OVER (PARTITION BY customer_id ORDER BY month) AS prev_arr
    FROM filled
)
SELECT customer_id, month, prev_arr, arr,
       arr - prev_arr AS change,
       CASE
         WHEN prev_arr = 0 AND arr > 0  THEN 'New'
         WHEN prev_arr > 0 AND arr = 0  THEN 'Churn'
         WHEN arr > prev_arr            THEN 'Upsell'
         WHEN arr < prev_arr            THEN 'Downsell'
         ELSE 'Flat'
       END AS movement_type
FROM movement
WHERE NOT (prev_arr = 0 AND arr = 0);
```
- The customer × month grid creates the missing rows, so churn shows up as ARR going to 0.
- A customer who comes back after churning shows as "New" here; many businesses label that "Reactivation", so confirm the rule.
- Check: Opening ARR + New + Upsell − Downsell − Churn = Closing ARR.
- Cross-sell needs product-level data; at account level it is just upsell.

---

## Q3. ROW_NUMBER vs RANK vs DENSE_RANK (Mock 01, 2026-11-19)
**Question:** Top 3 customers by revenue per region. Revenues 100, 90, 80, 80, 70. What does each function return?

**My answer:** Partly correct; mixed up which functions return 3 vs 4 rows.

**Model answer:**

| Revenue | ROW_NUMBER | RANK | DENSE_RANK |
|---:|---:|---:|---:|
| 100 | 1 | 1 | 1 |
| 90 | 2 | 2 | 2 |
| 80 | 3 | 3 | 3 |
| 80 | 4 | 3 | 3 |
| 70 | 5 | 5 | 4 |

- Filter `<= 3`: ROW_NUMBER returns 3 rows (one tie dropped arbitrarily); RANK returns 4; DENSE_RANK returns 4.
- With a filter of `<= 4`, the difference shows: RANK still 4 rows (it skips 4), DENSE_RANK returns 5.
- ROW_NUMBER needs a tie-breaker in ORDER BY to be deterministic.
- Choice is a business question: "exactly 3 customers" → ROW_NUMBER; "everyone in the top 3 revenue values" → DENSE_RANK.
