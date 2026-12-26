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
