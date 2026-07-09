# Performance Learnings & Patterns

## TinyDB Single Item Lookups
When searching for a single item by a unique ID using `tinydb`, avoid using `table.search(Query.id == id)` as it will perform a full scan of the dataset. Instead, use `table.get(Query.id == id)` which will stop searching and return early upon the first match, resulting in significant speedups (e.g. O(N) scan but halts early, up to ~170x faster if found near the beginning of the list).
## 2026-06-25 - Optimize TinyDB Existence Checks
**Learning:** Using `table.search(query)` forces TinyDB to perform a full table scan and instantiate all matching documents, which is inefficient for simple existence checks.
**Action:** Always use `table.contains(query)` instead of `len(table.search(query)) > 0` or checking the truthiness of the returned list. This short-circuits evaluation, returning True immediately upon finding the first match and significantly improving performance.
## 2026-06-25 - Optimize TinyDB Nested List Existence Checks
**Learning:** Checking for existence in nested lists using Python iteration (e.g., fetching `table.all()` and looping over items) causes unnecessary memory allocations and overhead for discarded items.
**Action:** In TinyDB, efficiently check for the existence of an item within a nested list using `table.contains(Query().nested_list.any(Query().field == value))`. This short-circuits evaluation, returning True immediately upon finding the first match and significantly improving performance compared to a full table scan.
