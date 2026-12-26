# Block 4: Power BI Data, Refresh, Migration and Speed

**To revise:** cover the correct answer, say yours out loud, then compare. These are type 3 questions: one-line answer → grain → approach → edge cases → how I'd check it.

The Power Query and DAX code here hasn't been run. Test it once in your own file.

---

## SC3. Monthly files keep changing column names. How do you combine them in Power Query?

### Correct answer (say this)

"I connect to the folder, so new files are picked up automatically. I keep a small mapping table with the old column names and the correct ones, and rename each file's columns from it before combining.

When a new name appears next month, I add one row to the mapping table. The code doesn't change.

If a required column is missing, I don't let it pass silently. I leave that file out, list it in a check table, and tell the owner. Then I compare row counts and totals with the source files."

**Remember:** folder → mapping table → rename → combine → check missing columns.

### The mapping table

Name it `ColumnMap`. It can live in Excel or SharePoint, so the business can update it.

| OldName | NewName |
|---|---|
| cust id | CustomerID |
| customer_no | CustomerID |
| customerid | CustomerID |
| sales amt | Amount |
| amount | Amount |
| total sales | Amount |

Write the old names in small letters, and include the correct names too. Power Query treats "Amount" and "amount" as different names.

### The conversation

> **Interviewer:** "You get a sales file every month, but the column names keep changing. How would you combine them automatically?"
>
> **You:** "Are the files in one folder, and does only the name change, or also the meaning of the columns?"
>
> **Interviewer:** "One folder. Only the names change."
>
> **You:** "Then I'd use the folder connector and rename the columns in each file from a mapping table before combining them."
>
> **Interviewer:** "Next month the column is called 'Client Code'. What happens?"
>
> **You:** "My check shows that CustomerID is missing for that file. I add one row to the mapping table, 'client code' to CustomerID, and refresh. No code change."
>
> **Interviewer:** "What if a file has no Amount column at all? Should the refresh fail?"
>
> **You:** "I'd load the good files and leave that one out, but show it clearly in a check table and on the report. If I filled it with blanks, sales would look low and nobody would know why. If finance needs a complete month, I'd rather stop the refresh."
>
> **Interviewer:** "How do you know everything loaded correctly?"
>
> **You:** "I keep the file name on every row, then compare row count and total amount per file with the source."

### Power Query

```powerquery
let
    Required = {"OrderID", "OrderDate", "CustomerID", "Product", "Amount"},
    Map = Table.TransformColumns(ColumnMap,
            {{"OldName", each Text.Lower(Text.Trim(_)), type text}}),

    // 1. Connect to the folder; skip temporary Excel files
    Source = Folder.Files("C:\Sales\Monthly"),
    Files = Table.SelectRows(Source, each
            Text.Lower([Extension]) = ".xlsx" and not Text.StartsWith([Name], "~$")),

    // 2. Open one file and rename its columns from the mapping table
    FixNames = (content as binary) as table =>
        let
            Book = Excel.Workbook(content, true),
            Sheet = Table.SelectRows(Book, each [Kind] = "Sheet"){0}[Data],
            Renamed = Table.TransformColumnNames(Sheet, (c) =>
                let
                    k = Text.Lower(Text.Trim(c)),
                    hit = Table.SelectRows(Map, each [OldName] = k)
                in
                    if Table.IsEmpty(hit) then c else hit{0}[NewName])
        in
            Renamed,

    Opened = Table.AddColumn(Files, "Data", each FixNames([Content])),

    // 3. Check for missing columns
    Checked = Table.AddColumn(Opened, "Missing", each
            Text.Combine(List.Difference(Required, Table.ColumnNames([Data])), ", ")),

    // 4. Combine only the complete files, and keep the file name
    Good = Table.SelectRows(Checked, each [Missing] = ""),
    Kept = Table.SelectColumns(Good, {"Name", "Data"}),
    Combined = Table.ExpandTableColumn(Kept, "Data", Required),
    Typed = Table.TransformColumnTypes(Combined,
            {{"OrderDate", type date}, {"Amount", type number}})
in
    Typed
```

**For the check table:** copy the query, end it at `Checked`, and keep the rows where `Missing` isn't empty. Show only `Name` and `Missing`.

### Edge cases
- Add every required column to the mapping table, not only the ones that changed.
- Rename the columns **before** setting data types, or the type step fails on the old name.
- If two columns in one file map to the same new name, the rename fails. Fix the mapping table.
- `MissingField.UseNull` also stops the error, but it fills the column with blanks and hides the problem.

### Follow-ups
- **What if there are hundreds of files?** "I'd combine them in Python or SQL first. Power Query opens every file on each refresh, so it gets slow."
- **What if the files are on SharePoint?** "I'd use the SharePoint folder connector, so the online refresh doesn't depend on my computer."

---

## SC7. Refresh takes hours, and old records also get updated. How do you use incremental refresh?

### Correct answer (say this)

"Incremental refresh splits the table by date. The first refresh loads everything. After that, only the recent window is refreshed and the older history stays as it is.

The risk is old records. If a 6-month-old order changes and I refresh only the last 30 days, the report misses it. 'Detect data changes' doesn't solve this, because it only checks inside the refresh window.

So I first measure how late the updates arrive, and set the window to cover almost all of them. For anything older, I refresh just the affected partitions, or run a full refresh from time to time. Then I compare monthly totals with the source."

**Remember:** history stays, window refreshes → measure how late changes arrive → handle older changes separately → compare totals.

### Set it up
1. Create two **Date/Time** parameters named exactly `RangeStart` and `RangeEnd`.
2. Filter the table with them. Use "equal to" on one side only, or rows on the boundary load twice.
3. Check **query folding**, so the source does the filtering.
4. Set the policy, for example: keep 5 years, refresh the last 30 days.
5. Publish. The first refresh in the Power BI Service loads everything and creates the partitions.

```powerquery
Filtered = Table.SelectRows(Source, each
    [OrderDate] >= RangeStart and [OrderDate] < RangeEnd)
```

### What happens to a changed record?

Policy: keep 5 years, refresh the last 30 days.

| Changed record | Refreshed? |
|---|---|
| 10 days old | Yes, it's inside the window |
| 6 months old, "detect data changes" off | No |
| 6 months old, "detect data changes" on | **Still no.** It only checks periods inside the window |

**What "detect data changes" really does:** inside the window, it skips the days where nothing changed. It makes the refresh faster. It doesn't look at history.

### How large should the window be? Measure it

```sql
SELECT CASE WHEN last_updated::date - order_date <= 30 THEN '1. within 30 days'
            WHEN last_updated::date - order_date <= 90 THEN '2. 31 to 90 days'
            ELSE '3. more than 90 days' END AS update_delay,
       COUNT(*) AS records,
       ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 1) AS pct
FROM sales
GROUP BY 1
ORDER BY 1;
```

If 99% of the changes arrive within 30 days, use 30 days and handle the other 1% separately.

### How to refresh only one old period

**Think of drawers.** Incremental refresh splits the table by date, like a cabinet with one drawer per period. Each drawer is a **partition**. The daily refresh opens only the recent drawers. If an order from June changes, you want to refill only the June drawer, not the whole cabinet.

**The XMLA endpoint** is a connection address for the model. It lets tools such as SQL Server Management Studio (SSMS) connect and refresh one partition. The normal Refresh button can't do that.

**Step 1:** find which old months changed since yesterday.

```sql
SELECT DATE_TRUNC('month', order_date) AS changed_month,
       COUNT(*) AS changed_rows
FROM sales
WHERE last_updated >= CURRENT_DATE - 1      -- changed since yesterday
  AND order_date   <  CURRENT_DATE - 30     -- outside the refresh window
GROUP BY 1
ORDER BY 1;
```

**Step 2:** connect SSMS to the workspace address, open the table's partitions, and process only the partition that covers that month. Older data may be stored in larger partitions, such as a quarter or a year.

**Step 3:** compare that month's total with the source.

**Automate it:** a scheduled job, for example in Airflow, can run step 1 and refresh only the partitions it finds.

**Licence:** incremental refresh works with Pro. The XMLA endpoint needs Premium, PPU or Fabric capacity. With only Pro, schedule a full reload at a quiet time.

### The conversation

> **Interviewer:** "Your sales table has 5 years of data and refresh takes 3 hours. Some old records also get updated. What would you do?"
>
> **You:** "How old are the records that change? And is there a last-updated column?"
>
> **Interviewer:** "Most change within a month, a few after 6 months. Yes, there's a last-updated column."
>
> **You:** "Then I'd use incremental refresh: keep 5 years and refresh the last 30 days. That covers most of the changes, and each refresh loads far less data."
>
> **Interviewer:** "What about an order from 6 months ago that changes today?"
>
> **You:** "The daily refresh would miss it. I'd use the last-updated column to find which old months changed, and refresh only those partitions through the XMLA endpoint, which needs Premium, PPU or Fabric capacity. Without that, I'd schedule a full reload at a quiet time, for example once a month."
>
> **Interviewer:** "Why not split the table by last-updated date instead of order date?"
>
> **You:** "Because it creates duplicates. The updated row lands in a new partition, and the old copy stays in the old one."
>
> **Interviewer:** "How do you know the numbers are right?"
>
> **You:** "I compare monthly totals between the source and the model. If an old month differs, I refresh that partition."

### Follow-ups
- **What about deleted rows?** "They disappear only when their partition is refreshed. I'd ask the source to mark rows as deleted instead of removing them."
- **What if the query doesn't fold?** "Power BI may read the whole table and filter it afterwards, so refresh stays slow. I'd filter in a SQL view or move the step that breaks folding."
- **What else would you check for a 3-hour refresh?** "Unused columns, calculated columns, slow source queries and missing indexes."

---

## SC12. A client moves Excel reports to Power BI with the same calculations. How do you check they're correct?

### Correct answer (say this)

"Before building, I write down every Excel calculation, including hidden sheets, manual changes and filters, and get the owner to confirm them.

Then I run both reports on the same frozen data and compare from top to bottom: row counts, grand total, then month, region and product. I go down to single rows only where something doesn't match.

I agree the allowed difference with the client, run both reports side by side for one or two cycles, and get sign-off before going live. If Excel turns out to be wrong, I show the client and let them decide. I don't fix it silently."

**Remember:** document → freeze the data → compare top to bottom → run in parallel → sign-off.

### Compare in this order

| Level | What to compare | Only go deeper if it differs |
|---|---|---|
| 1 | Row count | ↓ |
| 2 | Grand total for each KPI | ↓ |
| 3 | By month, region and product | ↓ |
| 4 | Single rows in the part that differs | Find the cause |

Also test filters, blanks, returns and the first month of the year. A matching grand total can hide two mistakes that cancel out, so always check level 3 too.

### Why Excel and Power BI often differ

| Cause | Example |
|---|---|
| Average of averages | Store A: 10 orders, average ₹100. Store B: 90 orders, average ₹200. Excel's average of the two is ₹150. The true average is ₹190 |
| Rounding | Three rows of 10.4: rounding each gives 30, rounding the total gives 31 |
| Manual changes | Someone typed a number over a formula |
| VLOOKUP | It takes only the first match. A join returns every match |
| Hidden or filtered rows | SUM includes them, SUBTOTAL can leave them out |
| Dates saved as text | Power BI may read them wrongly or leave them blank |

### The conversation

> **Interviewer:** "A client wants to move their Excel reports to Power BI without changing any calculations. How would you check the new reports are correct?"
>
> **You:** "Who owns the Excel file, and does anyone change numbers by hand?"
>
> **Interviewer:** "The finance manager owns it. Yes, a few numbers are adjusted every month."
>
> **You:** "Then I'd document every formula and adjustment first, and get finance to confirm the list. The adjustments need their own small table, so they aren't lost."
>
> **Interviewer:** "And how do you compare?"
>
> **You:** "I freeze one dataset and run both on it. Then I go top to bottom: row count, grand total, then month, region and product. Where something differs, I go down to the rows."
>
> **Interviewer:** "Excel shows an average order value of ₹150. Power BI shows ₹190. Which is right?"
>
> **You:** "I'd check whether Excel averages the store averages. If it does, ₹190 is the true average, because the bigger store counts for more. But the client asked for no changes, so I'd reproduce ₹150, show them the difference, and let them decide which to use. Then I'd write down the decision."
>
> **Interviewer:** "When do you go live?"
>
> **You:** "After both reports have matched for one or two cycles and finance has signed off. I'd keep the Excel file as a backup for a while."

### Excel formula for the check

```excel
=IF(ABS(B2 - C2) <= 1, "OK", "CHECK")
```

B2 is the Excel number and C2 is the Power BI number. The allowed difference of 1 is only an example, so agree it with the client.

### Follow-ups
- **What if they need it live in one week?** "I'd move the most used report first, with full checks, and move the others after it. I wouldn't skip the comparison."
- **How do users learn to trust it?** "I show them the side-by-side comparison, and let them drill from a total down to the rows."

---

## SC16. One page of a Power BI report takes 15 seconds to load. What do you do?

### Correct answer (say this)

"I open Performance Analyzer, refresh the page and find the slowest visual. It tells me whether the time goes to the DAX query, to drawing the visual, or to waiting for other visuals.

If it's DAX, I copy the query into DAX Studio and fix the measure: variables instead of repeated calculations, and filters on columns instead of whole tables. If it's the visuals, I reduce how many are on the page and move large tables to a drill-through page.

If the model itself is heavy, I simplify it to a star schema, remove unused columns and use an aggregated table. If it's DirectQuery, I tune the source or move to Import. Then I measure again and check that the totals haven't changed."

**Remember:** find the slowest visual → DAX, visuals or waiting → fix that → measure again.

### What Performance Analyzer tells you

| Where the time goes | What it means | What to fix |
|---|---|---|
| DAX query | The measure or model is slow | Rewrite the DAX, reduce the model |
| Visual display | The visual is heavy to draw | Fewer rows and points, a simpler visual |
| Other | It's mostly waiting for other visuals | Fewer visuals on the page |
| Direct query | The source database is slow | Tune the source, or use Import |

### Slow page or slow refresh? Don't mix them

| Slow page (users click and wait) | Slow refresh (data takes hours to load) |
|---|---|
| Complex measures | Query folding not working |
| Too many visuals | Slow source queries |
| Two-way or many-to-many relationships | Heavy Power Query steps |
| Very detailed data | Calculated columns |

A large model can cause both. Removing unused columns, splitting date and time, and turning off auto date/time all help.

### DAX fixes

```dax
-- Slow: works out last year's sales twice
Growth % =
DIVIDE (
    [Total Sales] - CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) ),
    CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )
)

-- Better: works it out once
Growth % =
VAR LastYear = CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )
RETURN
    DIVIDE ( [Total Sales] - LastYear, LastYear )
```

```dax
-- Slow: filters the whole Sales table
Large Orders = CALCULATE ( [Total Sales], FILTER ( Sales, Sales[Amount] > 1000 ) )

-- Better: filters one column
Large Orders = CALCULATE ( [Total Sales], KEEPFILTERS ( Sales[Amount] > 1000 ) )
```

### The conversation

> **Interviewer:** "One page of your report takes 15 seconds to load. What do you do?"
>
> **You:** "Is it only this page, and is the model Import or DirectQuery?"
>
> **Interviewer:** "Only this page. It's Import."
>
> **You:** "Then the source isn't involved when users click. I'd run Performance Analyzer and look for the slowest visual."
>
> **Interviewer:** "The page has 14 visuals. One table takes 11 seconds, and almost all of it is the DAX query."
>
> **You:** "So I'd start with that table, not the whole model. I'd copy its query into DAX Studio and look at the measure. Does it repeat a calculation or filter the whole Sales table?"
>
> **Interviewer:** "It works out last year's sales twice, and filters the whole Sales table."
>
> **You:** "I'd store last year's sales in a variable and filter only the column it needs. Then I'd ask if users need every row. If not, I'd show the top 20 and move the details to a drill-through page."
>
> **Interviewer:** "And the other 13 visuals?"
>
> **You:** "Each one sends its own query. I'd combine the cards and keep only what supports the decision this page is for."
>
> **Interviewer:** "How do you know it worked?"
>
> **You:** "I run Performance Analyzer again, compare before and after, and check that the totals are the same. My target is under 3 seconds."

### Follow-ups
- **What if every page is slow?** "Then it's probably the model. I'd use VertiPaq Analyzer to find the biggest columns, and check the relationships."
- **What if it's fast on my computer but slow online?** "I'd check the capacity load, how many people use it at the same time, row-level security and the network."
