# Evaluation Protocol Boundaries

This document defines three evaluation tracks. They are related but answer different questions.

| Track | Population and split | Candidate universe | Role |
|---|---|---|---|
| Principal common-cohort sampled benchmark | Common eligible cohort; per-user chronological leave-two-out | One held-out positive plus 99 sampled unseen negatives from training-only catalogue | Primary four-dataset within-dataset model comparison |
| Later-period / forward-time diagnostics | Separate future-time query populations; dataset-specific temporal construction | Dataset-specific future-time candidate eligibility and negative rules | Secondary temporal robustness diagnostics for selected datasets |
| Full-catalogue diagnostics | Dataset-specific eligible query subsets | Eligible catalogue, not a 100-item sampled set | Secondary catalogue-scale diagnostic; some subsets are small |

## Principal common-cohort benchmark
The common-data constraint applies within each dataset. All model families receive the same eligible cohort and bounded permissible histories. The training catalogue is derived from the common training partition. Candidate sets are generated independently of model scores and reused across models. The per-user leave-two-out split does not guarantee a globally chronological train-validation-test boundary across users.

## Later-period / forward-time diagnostics
These analyses are separate from the principal benchmark. They use later time windows and, where applicable, warm-catalogue or novel-target eligibility. The Amazon warm-catalogue result is conditional because 85.51% of review targets were absent from the pre-cutoff catalogue. It does not represent recommendation of all future unseen products.

## Full-catalogue diagnostics
Full-catalogue results are not sampled-ranking results. The reported subsets include 35 EdNet KT4 queries, 250 ASSISTments queries and 200 novel-target queries for RetailRocket. Their small sizes and eligibility rules must accompany every reported value. No full-catalogue result should be substituted for the principal NDCG@10.

## Reporting rule
Never pool these tracks or present their values as if they shared the same query population, temporal boundary or candidate universe. The primary claims in the abstract and main cross-dataset comparison refer only to the principal common-cohort sampled benchmark. Later-period and full-catalogue results are qualification and robustness evidence.
