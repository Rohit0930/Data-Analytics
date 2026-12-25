# My Answers: Questions and Answers

# Story 3: Xiaomi Partner Reconciliation

---

## Q1: Tell me about a time you had to deliver numbers that finance had to trust completely.

"At Xiaomi, the finance team had to reconcile their own sales records against data from partners: e-commerce platforms like Flipkart, Amazon and Tata CLiQ, banks like ICICI, IDFC and HDFC, and merchant apps. They needed to know what partners owed them, what they owed partners, and their profit or loss on each. It was all manual. They exported data from their RAS system, ran lookups against the partner's Excel and built pivots. Each reconciliation took about five working days.

I automated it. I pulled the RAS data from PostgreSQL with SQL, loaded the partner files in Python with pandas, and matched them at an aggregated level: by month, product, SKU and region. Where totals didn't match, I drilled down to order level to find the exact orders causing the gap. Then I built Power BI dashboards connected directly to the database, so finance just appends the partner's new file and sees the reconciled numbers, with profit, loss and variance.

The result: the first time, it took three days instead of five, including building the code. After that, each repeat run took one to two hours.

What I learned is that finance trusts a tool only when every mismatch can be traced back to the order."

---

## Q2: What exactly were you reconciling?

"Xiaomi's own records, the RAS data, against the files each partner sent, usually Excel or CSV. For each partner, finance needed three answers: how much the partner owed Xiaomi, how much Xiaomi owed the partner, and the resulting profit or loss."

---

## Q3: Why did you match at an aggregated level instead of order by order?

"Finance needed the totals to agree by month, product, SKU and region, so that's the level I matched at. It's faster and easier to read. Order-level matching for every record would be slow and noisy. So I only go down to order level where an aggregated total doesn't match, to find exactly which orders cause the difference."

---

## Q4: What happens when the numbers don't match?

"The mismatch shows up at the aggregated level, for example a month and SKU where RAS and the partner disagree. Then I drill down to order level for just that slice, to find the specific orders causing the gap. That way finance doesn't just see that there's a difference, they see exactly where it comes from."

---

## Q5: Why did you use both SQL and Python?

"The RAS data lives in a PostgreSQL database, so SQL was the right tool to extract it. The partner data comes as Excel or CSV files, so Python with pandas was the right tool to load and process those. Then the matching brings the two together."

---

## Q6: How does the finance team use it now?

"They don't reconcile by hand any more. When a partner sends a new file, they append it to the existing data. Power BI is connected directly to the database and the partner data, so the reconciled values, profit and loss percentages and variances update automatically."

---

## Q7: What did the dashboards show?

"For each partner: the amount receivable, the amount payable, profit and loss, percentage profit or loss, and the variance between RAS and the partner's numbers, by month, product, SKU and region. Where there's a variance, finance can see which orders are behind it."

---

## Q8: How did you measure the time saving?

"By comparing the old manual process with the new one. By hand, a reconciliation took finance about five working days. My first automated one took three days, including building the code. Once the code was ready, each repeat run took one to two hours."

---

## Q9: If it's automated, why did it take three days?

"That was the first time only. Those three days included building the code. After that the code already existed, so the same reconciliation took one to two hours each time."

---

## Q10: Was this one project?

"No, it was a series of reconciliation projects for different partner segments: e-commerce platforms, banks and merchant apps, on a weekly or monthly cycle. Once the approach worked, I applied the same pattern to each new partner type."

---

## Q11: How did you earn finance's trust in an automated number?

"By making every number traceable. A total on its own isn't enough for finance. So whenever a total didn't match, the dashboard let them drill down to the exact orders causing it. Once they could check any difference themselves, they trusted the tool instead of rebuilding it in Excel."
