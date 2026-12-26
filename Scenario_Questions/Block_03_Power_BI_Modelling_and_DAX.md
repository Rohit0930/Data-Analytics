# Block 3: Power BI Modelling and DAX

**To revise:** cover the correct answer, say yours out loud, then compare. These are type 3 questions: one-line answer → grain → approach → edge cases → how I'd check it.

The DAX here hasn't been run. Test it once in your own model.

---

## SC8. You have Sales, Targets, Customers, Products and Date. How do you compare actual against target?

### Correct answer (say this)

"I'd use two fact tables, Sales and Targets, at different grains. Sales is one row per product on an order. Targets is one row per product category per month.

They share the Date and Category tables, and I never join the two facts directly. All relationships are one-to-many, with filters going one way.

Where no target exists, such as at customer level, the target shows blank. During the month, I compare sales with the target to date, not the full month's target."

**Remember:** two facts → shared dimensions → blank where no target exists → compare to date.

### The model

| Table | Type | One row means |
|---|---|---|
| Sales | Fact | One product on one order, for one customer on one date |
| Targets | Fact | One product category in one month |
| Date, Customers, Products, Category | Dimensions | One date, customer, product or category |

```text
Category  ->  Products  ->  Sales  <-  Customers
Category  ->  Targets
Date      ->  Sales
Date      ->  Targets      (target date = 1st of the month)
```

**Fact or dimension?** A fact holds numbers you add up. A dimension holds words you filter by.

### The conversation

> **Interviewer:** "How would you model these tables to compare actual against target?"
>
> **You:** "At what level are the targets set, and at what level is Sales stored?"
>
> **Interviewer:** "Targets are monthly by product category. Sales is daily by order."
>
> **You:** "Then both are fact tables at different grains. I'd keep Sales daily and connect both to shared Date and Category tables."
>
> **Interviewer:** "Why not link Targets straight to Products?"
>
> **You:** "One category has many products, so the category repeats in both tables. That gives a many-to-many relationship. A Category table with one row per category fixes it."
>
> **Interviewer:** "A manager adds customer name to the report. What happens to the target?"
>
> **You:** "Targets has no customer, so the filter can't reach it, and every customer shows the same full target. I'd make the measure return blank at that level."
>
> **Interviewer:** "It's the 10th and we've sold ₹9 lakh against a target of ₹31 lakh. Are we failing?"
>
> **You:** "No. For 10 of 31 days, the target to date is ₹10 lakh, so we're at 90%, not 29%. If weekends or festivals sell more, I'd split the target by working days or last year's pattern."

### DAX

```dax
Total Sales = SUM ( Sales[Amount] )

Target =
IF (
    ISCROSSFILTERED ( Customers ) || ISFILTERED ( Products[ProductName] ),
    BLANK (),
    SUM ( Targets[TargetAmount] )
)

Target to Date =            -- use with one month selected
VAR LastSale = CALCULATE ( MAX ( Sales[OrderDate] ), ALL ( Sales ) )
VAR DaysInMonth = COUNTROWS ( 'Date' )
VAR DaysPassed = COUNTROWS ( FILTER ( 'Date', 'Date'[Date] <= LastSale ) )
RETURN
    [Target] * DIVIDE ( DaysPassed, DaysInMonth )

Achievement % = DIVIDE ( [Total Sales], [Target to Date] )
```

**Check it:** compare one month and one category with SQL, and check that the total target matches the source file.

---

## SC11. A many-to-many relationship gives wrong totals. How do you find and fix it?

### Correct answer (say this)

"Many-to-many means the joining column has repeated values in both tables. First I find out why, by comparing the row count with the distinct count of the key.

If it's duplicates by mistake, I clean them. If two fact tables are joined directly, I add shared dimensions between them. If it's a real many-to-many, I use a bridge table with one row per pair.

Then I check one customer and the grand total against SQL."

### Find the cause

| Cause | Example | Fix |
|---|---|---|
| Duplicates by mistake | Product P101 appears twice in Products | Remove duplicates in SQL or Power Query |
| Two fact tables joined directly | Sales joined to Targets | Put shared dimensions between them |
| Really many-to-many | Students and courses | Add a bridge table |

```sql
-- Any rows returned mean the key isn't unique
SELECT product_id, COUNT(*) AS row_count
FROM products
GROUP BY product_id
HAVING COUNT(*) > 1;
```

### What a bridge table looks like

One student takes many courses, and one course has many students. Enrolment holds one row for each pair:

| Student | Course |
|---|---|
| Amit | SQL |
| Amit | Power BI |
| Priya | SQL |

```text
Students  ->  Enrolment  <-  Courses
```

### The conversation

> **Interviewer:** "Your report has a many-to-many relationship and the totals look wrong. What do you do?"
>
> **You:** "First I'd find out why it's many-to-many. Is the key unique in the table that should be the 'one' side? I'd compare row count with distinct count."
>
> **Interviewer:** "There are no duplicates by mistake. One bank account can belong to several customers."
>
> **You:** "Then it's a real many-to-many. I'd add a bridge table with one row per customer and account."
>
> **Interviewer:** "Amit and Priya share an account with ₹1 lakh. The report shows ₹1 lakh for each, and a total of ₹1 lakh. Is the total wrong?"
>
> **You:** "No, the total is right. It's one account, so it shows under both customers but counts once in the total."
>
> **Interviewer:** "The manager wants the rows to add up."
>
> **You:** "Then I'd agree a share for each customer with the business, for example 50% each, and store it in the bridge. Each row shows ₹50,000 and the total is still ₹1 lakh. I'd call it 'allocated balance', so nobody mixes it up with the full balance."

### DAX

```dax
-- Full balance: ₹1 lakh for each person, ₹1 lakh in total
Balance =
CALCULATE (
    SUM ( Accounts[Balance] ),
    CROSSFILTER ( Bridge[AccountKey], Accounts[AccountKey], BOTH )
)

-- Allocated balance: the rows add up to the total
Allocated Balance =
SUMX ( Bridge, Bridge[Share] * RELATED ( Accounts[Balance] ) )
```

### Follow-ups
- **Why CROSSFILTER instead of two-way filtering in the model?** "It turns on two-way filtering only inside this measure. Doing it for the whole model can slow the report and give confusing totals."
- **Why not always divide by 2?** "Three people may share an account, or the split may be 70–30. The share has to come from the business."
