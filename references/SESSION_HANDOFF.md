# Host-Breadth Research Handoff

Saved: 2026-11-13. This is a task-state summary, not a full chat transcript.

## Resume Checkpoint

Session saved after the completed Markow/O'Grady (2008) review integration. The working file is [Host breadth_Updated2.xlsx](Host%20breadth_Updated2.xlsx), verified to open normally in Microsoft Excel with the prior research data, formulas, styles and source notes preserved. No processing task is left running or incomplete.

Session explicitly saved again at the user's request on 2026-11-13. Read-only verification confirmed 26 species, 291 evidence records, and final record MO2008-149: 82 R1, 4 R2, 57 R4, and 148 Needs review. No workbook data were changed during this save. Verified workbook SHA-256: `79729b63ddf72ed70135fbd01408ecb320331d050b08263cef5b8616cb82e55e`.

Start the next study by re-reading the user's latest workbook, not by restoring an older backup. Retain the approved expanded R4 mating-association rule, C12-only classification for Atkinson/Shorrocks (1977) market waste, and cumulative deduplicated common-resource-kind counts. Current totals, source attribution and outstanding eligibility/taxonomy/cactus questions are documented below. Do not invent database values or change prior classifications without evidence or user authorization.

## Current Review: Markow and O'Grady (2008)

- Analyzed the supplied Reproductive_ecology_of_Drosophila.pdf, Functional Ecology 22, 747-759; DOI 10.1111/j.1365-2435.2008.01457.x. This is a secondary review, not a primary field-rearing study.
- Added 149 fully populated evidence records, MO2008-001 through MO2008-149, in Evidence log rows 144-292. All A-S fields are filled. Coverage includes species-specific host claims, all 36 resource associations in Table 1's 20 taxonomic groups, all 67 resource associations in Figure 2's displayed group contexts, and relevant genus-level statements/exclusions.
- User explicitly approved adding provisional summary rows for newly named species with substrate claims. Added 13 species, local IDs DRO-014 through DRO-026, summary rows 16-28: pachea, phalerata, mettleri, nigrospiracula, silvarentis (review spelling), heedi, quinaria, falleni, tripunctata, buzzatii, koepferi, virilis and mulleri. All 26 species remain provisional for accepted taxonomy/genome-list eligibility; database fields were not fabricated.
- Four review-reported natural oviposition associations qualify as R2: mettleri in soil soaked by saguaro or cardon necrotic juice, silvarentis in Myoporum sap flux, and heedi in soil soaked by Myoporum sap. Original methods were not independently verified; records explicitly retain this limitation. Soil breeding is C10, not cactus tissue C6 or sap-flux C7 breeding.
- New Yes scores: mettleri C10 (U=1, V=2); silvarentis C7 (U=1, V=1); heedi C10 (U=1, V=1). V counts saguaro cactus/cardon cactus/naio tree as common host-derived resource kinds, not multiple soil samples or Latin taxa. The other ten new species have U=0, V=0 with categories Unknown, not No. Existing 13 species' category scores and U/V are unchanged.
- Other new records are Needs review: unspecified breeding does not automatically establish R1; experimental variation/choice without verified laboratory setting is not automatically R4; general/group-level descriptions are not automatically R5. Extrapolating such records to an individual species would be unsupported R5 inference and cannot support Yes.
- D. sechellia noni C1 and D. subobscura mushroom C5 remain Unknown pending qualifying original evidence. D. quinaria skunk-cabbage tissue is unspecified; do not infer flower/leaf/root use. D. buzzatii/koepferi/tripunctata choice claims retain primary-method follow-up. Unnamed fruits, culture medium, bait attraction, generic microbes and seminal nutrients do not add host-kind counts or inferred C11/C12 use.
- Figure 2 is explicitly group-level. Bracketed melanogaster-group symbols do not belong to every depicted subgroup or species. Table 1 laboratory development durations at 24 C do not prove rearing in each listed natural resource. Scaptodrosophila footnote: only flux breeders were sampled.
- Source discrepancy preserved in evidence summaries and D. immigrans reviewer notes: Table 1 lists fungi/fruits/flux/flower for the immigrans group, whereas Figure 2 shows fungus/cactus/other plant part/flux. Neither list is transferred to D. immigrans. Siphlodora is a group label, not a new individual-species row.
- Source actually accessed is the 2008 review. Cited original studies are recorded as follow-up leads, not extra accessed sources or independent observations. A PNAS cited-source fetch redirected to authentication and did not verify primary methods. X increments by one review source for the 21 species with species-specific records; U/V/X notes contain source attribution and evidence row references.
- Current workbook: 26 provisional species and 291 evidence records: 82 R1, 4 R2, 57 R4, 148 Needs review. No new No scores or R1/R4 claims were introduced by this review.
- Validation passed: every original populated value/formula, formatting property, merge and prior note was preserved except planned summary additions; complete evidence rows, unique IDs, cumulative breadths, cached formulas and source comments checked. Saved working file reopened normally in actual Excel with CorruptLoad=0. Used native Excel saving to avoid the prior OOXML namespace corruption.
- Definitive pre-review backup: discard/Host breadth_Updated2 - before Markow2008 2026-11-13_184012.xlsx. Later timestamped backups retain intermediate review states before final rigor/figure corrections; do not confuse them with the original 142-record baseline. Temporary reproducibility/validation script: C:\Users\guptmoh\AppData\Local\Temp\review2008.py (not a general-purpose updater; baseline/hash guards apply).

## Historical Atkinson Integration and Decisions

- Compatibility repair completed 2026-11-13 after Excel rejected the generated workbook. Standard ElementTree serialization had dropped namespace declarations referenced by Excel's `mc:Ignorable` and `mc:Choice Requires` metadata. Restored the original prefix bindings in workbook.xml and both worksheet XML files; every cell, formula, style and source comment remained unchanged. The saved working file was opened and checked directly in Microsoft Excel with `CorruptLoad=0`. Pre-repair copy: `discard/Host breadth_Updated2 - unreadable before compatibility repair 2026-11-13.xlsx`. Future package updates must preserve namespace bindings used inside attribute values and include Excel-native validation; successful openpyxl/ZIP checks alone are insufficient.
- Added Atkinson, W. and Shorrocks, B. (1977), "Breeding Site Specificity in the Domestic Species of Drosophila," Oecologia 29, 223-232, from the supplied PDF.
- Methods/Table 1: discarded produce collected weekly at a Leeds market, isolated in nylon-covered jars in an outdoor insectary, and emerging adults identified. Positive emergence is R1 developmental evidence; neither adult feeding nor wild egg laying was directly measured. All 25 rows and nine column totals reconcile: 6,824 adults from 437 sampled items; 180 items yielded Drosophila.
- User approved adding five provisional study species: busckii, funebris, hydei, immigrans and subobscura. They occupy summary rows 11-15 with local IDs DRO-009 through DRO-013, respectively. NCBI eligibility remains unverified.
- User chose C12 ONLY for this study's discarded market produce. Do not also score its fruit/vegetable/intermediate material categories; actual material is retained in the Evidence log.
- User explicitly approved extending R4 to laboratory mating associations, resolving the earlier mating-only scoring question. Preserve the distinction between mating, oviposition choice, feeding and development; R4 laboratory association does not establish a natural host.
- User chose common resource kinds, not named varieties/colours or biological Latin taxa, as V's counting unit. Merge grape colours, onion colours, mushroom forms, melon varieties, and courgette/zucchini/marrow. Count each kind once across sources; do not add per-study totals without subtracting overlap.
- U remains numeric COUNTIF(I:T,"Yes"). V is a numeric cumulative distinct-kind count. U/V cell notes give parenthetical study attribution; X cell notes list source-specific Evidence log row references. Existing user-edited C1/C2/C5 Yes scores for melanogaster were retained and backfilled with source records.
- Current evidence log: 142 records (82 R1, 57 R4, 3 Needs review). Appended 82 positive AS1977 records in rows 18-99 and 44 EBR2026-M mating records in rows 100-143; old 16 records retained. Blank Table 1 entries did not become No scores.
- Current backup: `discard/Host breadth_Updated2 - before Atkinson1977 2026-11-13.xlsx`. Existing user values/styles and unrelated package parts were preserved. Formula caches, source notes, table totals, duplicate handling and independent evidence-log reconstruction of every breadth passed validation.

| Species | U: Categories | V: Common Resource Kinds | This Study's Positive Types |
|---|---:|---:|---:|
| D. melanogaster | 5 | 40 | 16 |
| D. simulans | 2 | 15 | 14 |
| D. busckii | 1 | 10 | 10 |
| D. funebris | 1 | 5 | 5 |
| D. hydei | 1 | 11 | 11 |
| D. immigrans | 1 | 15 | 15 |
| D. subobscura | 1 | 11 | 11 |

The other six original species each remain U=1, V=1 (garlic association, Ebrahim 2026). Coverage is 13 provisional species: seven have R1 market-waste development records; six have laboratory garlic-choice evidence only. D. funebris has sparse evidence (15 adults) and was excluded from later niche analyses, not from positive Table 1 records.

For melanogaster, 37 common kinds from Ebrahim (2026) plus 16 from Atkinson/Shorrocks (1977), minus 13 shared kinds, gives V=40. New kinds are carrot, grapefruit and yam. The earlier labels "Cactus" and "Cactus leaf" are recorded but excluded from numeric breadth pending material/category clarification; do not infer cactus necrosis. Genome/taxonomy verification and database queries are still outstanding. Secondary historical claims cited in the new paper were not promoted to independently verified observations.

## Working Files

- Current workbook: `Host breadth_Updated2.xlsx`.
- Guide: `Aim0_Host breadth guide.pdf`.
- Reviewed study: `A phytoscreen identifies a garlic compound as a deterrent of mating and egg laying in Drosophila and mosquitoes.pdf`.
- Newly reviewed study: `Breeding Site Specificity in the Domestic Species of Drosophila.pdf`.
- Citation: Ebrahim et al. (2026), Cell 189, 3623-3635.e5; DOI: 10.1016/j.cell.2026.03.037.
- Before-scoring backup: `discard/Host breadth_Updated2 - before scoring 2026-11-13.xlsx`.

## Workbook Structure

- Tabs: Species summary and Evidence log.
- Species summary rows 3-10: D. melanogaster, D. simulans, D. sechellia, D. yakuba, D. biarmipes, D. suzukii, D. pseudoobscura, D. willistoni, respectively.
- I-T: C1 Fleshy fruit; C2 Vegetables; C3 Intermediate (garlic/onion); C4 Flowers; C5 Mushrooms/fungi; C6 Cactus necrosis; C7 Sap flux; C8 Bark/cambium/Stems/herbaceous; C9 Decaying leaves; C10 Soil/roots; C11 Animal substrate; C12 Human commensal.
- U: Host breadth (# Yes). V: cumulative common resource kinds. Both are now counted and source-annotated under Current Study and Decisions above.
- W: Evidence quality summary. X: Source count + Evidence Log Row Reference. Y: Reviewer questions.
- Evidence log: H = Evidence code; I = Evidence summary; O = source page/figure; Q = Directness/confidence; R = Supports summary.

## Agreed Rules

- Rigor belongs to the individual observation, not permanently to a species.
- R1: larvae/pupae collected from a substrate and reared to adults, or equivalent direct development/feeding evidence.
- R2: wild egg laying or specifically observed adult feeding.
- R3: adults caught on, in, or near a substrate; association alone is not proof of feeding/development.
- R4: laboratory feeding-preference or oviposition-choice tests; now explicitly expanded by the user to include laboratory mating associations.
- R5: related-species inference or unsupported assumption; cannot independently support Yes.
- User permits R1-R4 to support Yes under a revised use/association interpretation; this differs from the original guide's wild-host-only scoring.
- Yes requires qualifying evidence; Unknown means absent, insufficient or ambiguous evidence; No requires defensible negative evidence, not merely a missing record.
- Use the strongest applicable evidence when records conflict. Document discrepancies in both Species summary Y and Evidence log I. Preserve differences in behavior, genotype, concentration and setting.

## Historical Saved State Before Atkinson Integration

- 16 evidence records: 13 R4 and 3 Needs review.
- K3:K10 = Yes for the R4 garlic oviposition-choice association; all other I-T scores = Unknown. Total: 8 Yes, 88 Unknown, 0 No.
- These garlic Yes scores describe a demonstrated laboratory choice/avoidance association, NOT preferred host use, successful offspring development or a natural breeding host.
- Reviewer notes Y3:Y10 and evidence summaries I2:I9,I15:I17 include scoring-policy/context discrepancies.
- Validation and independent full XML/cell comparison passed. Only 35 authorized cells changed; U/V, other values, formulas, styles and unrelated Excel package parts were preserved.
- Genome eligibility, accepted taxonomy, genome accessions, TaxoDros counts and GBIF counts remain unverified. The eight study species are provisional, not a confirmed NCBI-eligible species list.

## Historical Scoring Discussion

The user challenged why garlic was Yes while fruits were Unknown. The assistant acknowledged inconsistent treatment if "other association" includes laboratory mating. This was subsequently resolved by the user's explicit R4 extension recorded above; laboratory association still does not establish preferred or natural host use.

- Garlic: all eight species had laboratory egg-laying-choice tests showing strong avoidance (Fig. 1E). R4, not R3. Avoidance alone does not prove positive host use or categorical non-use.
- C1 fleshy fruits, including cantaloupe: only D. melanogaster was tested in the laboratory mating screen (Fig. 1A). The other seven species must not inherit its fruit evidence.
- That same D. melanogaster mating-only screen also included C2 vegetable examples (broccoli, zucchini, green paprika, baby cucumber) and C5 white/black mushrooms. These were Unknown at that earlier stage; the user subsequently changed C1/C2/C5 to Yes, and the current workbook preserves those values with explicit expanded-R4 source records.
- Red/yellow onion were also mating-only treatments; C3 is currently Yes because of garlic, not because onion egg laying was tested.
- Cactus leaf cannot automatically be classified as cactus necrosis; necrotic condition was not established. Resolve material/category overlaps rather than forcing classifications.
- No workbook changes were made during those earlier questions alone; the subsequent user edits and Atkinson integration are reflected in Current Study and Decisions above.

The user now accepts demonstrated laboratory mating association within expanded R4 and common-kind counting. Apply that explicit rule while documenting the actual endpoint; never call a laboratory mating result R3 adult trapping, feeding, or developmental proof. The approved C12-only treatment of market waste is separately recorded above.

## Next Study

Use the actual current workbook and the new supplied paper. Preserve existing user edits and historical names. Record source-specific observations, life stage, behavior, wild/laboratory setting and page-level provenance; do not infer a substrate's use from its presence in an assay. Add distinct evidence records without treating repeated citations as independent observations. Keep U/V and other fields outside the next request unchanged unless the user expands scope. Back up and validate any workbook update.