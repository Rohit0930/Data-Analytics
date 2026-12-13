# Technical Mock Interview 02 — 2026-12-13

**Format:** 30 minutes, voice, resume-based (Xiaomi financial reconciliation), stopped early
**Overall:** Improving. Clearer project explanation than Mock 01; right instincts on joins and RLS. Gaps in NULL handling, RLS for admins, and query tuning.

## Questions asked, with links to the correct answers

| # | Question | Correct answer |
|---|---|---|
| 1 | Walk me through the Xiaomi reconciliation project | [Python Q7](../../Python/Interview_Questions_From_Mocks.md) |
| 2 | Which key do you match on; what if IDs differ? | [SQL Q5](../../SQL/Interview_Questions_From_Mocks.md) |
| 3 | 10,000.00 vs 9,999.50: mismatch or not? | [SQL Q6](../../SQL/Interview_Questions_From_Mocks.md) |
| 4 | Query to label matched, mismatch, only in RAS, only in partner | [SQL Q5](../../SQL/Interview_Questions_From_Mocks.md) |
| 5 | Which column tells you a row is missing? What if an amount is NULL? | [SQL Q5](../../SQL/Interview_Questions_From_Mocks.md) |
| 6 | Regional managers see only their region | [Power BI Q5](../../Power_BI/Power_BI/13_Senior_Interview_Questions/Interview_Questions_From_Mocks.md) |
| 7 | 30 regions: dynamic RLS | [Power BI Q5](../../Power_BI/Power_BI/13_Senior_Interview_Questions/Interview_Questions_From_Mocks.md) |
| 8 | How does the head of finance see everything? | [Power BI Q6](../../Power_BI/Power_BI/13_Senior_Interview_Questions/Interview_Questions_From_Mocks.md) |
| 9 | How do you test RLS? | [Power BI Q7](../../Power_BI/Power_BI/13_Senior_Interview_Questions/Interview_Questions_From_Mocks.md) |
| 10 | 50 million rows, 20-minute query: how do you diagnose and fix it? | [SQL Q7](../../SQL/Interview_Questions_From_Mocks.md) |
| 11 | Same reconciliation in pandas (not answered) | [Python Q8](../../Python/Interview_Questions_From_Mocks.md) |

## Key points to remember
1. Test the **join key** for NULL to find missing rows; compare amounts with **IS DISTINCT FROM** or COALESCE.
2. With RLS on, a user in **no role sees nothing**. Give admins an unfiltered "All Regions" role.
3. Slow query: **EXPLAIN ANALYZE first**, then indexes, then **partition by month**.
4. Tolerance is a **business rule agreed with finance**; say it firmly.
5. pandas: `merge(how="outer", indicator=True, validate="one_to_one")`.

## Delivery
Fewer restarts than Mock 01, but still many "uh". Pause, then say one clean sentence.
