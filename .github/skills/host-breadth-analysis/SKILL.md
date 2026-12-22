---
name: host-breadth-analysis
description: calculate and audit drosophila host breadth u and cumulative distinct common resource kinds v; use when recomputing species summary, deduplicating resources or checking category counts.
---
# Host breadth calculations
1. Read the approved protocol and current workbook column headers before computing.
2. U = count of distinct qualifying Yes categories per species under the approved association rule; never count repeated evidence within a category twice.
3. V = cumulative number of distinct common resource kinds for the species, deduplicated across all supporting studies. Do not count Latin names, cultivars or varieties as different kinds solely because names differ. Preserve a mapping of source strings to normalized common kind.
4. Keep unknowns distinct from explicit negatives; do not infer absence from no records.
5. Produce species, U previous/proposed, V previous/proposed, qualifying evidence IDs, deduplication decisions and unresolved questions. Do not silently replace user-entered summary values.
Example: two studies of the same apple resource contribute one common kind to V.
