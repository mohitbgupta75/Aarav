# Olazcuaga et al. (2019): fruit preference and larval performance

Analysis date: 2026-12-22.

Status: complete. The isolated Excel copy passed validation and replaced the
authoritative workbook, which was reopened read-only successfully. The researcher
confirmed OneDrive synchronization by its green-circle indicator. The paper and
publisher supplement are now archived in `papers/processed/`.

## Citation and source coverage

Olazcuaga, L., Rode, N.O., Foucaud, J., Facon, B., Ravigne, V., Ausset, A.,
Lemenager, N., Loiseau, A., Gautier, M., Estoup, A., and Hufbauer, R.A. (2019).
Oviposition Preference and Larval Performance of Drosophila suzukii (Diptera:
Drosophilidae), Spotted-Wing Drosophila: Effects of Fruit Identity and
Composition. *Environmental Entomology* 48(4):867-881.
DOI: [10.1093/ee/nvz062](https://doi.org/10.1093/ee/nvz062).
Author accents are retained in the workbook and companion evidence CSV.

- Supplied source: `papers/pending/Drosophila suzukii preference paper.pdf`,
  15 PDF pages, journal pp. 867-881. All pages, references, Tables 1-2 and
  Figures 1-6 were read; figures and rotated tables were also visually inspected.
- Publisher supplement: `nvz062_suppl_supplementary_material.docx`, obtained
  through the article's public Supplementary data link. Both appendices, all six
  supplementary tables, all six supplementary figures and references were read.
  The DOCX was rendered read-only in an isolated Word instance for visual
  inspection. Rendered pagination is not treated as original publication pagination.
- [Publisher landing page and supplement link](https://academic.oup.com/ee/article/48/4/867/5510287).
  The landing page provides abstract access; the main article was read from the
  user's supplied PDF, not represented as a newly obtained open-access full text.
- Cited original host studies were **not** accessed in this analysis. Their
  observations are recorded explicitly as secondary, not independent sources.
- [Complete row-level decision/provenance table](olazcuaga-2019-evidence.csv):
  195 added records, including original host strings, source context,
  classification, inclusion decision, locators, full citation and review flag.
  The CSV is the detailed extraction appendix, not just an aggregate summary.
- Archived sources: [main publication](../../papers/processed/Drosophila%20suzukii%20preference%20paper.pdf)
  and [publisher supplement](../../papers/processed/Olazcuaga2019_nvz062_supplementary_material.docx).

## Methodology and dictionary precedence

All four repository skills were used: literature-analysis,
evidence-classification, host-breadth-analysis and excel-research-management.
The approved protocol, original field guide, historical handoff and actual
current workbook headers/values were cross-checked before classification.

The original guide uses an older C1-C11 numbering and a narrower breeding
outcome. It must not replace the approved current C1-C12 association model:

| Code | Current workbook category |
|---|---|
| C1 | Fleshy fruit |
| C2 | Vegetables |
| C3 | Intermediate, e.g. garlic/onion |
| C4 | Flowers |
| C5 | Mushrooms/fungi |
| C6 | Cactus necrosis |
| C7 | Sap flux |
| C8 | Bark/cambium/stems/herbaceous tissue |
| C9 | Decaying leaves |
| C10 | Soil/roots |
| C11 | Animal substrate |
| C12 | Human commensal |

Tomato follows the existing workbook mapping **C2**, evidenced by
EBR2026-M014. It is not double-scored as C1 on botanical grounds. The other
11 named fruit kinds are C1 under the approved broad laboratory-association
outcome. None of these media is documented as rotting fruit or a wild breeding
substrate. Commercially supplied experimental puree is not discarded market
waste: the special C12-only market-waste rule does not apply.

R1 is assigned to direct successful laboratory development, with laboratory
setting retained. It is not an upgrade to wild evidence. Egg-laying tests are
R4, not R2. R3 applies only to actual adult capture. Unspecified host labels,
attraction with missing context and uncertain larval endpoints remain Needs
review rather than being forced into R1-R5. No unsupported R5 inference is
promoted to Yes, and no new category-level No is assigned.

## Species coverage and experimental conditions

**One experimentally studied resource-associated species:** Drosophila suzukii,
matching existing summary DRO-006, row 8, including abbreviation D. suzukii.
No new species or synonym merge is needed. Independent accepted-taxonomy and
genome-eligibility verification remains outstanding, as in the baseline workbook.

D. melanogaster, D. simulans and D. subobscura appear in comparative discussion
of density, nutrition or phosphorus turnover (pp. 875-878). They are not tested
on the named fruit media here. No fruit records are transferred to them.
Other taxa occurring only in references or mechanistic analogies are not
treated as new experimental host observations.

### Shared primary-study conditions

- Flies: approximately 1,000 adults collected using baited cup traps at six sites
  within 10 km of Montpellier, France, October 2016.
- Stock maintained for seven generations on fruit-free German food before assays.
- Temperature 21 +/- 2 C; relative humidity 65%; light cycle 16:8 h L:D.
- Fruit purees originated from optimally ripe fruit, were commercially processed,
  and were frozen before experimental use. Supplier processing differs among
  fruits (Table S1); fruit skin, structure, availability and microbial communities
  are not reproduced by this design.
- Table S2 recipe: 600 ml puree, 400 ml osmotic water, 10 g agar,
  60 g inactive brewer's yeast, 15 g inactive yeast extract, 10 ml alcohol,
  1 g Nipagin and 6 ml propionic acid. Agar cooled below 50 C before mixing.
- The yeast supplements are not separate independent fungal host assays.
  Success on the mixed medium does not prove fruit-alone nutritional sufficiency.
- Tubes were randomized among three racks and positions in the climate chamber.

### Three atomic primary observation types per resource

1. **Choice oviposition, R4:** 150 arenas in two blocks of 75 separated by two
   days; 20 six-day-old adults per arena; all 12 media offered simultaneously
   for 18 h. Sex ratios were neither controlled nor measured. Eggs counted on
   each fruit. IDs OLA2019-C001-C012.
2. **No-choice oviposition, R4:** 20 replicate tubes per fruit, approximately
   10 ml medium per tube, 18 seven-day-old adults, 14 h exposure. Sex ratios
   again uncontrolled and unmeasured. Eggs counted per tube.
   IDs OLA2019-N001-N012.
3. **Egg-to-adult development, R1:** the same no-choice tubes were followed,
   starting adult counts 10 d after egg laying and continuing daily until no
   adults emerged for at least 45 d. Fig. 2C shows positive emergence for every
   medium, including poor-performing rose hips, tomato and blackcurrant.
   Emergence rate, adult number and development time are metrics of this
   developmental observation, not three independent host associations.
   IDs OLA2019-D001-D012.

Primary methods: journal pp. 868-869 / PDF pp. 2-3.
Primary results: pp. 872-875 / PDF pp. 6-9, Figs. 1-5;
Table 2's present-study rows: p. 878 / PDF p. 12.

## Resource identity, normalization and primary decisions

Each suffix below occurs separately in C, N and D evidence series. All 36
observations support the approved association summary, but none proves natural
breeding on intact fruit. Latin strings follow Table 1, not an independently
verified taxonomic correction.

| Suffix | Original resource / Table 1 taxon | Table S1 variety | Common kind counted once | Category | Choice / no-choice / development |
|---|---|---|---|---|---|
| 001 | Tomato / Solanum lycopersicum | Daniela y Roma | tomato | C2 | R4 / R4 / R1 |
| 002 | Grape / Vitis vinifera | Muscat rouge | grape | C1 | R4 / R4 / R1 |
| 003 | Blackberry / Rubus fruticosus | Wild | blackberry | C1 | R4 / R4 / R1 |
| 004 | Kiwi / Actinidia chinensis | Hayward | kiwi | C1 | R4 / R4 / R1 |
| 005 | Raspberry / Rubus idaeus | Willamette | raspberry | C1 | R4 / R4 / R1 |
| 006 | Strawberry / Fragaria x ananassa | Several | strawberry | C1 | R4 / R4 / R1 |
| 007 | Fig / Ficus carica | Violette | fig | C1 | R4 / R4 / R1 |
| 008 | Rose hips / Rosa canina | Wild | rose hips | C1 | R4 / R4 / R1 |
| 009 | Cherry / Prunus avium | Black cherry | cherry | C1 | R4 / R4 / R1 |
| 010 | Blackcurrant / Ribes nigrum | Black down/Andorine | blackcurrant | C1 | R4 / R4 / R1 |
| 011 | Cranberry / Vaccinium macrocarpon | cultivee | cranberry | C1 | R4 / R4 / R1 |
| 012 | Apricot / Prunus armeniaca | Bergeron | apricot | C1 | R4 / R4 / R1 |

Supplier/product references are preserved in each primary evidence record.
No variety, color, scientific name or repeated endpoint adds another V kind.
Kiwi's reported Actinidia name versus Hayward cultivar is retained for review
(Q013), without substituting an unverified accepted botanical identity.

## Main scientific findings and interpretation

- Choice egg allocation differed among fruit media:
  chi-square=273.13, df=11, P<0.001 (p. 872). Blackberry, blackcurrant and cherry
  were preferred above random allocation; the other nine were relatively
  avoided. Relative avoidance is not zero egg laying or categorical non-use.
- No-choice egg production also differed:
  chi-square=138.24, df=11, P<0.001. Blackcurrant/kiwi stimulated much egg
  laying; grape/tomato stimulated little. Context-dependent rankings are not
  contradictory statements about the existence of an association.
- The fruit-by-egg-density interaction affected emergence rate
  (chi-square=27.20, df=11, P=0.004) and adult number
  (chi-square=28.99, df=11, P=0.002). High preference for blackcurrant did not
  imply high performance. Low survival is not universal failure to develop.
- Cranberry had the greatest total adult production, followed by blackberry,
  kiwi, raspberry, cherry and strawberry; rose hips, tomato and blackcurrant
  were lowest (p. 872). These are relative performance results on supplemented
  media, not estimates of field damage.
- Observed choice preference and emergence rate were not correlated:
  r=-0.089, P=0.784; controlling egg density likewise did not establish the
  correlation (r=0.159, P=0.622), pp. 873-875, Fig. 5.
- Phosphorus covaried with choice oviposition: rho=0.692, P=0.016; a
  phosphorus model had delta-BIC=4.44 relative to the fruit model.
  This observational between-fruit association is not a causal nutrient
  manipulation or proof that phosphorus bait works in the field.
- Table S6 reports phosphorus delta-BIC rounded to 4, consistent with the
  main-text 4.44. The best emergence/adult-number single-component models used
  ash (delta-BIC 18/50), while development-time ranking favored zinc (311).
  Components are not separate host kinds or categories.
- The paper itself notes that supplemental yeast can overwhelm natural
  protein and protein:carbohydrate differences (p. 879). This limitation
  prevents treating the fruit-composition associations as isolated causal tests.

## Secondary observations, provenance and exclusions

All named Table 2 entries were extracted separately by resource and printed
experiment/context, rather than only retaining the primary experiment.
The **144 secondary records** OLA2019-T2-001-T2-144 cover 36 printed
experiment rows:

| Cited study, not accessed | Printed experiments | Atomic resource/context records |
|---|---:|---:|
| Abraham et al. 2015 | 3 | 8 |
| Aly 2018 | 16 | 64 |
| Bellamy et al. 2013 | 7 | 35 |
| Burrack et al. 2013 | 4 | 12 |
| Kenis et al. 2016 | 1 | 5 |
| Lee et al. 2011a | 1 | 5 |
| Poyet et al. 2015 | 4 | 15 |
| Total | 36 | 144 |

Printed rank, trait, fruit form, laboratory/wild/NA setting, choice and
statistical-difference fields are preserved in each record. **99 R1 and
23 R4 codes describe explicitly review-reported endpoints, not independently
verified original experiments.** All 144 are withheld from new breadth
support pending original verification. The remaining 22 are Needs review:
attraction with NA setting (13), composite host ranking (5), and larval
counts lacking a verified developmental endpoint (4). A secondary record can
have a reported-endpoint rigor code while still failing the provenance gate
for this update's summary support.

Additional retained records:

- **OLA2019-T1-001-T1-012:** 12 secondary potential-field-host/damage labels
  from Table 1, all Needs review. Table 1 gives collective citations rather
  than a reliable host-to-primary-source mapping. Neither a Yes host label
  nor "High"/"Low" damage identifies an R1/R2 observation by itself.
- **OLA2019-B001:** general ripe-fruit oviposition background, Needs review;
  no named common kind added.
- **OLA2019-X001:** actual wild adult bait-trap capture, R3; bait composition
  is unspecified, so no substrate category or host kind is invented.
- **OLA2019-X002:** laboratory stock development, R1, explicitly excluded
  from U/V; compound fruit-free culture medium is not a named natural resource.

The Table 2 primary-study rows are represented within C/N/D records, not
duplicated as a second paper. Duplicate-looking secondary experiments retain
their printed row identity until original-source reconciliation establishes
whether they are truly redundant. All source-specific references remain
traceable to the accessed 2019 publication; X does not count unaccessed works.

Supplement coverage:

- Appendix 1: October 2018 search, 26 initially identified studies, four
  exclusions and one collaborator-suggested addition, leaving 23 reviewed studies.
- Appendix 2: model selection and likelihood-ratio methods.
- S1/S2: puree origins, varieties, processing and complete recipe, incorporated
  in primary context.
- S3/S4: secondary study inventories with aggregate numbers of treatments,
  not named additional species-host observations. Their actual headings are
  performance (S3) and preference (S4), reversed in some main-text references.
- S5/S6: measured chemical-variable definitions and model-comparison rankings.
- S1 figure: fruit-selection chemistry PCA; labels such as banana, guava,
  pineapple or redcurrant are composition-reference items, not tested fly hosts.
- S2/S3 figures: actual arena and tube photographs, visually inspected.
- S4/S5 figures: chemistry PCA/correlation circle, no new biological host tests.
- S6 figure: phosphorus/preference relationship, not an extra assay.
- Titles in the reference list (e.g. mistletoe or guava studies) are follow-up
  leads, not extracted primary findings from those unaccessed studies.
- Cannibalism/microbial explanations in the discussion are hypotheses, not
  observed animal-substrate or fungal breeding events; no C11/C5 score added.

## U/V, summary and source changes

| Species / key | U previous -> final | V previous -> final | X previous -> final |
|---|---|---|---|
| D. suzukii / DRO-006, row 8 | 1 -> 3 | 1 -> 13 | 1 -> 2 |

- C1: Unknown -> Yes (11 named fruit kinds; R1 supplemented development plus R4).
- C2: Unknown -> Yes (tomato; same endpoint distinction).
- C3: existing garlic Yes remains; EBR2026-006 and EBR2026-M049 retained.
- C4-C12 remain as before; no category-level No introduced.
- U formula `COUNTIF(I8:T8,"Yes")` is preserved, not replaced by a hard-coded number.
- V is the union of **garlic plus the 12 normalized common kinds above**;
  repeated assays and cited studies do not multiply counts.
- X increases by one accessed publication; main text plus supplement is one
  publication. All other species values, sources and historical notes are preserved.
- Applied summary edits: I8, J8, V8, W8, X8, Y8. Current explanatory notes
  are prepended; all earlier scientific notes remain verbatim below them.
- Validated final totals: **26 unique species rows; 500 unique evidence records**
  (305 preserved + 195 added), new evidence rows 307-501.
- Added classifications: **112 R1, 47 R4, 1 R3, 35 Needs review**.
  Of these, **36 primary observations** qualify for new summary support:
  12 R1 development and 24 R4 oviposition. Codes on secondary records are
  explicitly provisional and their support fields exclude them.
- No source claim was upgraded to R2 natural oviposition or adult feeding.

## Unresolved scientific questions

The central [question register](../unresolved-questions.md) retains all prior
questions and adds:

- **Q012:** tomato/kiwi "not currently attacked" selection rationale versus
  Table 1's potential-field-host Yes; original field endpoints remain unverified.
- **Q013:** Actinidia chinensis as reported versus Hayward cultivar identity.
- **Q014:** rose-hip/apricot discussion of positive density effects versus
  near-zero positive coefficients with uncertainty; no significant positive
  causal effect should be invented.
- **Q015:** verify secondary studies' original methods, observed endpoints,
  source-to-host mapping and independence of duplicated-looking experiment rows.
- **Q016:** reconcile Table 2's present-study "Dif. Stat.=No" with significant
  main-text fruit tests, and establish exact raw values if quantitative reuse
  requires them. Ranks and plotted summaries are not raw replicate data.

None of these open issues invalidates the directly observed laboratory
association or the common-kind U/V calculation. No resolution is invented;
no existing question is closed by this paper.

## Workbook safety and validation

Baseline authoritative SHA-256:
`862d3fb34fa434a447b1ea88c9a7084d1d7e822e0fe467ce63b82534dd15083b`.

The baseline and working copy were isolated in a local, non-OneDrive temporary
directory. Only an isolated Microsoft Excel COM instance saved the working copy;
openpyxl was used read-only. No authoritative intermediate write occurred.

**Validation passed before replacement:**

1. Both worksheet names and structures, merged cells, row/column formatting,
   existing styles, comments, hyperlinks, page settings and existing values
   were preserved except for the six explicitly authorized summary edits.
2. All 305 previous evidence records remain, with all original field values.
   All 195 new records match the extraction plan, preserving distinct
   paper/observation/context identities.
3. Exactly 26 unique species-summary rows and 500 unique evidence IDs.
4. Every summary U formula cache matches its Yes-category count; no cached
   formula errors. D. suzukii U=3, V=13, X=2 independently reconstructed.
5. Specialized package parts, including comments metadata and custom
   properties, were preserved byte-for-byte; no package parts were lost.
6. Saved working copy reopened in Microsoft Excel with `CorruptLoad=0`,
   with key values and final evidence ID checked.
7. Baseline SHA-256 was unchanged immediately before replacement; the
   authoritative workbook was checked not to be open. The verified copy
   replaced it through a same-directory atomic rename.
8. The authoritative replacement reopened read-only in a fresh Excel instance
   with `CorruptLoad=0`; U/V/X and OLA2019-X002 in row 501 were verified.
9. OneDrive: the immediate automated Cloud Files query returned
   `0x80070178` (replacement not registered as a cloud placeholder). Processing
   paused without moving the paper. The researcher subsequently confirmed
   that the workbook was synchronized and displayed a green circle. This is
   **researcher-confirmed synchronization**, not a claimed automated pass.
10. Only after that confirmation were the paper moved and supplement archived;
    both resulting source hashes match their originals.

Excel renumbered internal style IDs and represented ISO dates as native date
cells. The validator was corrected to compare resolved formatting, exact
calendar dates and empty-cell semantics rather than serialization IDs/types.
No workbook rewrite or relaxation of actual value/style preservation was needed.

Final authoritative SHA-256:
`3807bea02b3039bc31f56e79d472e40714398550f854d9137698175ca31677d9`.

Processed main PDF SHA-256:
`6bce20c8b1c543ea5ee19ee62d715caca4942ba06261b83bbec7dc4bd2d7a5d5`.

Archived supplementary DOCX SHA-256:
`63cd8bf91952a0806fc32021f574e1ca4386409febf3403327976c2092a57ee4`.

Final workbook rigor totals: 196 R1, 4 R2, 3 R3, 111 R4 and
186 Needs review = 500 records. No R5-only inference was used for Yes.

Change log: one paper processed; one existing species row updated; no species
added or merged; 195 paper-specific records added; C1/C2 changed to Yes;
U/V changed 1/1 -> 3/13; five questions Q012-Q016 opened; no prior evidence
removed and no existing scientific question silently resolved.
