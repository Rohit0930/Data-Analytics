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

---

## SC5. The model has many calculated columns and complex relationships. How do you optimise it?

### Correct answer (say this)

"I measure first, because slow visuals, a large file and a slow refresh have different causes.

I use Performance Analyzer for slow visuals and DAX Studio's VertiPaq Analyzer to see which columns take the most memory. Then I remove columns nobody uses, move row-level calculations to SQL or Power Query, and replace calculated columns that only feed totals with measures.

After that I simplify the model to a star schema with one-way filters, and check that the key totals haven't changed."

**Remember:** measure → remove → move upstream → measures → star schema → check.

### Which tool for which problem

| Problem | Tool | What to look for |
|---|---|---|
| A visual is slow | Performance Analyzer | DAX query time against visual display time |
| The file is large | DAX Studio, VertiPaq Analyzer | The columns using the most memory |
| A measure is slow | DAX Studio, Server Timings | Formula engine against storage engine time |
| Refresh is slow | Power Query | Whether query folding works, slow sources, heavy steps |
| Rules are broken | Tabular Editor, Best Practice Analyzer | Unused columns, two-way filters |

### Calculated column or measure?

| | Calculated column | Measure |
|---|---|---|
| When it's calculated | At refresh | When a visual asks for it |
| Stored in the file | Yes, so the file gets bigger | No, only the formula is saved |
| Use it for | Slicers, axes, fixed groups such as age band | Totals, %, year on year, ratios |

**Better than a calculated column:** create it in SQL or Power Query. It usually compresses better, and every report can use it.

### Storage engine and formula engine
- **Storage engine:** reads and adds up data from memory. It's fast and uses several processor cores.
- **Formula engine:** does the complex logic. It works on one core, so a slow measure often spends most of its time here.

Both are about **query speed**. Calculated columns are about **memory and refresh time**.

### The conversation

> **Interviewer:** "The model has many calculated columns and complex relationships. The file is large and refresh is slow. How would you optimise it?"
>
> **You:** "Is the main complaint the file size, the refresh time or slow visuals? Each has a different cause."
>
> **Interviewer:** "File size and refresh."
>
> **You:** "Then I'd start with VertiPaq Analyzer in DAX Studio to find the biggest columns. How many calculated columns are there, and does anyone use all of them?"
>
> **Interviewer:** "About 40. We don't know who uses them."
>
> **You:** "I'd check visuals, measures, relationships, sort-by columns and row-level security, and remove the ones nobody uses. For the rest: if it's fixed for each row, I'd move it to SQL. If it only feeds a total or a %, I'd make it a measure."
>
> **Interviewer:** "What else makes the file large?"
>
> **You:** "Columns with many different values, such as date with time, long IDs and decimals. I'd split date and time, round decimals and drop IDs nobody needs. I'd also turn off auto date/time, because it creates a hidden date table for every date column."
>
> **Interviewer:** "And the complex relationships?"
>
> **You:** "I'd move to a star schema: facts in the middle, dimensions around them, one-way filters, and no fact joined to another fact."
>
> **Interviewer:** "How do you know you haven't broken anything?"
>
> **You:** "I save the key totals before I start and compare them after each change. I also report file size, refresh time and page load, before and after."

### Follow-ups
- **Does removing visuals make the file smaller?** "Not really. It makes the page load faster, because fewer queries run. File size comes from the data."
- **What if the source is slow?** "I'd check that Power Query steps fold back to the source, filter early, load only the columns I need, and use incremental refresh for large tables."
- **When would you keep a calculated column?** "When users need it on a slicer or axis and I can't create it in the source or Power Query."

---

## SC10. Explain VALUES, DISTINCT, HASONEVALUE and SELECTEDVALUE, with examples

### Correct answer (say this)

"VALUES and DISTINCT both return a table of unique values. The difference is that VALUES also includes the blank row Power BI adds when the fact table has keys missing from the dimension.

HASONEVALUE returns true or false: is exactly one value visible in this column? SELECTEDVALUE returns that one value, or a default if there are none or several.

I use VALUES to loop over what's visible, DISTINCT to count real members, HASONEVALUE to hide results on the total row, and SELECTEDVALUE for dynamic titles."

**Remember:** list → list without the extra blank → yes or no → the one value or a default.

### Side by side

| Function | Returns | Use it for |
|---|---|---|
| `VALUES ( column )` | A table of unique values, plus the blank row for unmatched keys | Looping over visible values |
| `DISTINCT ( column )` | A table of unique values, without that extra blank row | Counting real members |
| `HASONEVALUE ( column )` | TRUE or FALSE | Hiding a result on the total row |
| `SELECTEDVALUE ( column, default )` | One value, or the default | Dynamic titles, what-if slicers |

### One example for all four

The Customers table has regions North, South and East.

| Slicer | VALUES | HASONEVALUE | SELECTEDVALUE with "All Regions" |
|---|---|---|---|
| Nothing selected | North, South, East | FALSE | All Regions |
| North | North | TRUE | North |
| North and South | North, South | FALSE | All Regions |

If some sales belong to a customer who isn't in the Customers table, VALUES also returns a blank row when nothing is selected. DISTINCT doesn't.

### DAX

```dax
-- VALUES: average sales per visible city
Avg Sales per City = AVERAGEX ( VALUES ( Customers[City] ), [Total Sales] )

-- DISTINCT: count real products
Real Products = COUNTROWS ( DISTINCT ( Products[ProductKey] ) )

-- HASONEVALUE: show the rank on each region, not on the total
Region Rank =
IF (
    HASONEVALUE ( Customers[Region] ),
    RANKX ( ALL ( Customers[Region] ), [Total Sales] )
)

-- SELECTEDVALUE: dynamic title
Report Title = "Sales for " & SELECTEDVALUE ( Customers[Region], "All Regions" )
```

### The conversation

> **Interviewer:** "What's the difference between VALUES and DISTINCT?"
>
> **You:** "Both return a table of unique values. VALUES adds a blank row if the fact table has keys that don't exist in the dimension. DISTINCT doesn't."
>
> **Interviewer:** "VALUES gives 101 products and DISTINCT gives 100. What does that tell you?"
>
> **You:** "Some sales have a product key that isn't in the Products table. It's a data quality problem, so I'd fix the Products table instead of hiding the blank."
>
> **Interviewer:** "I want the title to show the selected region, or 'All Regions' if nothing is selected."
>
> **You:** "I'd use SELECTEDVALUE with 'All Regions' as the default."
>
> **Interviewer:** "And if the user picks two regions?"
>
> **You:** "It also shows 'All Regions', which would be misleading. If users can pick several, I'd use CONCATENATEX to list the names."

### Follow-ups
- **How are HASONEVALUE and SELECTEDVALUE related?** "SELECTEDVALUE is a short form of: IF HASONEVALUE, return VALUES, otherwise return the default."
- **Does SELECTEDVALUE change the filters?** "No. It only reads what's selected. To remove filters I'd use ALL or REMOVEFILTERS."
- **Does DISTINCT ignore blanks?** "Only the extra blank row that Power BI adds. If the column itself has a blank value, DISTINCT still returns it."
