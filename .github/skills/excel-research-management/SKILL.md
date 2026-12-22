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

## Mandatory Workbook Editing Safety Protocol

These rules apply to every operation that modifies an Excel workbook.

### 1. Never edit the authoritative workbook directly

The authoritative workbook is:

data/Host breadth_Updated.xlsx

Before making changes:

1. Confirm that the authoritative workbook exists.
2. Record its SHA-256 hash.
3. Create an isolated working copy outside any OneDrive-synchronized
   directory, preferably in a temporary local directory.
4. Perform all modifications on the isolated copy.
5. Never open the authoritative workbook for writing during processing.

The researcher maintains historical workbook versions separately.
Do not create additional permanent backups for every routine update.

### 2. Use Microsoft Excel for workbook modifications

This workbook contains specialized Excel package components,
comments, formatting, and formulas.

Prefer Microsoft Excel automation through Python win32com
when available.

Do not use openpyxl to save this workbook unless preservation
of all existing workbook features has been independently verified.

Read-only analysis using openpyxl is permitted.

Python environment: always run Python with the `adapter3` conda
environment, calling its interpreter by full path:

`C:\ProgramData\miniconda3\envs\adapter3\python.exe`

It provides pywin32 (win32com), openpyxl and pdfplumber. The `python`
and `python3` commands on PATH are only Windows Store stubs, and conda
activation does not persist between commands.

### 3. Prevent unintended Excel saves

When using Excel COM automation:

1. Use an isolated Excel application instance.
2. Open only the temporary working copy.
3. Disable alerts during controlled automation.
4. Save only after all intended modifications are complete.
5. If an operation fails, close the temporary workbook without saving.
6. Never assume that Excel.Quit() will discard changes.

Explicitly close workbooks and release COM resources.

### 4. Validate before committing changes

After editing the temporary workbook:

1. Reopen it in Microsoft Excel.
2. Confirm that Excel opens it without repair warnings.
3. Verify expected worksheet names and structure.
4. Confirm species-summary uniqueness.
5. Verify evidence IDs are unique.
6. Verify that all distinct paper-specific observations remain.
7. Check formulas and calculated U/V values.
8. Verify citations, comments, notes, and formatting.
9. Compare changes against the original workbook.
10. Confirm that only intended cells were modified.

If validation fails, discard the temporary workbook.
Leave the authoritative workbook unchanged.

### 5. Commit only after successful validation

When all checks pass:

1. Ensure the authoritative workbook is not open in Excel.
2. Check that its SHA-256 hash still matches the original hash.
3. If the hash changed, stop and investigate.
4. Replace the authoritative workbook with the verified working copy.
5. Confirm that the replacement completed successfully.
6. Reopen the authoritative workbook and verify key values.

If the authoritative workbook is synchronized through OneDrive,
verify that synchronization completes without a conflict.

Never overwrite a newer workbook version.

### 6. Error recovery

If any editing, validation, or replacement operation fails:

1. Stop processing.
2. Preserve the original authoritative workbook.
3. Discard or quarantine the failed temporary copy.
4. Record the error and affected operation.
5. Report the failure without claiming successful completion.

Never silently retry a potentially destructive write.

### 7. Completion report

After each successful workbook update, report:

- Number of species-summary rows.
- Number of distinct evidence records.
- Evidence IDs added or modified.
- Scientific classifications changed.
- U/V values changed.
- Citations and notes updated.
- Workbook validation results.
- Any unresolved scientific questions.

Do not claim successful validation unless the checks were
actually performed.