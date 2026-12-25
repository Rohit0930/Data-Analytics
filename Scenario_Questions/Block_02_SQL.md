# Block 2: SQL

**To revise:** cover the correct answer, say yours out loud, then compare. All four are type 3 questions: one-line answer → grain → approach → edge cases → how I'd check it. Queries are written for PostgreSQL.

---

## SC2. Find customers whose purchase amount is greater than the average of their city

### Correct answer (say this)

"First I'd clarify whether purchase amount means each customer's total or a single transaction. I'll assume the total.

I sum purchases per customer, then use AVG as a window function, partitioned by city, to put the city average on every row. Then I keep the customers whose total is above that average.

A window function can't go in WHERE, so I calculate it in a CTE and filter outside."

**Remember:** total → average → filter.

```sql
WITH customer_total AS (
    SELECT c.customer_id, c.customer_name, c.city,
           SUM(o.amount) AS total_amount
    FROM customers c
    JOIN orders o ON o.customer_id = c.customer_id
    GROUP BY c.customer_id, c.customer_name, c.city
),
with_avg AS (
    SELECT *, AVG(total_amount) OVER (PARTITION BY city) AS city_avg
    FROM customer_total
)
SELECT customer_id, customer_name, city, total_amount,
       ROUND(city_avg, 2) AS city_avg
FROM with_avg
WHERE total_amount > city_avg;
```

**Edge cases**
- Customers with a NULL city are grouped together. Decide whether to leave them out.
- A city with only one customer never appears, because the total equals the average.

**Follow-up: how would you include customers with no orders?**
"I'd use a LEFT JOIN and COALESCE the total to 0. That lowers the city average, so I'd agree it with the business first."

---

## SC6. Show the difference between each customer's current and previous transaction, using LAG

### Correct answer (say this)

"I use LAG on the amount, partitioned by customer and ordered by transaction date, with the transaction ID as a tie-breaker. Then I subtract the previous amount from the current one.

The first transaction has no previous row, so its difference stays NULL. If they want a percentage, I use NULLIF so it never divides by zero."

```sql
WITH t AS (
    SELECT customer_id, transaction_id, transaction_date, amount,
           LAG(amount) OVER (
               PARTITION BY customer_id
               ORDER BY transaction_date, transaction_id) AS prev_amount
    FROM transactions
)
SELECT *,
       amount - prev_amount AS diff,
       ROUND(100.0 * (amount - prev_amount) / NULLIF(prev_amount, 0), 1) AS pct_change
FROM t
ORDER BY customer_id, transaction_date, transaction_id;
```

**Edge cases**
- Two transactions on the same day: the transaction ID keeps the order the same every time.
- Don't use `LAG(amount, 1, 0)`. It would show a false jump on the first transaction.

**Follow-up: which customers' spend fell twice in a row?**
"I add LAG of amount, 2 to see two transactions back. Then I keep rows where the current amount is below the previous one, and the previous one is below the one before it."

Example: 500 → 300 → 200.

```sql
WITH t AS (
    SELECT customer_id, amount,
           LAG(amount)    OVER w AS prev_1,
           LAG(amount, 2) OVER w AS prev_2
    FROM transactions
    WINDOW w AS (PARTITION BY customer_id ORDER BY transaction_date, transaction_id)
)
SELECT DISTINCT customer_id
FROM t
WHERE amount < prev_1
  AND prev_1 < prev_2;
```

---

## SC14. The customer table has duplicates, some with a missing email. Keep the best, latest record

### Correct answer (say this)

"I use ROW_NUMBER, partitioned by what identifies the person, such as phone number, because duplicates often have different customer IDs.

I order by filled email first, then the latest updated date, then customer ID as a tie-breaker, and keep row number 1.

If the phone is NULL, all those rows fall into one group and I'd keep only one of them, so I handle them separately."

```sql
WITH ranked AS (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY phone
               ORDER BY CASE WHEN email IS NULL THEN 1 ELSE 0 END,  -- filled email first
                        updated_at DESC NULLS LAST,                 -- then latest
                        customer_id DESC) AS rn                     -- then tie-breaker
    FROM raw_customers
    WHERE phone IS NOT NULL
)
SELECT customer_id, phone, email, updated_at
FROM ranked
WHERE rn = 1;
```

**Edge cases**
- Don't order by the email itself. That sorts alphabetically. Use CASE to check whether it's filled.
- `email = NULL` is never true. Use `IS NULL`.

**Check it:** the number of rows returned equals the number of different phone numbers.

**Follow-up: why ROW_NUMBER and not RANK?**
"RANK gives tied rows the same number, so two rows can both be 1 and the duplicate survives. ROW_NUMBER always gives exactly one row 1."

---

## SC15. After joining payments to orders, total revenue doubled. What happened, and how do you fix it?

### Correct answer (say this)

"It's a fan-out. One order can have several payments, so the join repeats the order amount once for each payment.

First I prove it by finding orders with more than one payment. Then I add up payments to one row per order in a CTE, and join that to orders. Both sides now have one row per order, so nothing repeats.

To check it, the row count and total revenue must be the same before and after the join."

```sql
-- 1. Prove it
SELECT order_id, COUNT(*) AS payments
FROM payments
GROUP BY order_id
HAVING COUNT(*) > 1;
```

```sql
-- 2. Fix it: one row per order on both sides
WITH pay AS (
    SELECT order_id, SUM(paid_amount) AS paid
    FROM payments
    GROUP BY order_id
)
SELECT SUM(o.amount)            AS revenue,
       SUM(COALESCE(p.paid, 0)) AS collected
FROM orders o
LEFT JOIN pay p ON p.order_id = o.order_id;
```

**Don't use `SUM(DISTINCT amount)`.** Two different orders of ₹500 would be counted once.

**Follow-up: the query is also slow. Where do you start?**
"I start with EXPLAIN ANALYZE, because it runs the query and shows where the time goes. Then I:
1. filter early and select only the columns I need
2. index the join and filter columns, and match their data types
3. keep functions off the date column, so the index can be used
4. partition big tables by month
5. measure again."

```sql
-- Index-friendly date filter
WHERE order_date >= DATE '2026-12-01'
  AND order_date <  DATE '2027-01-01'
```

More detail: [SQL questions from mocks, Q7](../SQL/Interview_Questions_From_Mocks.md).
