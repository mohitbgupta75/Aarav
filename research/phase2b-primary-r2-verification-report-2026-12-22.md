# Phase 2B: primary-source investigation of four review-reported R2 records

Date: 2026-12-22.
Authoritative workbook: [Host breadth_Updated.xlsx](../data/Host%20breadth_Updated.xlsx).

## Executive finding

The four records are **MO2008-005, MO2008-006, MO2008-009 and MO2008-010**, Evidence log rows 148, 149, 152 and 153. They represent three species, not four.

- **D. mettleri, two records:** primary-source verification remains **unresolved**. The cited Heed chapter was located, but its public PDF contains only the first page. Preserve provisional review-reported R2, C10 Yes, U=1 and V=2; do not invent a correction.
- **D. silvarentis:** the full Hawaiian primary paper supports **R1 development in Myoporum trunk flux**, plus separately reported **R2 adult feeding** and **R3 adult presence**. Directly watched wild oviposition is not established by its methods. The review record is preserved but its oviposition code becomes Needs review; separate primary records supply the summary support. U=1, V=1 unchanged.
- **D. heedi:** the original supports **R1 development in flux-soaked soil**, and separately **R2 adult feeding on Myoporum flux**. These are C10 development and C7 adult feeding, not two breeding categories. Under the approved broad-association rule, **U changes from 1 to 2; V stays 1**, because both resources derive from one naio common kind.
- **No review record was deleted or replaced by a primary row.** Seven primary observation rows were added. There are now **26 unique species-summary rows and 305 unique evidence records**; all 298 previous IDs remain.

The actual workbook update is narrowly scoped to the four flagged review associations and their directly relevant Myoporum endpoints. It is not a comprehensive new-paper extraction or a taxonomic/genome-eligibility certification.

## Methods and source access

Applied the approved evidence-classification, literature-analysis, host-breadth-analysis and Excel-research-management skills, the classification protocol, the original project guide, and the actual workbook headers.

The guide's historical category numbers differ from the current workbook. Current **C7 = Sap flux** and **C10 = Soil/roots**; the guide's verbal definitions, not its old numbers, were used. Sap/exudate on a tree is C7; soil wet by that exudate is C10 for the developmental observation. No root feeding, leaf decay or cactus-tissue breeding is inferred.

R1 = direct field developmental evidence, including rearing field-collected immatures; R2 = wild oviposition or specifically reported adult feeding; R3 = adult presence; R4 = laboratory association/choice, including approved mating experiments. R1-R4 can support the approved broad association outcome. R5 inference alone cannot. A laboratory identification/rearing step applied to field-collected immatures does **not** make a field-development record R4.

### Publications actually inspected

1. **Markow, T.A. & O'Grady, P. (2008).** Reproductive ecology of Drosophila. Functional Ecology 22:747-759. [doi:10.1111/j.1365-2435.2008.01457.x](https://doi.org/10.1111/j.1365-2435.2008.01457.x). [Existing local review](../papers/processed/Reproductive_ecology_of_Drosophila.pdf). The four claims are on PDF p.6 / journal p.752; its reference list supplies the cited leads.
2. **Kaneshiro, K.Y., Carson, H.L., Clayton, F.E. & Heed, W.B. (1973).** Niche Separation in a Pair of Homosequential Drosophila Species from the Island of Hawaii. The American Naturalist 107(958):766-774. [doi:10.1086/282874](https://doi.org/10.1086/282874). **Complete nine-page original scan inspected**, including methods, discussion and Summary. [Public repository](https://zenodo.org/records/10751411); [local original](../papers/processed/Kaneshiro1973_Niche_separation_Hawaii.pdf). Tables 1-2 and the feeding statement on p.773 were checked visually because OCR corrupts table columns. The review's reference-list pagination, **766-755**, is erroneous; corrected to **766-774** in new primary citations and review provenance notes.
3. **Heed, W.B. (1982).** The origin of Drosophila in the Sonoran Desert. In J.S.F. Barker & W.T. Starmer (eds), Ecological Genetics and Evolution: The Cactus-Yeast-Drosophila Model System, pp.65-80. Academic Press. **Only p.65 accessed**, not the complete chapter. [Repository](https://zenodo.org/records/10748643); [local one-page excerpt, explicitly incomplete](../papers/processed/Heed1982_Origin_Sonoran_Desert_p65_ONLY.pdf). The repository PDF is one page / 37,530 bytes. Its introductory material contains no host-specific mettleri methods or results. The chapter's role as an original field study versus synthesis also remains unverified.

The publisher/JSTOR routes for the Hawaiian article did not deliver usable full text, but the complete repository scan did. The [Internet Archive listing for the Heed edited volume](https://archive.org/details/ecologicalgeneti0000unse_o7p2) is explicitly access-restricted. No restriction was bypassed; search snippets, bibliographic metadata and an incomplete PDF were not treated as original evidence for missing pages.

Source file SHA-256:

| File | SHA-256 |
|---|---|
| Complete Kaneshiro 1973 scan | `F3CC695DB441A0E400DC10B0CF66D1B2B4821BDBBF0DE3C1EA828AE039D73DA2` |
| Heed 1982 p.65-only excerpt | `57C8ADB2BD2F42FF2C12FAC00F71FA80E4946722DD781BF0B29E4397B978E5EA` |

## Decisions for the four flagged records

The review remains the cited publication on its original rows. Primary records have their own publication, IDs, dates and locators. Upgrading a species' strongest evidence is not a reason to relabel a review sentence as a newly observed primary experiment.

| Original ID / row | Species and resource | Original classification | Original/cited source | Verified primary observation and locator | Current review-row decision / separate primary classification | U/V impact | Remaining uncertainty |
|---|---|---|---|---|---|---|---|
| MO2008-005 / 148 | D. mettleri; soil soaked by necrotic juice of Carnegiea gigantea; saguaro cactus | R2, C10, review-reported natural oviposition; supports summary Yes | Review p.752 cites Heed 1982 pp.65-80 | **None verified for this association.** Only introduction p.65 accessible; no original host-specific result or method located there | **Preserve R2 provisionally**, C10 and existing support unchanged. Add explicit primary-verification UNRESOLVED / Q009 notes | U 1 to 1; V 2 to 2, jointly with -006 | Was egg laying directly watched, or inferred from immatures/rearing? Complete chapter and underlying field studies needed |
| MO2008-006 / 149 | D. mettleri; soil soaked by necrotic juice of Pachycereus pringlei; cardon cactus | R2, C10, review-reported natural oviposition; supports summary Yes | Same cited chapter | **None verified for cardon-specific association.** The fact that a chapter spans pp.65-80 is not evidence that these pages were read | **Preserve R2 provisionally**, C10 and existing support unchanged; Q009 | U 1 to 1; V 2 to 2, not a third kind or a second category | Original cardon-specific field behavior and method inaccessible; no adult feeding or R1 upgrade inferred |
| MO2008-009 / 152 | D. silvarentis; Myoporum sap flux | R2, C7, review-reported oviposition; supports summary Yes | Review p.752; Kaneshiro et al.1973 | Field trunk-flux immatures reared/identified: pp.768-770, Table 1 p.769, Fig.2 p.770. Adult feeding explicitly reported: Summary p.773 | Review's **direct-oviposition endpoint becomes Needs review** and is excluded as independent summary support. New **R1 C7** KCCH1973-001; separate **R2 C7 adult feeding** -003; **R3 C7 presence** -005 | U 1 to 1; V 1 to 1; X 1 to 2 | Directly watched egg laying not established. Ground-sample soil-host interpretation is separately unresolved, -007 / Q011 |
| MO2008-010 / 153 | D. heedi; soil soaked by Myoporum sap | R2, C10, review-reported oviposition; supports summary Yes | Review p.752; Kaneshiro et al.1973 | Field larvae embedded in caked wet soil plus reared adults/cytology: pp.768,770-771, Table 2, Fig.2. Adult feeding on flux: p.773 | Review's **direct-oviposition endpoint becomes Needs review**, excluded as independent support. New **R1 C10** -002; separate **R2 C7 adult feeding** -004; **R3 C7 presence** -006 | **U 1 to 2**; V 1 to 1; X 1 to 2 | C7 Yes means adult association, not trunk-flux breeding. No directly watched laying protocol or detailed feeding-scoring protocol established |

**What “Needs review” means here:** it does not deny natural reproduction or erase a review observation. It prevents coding inferred/reported oviposition as a verified directly observed R2 act. The original R2 code, original wording and original review citation remain in labeled history; primary developmental evidence is stronger R1 in its own row. The same species can also have a valid R2 record for a **different endpoint**, adult feeding.

## Verified primary observations and new evidence rows

All rows retain the primary citation, DOI, access date, exact resource string, setting, life stage, confidence/limits and locators.

| New ID / row | Species | Observation | Current code/category | Supports broad summary? | Locator |
|---|---|---|---|---|---|
| KCCH1973-001 / 300 | D. silvarentis | Field trunk-flux developmental sampling and adult eclosion/identification | R1, C7 | Yes | pp.768-770; Table 1 p.769; Fig.2 p.770 |
| KCCH1973-002 / 301 | D. heedi | Larvae in wet soil; ground-sample rearing and cytology | R1, C10 | Yes | pp.768,770-771; Table 2 p.771; Fig.2 p.770 |
| KCCH1973-003 / 302 | D. silvarentis | Explicit primary report of adults feeding on Myoporum flux | R2, C7 | Yes; redundant category/kind with -001 | Summary p.773; field context p.768 |
| KCCH1973-004 / 303 | D. heedi | Explicit primary report of adults feeding on Myoporum flux | R2, C7 | Yes; new C7 category, same naio kind | Summary p.773; field context p.768 |
| KCCH1973-005 / 304 | D. silvarentis | Adult collection on/near flux and nearby branches, not feeding inferred from capture | R3, C7 | Yes under broad association; no extra breadth beyond stronger C7 evidence | p.768 |
| KCCH1973-006 / 305 | D. heedi | Adult collection on/near flux despite absence of heedi immatures in the sampled elevated trunk fluxes | R3, C7 | Yes under broad association; no extra breadth beyond -004 | pp.768,770 |
| KCCH1973-007 / 306 | D. silvarentis | Ground samples yield reared adults and identified larvae, but soil-host interpretation is confounded | Needs review, candidate C10 | **No**; C10 remains Unknown, not No | Table 2 and discussion p.771; Fig.2 p.770; Q011 |

### Development and species identification

On p.768 the authors describe identifying eggs/larvae by rearing field-collected flux samples to adults, or by cytology of third-instar larvae. The high-elevation Hamakua trunk-flux series comprises 283 larvae from 38 trunk fluxes at least two feet above ground and 206 additional eclosed flies; all were identified as silvarentis (pp.768-770). These are the text's Hamakua figures, not claimed totals for all localities in Table 1.

For heedi, the field description on p.770 places larvae **embedded in flux-moistened soil**, with pupae in drier peripheral parts. Table 2 on p.771 gives:

| Species in seven ground fluxes | Reared | Cytologically identified (“smeared”) | Total | Share |
|---|---:|---:|---:|---:|
| D. heedi | 202 | 12 | 214 | 89.0% |
| D. silvarentis | 23 | 3 | 26 | 11.0% |
| Total | 225 | 15 | 240 | 100.0% |

The caption “Oviposition site of D. heedi” does not change the measured endpoint into watched egg laying. The table footnote specifies identification by rearing or cytological smears from ground/base-of-trunk flux drippings, Ahumoa, September 1971.

The silvarentis ground records were **not suppressed**. On p.771 the authors discuss trunk-base overlap and the possibility that ground samples contain pupae derived from larvae that developed above ground and fell to pupate. Therefore the sampling counts are retained in a separate row without asserting a new independent C10 soil host. Q011 tracks that narrower uncertainty.

### Adult feeding versus presence versus laboratory work

| Evidence type | What the original actually supplies | Interpretation |
|---|---|---|
| Wild oviposition | Introductory/summary claims and oviposition-site interpretation; methods measure immatures/rearing/cytology | No directly watched wild laying act established; do not independently certify the original review endpoint as R2 |
| Adult feeding on the focal resource | Primary Summary p.773: “both feed as adults on Myoporum flux” | Explicit R2 adult-feeding report, one row per species; no feeding rate or detailed scoring protocol claimed |
| Adult presence | Adults of both sexes on slime fluxes and nearby branches, p.768; adult heedi abundant on trees whose sampled trunk immatures were silvarentis, p.770 | R3 only for these observations; presence alone is not ingestion or breeding |
| Laboratory observations | Rearing/identification after wild collection; cytology | R1 field developmental verification, not R4 host-choice testing |
| Secondary-review claims | Review p.752 summarizes where species oviposit | Keep separate from original observations; cited leads are not extra experiments |

The primary methods also describe adults collected while feeding on **fermented banana bait** on p.768. That is not evidence of feeding on Myoporum. It is noted to prevent resource substitution, but a new banana host association is **outside this four-resource verification scope**: no banana record/category/kind is added here. This report does not certify complete extraction of all host resources from Kaneshiro 1973.

The primary discussion on p.772 mentions an **unnamed** Sonoran soil-breeding species. It is not assigned to mettleri, and no feeding or larval record is transferred to mettleri from that passage.

## U/V recalculation and normalization

U is the number of distinct qualifying Yes categories, not the number of papers or observations. V is the union of common resource kinds across studies, not tissues, individual trees, samples or Latin-name spellings.

| Species / summary row | Qualifying categories after investigation | U before | U after | V before | V after | Source count X |
|---|---|---:|---:|---:|---:|---|
| D. mettleri / 18 | C10, provisional secondary R2 from MO2008-005/-006 | 1 | 1 | 2 | 2 | 1 to 1 |
| D. silvarentis / 20 | C7, primary R1/R2/R3 from KCCH1973-001/-003/-005 | 1 | 1 | 1 | 1 | 1 to 2 |
| D. heedi / 21 | C10 primary R1 -002; C7 primary R2/R3 -004/-006 | 1 | **2** | 1 | 1 | 1 to 2 |

All other 23 species' category scores, U, V and source counts are unchanged. The table distinguishes the provisional review-supported mettleri breadth from primary-supported Hawaiian breadth; it does not turn inaccessible evidence into an ecological zero.

Normalization mapping retained:

- `Carnegiea gigantea` juice-soaked soil -> **saguaro cactus**.
- `Pachycereus pringlei` juice-soaked soil -> **cardon cactus**.
- Review `Myoporum sandwichenses`, original `Myoporum sandwicense` and flux/ground descriptions -> **naio tree**, one host-derived common kind.
- The primary p.768 calls the tree naio. Original scientific strings are retained; this is not an accepted-name/taxonomic-synonym audit. Sap, soil, developmental stages and repeated studies do not become additional V kinds.

X counts distinct accessed publications represented by species-specific evidence, not independent experiments. The review and the primary article are two publications but linked reports of the same original work. The one-page Heed introduction supplied no new mettleri observation and was not added as a new primary evidence source.

## Unresolved-question register

Updated [unresolved-questions.md](unresolved-questions.md), preserving prior questions and histories:

- **Q009 open:** the two mettleri records need the complete Heed chapter and, if necessary, its underlying field studies.
- **Q010 resolved for endpoint/provenance:** the Hawaiian claims rest on developmental identification/rearing; adult feeding is a separate primary R2 endpoint. This does not resolve watched oviposition as present or absent.
- **Q011 open:** silvarentis ground material does not unambiguously establish an independent soil developmental host.
- Q001-Q008 are otherwise unchanged. Existing broader taxonomy/genome-eligibility limitations remain.

## Workbook changes and safety validation

### Exact change boundary

- Original review IDs modified: **MO2008-005, MO2008-006, MO2008-009, MO2008-010** only.
- Rows 148/149: append primary-access failure/status notes in **I/Q/S**; keep H=R2, categories, resources, citations and support.
- Rows 152/153: modify **H/I/J/K/Q/R/S** to distinguish unverified review-oviposition from separately verified primary endpoints; preserve historical content and M/N/O review citation/locator fields.
- Add **KCCH1973-001 through -007**, rows 300-306, all 19 evidence fields populated.
- Species-summary changes: **O21** C7 -> Yes; **X20/X21** -> 2; updated **W/Y** notes on rows 18,20,21.
- **Exactly 162 cell values changed**, including 133 values in seven new evidence rows. **26 U formulas remain identical**; heedi's existing COUNTIF recalculates to 2. Numeric V values are unchanged and independently rederived for all three affected species.

### Safety sequence

1. Original authoritative SHA-256:
   `6EC4F9A779E81172FB08DE7B608773635E7488E74A0FBF5A1C11486EDF3F668E`.
2. All workbook edits used Microsoft Excel COM in a separate application instance on an isolated `%TEMP%\entomology_phase2b_*` copy outside OneDrive. openpyxl was used **only for reading/comparison**, never saving.
3. **First attempt aborted safely:** Excel auto-converted a new access-date string and failed the exact read-back check at P300. The workbook was explicitly closed **without saving**; the original hash was rechecked unchanged. The failed copy was quarantined. No silent edit retry occurred: the researcher explicitly authorized a fresh isolated-copy attempt.
4. The authorized attempt wrote access dates as explicit text, saved only the isolated copy after all edits, and reopened it in Excel normally with `CorruptLoad=0` and alerts enabled.
5. Before replacement, validation passed:

   | Check | Result |
   |---|---|
   | Exact cell delta against original | Only the intended 162 values |
   | Species identities / IDs | 26 unique rows / 26 unique IDs; no species insertion, merge or deletion |
   | Evidence IDs | 305 unique; all 298 previous IDs and observation rows retained; seven additions |
   | Citation separation | Original review citations retained; new primary rows have their own full citation and locators |
   | Formula preservation | All 26 formulas identical |
   | Calculated U | All 26 caches match independent Yes-cell counts and Excel values |
   | V | All prior numeric values retained; affected species' unions independently reconstructed from qualifying evidence |
   | Existing formatting/comments/layout/hyperlinks | Preserved by cell and layout comparison |
   | New evidence formatting | Copied from existing evidence-row format |
   | ZIP/package | Integrity passes; same package-part set; existing comments/person/drawing/VML/theme parts unchanged byte-for-byte |

6. Verified no workbook lock and obtained exclusive file access; rechecked the original hash immediately before replacement. Copied the validated result to a staging file and atomically replaced the authoritative path. No newer workbook version was overwritten.
7. Replacement SHA-256 equals the validated isolated copy:
   `862D3FB34FA434A447B1EA88C9A7084D1D7E822E0FE467CE63B82534DD15083B`.
8. **Post-replacement pathname guard:** Excel resolved the OneDrive file to its canonical HTTPS document location, not the requested local path, so the strict local-path equality check stopped post-replacement verification. No additional workbook writes or replacement retries followed. A read-only diagnostic confirmed that Excel opened the workbook read-only in normal mode, and compared **every used-range cell value** with the installed local workbook (normalizing COM versus Python date timezone representation). All values matched, including heedi U=2/V=1, C7 Yes, X=2, both revised review codes and the final new evidence ID. The local SHA-256 remained unchanged throughout.
9. OneDrive synchronization status and final conflict check are recorded below.

After final verification of the installed workbook against the original baseline, the two task-created isolated-copy directories were removed by deleting only their named working/baseline files and then the empty directories. The failed-attempt and successful-attempt logs remain available for the audit trail.

No git commit was requested or created. Pre-existing unrelated working-tree edits were left untouched. Session-local machine-readable edit/validation/recovery logs retain the exact cell changes and former isolated-copy locations; no routine permanent backup was added to the repository.

### OneDrive final status

After replacement, File Explorer initially reported **Sync pending** for the workbook. A later direct UI observation reported **Always available on this device**, with the new 108 KB file, and the data folder contained exactly one item: the authoritative workbook. No conflict copy or temporary staging file was present. This records the OneDrive client's completed/pinned status, not a separately computed remote server hash. The canonical cloud-location Excel read also matched every installed local cell value. Final local bytes match the validated-copy SHA-256 above.
