# Power BI — Questions from Mock Interviews

Questions actually asked in mock interviews, with a model answer and how I answered. Newest at the bottom.

---

## Q1. Hummel data model design (Mock 01, 2026-11-19)
**Question:** Sales, purchase orders, returns, backlog and inventory: how many fact tables, which shared dimensions, and why?

**My answer:** One fact table with flags (return value etc.) in a star schema.

**Model answer:**
- Separate fact tables by **grain**: Sales (order line), Returns (return line), Purchase Orders (PO line), Backlog (open orders), Inventory (product × facility × day snapshot).
- **Shared (conformed) dimensions:** Date, Product, Customer, Channel, Facility. One date table drives all facts.
- Why not one fact: different grains in one table cause wrong sums, many blank columns, and confusing measures. Separate facts with shared dimensions let one slicer filter everything correctly.
- Returns could sit in the sales fact as negative rows if the grain matches; inventory cannot.

---

## Q2. Inventory as a snapshot (Mock 01, 2026-11-19)
**Question:** Inventory is stock on hand per day. How does it fit, and what happens if a user sums it across a month?

**My answer:** Unclear; described reducing inventory per purchase.

**Model answer:**
- Inventory is a **semi-additive** measure: it adds across products and facilities, but **not across time**. Summing 30 days of closing stock gives a meaningless number.
- Store it in its own snapshot fact (product × facility × date, closing quantity and value).
- Use a measure that takes the last date in the period (Q3).

---

## Q3. Closing stock DAX, including missing last day (Mock 01, 2026-11-19)
**Question:** Show closing stock for the month. What if the last day (Sunday) has no data?

**My answer:** Last-date logic correct after clarification. Missing day: "use working day" (unclear).

**Model answer:**
```DAX
Closing Stock =
CALCULATE (
    SUM ( Inventory[StockQty] ),
    LASTNONBLANK ( 'Date'[Date], CALCULATE ( SUM ( Inventory[StockQty] ) ) )
)
```
- `LASTDATE('Date'[Date])` returns blank if the 31st has no row; `LASTNONBLANK` falls back to the last date that has stock.
- Simpler alternative when the data date is reliable: `CALCULATE(SUM(...), FILTER(ALL('Date'), 'Date'[Date] = MAX(Inventory[Date])))`, scoped to the current period.
- Interview line: "Stock is semi-additive, so I take the last available value in the period rather than summing."

---

## Q4. Copilot and the 40% reporting-time claim (Mock 01, 2026-11-19)
**Question:** What did GenAI insight generation actually look like, and how did you make sure answers were correct?

**My answer:** Stakeholders ask Copilot directly instead of requesting visuals; added descriptions, synonyms, business-friendly names. Good answer.

**Model answer additions:**
- Prepare the model: clear table/column names, descriptions, synonyms, hide technical columns, mark the Date table, set default summarisation.
- Use AI instructions and verified answers for the most common questions.
- Validate: test the top 20 business questions and compare against existing reports before release.
- Quantify the 40%: e.g. "ad hoc requests went from ~10 hours a week to ~6".
