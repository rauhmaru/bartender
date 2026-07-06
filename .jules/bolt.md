# Performance Learnings & Patterns

## TinyDB Single Item Lookups
When searching for a single item by a unique ID using `tinydb`, avoid using `table.search(Query.id == id)` as it will perform a full scan of the dataset. Instead, use `table.get(Query.id == id)` which will stop searching and return early upon the first match, resulting in significant speedups (e.g. O(N) scan but halts early, up to ~170x faster if found near the beginning of the list).
## 2026-06-25 - Optimize TinyDB Existence Checks
**Learning:** Using `table.search(query)` forces TinyDB to perform a full table scan and instantiate all matching documents, which is inefficient for simple existence checks.
**Action:** Always use `table.contains(query)` instead of `len(table.search(query)) > 0` or checking the truthiness of the returned list. This short-circuits evaluation, returning True immediately upon finding the first match and significantly improving performance.
## 2024-07-06 - Filter data before O(N) mapping operations
**Learning:** In scenarios where a list undergoes a mapping or transformation (e.g. mapping DB models to dictionaries), performing the filter *after* the transformation is highly inefficient. It processes and allocates memory for elements that are immediately discarded.
**Action:** Always fetch the base DB collection, apply any required filters (or limits/slices) on the raw DB objects first, and only then pass the reduced subset to mapping/formatting functions. This avoids unnecessary O(N) operations and memory overhead.
