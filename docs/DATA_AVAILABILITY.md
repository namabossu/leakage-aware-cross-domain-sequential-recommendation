# Data Availability

The study uses four public secondary datasets: EdNet KT4 and ASSISTments for educational recommendation, and RetailRocket and Amazon Electronics for e-commerce recommendation.

The raw datasets are not redistributed in this repository or the Zenodo release package. They remain subject to the access conditions, licences and terms of their respective providers. The repository archives the executed computational notebooks, experimental workflow documentation and reproducibility metadata supporting the four experiments.

## Evaluation tracks archived

The release distinguishes three separate evaluation tracks:

1. **Principal common-cohort sampled benchmark.** Per-user chronological leave-two-out, common eligible cohort and bounded histories, training-only catalogue, and frozen candidate sets containing one held-out positive and 99 sampled unseen negatives.
2. **Later-period / forward-time diagnostics.** Separate future-time query populations and dataset-specific temporal boundaries and candidate eligibility.
3. **Full-catalogue diagnostics.** Separate query subsets ranked against the eligible catalogue, not a 100-item sampled candidate set.

These tracks are not pooled. The principal sampled benchmark is the primary four-dataset comparison. Later-period and full-catalogue analyses are secondary robustness evidence.

## Dataset-level provenance

- **EdNet KT4:** educational sequential recommendation experiment.
- **ASSISTments:** educational sequential recommendation experiment.
- **RetailRocket:** implicit-feedback e-commerce sequential recommendation experiment.
- **Amazon Electronics:** e-commerce sequential recommendation experiment.

The authoritative access location and bibliographic citation for the exact release of each source dataset should be retained in the manuscript and repository metadata. Raw source data should not be redistributed unless the original licence explicitly permits redistribution.

## Archival status

The repository documents the prior Zenodo archive reference DOI 10.5281/zenodo.23199215. The corrected manuscript and supplementary materials have been prepared as a new release package, but a new Zenodo version must be published by the record owner before a new version DOI can be cited. Do not describe the new package as deposited until Zenodo confirms publication.

## Dissertation Data Availability Statement

> The empirical analyses use four publicly available datasets: EdNet KT4 and ASSISTments for educational recommendation, and RetailRocket and Amazon Electronics for e-commerce recommendation. The original datasets remain subject to the access conditions and licences of their respective providers and are therefore not redistributed as part of this reproducibility package. The executed experimental notebooks, workflow documentation and reproducibility metadata are archived in the public GitHub repository at https://github.com/namabossu/leakage-aware-cross-domain-sequential-recommendation. The associated Zenodo record is versioned. The DOI for the updated version should be inserted after the new deposit has been published.
