# Release note: manuscript and evaluation protocol corrections

This release aligns the repository documentation with the revised manuscript and supplementary materials.

## Evaluation tracks

The work is explicitly divided into three non-interchangeable tracks:

- Principal common-cohort sampled benchmark: per-user chronological leave-two-out, common eligible cohort and bounded histories, training-only catalogue, and frozen one-positive/99-negative candidates.
- Later-period / forward-time diagnostics: separate temporal query populations and dataset-specific candidate eligibility.
- Full-catalogue diagnostics: separate eligible query subsets ranked against the eligible catalogue.

The principal sampled results remain the primary cross-dataset comparison. Later-period and full-catalogue results are secondary robustness analyses and must not be pooled with the principal results.

## Architecture naming

ASSISTments and Amazon Electronics use four-component principal architectures. EdNet KT4 and RetailRocket use five-component principal architectures. The separate ASSISTments later-period and full-catalogue analyses use CF+RF.

## Ablation correction

Five-seed fusion-stage ablation claims are limited to EdNet KT4, ASSISTments and Amazon Electronics. RetailRocket is excluded because the supplied executed notebook does not implement the same five-seed leave-one-component-out experiment. Cached base-model scores are held fixed during the reported fusion-stage seed analysis, so the results are not end-to-end base-model retraining estimates.

## SHAP correction

Supplementary Table S5 is the dataset-specific global SHAP feature attribution table. It is not a computational profile. Computational measurements are in Supplementary Table S4.

## Data handling

Raw datasets are not included in the repository or release archive. Users must obtain them from the original providers and follow their access conditions and licences.
