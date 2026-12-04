# KuaiRand Analysis: Exposure and Engagement in Short-Video Recommendations

This project uses KuaiRand-Pure to compare how impressions are distributed across videos and creators under standard recommendations and randomized exposure on Kuaishou. It also examines whether videos with higher watch fractions under randomized exposure receive more impressions under standard recommendations.

## Exposure findings

Standard impressions were more concentrated than randomized impressions within the released KuaiRand-Pure candidate pool. The gap persisted within app scenario 1 (`tab = 1`) when both logs were compared using the same videos or creators.

| Shared pool in app scenario 1 | Top 10% share, standard | Top 10% share, randomized | Gini, standard | Gini, randomized |
| --- | ---: | ---: | ---: | ---: |
| 5,829 videos | 60.87% | 11.70% | 0.744 | 0.067 |
| 5,206 creators | 59.95% | 20.96% | 0.739 | 0.180 |

## Engagement findings

Among 5,681 videos shown in both logs within app scenario 1, average watch fraction under randomized exposure had a modest positive association with standard impressions (Spearman’s ρ = 0.244). Median standard impressions rose from 5 in the lowest watch-fraction quartile to 17 in the highest.

Across 7,299 videos with a valid randomized watch-fraction estimate, 83.8% of videos in the highest quartile received at least one recorded standard impression, compared with 72.8% in the lowest quartile.

Early watch fraction had a positive association with later standard impressions across two time splits. After accounting for prior standard impressions and video duration, the association was small at both cutoffs (partial rank correlations of 0.053 for April 30 and 0.059 for April 28).

## Video duration findings

Among the 5,681 videos shown in both logs, the rank correlation between randomized watch fraction and standard impressions was 0.401 after accounting for video duration, compared with 0.244 before adjustment.

## Data

Download [KuaiRand-Pure](https://zenodo.org/records/10439422) and place these three CSVs directly in `data/raw/`.

- `log_standard_4_22_to_5_08_pure.csv`
- `log_random_4_22_to_5_08_pure.csv`
- `video_features_basic_pure.csv`

The two logs cover April 22–May 8, 2022.

## Setup

Run the following commands from the repository root.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab
```

Run the notebooks in this order.

1. [Data preparation](notebooks/data_preparation.ipynb) checks coverage and overlap across the logs and generates `data/processed/video_exposure.csv`.
2. [Exposure analysis](notebooks/exposure_analysis.ipynb) compares top impression shares and Gini coefficients and plots video exposure distributions.
3. [Engagement analysis](notebooks/engagement_analysis.ipynb) compares randomized watch fraction with standard exposure and exports `data/processed/video_engagement_exposure.csv`.
4. [Video duration analysis](notebooks/video_duration_analysis.ipynb) uses that export to examine how video duration relates to the engagement–exposure association.