# Staging report 2026-12-10

Generated 2026-12-10 18:51 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-10 17:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 81 | 1 | 76.2 | 0.757 | 76.4 | 77.4 | 46.9 | 82.4 | 100.6 | 108.6 |
| bayes-option | bayes | 81 | 1 | 81.2 | 0.807 | 76.2 | 87.7 | 28.6 | 89.6 | 100.6 | 108.6 |
| bayes-option | default | 81 | 1 | 81.3 | 0.808 | 76.1 | 88.0 | 28.4 | 88.9 | 100.6 | 108.6 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 72 | 0 | 79.8 | 0.775 | 77.2 | 83.5 | 32.7 | 85.4 | 102.9 | 112.5 |
| freeze | baseline | 80 | 1 | 76.8 | 0.763 | 77.7 | 77.3 | 48.6 | 82.4 | 100.7 | 109.0 |
| freeze | bayes | 80 | 1 | 82.2 | 0.817 | 77.4 | 88.5 | 30.2 | 90.8 | 100.7 | 109.0 |
| freeze | default | 80 | 1 | 82.3 | 0.818 | 77.4 | 88.8 | 29.9 | 90.7 | 100.7 | 109.0 |
| linear-v2 | baseline | 168 | 1 | 106.0 | 0.809 | 82.3 | 137.1 | 36.2 | 130.5 | 131.0 | 133.0 |
| linear-v2 | default | 168 | 1 | 95.1 | 0.726 | 77.6 | 117.6 | 26.4 | 122.8 | 131.0 | 133.0 |
| near-miss-a | baseline | 80 | 1 | 77.6 | 0.771 | 78.3 | 78.4 | 48.4 | 82.1 | 100.7 | 109.0 |
| near-miss-a | bayes | 80 | 1 | 83.2 | 0.827 | 78.2 | 89.7 | 30.2 | 91.0 | 100.7 | 109.0 |
| near-miss-a | default | 80 | 1 | 84.7 | 0.841 | 80.7 | 90.0 | 33.3 | 94.5 | 100.7 | 109.0 |
| near-miss-b | baseline | 80 | 1 | 78.2 | 0.777 | 79.4 | 78.6 | 49.7 | 84.0 | 100.7 | 109.0 |
| near-miss-b | bayes | 80 | 1 | 83.7 | 0.831 | 79.0 | 89.7 | 31.1 | 92.4 | 100.7 | 109.0 |
| near-miss-b | default | 80 | 1 | 78.2 | 0.777 | 75.0 | 82.8 | 31.8 | 83.3 | 100.7 | 109.0 |
| near-miss-c | baseline | 79 | 1 | 77.8 | 0.770 | 78.3 | 78.7 | 48.2 | 81.2 | 100.9 | 109.4 |
| near-miss-c | bayes | 79 | 1 | 77.8 | 0.771 | 74.4 | 82.4 | 31.5 | 81.2 | 100.9 | 109.4 |
| near-miss-c | default | 79 | 1 | 77.9 | 0.771 | 74.2 | 82.9 | 30.8 | 80.8 | 100.9 | 109.4 |
| pfss-dhcs | baseline | 119 | 1 | 76.3 | 0.806 | 77.6 | 75.9 | 47.3 | 83.4 | 94.7 | 108.4 |
| pfss-dhcs | default | 119 | 1 | 77.3 | 0.816 | 75.0 | 80.0 | 34.9 | 91.2 | 94.7 | 108.4 |
| pfss-shadow | baseline | 121 | 1 | 85.9 | 0.868 | 79.3 | 94.7 | 43.2 | 87.4 | 99.0 | 113.5 |
| pfss-shadow | default | 121 | 1 | 83.0 | 0.838 | 79.4 | 87.3 | 37.3 | 101.3 | 99.0 | 113.5 |
| pfss-shadow-2 | baseline | 121 | 1 | 86.3 | 0.872 | 80.0 | 94.7 | 43.8 | 87.0 | 99.0 | 113.5 |
| pfss-shadow-2 | default | 121 | 1 | 83.2 | 0.841 | 79.9 | 87.3 | 37.8 | 100.8 | 99.0 | 113.5 |
| pfss-shadow-3 | baseline | 121 | 1 | 86.1 | 0.870 | 79.6 | 94.8 | 43.2 | 87.4 | 99.0 | 113.5 |
| pfss-shadow-3 | default | 121 | 1 | 83.1 | 0.839 | 79.6 | 87.4 | 37.4 | 101.1 | 99.0 | 113.5 |
| submitted | baseline | 72 | 0 | 79.9 | 0.777 | 81.5 | 79.9 | 50.8 | 85.2 | 102.9 | 112.5 |
| submitted | bayes | 72 | 0 | 79.8 | 0.775 | 77.1 | 83.6 | 32.4 | 85.0 | 102.9 | 112.5 |
| submitted | default | 72 | 0 | 79.8 | 0.775 | 77.1 | 83.6 | 32.4 | 85.0 | 102.9 | 112.5 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 72 | 0 | 78.2 | 0.760 | 78.8 | 79.0 | 48.2 | 84.1 | 102.9 | 112.5 |
| bayes-option | bayes | 72 | 0 | 83.2 | 0.809 | 78.4 | 89.5 | 28.7 | 91.5 | 102.9 | 112.5 |
| bayes-option | default | 72 | 0 | 83.3 | 0.809 | 78.3 | 89.7 | 28.4 | 90.9 | 102.9 | 112.5 |
| benchlab | live | 72 | 0 | 79.8 | 0.775 | 77.2 | 83.5 | 32.7 | 85.4 | 102.9 | 112.5 |
| freeze | baseline | 72 | 0 | 78.5 | 0.763 | 79.9 | 78.6 | 49.7 | 83.9 | 102.9 | 112.5 |
| freeze | bayes | 72 | 0 | 84.0 | 0.816 | 79.4 | 90.0 | 29.8 | 92.4 | 102.9 | 112.5 |
| freeze | default | 72 | 0 | 84.1 | 0.817 | 79.3 | 90.2 | 29.4 | 92.4 | 102.9 | 112.5 |
| linear-v2 | baseline | 72 | 0 | 78.0 | 0.758 | 79.1 | 78.3 | 48.9 | 82.0 | 102.9 | 112.5 |
| linear-v2 | default | 72 | 0 | 88.8 | 0.862 | 82.0 | 97.3 | 30.7 | 100.0 | 102.9 | 112.5 |
| near-miss-a | baseline | 72 | 0 | 79.3 | 0.771 | 80.4 | 79.8 | 49.5 | 83.5 | 102.9 | 112.5 |
| near-miss-a | bayes | 72 | 0 | 85.0 | 0.826 | 80.2 | 91.2 | 29.8 | 92.6 | 102.9 | 112.5 |
| near-miss-a | default | 72 | 0 | 86.4 | 0.839 | 82.6 | 91.4 | 32.6 | 96.0 | 102.9 | 112.5 |
| near-miss-b | baseline | 72 | 0 | 80.0 | 0.778 | 81.6 | 80.0 | 50.9 | 85.5 | 102.9 | 112.5 |
| near-miss-b | bayes | 72 | 0 | 85.5 | 0.830 | 81.1 | 91.2 | 30.8 | 94.1 | 102.9 | 112.5 |
| near-miss-b | default | 72 | 0 | 79.9 | 0.777 | 76.9 | 84.2 | 31.6 | 84.8 | 102.9 | 112.5 |
| near-miss-c | baseline | 72 | 0 | 79.2 | 0.769 | 80.2 | 79.6 | 49.0 | 82.3 | 102.9 | 112.5 |
| near-miss-c | bayes | 72 | 0 | 79.1 | 0.769 | 76.0 | 83.4 | 31.0 | 82.2 | 102.9 | 112.5 |
| near-miss-c | default | 72 | 0 | 79.2 | 0.769 | 75.7 | 83.9 | 30.2 | 81.8 | 102.9 | 112.5 |
| pfss-dhcs | baseline | 72 | 0 | 79.8 | 0.776 | 81.3 | 79.8 | 50.6 | 85.1 | 102.9 | 112.5 |
| pfss-dhcs | default | 72 | 0 | 85.3 | 0.829 | 80.7 | 91.3 | 30.1 | 93.7 | 102.9 | 112.5 |
| pfss-shadow | baseline | 72 | 0 | 79.2 | 0.769 | 80.2 | 79.5 | 49.5 | 86.0 | 102.9 | 112.5 |
| pfss-shadow | default | 72 | 0 | 90.0 | 0.874 | 83.5 | 98.3 | 31.1 | 103.5 | 102.9 | 112.5 |
| pfss-shadow-2 | baseline | 72 | 0 | 79.8 | 0.776 | 81.3 | 79.8 | 50.6 | 85.1 | 102.9 | 112.5 |
| pfss-shadow-2 | default | 72 | 0 | 90.4 | 0.879 | 84.2 | 98.4 | 31.8 | 102.7 | 102.9 | 112.5 |
| pfss-shadow-3 | baseline | 72 | 0 | 79.6 | 0.774 | 80.7 | 80.1 | 49.7 | 86.1 | 102.9 | 112.5 |
| pfss-shadow-3 | default | 72 | 0 | 90.3 | 0.877 | 83.8 | 98.6 | 31.3 | 103.2 | 102.9 | 112.5 |
| submitted | baseline | 72 | 0 | 79.9 | 0.777 | 81.5 | 79.9 | 50.8 | 85.2 | 102.9 | 112.5 |
| submitted | bayes | 72 | 0 | 79.8 | 0.775 | 77.1 | 83.6 | 32.4 | 85.0 | 102.9 | 112.5 |
| submitted | default | 72 | 0 | 79.8 | 0.775 | 77.1 | 83.6 | 32.4 | 85.0 | 102.9 | 112.5 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 8.0 | 246.7 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 7.0 | 165.1 | 5.5 | 98.4% | — | — |
| bayes-option | default | 28 | 0 | 0 | 9.6 | 247.5 | 5.5 | 98.4% | — | — |
| benchlab | live | 28 | 0 | 0 | 42.0 | 55.0 | 3.0 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 6.8 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.1 | 165.0 | 5.5 | 98.4% | — | — |
| freeze | default | 28 | 0 | 0 | 9.8 | 247.5 | 5.5 | 98.4% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 7.4 | 246.7 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 7.2 | 247.5 | 5.5 | 97.1% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.7 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 7.1 | 165.0 | 5.5 | 98.4% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.1 | 247.3 | 5.5 | 98.4% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.4 | 23.3 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 7.7 | 11.3 | 5.5 | 100.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.8 | 12.2 | 5.5 | 100.0% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 7.4 | 24.7 | 5.6 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 7.2 | 10.7 | 5.6 | 100.0% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 9.9 | 11.9 | 5.6 | 100.0% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 8.0 | 26.5 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 10.0 | 12.2 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 8.1 | 246.8 | 5.6 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.7 | 247.4 | 5.6 | 94.2% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 6.7 | 9.8 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 47.0 | 47.2 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 5.8 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.6 | 247.5 | 5.5 | 97.1% | — | — |
| submitted | baseline | 28 | 0 | 0 | 5.7 | 12.0 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.1 | 10.7 | 5.5 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 7.6 | 11.0 | 5.5 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 94 | 1 | 0 | 7.9 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 94 | 1 | 0 | 7.0 | 165.1 | 5.5 | 98.6% | — | — |
| bayes-option | default | 94 | 1 | 0 | 9.7 | 247.5 | 5.5 | 98.6% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 85 | 0 | 0 | 42.0 | 101.0 | 3.0 | 99.6% | — | — |
| freeze | baseline | 93 | 1 | 0 | 6.9 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 93 | 1 | 0 | 7.0 | 165.0 | 5.5 | 99.5% | — | — |
| freeze | default | 93 | 1 | 0 | 9.7 | 247.5 | 5.5 | 99.5% | — | — |
| linear-v2 | baseline | 181 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 181 | 1 | 0 | 7.1 | 247.5 | 5.5 | 98.2% | — | — |
| near-miss-a | baseline | 93 | 1 | 0 | 6.5 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 93 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.5% | — | — |
| near-miss-a | default | 93 | 1 | 0 | 9.6 | 247.3 | 5.5 | 99.5% | — | — |
| near-miss-b | baseline | 93 | 1 | 0 | 6.7 | 246.7 | 5.5 | — | — | — |
| near-miss-b | bayes | 93 | 1 | 0 | 7.3 | 165.0 | 5.5 | 99.5% | — | — |
| near-miss-b | default | 93 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.7% | — | — |
| near-miss-c | baseline | 92 | 1 | 0 | 7.4 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 92 | 1 | 0 | 7.2 | 165.2 | 5.5 | 99.3% | — | — |
| near-miss-c | default | 92 | 1 | 0 | 9.8 | 247.4 | 5.5 | 99.3% | — | — |
| pfss-dhcs | baseline | 132 | 1 | 0 | 7.0 | 28.0 | 5.5 | — | — | — |
| pfss-dhcs | default | 132 | 1 | 0 | 9.9 | 137.2 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 134 | 1 | 0 | 7.2 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 134 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.8% | pfss ×133 | — |
| pfss-shadow-2 | baseline | 134 | 1 | 0 | 6.2 | 9.8 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 134 | 1 | 0 | 47.0 | 125.1 | 5.5 | 100.0% | pfss ×133 | — |
| pfss-shadow-3 | baseline | 134 | 1 | 0 | 5.9 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 134 | 1 | 0 | 9.8 | 247.5 | 5.5 | 99.4% | — | — |
| submitted | baseline | 85 | 0 | 0 | 6.6 | 246.7 | 5.5 | — | — | — |
| submitted | bayes | 85 | 0 | 0 | 7.1 | 164.9 | 5.5 | 99.6% | — | — |
| submitted | default | 85 | 0 | 0 | 7.6 | 165.7 | 5.5 | 99.6% | — | — |

## Schedule

Last cycle: 2026-12-10 18:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261204T000000Z | near-miss-a | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T000000Z | near-miss-a | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T060000Z | freeze | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T060000Z | freeze | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T060000Z | linear-v2 | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T120000Z | bayes-option | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T120000Z | bayes-option | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T180000Z | pfss-shadow | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261205T060000Z | pfss-shadow-3 | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261206T060000Z | benchlab | live | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261206T060000Z | benchlab | live | differs from staging | max |live - staging| 56.85 km/s |
| 20261208T000000Z | pfss-shadow | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 27

