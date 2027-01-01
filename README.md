# Leakage-Aware Cross-Domain Common-Data Hybrid Framework

**Author:** Daniel Addae Boadu  
**Institution:** KNUST, Ghana

## Three distinct evaluation tracks

### 1. Principal common-cohort sampled benchmark
This is the primary four-dataset comparison. Within each dataset, models use the same eligible cohort, bounded permissible histories, training-only catalogue and frozen model-independent candidate sets. Each test query contains one held-out positive target and 99 sampled unseen negatives from the training catalogue. The split is per-user chronological leave-two-out, not a global calendar-time split. NDCG@10 is conditional on the sampled candidate distribution and is not a full-catalogue estimate.

### 2. Later-period / forward-time diagnostics
These analyses use separately constructed future-time query populations and dataset-specific candidate eligibility rules. They are not the same test queries or candidate banks as the principal benchmark. They provide additional temporal evidence for selected datasets only and do not constitute a uniform four-dataset global-time benchmark.

### 3. Full-catalogue diagnostics
These analyses rank against the eligible catalogue rather than a 100-item sampled candidate set. Some subsets are small, including 35 EdNet KT4 queries and 200 RetailRocket novel-target queries. Report query counts and eligibility rules. Do not compare these values as if they were principal sampled results.

## Principal common-cohort results

| Dataset | Selected principal architecture | Hybrid NDCG@10 | Comparator | Comparator NDCG@10 | Difference |
|---|---|---:|---|---:|---:|
| EdNet KT4 | CF + RF + GRU4Rec + SASRec + BERT4Rec-style | 0.788692 | CF | 0.677971 | +0.110721 |
| ASSISTments | CF + RF + GRU4Rec + BERT4Rec-style | 0.634559 | CF | 0.508455 | +0.126104 |
| RetailRocket | Five-component hybrid | 0.754355 | CF + SASRec + BERT4Rec-style | 0.753234 | +0.001121 |
| Amazon Electronics | CF + RF + GRU4Rec + BERT4Rec-style | 0.368965 | BERT4Rec-style | 0.323031 | +0.045934 |

These are within-dataset sampled-ranking estimates, not a ranking of domain difficulty.

## Ablation and explainability
Five-seed ablation refits the fusion-stage XGBRanker while holding cached base-model candidate scores fixed. It estimates fusion-stage contribution stability conditional on those outputs. It is not independent end-to-end retraining of all base recommenders. SHAP describes the fitted fusion model and is not causal evidence.

## Repository contents and data
The four notebooks in the repository root are the current computational records. A submission release package v1.2.0 has been prepared with the newly supplied manuscript, supplementary materials and four supplied notebooks. The package is available for Zenodo deposit, but the new Zenodo version has not yet been published. Raw datasets are not redistributed and remain subject to provider access conditions and licences.

See docs/REPRODUCIBILITY.md, docs/EVALUATION_PROTOCOLS.md and docs/DATA_AVAILABILITY.md.

## Citation
The prior Zenodo record DOI is 10.5281/zenodo.23199215. A new version DOI must be added after the v1.2.0 package is published by Zenodo. Do not cite an unissued version DOI.
