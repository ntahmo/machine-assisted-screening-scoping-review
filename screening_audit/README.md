# Screening audit

These eight tables preserve the supplied records, including duplicate flags and original predictions. See the [count reconciliation](#screening-counts-and-duplicate-resolution) for the approved study-level treatment of #6611 and #390. The supplied tables retain the original provisional flag names and qualifications. The historical adjudication log is unavailable.

Use stage-specific IDs. A shared ID number across stages does not establish a match. Of the 459 December PDF records, 246 citation links rely on a title prefix and nine remain unresolved, including three scored records. Review inferred links before reusing them. Blank predictions do not imply exclusion.

## Files

- `title_abstract_citations.csv`: 9,846 original records (2,186 manually included, 2,299 manually excluded, 5,361 unlabeled); five exact title duplicates in the unlabeled set are flagged, not deleted. All 459 December follow-up citations have exact title and identifier matches to the original unlabeled set. The complete recovered Random Forest output contains 5,361 exact ID-and-title matches (5,204 excluded, 157 included), including five exact-title duplicates (four predicted excluded, one predicted included). The source predictions are retained for every record; applying the original code’s duplicate rule leaves 5,356 records (5,200 excluded and 156 included). All 459 follow-up records were originally predicted excluded. A candidate flag marks 615 model/recovery records (156 + 459), plus 2,186 manually included records. It is not the historical final PDF transfer list. Potential duplicate title and DOI flags are review aids only, not automatic exclusion decisions.
- `fulltext_citations.csv`: 1,146 raw records from the original full-text development cohort (929) and the later community-keyword triage passes (217). Original and follow-up predictions are attached using the original Covidence ID and exact PDF filename, respectively. Contains 601 original and 211 December predictions. Source review IDs are stage-specific; identical-looking IDs across stages are not a crosswalk.
- `fulltext_followup_triage.csv`: all 459 PDFs checked in December, including 217 community-keyword passes, 118 supplemental-only passes and 124 exclusions (35 failed infectious disease/modeling matching). This is a supporting stage-level audit, not 459 additional model predictions. Use its source row IDs to join to the December rows in fulltext_citations.csv.
- `fulltext_contextual_gold_set.csv`: nine original contextual ML gold records. The ten-paper gold set described in the manuscript as validating the algorithmic triage has not been independently recovered.
- `fulltext_original_pdf_index.csv`: 934 source PDF index rows for title-to-filename matching; index row counts are not equivalent to model record counts.
- `fulltext_original_triage_results.csv`: recovered original algorithmic output of 1,556 infectious disease/modeling matches: 727 community passes, 538 supplemental-only passes and 291 exclusions. It excludes PDFs that failed the initial infectious disease/modeling criteria (the R script returns NULL for those); it is not the complete initial PDF inventory.
- `fulltext_original_triage_subset.csv`: 727 community-keyword passes from the recovered original algorithm output. Every filename is present exactly in the 934-row index; this is a subset, not the complete original triage output.
- `reconciliation_counts.csv`: aggregate observed and manuscript counts with qualifications.

## Screening counts and duplicate resolution

| Stage | Raw records | After applying the documented flags |
| --- | --- | --- |
| Title and abstract | 9,846 total, including 4,485 manually labeled and 5,361 Random Forest predictions (157 included, 5,204 excluded) | Five exact-title overlaps leave 5,356 predictions (156 included, 5,200 excluded) |
| Original full text, August 2025 | 929 citations (74 manually included, 239 manually excluded, 616 unlabeled) | Reconstructed processing flags 13 normalized-title duplicates and one fuzzy match. Two gold-set relabelings leave 601 predictions (298 included, 303 excluded) |
| December 2025 follow-up | 459 previously RF-excluded records. Triage found 217 community matches, 118 supplemental-only matches and 124 exclusions | Five normalized-title duplicates and one unscored community match leave 211 predictions (112 included, 99 excluded) |
| Combined full-text predictions | 812 scored records (410 included, 402 excluded) | 811 study-level predictions (409 included, 402 excluded) after the approved consolidation |

For study-level counts, the 2023 conference abstract (title and abstract ID #6611) is counted with the 2024 journal article (#390). Both predictions remain in the audit. Only #390 counts toward the reconciled total for this pair. This approved grouping does not establish which record was historically removed or imply final inclusion.

The [reconciliation table](reconciliation_counts.csv) records unresolved differences from the manuscript.

- The 2,186 manual inclusions, 156 RF inclusions after duplicate flags and 459 follow-up candidates yield 2,801 potential transfers versus 2,786 reported. No further duplicate decisions were inferred from titles or DOIs.
- The 929 original citations plus 217 December passes yield 1,146 records versus 1,149 reported. The 934 original PDF index entries count filenames and cannot resolve this difference.
- The original manual labels total 313. The manuscript also reports 65 included and 257 excluded, which sum to 322. The original decisions are preserved.

## Key fields

- `source_row_id`: stage-prefixed local identifier used to avoid collisions.
- `manual_label`: original decision or unlabeled status, not the model result.
- `rf_prediction`: observed raw RF output for all 5,361 unscreened records, including the five flagged exact-title duplicates. Blank for manually screened records.
- `potential_fulltext_candidate_before_further_dedup`: gross candidate flag using manual inclusion, RF inclusion after the original duplicate rule, or December review selection; does not represent the final historical transfer.
- `screening_route`: observed manual or classifier status and December review selection.
- `potential_duplicate_title_within_rf_candidates`, `potential_duplicate_doi_within_rf_candidates`: review flags within the 615 gross RF/follow-up candidates; not historical duplicate decisions.
- `model_label`: original or reconstructed gold-set-adjusted label for full-text model development, not final review status.
- `model_input_status`: the record's inclusion, deduplication or prediction status. Original fuzzy deduplication and gold relabeling were reconstructed from code and inputs; no model rerun.
- `ml_prediction`, `probability_included`, `threshold`, `lambda`: observed prediction output fields. Missing values indicate not available/not applicable. The December output does not contain lambda.
- `prediction_norm_title`: normalized title as stored in the prediction output, not a substitute for the citation title.
- `title_match_method`: how December filename records were linked to citation titles. Original records retain original titles; unresolved records use a filename-derived title.
- `provisional_prediction_count_eligible`: TRUE for scored records, except the provisional earlier-report duplicate. This flag is for aggregate reconciliation only.
- `reconciliation_group`, `reconciliation_note`: candidate study-level grouping and evidence.
- `algorithmic_triage`: December rule-based output; original values identify membership in the development cohort rather than the complete original algorithm output.
