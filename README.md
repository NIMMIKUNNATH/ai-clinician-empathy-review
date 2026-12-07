# Supplementary data and analysis code

Supporting materials for *A systematic review of validity evidence for artificial intelligence assessing clinician empathy* (71 studies, 74 reports).

Authors: N. Kunnath, P. Gurram, M. Elgendi (corresponding author).

## Contents

The supplementary files use the same filenames as the Overleaf submission package.

| File | What it contains |
|---|---|
| [`data/Supplementary_Data_1.xlsx`](data/Supplementary_Data_1.xlsx) | Study selection records, extraction, coding and review-specific appraisal for the 71 included studies (74 reports). |
| [`data/Supplementary_Data_2.xlsx`](data/Supplementary_Data_2.xlsx) | Independent screening decisions, reconciliation, screening agreement and full-text cross-check. |
| [`data/Supplementary_Note_1_related_reviews.pdf`](data/Supplementary_Note_1_related_reviews.pdf) | Related-review comparison supporting Supplementary Note 1. |
| [`data/Supplementary_Note_1_review_list.xlsx`](data/Supplementary_Note_1_review_list.xlsx) | List of reviews examined for Supplementary Note 1. |
| [`data/Supplementary_Note_3_coding_codebook.pdf`](data/Supplementary_Note_3_coding_codebook.pdf) | Coding definitions and decision rules for Supplementary Note 3. |
| [`data/Supplementary_Note_4_supplementary_codebook.pdf`](data/Supplementary_Note_4_supplementary_codebook.pdf) | Supplementary coding definitions for Supplementary Note 4. |
| [`data/Supplementary_Tables_3_6_12.pdf`](data/Supplementary_Tables_3_6_12.pdf) | Supplementary Tables 3, 6 and 12. |
| [`code/screening_agreement_kappa.py`](code/screening_agreement_kappa.py) | Observed screening agreement, Cohen's kappa and its 95% bootstrap confidence interval. |

## Running the analysis

Requirements: Python 3.10 or later, `numpy`, `openpyxl`.

```bash
python code/screening_agreement_kappa.py
```

Expected output: 3,115 of 3,158 records agreed (98.6%), Cohen's kappa 0.92 (95% bootstrap CI 0.90-0.94; 100,000 resamples, seed 20261116).

## Licence

Code: MIT licence ([`LICENSE`](LICENSE)). Data: CC BY 4.0 ([`LICENSE-DATA.md`](LICENSE-DATA.md)).

## Citation

Kunnath N, Gurram P, Elgendi M. A systematic review of validity evidence for artificial intelligence assessing clinician empathy. Manuscript.
