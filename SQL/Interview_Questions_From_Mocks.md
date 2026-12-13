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

---

## Q5. Reconciliation query: matched, mismatch, only in one side (Mock 02, 2026-12-13)
**Question:** Two tables, `ras_orders` and `partner_orders`, both with `order_id` and `amount`. Label every order as Matched, Amount mismatch, Only in RAS or Only in partner.

**Correct answer:**
```sql
SELECT COALESCE(r.order_id, p.order_id) AS order_id,
       r.amount AS ras_amount,
       p.amount AS partner_amount,
       COALESCE(r.amount, 0) - COALESCE(p.amount, 0) AS difference,
       CASE
         WHEN p.order_id IS NULL THEN 'Only in RAS'
         WHEN r.order_id IS NULL THEN 'Only in partner'
         WHEN ABS(COALESCE(r.amount, 0) - COALESCE(p.amount, 0)) <= 1
              THEN 'Matched'
         ELSE 'Amount mismatch'
       END AS status
FROM ras_orders r
FULL OUTER JOIN partner_orders p
  ON r.order_id = p.order_id;
```
How to explain it:
- **FULL OUTER JOIN** keeps orders from both sides, including those missing on one side.
- **Test the join key (order_id) for NULL, never the amount.** A NULL amount can be a real order with a missing value; a NULL order_id after the join means the row doesn't exist on that side.
- **NULL amounts:** `r.amount = p.amount` returns NULL (not true, not false) if either is NULL, so the row silently falls into the wrong bucket. Use `IS DISTINCT FROM` for exact comparison, or `COALESCE` to 0 when finance agrees missing means zero. Better still, give it its own label like 'Missing amount'.
- **Check duplicates first:** `order_id` must be unique on each side, or the join multiplies rows. Pre-aggregate with `GROUP BY order_id` if a partner sends several lines per order.
- Then roll up: `GROUP BY region, status` with counts and amounts for the summary, and drill down to order level for exceptions.

---

## Q6. Tolerance: when is a small difference a mismatch? (Mock 02, 2026-12-13)
**Question:** Xiaomi says 10,000.00 and the partner says 9,999.50. Mismatch or not?

**Correct answer (say it firmly):**
> "That's a business rule, so I agree a tolerance with finance up front, for example up to 1 rupee per order for rounding, or 0.5% of value. Inside the tolerance it's marked 'Matched within tolerance' so it stays visible; above it, it goes to the exceptions list with the difference and the likely reason, such as discount, tax or timing. I also check the total of small differences, because many tiny gaps can add up to a big one."

- Keep three statuses: Exact match, Matched within tolerance, Mismatch.
- Common causes to name: rounding, tax (GST) included on one side only, discounts or schemes, timing (order in different months), returns or cancellations.

---

## Q7. A query takes 20 minutes on 50 million rows: what do you do? (Mock 02, 2026-12-13)
**Question:** The reconciliation query in PostgreSQL has become slow. How do you find out why, and how do you fix it?

**Correct answer, in order:**
1. **Measure first:** run `EXPLAIN (ANALYZE, BUFFERS)` on the query. It shows the actual plan, time per step and rows read. Look for sequential scans on big tables, estimated rows very different from actual rows, and sorts or hash joins spilling to disk.
2. **Indexes:** on join keys and filter columns, e.g. `CREATE INDEX ON ras_orders (order_month, order_id);`.
3. **Make filters index-friendly:** no functions on the column in WHERE or JOIN. Write `order_date >= '2026-11-01' AND order_date < '2026-12-01'`, not `DATE_TRUNC('month', order_date) = ...`. Match data types on join keys so there's no cast.
4. **Partition by month:** reconciliation runs one month at a time, so range-partition the table by month. PostgreSQL then reads only that month's partition (partition pruning), and old months can be archived easily.
   ```sql
   CREATE TABLE ras_orders (order_id bigint, order_date date, amount numeric, ...)
     PARTITION BY RANGE (order_date);
   CREATE TABLE ras_orders_2026_11 PARTITION OF ras_orders
     FOR VALUES FROM ('2026-11-01') TO ('2026-12-01');
   ```
5. **Load incrementally:** only load and reconcile the new month, instead of reprocessing everything.
6. **Keep statistics fresh:** `ANALYZE` the table after big loads so the planner estimates correctly.
7. **Pre-aggregate:** store the monthly summary in a summary table for the dashboard, so Power BI doesn't hit 50 million rows.

Interview line: "I don't guess; I run EXPLAIN ANALYZE, fix the biggest step, then re-measure."
