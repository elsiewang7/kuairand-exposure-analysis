# KuaiRand Analysis: Exposure and Engagement in Short-Video Recommendations

This project uses KuaiRand-Pure to compare how impressions are distributed across videos and creators under standard recommendations and randomized exposure on Kuaishou. The next phase will examine whether videos that viewers engage with under randomized exposure also receive more standard impressions.

## Exposure findings

Standard recommendations concentrated impressions among fewer videos and creators in the released logs. The gap persisted within app scenario 1 (`tab = 1`) when both logs were compared using the same videos or creators.

| Shared pool in app scenario 1 | Top 10% share, standard | Top 10% share, randomized | Gini, standard | Gini, randomized |
| --- | ---: | ---: | ---: | ---: |
| 5,829 videos | 60.87% | 11.70% | 0.744 | 0.067 |
| 5,206 creators | 59.95% | 20.96% | 0.739 | 0.180 |

## Data

Download [KuaiRand-Pure](https://zenodo.org/records/10439422) and place these three CSVs directly in `data/raw/`:

- `log_standard_4_22_to_5_08_pure.csv`
- `log_random_4_22_to_5_08_pure.csv`
- `video_features_basic_pure.csv`

The two logs cover April 22–May 8, 2022.

## Setup

From the repository root, run:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab
```

Run the notebooks in this order:

1. [Data preparation](notebooks/data_preparation.ipynb) checks coverage and overlap across the logs and generates `data/processed/video_exposure.csv`.
2. [Exposure analysis](notebooks/exposure_analysis.ipynb) compares top impression shares and Gini coefficients and plots the video exposure distributions.