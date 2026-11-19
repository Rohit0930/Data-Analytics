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

**Business view (how to explain the snowball):**
- Opening ARR + New + Upsell + Cross-sell − Downsell − Churn = Closing ARR.
- NRR = (Opening + Upsell + Cross-sell − Downsell − Churn) / Opening → growth from existing customers.
- GRR = (Opening − Downsell − Churn) / Opening → retention, ignores expansion, max 100%.
- Always reconcile the snowball total to the finance closing ARR before publishing.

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

---

## Q4. Did the campaign actually work? (Mock 01, 2026-11-19)
**Question:** 20% of targeted customers bought during the festive campaign. How do you know it was the campaign and not the festival season?

**My answer:** Hadn't done it in the project, but suggested comparing with eligible customers who weren't targeted. Right idea, lost the thread at the end.

**Model answer:**
- Before the campaign, randomly keep aside a **holdout (control) group** from the eligible list, e.g. 10%, who don't get the message.
- Both groups see the same festival season, so the difference between them is the campaign's effect.
- **Incremental lift** = conversion(targeted) − conversion(control). Example: 20% vs 14% → 6 points of lift, about 43% relative uplift.
- Also compare revenue per customer, not just conversion.
- Check the result is statistically significant (chi-square / two-proportion test) and the groups were similar before the campaign.
- No holdout? Second best: compare with a similar group (matched on region, tier, LTV) or with the same customers' behaviour in last year's festival.
- Interview line: "I don't report response rate alone; I report incremental lift against a holdout."

```sql
SELECT group_flag,                         -- 'Targeted' or 'Holdout'
       COUNT(*)                              AS customers,
       AVG(CASE WHEN purchased THEN 1.0 ELSE 0 END) AS conversion_rate,
       AVG(festive_revenue)                  AS revenue_per_customer
FROM campaign_results
GROUP BY group_flag;
-- Lift = conversion_rate(Targeted) - conversion_rate(Holdout)
```
