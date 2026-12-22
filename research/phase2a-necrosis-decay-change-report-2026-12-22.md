# Phase 2A change report: necrosis/decay classification

Date: 2026-12-22
Workbook: `data/Host breadth_Updated.xlsx`
Source checked: Markow, T. A. & O'Grady, P. (2008). Reproductive ecology of *Drosophila*. *Functional Ecology* 22, 747–759. doi:10.1111/j.1365-2435.2008.01457.x (`papers/processed/Reproductive_ecology_of_Drosophila.pdf`)
Category definitions: Aim0 Host breadth guide. The guide numbers categories differently from the workbook. Its Cactus necrosis category is "Rotting or necrotic cactus tissue" (workbook C6), and its Decaying leaves category is "Leaf litter or other decaying leaves" (workbook C9).
Scope: the 14 category fields flagged by the 2026-12-21 independent verification (finding F2). The four review-reported R2 records (MO2008-005, -006, -009, -010) were not investigated.

## Summary

- **14 of 14** flagged category fields were overstated. The source names "cactus", "Cactus", "leaves" or "cactophilic" but never states a necrotic, rotting or decayed condition for these resources.
- All 14 were changed to the workbook's existing unresolved convention, with the candidate category kept in the label. Each original label is preserved in the evidence summary as provenance.
- **No evidence rows were added, deleted or merged.** There are still 298 records with unique IDs.
- **No species category score changed, and no U or V value changed.** None of the 14 records counted toward breadth.
- One copy error was fixed in the MO2008-038 notes.
- One summary note was updated, for *D. mulleri* (row 28).
- Four new unresolved questions were added (Q005–Q008).

## Explicitly documented and inferred condition

| Status | Source wording | Records |
|---|---|---|
| Explicitly documented (unchanged) | "rotting stems of the cactus *Lophocerus schottii*" (p. 747) | MO2008-002 *D. pachea* |
| Explicitly documented (unchanged) | "breeds in the necrotic tissue itself" (p. 752) | MO2008-007, -008 *D. nigrospiracula* |
| Explicitly documented (unchanged) | "patches of necrotic opuntia" (PDF p. 8) | MO2008-016 *D. buzzatii* |
| Inferred only (corrected) | "cactus (Heed 1978)"; Table 1 "Cactus"; Fig. 2 legend "Cactus" | 12 group/genus records |
| Inferred only (corrected) | "leaves (Carson 1971)" | MO2008-036 |
| Inferred only (corrected) | "the cactophilic *D. mulleri*" | MO2008-145 |

General statements found in the review do not count as group-specific evidence:
- "utilize decaying plant material of all sorts" (PDF p. 5)
- "longer lasting resources like necrotic cacti and rotting trees (Table 1)" (PDF p. 6)

They describe the genus or development-time patterns in general, so they are treated as inference, not as documented observations (see Q005).

## Record-level changes (Evidence log)

The new value for every record starts with `Unresolved substrate category; do not infer` and adds a candidate note:
- **C6 cactus records:** `(candidate C6: Cactus necrosis; source names cactus but does not state necrotic or rotting tissue)`
- **MO2008-036:** `(candidate C9: Decaying leaves; source names leaves but does not state decay or leaf litter)`
- **MO2008-145:** `(candidate C6: Cactus necrosis; 'cactophilic' names no cactus host, tissue or necrotic condition)`

| Evidence ID | Row | Taxon | Original category | Corrected category | Supporting source wording and location | Affects |
|---|---:|---|---|---|---|---|
| MO2008-036 | 179 | *Drosophila* spp. (genus) | C9: Decaying leaves | Unresolved (candidate C9) | "feed and breed exclusively in resources such as … leaves (Carson 1971)", PDF p. 1 / p. 747 | No species |
| MO2008-038 | 181 | *Drosophila* spp. (genus) | C6: Cactus necrosis | Unresolved (candidate C6) | "… cactus (Heed 1978)", PDF p. 1 / p. 747; "rotting" is used only for *D. pachea* | No species |
| MO2008-059 | 202 | Melanogaster group | C6: Cactus necrosis | Unresolved (candidate C6) | Table 1 substrate "Fruit, flower, other plant part, cactus", PDF p. 6 / p. 752 | No species |
| MO2008-067 | 210 | Nannoptera group | C6: Cactus necrosis | Unresolved (candidate C6) | Table 1 substrate "Cactus" | No species |
| MO2008-068 | 211 | Repleta group | C6: Cactus necrosis | Unresolved (candidate C6) | Table 1 substrate "Cactus" | No species |
| MO2008-075 | 218 | Mesophragmatica group | C6: Cactus necrosis | Unresolved (candidate C6) | Table 1 substrate "Cactus" | No species |
| MO2008-081 | 224 | Melanogaster group (bracketed) | C6: Cactus necrosis | Unresolved (candidate C6) | Fig. 2 green legend symbol "Cactus", PDF p. 5 / p. 751 | No species |
| MO2008-101 | 244 | Dorsilopha | C6: Cactus necrosis | Unresolved (candidate C6) | Fig. 2 "Cactus" symbol | No species |
| MO2008-105 | 248 | Repleta group | C6: Cactus necrosis | Unresolved (candidate C6) | Fig. 2 "Cactus" symbol | No species |
| MO2008-111 | 254 | Mesophragmatica group | C6: Cactus necrosis | Unresolved (candidate C6) | Fig. 2 "Cactus" symbol | No species |
| MO2008-115 | 258 | Nannoptera group | C6: Cactus necrosis | Unresolved (candidate C6) | Fig. 2 "Cactus" symbol | No species |
| MO2008-120 | 263 | Hawaiian *Drosophila* | C6: Cactus necrosis | Unresolved (candidate C6) | Fig. 2 "Cactus" symbol; conflicts with Table 1 "Other plant parts" (Q008) | No species |
| MO2008-139 | 282 | Immigrans group | C6: Cactus necrosis | Unresolved (candidate C6) | Fig. 2 "Cactus" symbol | No species (not transferred to *D. immigrans*) |
| MO2008-145 | 288 | *D. mulleri* (DRO-026) | C6: Cactus necrosis | Unresolved (candidate C6) | "such as the cactophilic *D. mulleri*, oogenesis is synchronous", PDF p. 9 / p. 755 | *D. mulleri* (note only) |

Fields edited on each of the 14 rows:
- **E (category):** corrected as shown in the table.
- **I (evidence summary):** a "PHASE 2A CORRECTION 2026-12-22" note was appended, giving the original label, the exact source wording and location, the C6/C9 definition, and the unresolved-question ID.
- **Q (directness notes):** a short Phase 2A provenance note was appended.
- **S (follow-up):** "confirm necrotic/decay condition in the primary source before assigning C6/C9" was appended.

Fields not edited:
- Rigor (H) stays "Needs review".
- Supports summary (R) stays "No – unresolved … no new score or type".
- The citation fields (M–O) were not touched.

### Additional correction

The MO2008-038 cactus notes (I181 and Q181) repeated the MO2008-036 sentence "Leaves are only a candidate C9: decay state is not stated." by mistake. It was replaced with "Cactus is only a candidate C6: necrotic condition is not stated.", and the replacement is recorded in the Phase 2A note.

## Species summary

- **D. mulleri (row 28, DRO-026):** a Phase 2A line was added to the reviewer questions (Y28) explaining the MO2008-145 correction. C6 is still Unknown. Repleta-group cactus records are not inherited.
- **All other species rows:** unchanged. There are 26 rows, one per species.

## U/V changes

**None.** None of the 14 records was a qualifying record (all had Supports summary = No), and no species category score changed.

| Species | U before → after | V before → after |
|---|---|---|
| *D. mulleri* | 0 → 0 | 0 → 0 |
| All other 25 species | unchanged | unchanged |

Current U for rows 3–28: 5, 2, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 1, 0, 1, 1, 0, 0, 0, 0, 0, 0, 0.
Current V for rows 3–28: 40, 15, 1, 1, 1, 1, 1, 1, 10, 5, 11, 15, 11, 0, 0, 2, 0, 1, 1, 0, 0, 0, 0, 0, 0, 0.

## Unresolved questions (research/unresolved-questions.md)

- **Q005:** Do the review's generic "cactus" resources (12 group/genus records) mean necrotic cactus? Is the p. 6 general sentence enough to assign C6?
- **Q006:** Does "leaves (Carson 1971)" mean decaying leaves (C9)?
- **Q007:** Which cactus host and tissue does *D. mulleri* use, and is there qualifying evidence for C6?
- **Q008:** The review contradicts itself on Hawaiian *Drosophila*: Table 1 lists "Other plant parts" only, but Fig. 2 also shows flower, fruit and cactus symbols.

## Workbook safety and validation

1. Before editing, the authoritative workbook's SHA-256 was `DB5269C6…B97ED612`. The file was not open, and there was no lock file.
2. All edits were made on an isolated copy in `%TEMP%\p2a_work`, outside OneDrive, using a separate Excel COM instance (Python `adapter3` environment). The authoritative file was never opened for writing. The script checked each row's ID and original value before editing and read each value back after writing.
3. Validation results:

   | Check | Result |
   |---|---|
   | Excel reopen of the edited copy | Opened normally; not marked as repaired |
   | Sheet names | Unchanged |
   | Cells changed | Exactly 57 (14 × E/I/Q/S + Y28), no others |
   | Cell formatting, comments, merges, column widths and row heights | Identical to the original |
   | Formulas | All 26 identical |
   | U values | Cached values, Excel-calculated values and a recount of Yes cells all agree |
   | Category scores and U/V | Unchanged |
   | Evidence records | 298 with unique IDs, all preserved |
   | Species summary | 26 unique species |
   | Qualifying evidence set and citation fields | Unchanged |
   | ZIP and package parts | Intact |

4. Commit:
   - The original's fingerprint was re-checked and still matched.
   - The validated copy was staged in `data/` and swapped in by atomic rename.
   - The new SHA-256 is `6EC4F9A7…EDF3F668E` and matches the validated copy.
   - The workbook reopened read-only in Excel, and the key values were confirmed.
   - No OneDrive conflict copy appeared.

Rollback copy (state before Phase 2A): `backups/Host breadth_Updated - before phase1 garlic-mating 2026-12-22_001356.xlsx` holds the state before Phase 1, not the state immediately before Phase 2A. The exact pre-Phase 2A file (SHA-256 `DB5269C6…`) was not kept as a separate backup, following the protocol's "no routine backups" rule. The Phase 2A edits can be reversed from this report: restore the original E labels and remove the appended Phase 2A notes.
