# Reproducibility Notes

## Authoritative computational records
The four executed notebooks in the repository root are the computational records for the four dataset experiments: ednet_kt4.ipynb, assistments.ipynb, retailrocket.ipynb and amazon_electronics.ipynb.

## Three evaluation tracks
The study contains three distinct tracks. Keep them separate in code, result tables, narrative interpretation and archival metadata.

1. **Principal common-cohort sampled benchmark.** Per-user chronological leave-two-out. Common eligible users, bounded permissible histories and a training-only catalogue within each dataset. Frozen model-independent candidate sets contain one held-out positive and 99 sampled unseen negatives from the training catalogue. This is not a global calendar-time evaluation.
2. **Later-period / forward-time diagnostics.** Separately defined future-time query populations with dataset-specific temporal boundaries and candidate eligibility. These analyses are available only for selected datasets and do not constitute a uniform four-dataset global-time benchmark.
3. **Full-catalogue diagnostics.** Ranking against the eligible catalogue, with smaller query subsets in some experiments. Report query count, target eligibility and catalogue definition. Do not combine these metrics with the principal 100-candidate sampled results.

## Principal common-cohort results

| Dataset | Selected architecture | NDCG@10 |
|---|---|---:|
| EdNet KT4 | CF + RF + GRU4Rec + SASRec + BERT4Rec-style | 0.788692 |
| ASSISTments | CF + RF + GRU4Rec + BERT4Rec-style | 0.634559 |
| RetailRocket | Five-component hybrid | 0.754355 |
| Amazon Electronics | CF + RF + GRU4Rec + BERT4Rec-style | 0.368965 |

All values are conditional on one-positive/99-negative sampled candidates and are within-dataset estimates.

## Validation and fusion
Reliability estimation, component selection and final fusion fitting are confined to validation data. The final test is not used to select the principal architecture or tune the final ranker. Dataset-specific validation partition counts and configurations should be read from the manuscript and supplement. RetailRocket validation partition counts are not retained in the current supplementary summary and should not be reconstructed by guesswork.

## Ablation scope
Five-seed ablation uses seeds 42, 59, 73, 89 and 115. The fusion ranker is refitted for the full selected feature set and leave-one-component-out variants while cached first-stage candidate scores are held fixed. These estimates describe fusion-stage variability conditional on fixed base-model outputs, not independent end-to-end retraining of each base model.

## Release checks
Verify notebook names and contents, cohort and history digests, candidate-generation logic, and matching manuscript/supplement versions. Do not redistribute raw datasets unless the original licence permits it. Record package versions and hardware only when supported by the actual execution environment.
