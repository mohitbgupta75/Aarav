---
name: excel-research-management
description: maintain drosophila host breadth excel workbooks with one species summary row per species and separate evidence rows per paper; use for workbook updates, duplicate consolidation, provenance and recalculation.
---
# Excel research management
1. Inspect the current workbook's actual sheet names, column headers, evidence IDs, formulas, comments and existing values before editing. Use the researcher-designated latest version. The researcher maintains older versions; do not require a new backup for each routine update.
2. **Species summary:** Maintain exactly one row per confirmed species. Before inserting, match existing species and documented synonyms. When the species already exists, update the same row with additional categories, evidence sources, notes and recalculated U/V. Never add one summary row per paper.
3. When multiple summary rows are verified to represent the same species, merge every unique classification, source, note and citation into a single row, reconcile evidence-backed conflicts, recalculate U/V, and only then remove redundant rows. Never simply delete a repeated species row. Flag unresolved taxonomic identity conflicts.
4. **Evidence log:** Maintain distinct rows for observations from distinct papers, even if species and host category repeat. Two papers reporting one species must have at least two source-specific records. A paper with multiple distinct observations may need more rows. Preserve unique evidence IDs, citations, page/figure, original text, rigor and experimental context.
5. Never deduplicate Evidence log by species name alone. Consolidate an accidental duplicate only when the paper identity and observation identity both match and no unique information is lost.
6. Apply routine, unambiguous R1-R5 and C1-C12 classifications automatically under the established protocol; distinguish broad association from natural breeding, and Unknown from No. Flag genuine ambiguity instead of inventing evidence.
7. Recompute U (distinct qualifying Yes categories) and V (cumulative distinct common resource kinds, deduplicated across studies). Cross-check summary sources against evidence rows. Preserve formulas, formatting and workbook integrity; verify the resulting file can be opened when possible.
8. Report a concise change log of species merged, evidence added, corrections, U/V changes and unresolved questions.

Example: Paper A and Paper B both report D. melanogaster. Keep one D. melanogaster summary row, updated with both sources, and at least two distinct Evidence log rows, one per paper.
