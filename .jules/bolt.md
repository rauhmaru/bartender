# Performance Learnings & Patterns

## TinyDB Single Item Lookups
When searching for a single item by a unique ID using `tinydb`, avoid using `table.search(Query.id == id)` as it will perform a full scan of the dataset. Instead, use `table.get(Query.id == id)` which will stop searching and return early upon the first match, resulting in significant speedups (e.g. O(N) scan but halts early, up to ~170x faster if found near the beginning of the list).
## 2026-06-25 - Optimize TinyDB Existence Checks
**Learning:** Using `table.search(query)` forces TinyDB to perform a full table scan and instantiate all matching documents, which is inefficient for simple existence checks.
**Action:** Always use `table.contains(query)` instead of `len(table.search(query)) > 0` or checking the truthiness of the returned list. This short-circuits evaluation, returning True immediately upon finding the first match and significantly improving performance.
## 2026-06-25 - Optimize TinyDB Nested List Existence Checks
**Learning:** Using `table.all()` and iterating in Python to check if a nested attribute exists (like a product ID inside a cocktail's ingredients list) is highly inefficient as it fetches the entire table into memory and instantiates all records.
**Action:** Always use TinyDB's `table.contains(Query().nested_list.any(Query().field == value))` to short-circuit the evaluation. This halts processing immediately on the first match and significantly reduces memory usage and execution time.
