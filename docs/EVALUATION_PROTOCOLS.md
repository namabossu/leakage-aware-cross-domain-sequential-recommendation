# Evaluation Protocol Boundaries

This repository reports three separate evaluation tracks. They answer different questions and must remain separate in code, tables, narrative interpretation and archival metadata.

| Track | Population and split | Candidate universe | Role |
|---|---|---|---|
| Principal common-cohort sampled benchmark | Common eligible cohort; per-user chronological leave-two-out | One held-out positive plus 99 sampled unseen negatives from the training-only catalogue | Primary four-dataset within-dataset model comparison |
| Later-period / forward-time diagnostics | Separately constructed future-time query populations; dataset-specific temporal boundaries | Dataset-specific future-time candidate eligibility and negative rules | Secondary temporal robustness diagnostics for selected datasets |
| Full-catalogue diagnostics | Dataset-specific eligible query subsets | Eligible catalogue, not a 100-item sampled set | Secondary catalogue-scale diagnostic |

## 1. Principal common-cohort sampled benchmark

The common-data constraint applies within each dataset. All model families receive the same eligible cohort and bounded permissible histories. The training catalogue is derived from the common training partition. Candidate sets are generated independently of model scores and reused across models. The per-user leave-two-out split does not guarantee a globally chronological train-validation-test boundary across users.

| Dataset | Queries | Selected principal architecture | Hybrid NDCG@10 | Comparator | Comparator NDCG@10 | Difference |
|---|---:|---|---:|---|---:|---:|
| EdNet KT4 | 5,000 | CF + RF + GRU4Rec + SASRec + BERT4Rec-style | 0.788692 | CF | 0.677971 | +0.110721 |
| ASSISTments | 3,565 | CF + RF + GRU4Rec + BERT4Rec-style | 0.634559 | CF | 0.508455 | +0.126104 |
| RetailRocket | 5,000 | Five-component hybrid | 0.754355 | CF + SASRec + BERT4Rec-style | 0.753234 | +0.001121 |
| Amazon Electronics | 5,000 | CF + RF + GRU4Rec + BERT4Rec-style | 0.368965 | BERT4Rec-style | 0.323031 | +0.045934 |

All values are within-dataset estimates conditional on one-positive/99-negative sampled candidates. They are not directly comparable measures of domain difficulty and are not full-catalogue estimates.

## 2. Later-period / forward-time diagnostics

These analyses are separate from the principal benchmark. They use later time windows and dataset-specific candidate eligibility. They are available only for selected datasets and do not constitute a uniform four-dataset global-time benchmark.

| Dataset | Protocol | Queries | Comparison | NDCG@10 |
|---|---|---:|---|---:|
| EdNet KT4 | Later-period, uniform negatives | 439 | Five-tier hybrid | 0.300609 |
| EdNet KT4 | Later-period, hard-popularity negatives | 439 | Five-tier hybrid | 0.074664 |
| RetailRocket | Forward-time novel targets | 2,062 | Five-tier / CF+SASRec+BERT4Rec-style | 0.270410 / 0.271343 |
| Amazon Electronics | Forward-time warm catalogue | 2,000 | Five-tier / CF+SASRec+BERT4Rec-style | 0.181596 / 0.181033 |

The Amazon warm-catalogue result is conditional. In the global forward-time analysis, 85.51% of review targets were absent from the pre-cutoff catalogue. The warm-catalogue score therefore does not evaluate recommendation of the majority of future unseen items.

## 3. Full-catalogue diagnostics

Full-catalogue results rank against the eligible catalogue and must not be presented as sampled-ranking results.

| Dataset | Queries | Protocol | Comparison | NDCG@10 |
|---|---:|---|---|---:|
| EdNet KT4 | 35 | Full catalogue | CF / full hybrid | 0.075169 / 0.060884 |
| ASSISTments | 250 | Full catalogue | CF+RF / five-component hybrid | 0.093339 / 0.089345 |
| RetailRocket | 200 | Full-catalogue novel targets | Five-tier / CF+SASRec+BERT4Rec-style | 0.008155 / 0.015777 |

Query counts, target eligibility and catalogue definition must accompany every full-catalogue result. No full-catalogue result should be substituted for the principal NDCG@10.

## Architecture naming

The five model families are candidate components, not a claim that all five are retained in every dataset. The selected principal architecture contains five components for EdNet KT4 and RetailRocket and four components for ASSISTments and Amazon Electronics. The separate ASSISTments later-period and full-catalogue analyses use CF+RF. Keep these labels protocol-specific.

## Reporting rule

Never pool the three tracks or present their values as if they shared the same query population, temporal boundary or candidate universe. Abstract and main cross-dataset claims refer only to the principal common-cohort sampled benchmark. Later-period and full-catalogue results qualify those claims as secondary robustness evidence.
