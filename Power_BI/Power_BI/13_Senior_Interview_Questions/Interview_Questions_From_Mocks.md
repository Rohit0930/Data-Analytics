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
- For the 40%, use one answer only: [Project deep dives, Q2](../../../Managerial_Round/Managerial_Questions/Model_Answers/02-project-deep-dives.md).

---

## Q5. Regional managers see only their region (Mock 02, 2026-12-13)
**Question:** In the Xiaomi reconciliation dashboard, each regional finance manager should see only their region; the head of finance sees everything. 30 regions, managers change often. How do you set it up?

**Correct answer: dynamic row-level security (RLS)**
1. Create a **security table**, `UserRegion`, with one row per user per region: `UserEmail | Region`. Keep it in a SQL table or SharePoint list so the business can maintain it without republishing.
2. Relate it to the Region dimension (`UserRegion[Region]` → `Region[Region]`, single direction, so the filter flows from security table to region to fact).
3. Create **one** role, "Regional", with this filter on the `UserRegion` table:
   ```DAX
   [UserEmail] = USERPRINCIPALNAME()
   ```
4. In the Power BI Service, add the managers (or better, an Azure AD security group) to the role.
- One role works for all 30 regions; when a manager changes, you update a row in the table, not the model.
- A manager covering two regions simply gets two rows.

---

## Q6. How does the head of finance see everything? (Mock 02, 2026-12-13)
**Correct answer:**
- **Not** by leaving them out of all roles. Once RLS is on, a user who has only Viewer access and belongs to no role sees **nothing** (they get an error), not everything.
- Option 1 (simplest): create a second role, "All Regions", with **no filter**, and add the head of finance there. Power BI combines roles, so they see all data.
- Option 2: keep one role and add an `IsAdmin` flag in the security table:
  ```DAX
  VAR _me = USERPRINCIPALNAME()
  RETURN
      LOOKUPVALUE ( Users[IsAdmin], Users[UserEmail], _me ) = TRUE ()
      || CONTAINS ( FILTER ( UserRegion, UserRegion[UserEmail] = _me ), UserRegion[Region], Region[Region] )
  ```
  (applied on the Region table)
- Note: workspace Admins, Members and Contributors bypass RLS; give business users the **Viewer** role or share the app.

---

## Q7. How do you test RLS before going live? (Mock 02, 2026-12-13)
**Correct answer:**
- In **Power BI Desktop**: Modeling → **View as** → tick the role and "Other user", enter a manager's email. Check totals, slicers and every page.
- In the **Service**: dataset → Security → the role → **Test as role**, with a real user's email.
- Check the numbers: the sum of all regional views should equal the head of finance's total.
- Test edge cases: a user in two regions, a user in no region (should see nothing), and the admin user.
