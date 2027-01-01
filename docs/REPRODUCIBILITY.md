# Reproducibility Notes

## Authoritative computational records

The four executed notebooks in the repository root are the computational records for the four dataset experiments: ednet_kt4.ipynb, assistments.ipynb, retailrocket.ipynb and amazon_electronics.ipynb. Use the exact notebook names and outputs present in the repository. Do not infer missing experiment outputs from earlier manuscript drafts.

## Three distinct evaluation tracks

Keep these tracks separate in code, result tables, narrative interpretation and archival metadata.

1. **Principal common-cohort sampled benchmark.** Per-user chronological leave-two-out. Common eligible users, bounded permissible histories and a training-only catalogue within each dataset. Frozen model-independent candidate sets contain one held-out positive and 99 sampled unseen negatives from the training catalogue. This is not a global calendar-time evaluation.
2. **Later-period / forward-time diagnostics.** Separately defined future-time query populations with dataset-specific temporal boundaries and candidate eligibility. These analyses are available only for selected datasets and do not constitute a uniform four-dataset global-time benchmark.
3. **Full-catalogue diagnostics.** Ranking against the eligible catalogue, with smaller query subsets in some experiments. Report query count, target eligibility and catalogue definition. Do not combine these metrics with the principal 100-candidate sampled results.

## Principal common-cohort results

| Dataset | Selected principal architecture | NDCG@10 |
|---|---|---:|
| EdNet KT4 | CF + RF + GRU4Rec + SASRec + BERT4Rec-style | 0.788692 |
| ASSISTments | CF + RF + GRU4Rec + BERT4Rec-style | 0.634559 |
| RetailRocket | Five-component hybrid | 0.754355 |
| Amazon Electronics | CF + RF + GRU4Rec + BERT4Rec-style | 0.368965 |

All values are conditional on one-positive/99-negative sampled candidates and are within-dataset estimates.

## Later-period and full-catalogue results

These results are separate robustness diagnostics. Later-period results include EdNet KT4 (439 queries for uniform and hard-popularity negatives), RetailRocket (2,062 forward-time novel-target queries) and Amazon Electronics (2,000 forward-time warm-catalogue queries). Full-catalogue diagnostics include EdNet KT4 (35 queries), ASSISTments (250 queries) and RetailRocket (200 novel-target queries). Their candidate universes and eligibility rules differ from the principal sampled benchmark.

## Validation and fusion

Reliability estimation, component selection and final fusion fitting are confined to validation data. The final test is not used to select the principal architecture or tune the final ranker. Dataset-specific validation partition counts and configurations should be read from the manuscript and supplement. RetailRocket validation partition counts are not retained in the current supplementary summary and must not be reconstructed by guesswork.

## Ablation scope

Five-seed ablation uses seeds 42, 59, 73, 89 and 115. For EdNet KT4, ASSISTments and Amazon Electronics, the fusion ranker is refitted for the full selected feature set and leave-one-component-out variants while cached first-stage candidate scores are held fixed. These estimates describe fusion-stage variability conditional on fixed base-model outputs, not independent end-to-end retraining of each base model. The supplied executed RetailRocket notebook does not implement the same five-seed leave-one-component-out experiment. RetailRocket is therefore excluded from five-seed ablation claims and tables.

## Explainability

Table S5 reports dataset-specific global SHAP feature attributions. SHAP describes how the fitted fusion model uses its inputs. It is not causal evidence. The supplementary Table S5 title must identify SHAP attribution and must not call these values a computational profile.

## Release checks

Verify notebook names and contents, cohort and history digests, candidate-generation logic, random seeds, model configurations, validation partitions, metric implementations and matching manuscript/supplement versions. Do not redistribute raw datasets unless the original licence permits it. Record package versions and hardware only when supported by the actual execution environment.
