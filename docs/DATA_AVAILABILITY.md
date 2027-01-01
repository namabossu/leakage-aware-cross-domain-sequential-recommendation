# Data Availability

The study uses four public secondary datasets: EdNet KT4 and ASSISTments for educational recommendation, and RetailRocket and Amazon Electronics for e-commerce recommendation.

The raw datasets are not redistributed in this repository or the prepared Zenodo release package. They remain subject to the access conditions, licences and terms of their respective providers.

## Archived materials
The prepared v1.2.0 release package contains the submission-ready manuscript, supplementary materials and the four experimental notebooks supplied for this submission. It also includes release notes and SHA-256 checksums. The package is ready for Zenodo deposit, but the new version has not yet been published.

## Evaluation tracks
The release distinguishes three separate evaluation tracks:

1. **Principal common-cohort sampled benchmark.** Per-user chronological leave-two-out, common eligible cohort and bounded histories, training-only catalogue, and frozen candidate sets containing one held-out positive and 99 sampled unseen negatives.
2. **Later-period / forward-time diagnostics.** Separate future-time query populations and dataset-specific temporal boundaries and candidate eligibility.
3. **Full-catalogue diagnostics.** Separate query subsets ranked against the eligible catalogue, not a 100-item sampled candidate set.

These tracks are not pooled. The principal sampled benchmark is the primary four-dataset comparison. Later-period and full-catalogue analyses are secondary robustness evidence.

## Repository
The public GitHub repository is https://github.com/namabossu/leakage-aware-cross-domain-sequential-recommendation. The repository's notebook files should be checked against the v1.2.0 release package before describing them as byte-identical to the supplied submission notebooks.

## Archival status
The prior Zenodo record DOI is 10.5281/zenodo.23199215. The v1.2.0 release package has been prepared but not deposited. Add the new version DOI to the manuscript and repository only after Zenodo confirms publication.

## Suggested Data Availability Statement
> The empirical analyses use four publicly available datasets: EdNet KT4 and ASSISTments for educational recommendation, and RetailRocket and Amazon Electronics for e-commerce recommendation. The original datasets remain subject to the access conditions and licences of their respective providers and are therefore not redistributed as part of this reproducibility package. The experimental notebooks, workflow documentation and reproducibility metadata are available in the public GitHub repository at https://github.com/namabossu/leakage-aware-cross-domain-sequential-recommendation. The updated Zenodo version DOI will be added after publication of the new deposit.
