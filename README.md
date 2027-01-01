# Reproducibility release v1.2.0

This release accompanies the submission-ready manuscript and supplementary materials for:

*A leakage-aware, common-data hybrid framework for explainable sequential recommendation across education and e-commerce.*

## Contents
- `manuscript/` contains the supplied submission-ready manuscript and supplementary document.
- `notebooks/` contains the four supplied experimental notebooks for EdNet KT4, ASSISTments, RetailRocket and Amazon Electronics.
- `SHA256SUMS.txt` records file integrity hashes.

## Evaluation boundaries
The principal benchmark is a per-user chronological leave-two-out sampled-ranking evaluation with one held-out positive and 99 sampled unseen negatives. It is not a globally chronological four-dataset benchmark. Later-period/forward-time and full-catalogue analyses are separate diagnostics with their own query populations and candidate eligibility rules. Do not pool these tracks.

## Data access
Raw datasets are not included. They remain subject to the terms and licences of their respective providers.

## Archival status
This package is prepared for a new Zenodo version. It is not a published Zenodo deposit and has no new version DOI until Zenodo confirms publication. The prior record DOI is 10.5281/zenodo.23199215.
