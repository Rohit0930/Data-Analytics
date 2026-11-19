# Business & Analytics — Questions from Mock Interviews

Questions actually asked in mock interviews, with a model answer and how I answered. Newest at the bottom.

---

## Q1. Did the campaign actually work? (Mock 01, 2026-11-19)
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

---

## Q2. Explaining the ARR snowball (Mock 01, 2026-11-19)
**Question:** How did you get from Beginning of Period ARR to Ending ARR?

**Model answer (business view; SQL in [SQL questions](../SQL/Interview_Questions_From_Mocks.md#q2-arr-movement-classification-mock-01-2026-11-19)):**
- Opening ARR + New + Upsell + Cross-sell − Downsell − Churn = Closing ARR.
- NRR = (Opening + Upsell + Cross-sell − Downsell − Churn) / Opening → growth from existing customers.
- GRR = (Opening − Downsell − Churn) / Opening → retention, ignores expansion, max 100%.
- Always reconcile the snowball total to the finance closing ARR before publishing.
