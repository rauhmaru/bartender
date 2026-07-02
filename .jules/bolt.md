# Performance Learnings & Patterns

## TinyDB Single Item Lookups
When searching for a single item by a unique ID using `tinydb`, avoid using `table.search(Query.id == id)` as it will perform a full scan of the dataset. Instead, use `table.get(Query.id == id)` which will stop searching and return early upon the first match, resulting in significant speedups (e.g. O(N) scan but halts early, up to ~170x faster if found near the beginning of the list).
## 2026-06-25 - Optimize TinyDB Existence Checks
**Learning:** Using `table.search(query)` forces TinyDB to perform a full table scan and instantiate all matching documents, which is inefficient for simple existence checks.
**Action:** Always use `table.contains(query)` instead of `len(table.search(query)) > 0` or checking the truthiness of the returned list. This short-circuits evaluation, returning True immediately upon finding the first match and significantly improving performance.
## 2026-06-25 - Filter Before Data Transformation
**Learning:** In `visualizar_cocktails`, filtering after transforming database records with `listar_cocktails` (which maps IDs to names and restructures data in an `O(N)` operation) resulted in wasted processing and memory allocations for cocktails that were eventually discarded.
**Action:** Always apply filters and limits (slicing) *before* performing expensive transformations, mappings, or joins. By passing pre-filtered data to helper functions (like `listar_cocktails(produtos=produtos, cocktails=cocktails_db)`), processing overhead is minimized, leading to up to ~38% faster route execution times during searches.
