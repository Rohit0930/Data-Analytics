# Python + Airflow Tracker

Coach reads this at the start of every session. Anything in "Syntax I forgot" must come back in warm-ups within 3 days, until it's right **twice in a row**.

---

## ▶ Resume point

**Next session:** Day 2 (P2: tuples, sets, conversions), **resume at Q2**, comparing two lists. Warm-up and Q1 are already done.

Q2 waiting for you:
```python
crm     = [101, 102, 103, 104, 105]
billing = [103, 104, 105, 106, 107]
```
1. IDs in **both** lists
2. IDs in `crm` but **missing** from `billing`
3. IDs in **only one** list (not both)
4. Check `[1, 2, 3]` and `[3, 2, 1]` hold the same items ignoring order → `True`

After Q2: 3–4 more P2 questions (duplicates, `==` vs `is`, mutable vs immutable, list → dict, 1-crore follow-up), then syntax cards.

---

## Syntax I forgot (active list)

| # | Card | First missed | Last tested | Right in a row | Status |
|---|---|---|---|---|---|
| 1 | Create a list: `nums = [10, 20, 30]` (not `list[...]`; `list(...)` converts) | Day 1 | Day 2 ✓ | 1 | active |
| 2 | Add to end: `nums.append(60)` (`.add()` is for sets) | Day 1 | Day 1 | 0 | active |
| 3 | Remove by value: `nums.remove(20)`: ONE value, deletes first match only, returns None | Day 1 | Day 2 ✗ (wrote `ids.remove([5,3,8])`) | 0 | active ⚠ missed twice |
| 4 | Remove + return: `last = nums.pop()`; `nums.pop(i)` takes an INDEX, not a value | Day 1 | Day 2 ✓ | 1 | active |
| 5 | Delete by position: `del nums[1]` (keyword; also `del nums[1:3]`) | Day 1 | Day 1 | 0 | active |
| 6 | `x.sort()` sorts in place and returns None; `y = sorted(x)` returns new list | Day 1 | Day 1 | 0 | active |
| 7 | Comprehension order: `[x * 2 for x in sales if x > 100]` (result → loop → filter) | Day 1 | Day 2 ✓ | 1 | active |
| 8 | Comprehension with else: `[x * 2 if x > 100 else x for x in sales]` (if/else before for) | Day 1 | Day 1 | 0 | active |
| 9 | Booleans are capitalised: `True` / `False` | Day 1 | Day 1 | 0 | active |
| 10 | Top N: `sorted(sales, reverse=True)[:3]` | Day 1 | Day 2 ✓ | 1 | active |
| 11 | Top N on huge data: `import heapq; heapq.nlargest(3, sales)` (O(n log k)); pandas `.nlargest(3)`; SQL `ORDER BY ... DESC LIMIT 3` | Day 1 | Day 1 | 0 | active |
| 12 | Changing a tuple → `TypeError: 'tuple' object does not support item assignment` (tuples are immutable). Say the error name. | Day 2 | Day 2 | 0 | active |
| 13 | Unique but keep order: `list(dict.fromkeys(cities))` (`set()` loses order) | Day 2 | Day 2 | 0 | active |

## Mastered (right twice in a row)

| Card | Mastered on |
|---|---|
| | |

## Strengths seen
- append vs extend vs insert (Day 1, 5/5)
- Slicing incl. negative index, step, reverse (Day 1, 5/5)
- Conversions `tuple(x)`, `list(t)`, `set(x)` (Day 2, right first time)

---

## Revision notes (read before an interview)

### Lists (Day 1)
```python
nums = [10, 20, 30, 40, 50]          # create
nums[-1]        # last item → 50
nums[:3]        # first 3 → [10, 20, 30]
nums[1:4]       # index 1 to 3 → [20, 30, 40]
nums[::2]       # every 2nd → [10, 30, 50]
nums[::-1]      # reversed copy
len(nums)       # count

nums.append(60)          # add ONE item at end (even a list → nested)
nums.extend([70, 80])    # add EACH item
nums.insert(0, 5)        # insert at index

nums.remove(20)          # by VALUE, first match, returns None
x = nums.pop()           # last item, returns it
nums.pop(1)              # by INDEX, returns it
del nums[1]              # by INDEX, keyword, no return

nums.sort()                      # in place, returns None  ← y = x.sort() gives None!
new = sorted(nums)               # new list, original unchanged
new = sorted(nums, reverse=True) # highest first

[x * 2 for x in sales if x > 100]          # result → for → if
[x * 2 if x > 100 else x for x in sales]   # if/else BEFORE for

sorted(sales, reverse=True)[:3]  # top 3
import heapq
heapq.nlargest(3, sales)         # top 3 on huge data
```
**Interview lines:**
- "`sort()` sorts in place and returns None; `sorted()` works on any iterable and returns a new list."
- "`append` adds one element; `extend` adds each element of an iterable."
- "For top-N on crores of rows I avoid full sort: `heapq.nlargest`, pandas `nlargest`, or push to SQL with `ORDER BY … LIMIT`."

### Tuples, sets, conversions (Day 2, in progress)
```python
t = tuple(cities)                 # list → tuple
back = list(t)                    # tuple → list
u = set(cities)                   # unique, NO order
u = list(dict.fromkeys(cities))   # unique, KEEPS order
t[0] = "Mumbai"                   # TypeError: 'tuple' object does not support item assignment
```
**Interview line:** "Lists are mutable; tuples are immutable, so they're safer for fixed data, slightly faster, and can be dict keys."

---

## Session log

| Date | Day | Topic | Warm-up | Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Avg (Qs) | Weakest point |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Sun 13 Dec 2026 | 1 | Lists | 3/5 | 5 (append/extend/insert) | 1 (remove/pop/del) | 2 (sort vs sorted) | 2 (list comprehension) | 5 (slicing) | 2 (top N + scale) | 2.8 | Mixing up which list method takes a value vs an index (remove/pop/add), plus comprehension order |
| Sun 13 Dec 2026 (extra, partial) | 2 | Tuples, sets, conversions | 4/5 | 4 (conversions + tuple immutability) | pending | pending | pending | pending | pending | 4.0 so far | `remove()` syntax again: passed a list instead of one value. Name exact error types. |

---

## Sunday tests

| Date | Covered | Score /10 | Notes |
|---|---|---|---|
| | | | |
