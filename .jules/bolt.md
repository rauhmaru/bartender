# Performance Learnings & Patterns

## TinyDB Single Item Lookups
When searching for a single item by a unique ID using `tinydb`, avoid using `table.search(Query.id == id)` as it will perform a full scan of the dataset. Instead, use `table.get(Query.id == id)` which will stop searching and return early upon the first match, resulting in significant speedups (e.g. O(N) scan but halts early, up to ~170x faster if found near the beginning of the list).
## 2026-06-25 - Optimize TinyDB Existence Checks
**Learning:** Using `table.search(query)` forces TinyDB to perform a full table scan and instantiate all matching documents, which is inefficient for simple existence checks.
**Action:** Always use `table.contains(query)` instead of `len(table.search(query)) > 0` or checking the truthiness of the returned list. This short-circuits evaluation, returning True immediately upon finding the first match and significantly improving performance.

## 2024-05-18 - Optimized `remover_produto` Nested Loop
**Learning:** Found an `O(N*M)` Python-side nested loop and full table scan `cocktails_table.all()` inside `remover_produto`. In TinyDB, we can efficiently check for the existence of an item within a nested list (like checking if a product is used in a cocktail's ingredients) by using `table.contains(Query().nested_list.any(Query().field == value))`. This offloads the evaluation to TinyDB and halts upon the first match, preventing unnecessary full table reads and memory overhead.
**Action:** Always prefer `table.contains(...)` with `.any()` over pulling all records and manually scanning nested arrays in Python.
