# Staging report 2026-12-05

Generated 2026-12-05 12:33 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-05 10:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 60 | 1 | 73.5 | 0.680 | 68.7 | 81.8 | 45.1 | 80.5 | 108.1 | 82.4 |
| bayes-option | bayes | 60 | 1 | 78.3 | 0.724 | 64.9 | 96.7 | 21.4 | 88.5 | 108.1 | 82.4 |
| bayes-option | default | 60 | 1 | 79.1 | 0.731 | 65.4 | 97.9 | 21.2 | 88.5 | 108.1 | 82.4 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 51 | 0 | 72.2 | 0.647 | 61.9 | 86.2 | 22.0 | 78.6 | 111.7 | 85.9 |
| freeze | baseline | 59 | 1 | 73.4 | 0.679 | 69.2 | 81.1 | 45.8 | 79.2 | 108.0 | 82.5 |
| freeze | bayes | 59 | 1 | 78.9 | 0.730 | 65.5 | 97.1 | 22.3 | 89.4 | 108.0 | 82.5 |
| freeze | default | 59 | 1 | 79.8 | 0.738 | 66.0 | 98.5 | 22.0 | 89.7 | 108.0 | 82.5 |
| linear-v2 | baseline | 147 | 1 | 105.5 | 0.797 | 79.9 | 139.8 | 33.8 | 132.4 | 132.3 | 124.1 |
| linear-v2 | default | 147 | 1 | 93.2 | 0.704 | 73.8 | 118.6 | 24.0 | 124.1 | 132.3 | 124.1 |
| near-miss-a | baseline | 59 | 1 | 73.4 | 0.679 | 69.2 | 81.1 | 45.8 | 79.2 | 108.0 | 82.5 |
| near-miss-a | bayes | 59 | 1 | 78.9 | 0.730 | 65.6 | 97.1 | 22.3 | 89.4 | 108.0 | 82.5 |
| near-miss-a | default | 59 | 1 | 77.8 | 0.721 | 66.0 | 93.9 | 23.9 | 89.2 | 108.0 | 82.5 |
| near-miss-b | baseline | 59 | 1 | 73.6 | 0.682 | 69.6 | 81.2 | 46.2 | 79.7 | 108.0 | 82.5 |
| near-miss-b | bayes | 59 | 1 | 79.1 | 0.732 | 65.8 | 97.2 | 22.5 | 89.7 | 108.0 | 82.5 |
| near-miss-b | default | 59 | 1 | 71.9 | 0.666 | 61.3 | 86.5 | 23.1 | 78.0 | 108.0 | 82.5 |
| near-miss-c | baseline | 58 | 1 | 73.6 | 0.680 | 69.5 | 81.2 | 46.1 | 79.5 | 108.3 | 82.8 |
| near-miss-c | bayes | 58 | 1 | 70.7 | 0.653 | 60.7 | 84.1 | 23.5 | 77.8 | 108.3 | 82.8 |
| near-miss-c | default | 58 | 1 | 72.1 | 0.666 | 61.5 | 86.6 | 23.3 | 78.2 | 108.3 | 82.8 |
| pfss-dhcs | baseline | 98 | 1 | 71.8 | 0.748 | 70.8 | 74.0 | 44.0 | 80.7 | 96.0 | 91.4 |
| pfss-dhcs | default | 98 | 1 | 72.1 | 0.751 | 65.5 | 79.8 | 30.2 | 88.8 | 96.0 | 91.4 |
| pfss-shadow | baseline | 100 | 1 | 83.2 | 0.831 | 74.1 | 95.3 | 39.8 | 84.5 | 100.1 | 98.1 |
| pfss-shadow | default | 100 | 1 | 79.7 | 0.796 | 73.1 | 87.5 | 34.9 | 101.5 | 100.1 | 98.1 |
| pfss-shadow-2 | baseline | 100 | 1 | 83.2 | 0.831 | 74.1 | 95.3 | 39.8 | 84.5 | 100.1 | 98.1 |
| pfss-shadow-2 | default | 100 | 1 | 79.7 | 0.796 | 73.1 | 87.5 | 34.9 | 101.5 | 100.1 | 98.1 |
| pfss-shadow-3 | baseline | 100 | 1 | 83.2 | 0.831 | 74.1 | 95.3 | 39.8 | 84.5 | 100.1 | 98.1 |
| pfss-shadow-3 | default | 100 | 1 | 79.7 | 0.796 | 73.1 | 87.5 | 34.9 | 101.5 | 100.1 | 98.1 |
| submitted | baseline | 51 | 0 | 75.7 | 0.678 | 71.7 | 83.4 | 47.1 | 80.7 | 111.7 | 85.9 |
| submitted | bayes | 51 | 0 | 72.2 | 0.647 | 61.9 | 86.2 | 22.1 | 78.5 | 111.7 | 85.9 |
| submitted | default | 51 | 0 | 72.2 | 0.647 | 61.9 | 86.2 | 22.1 | 78.5 | 111.7 | 85.9 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 51 | 0 | 76.0 | 0.680 | 71.4 | 84.2 | 46.4 | 82.3 | 111.7 | 85.9 |
| bayes-option | bayes | 51 | 0 | 80.5 | 0.721 | 66.9 | 99.2 | 20.4 | 90.2 | 111.7 | 85.9 |
| bayes-option | default | 51 | 0 | 81.3 | 0.728 | 67.4 | 100.5 | 20.2 | 90.3 | 111.7 | 85.9 |
| benchlab | live | 51 | 0 | 72.2 | 0.647 | 61.9 | 86.2 | 22.0 | 78.6 | 111.7 | 85.9 |
| freeze | baseline | 51 | 0 | 75.5 | 0.676 | 71.5 | 83.3 | 46.8 | 80.6 | 111.7 | 85.9 |
| freeze | bayes | 51 | 0 | 80.9 | 0.725 | 67.2 | 99.6 | 20.7 | 90.8 | 111.7 | 85.9 |
| freeze | default | 51 | 0 | 81.8 | 0.733 | 67.8 | 101.1 | 20.4 | 91.2 | 111.7 | 85.9 |
| linear-v2 | baseline | 51 | 0 | 75.7 | 0.678 | 71.8 | 83.4 | 47.3 | 81.1 | 111.7 | 85.9 |
| linear-v2 | default | 51 | 0 | 91.2 | 0.817 | 75.1 | 113.6 | 25.5 | 107.1 | 111.7 | 85.9 |
| near-miss-a | baseline | 51 | 0 | 75.5 | 0.676 | 71.5 | 83.3 | 46.8 | 80.6 | 111.7 | 85.9 |
| near-miss-a | bayes | 51 | 0 | 80.9 | 0.725 | 67.2 | 99.6 | 20.7 | 90.8 | 111.7 | 85.9 |
| near-miss-a | default | 51 | 0 | 79.6 | 0.713 | 67.5 | 96.2 | 21.8 | 90.4 | 111.7 | 85.9 |
| near-miss-b | baseline | 51 | 0 | 75.8 | 0.679 | 71.9 | 83.5 | 47.3 | 81.2 | 111.7 | 85.9 |
| near-miss-b | bayes | 51 | 0 | 81.1 | 0.727 | 67.5 | 99.7 | 21.0 | 91.1 | 111.7 | 85.9 |
| near-miss-b | default | 51 | 0 | 73.7 | 0.660 | 62.8 | 88.8 | 21.7 | 79.2 | 111.7 | 85.9 |
| near-miss-c | baseline | 51 | 0 | 75.5 | 0.676 | 71.5 | 83.3 | 46.8 | 80.6 | 111.7 | 85.9 |
| near-miss-c | bayes | 51 | 0 | 72.2 | 0.646 | 61.9 | 86.2 | 22.0 | 78.6 | 111.7 | 85.9 |
| near-miss-c | default | 51 | 0 | 73.6 | 0.660 | 62.6 | 88.7 | 21.6 | 79.1 | 111.7 | 85.9 |
| pfss-dhcs | baseline | 51 | 0 | 75.5 | 0.676 | 71.5 | 83.3 | 46.8 | 80.6 | 111.7 | 85.9 |
| pfss-dhcs | default | 51 | 0 | 81.8 | 0.733 | 67.8 | 101.1 | 20.4 | 91.2 | 111.7 | 85.9 |
| pfss-shadow | baseline | 51 | 0 | 75.5 | 0.676 | 71.5 | 83.3 | 46.8 | 80.6 | 111.7 | 85.9 |
| pfss-shadow | default | 51 | 0 | 91.1 | 0.816 | 74.8 | 113.6 | 24.6 | 106.7 | 111.7 | 85.9 |
| pfss-shadow-2 | baseline | 51 | 0 | 75.5 | 0.676 | 71.5 | 83.3 | 46.8 | 80.6 | 111.7 | 85.9 |
| pfss-shadow-2 | default | 51 | 0 | 91.1 | 0.816 | 74.8 | 113.6 | 24.6 | 106.7 | 111.7 | 85.9 |
| pfss-shadow-3 | baseline | 51 | 0 | 75.5 | 0.676 | 71.5 | 83.3 | 46.8 | 80.6 | 111.7 | 85.9 |
| pfss-shadow-3 | default | 51 | 0 | 91.1 | 0.816 | 74.8 | 113.6 | 24.6 | 106.7 | 111.7 | 85.9 |
| submitted | baseline | 51 | 0 | 75.7 | 0.678 | 71.7 | 83.4 | 47.1 | 80.7 | 111.7 | 85.9 |
| submitted | bayes | 51 | 0 | 72.2 | 0.647 | 61.9 | 86.2 | 22.1 | 78.5 | 111.7 | 85.9 |
| submitted | default | 51 | 0 | 72.2 | 0.647 | 61.9 | 86.2 | 22.1 | 78.5 | 111.7 | 85.9 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 8.0 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 7.2 | 165.1 | 5.5 | 96.8% | — | — |
| bayes-option | default | 28 | 0 | 0 | 10.1 | 247.5 | 5.5 | 96.8% | — | — |
| benchlab | live | 27 | 0 | 0 | 45.0 | 52.0 | 3.6 | 100.0% | — | — |
| freeze | baseline | 28 | 0 | 0 | 6.7 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.0 | 165.0 | 5.5 | 98.4% | — | — |
| freeze | default | 28 | 0 | 0 | 9.6 | 247.5 | 5.5 | 98.4% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 7.7 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 8.4 | 247.5 | 5.5 | 94.2% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.7 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 7.2 | 165.0 | 5.5 | 98.4% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.3 | 247.3 | 5.5 | 98.4% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.7 | 23.3 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 8.1 | 121.0 | 5.5 | 100.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.4 | 130.0 | 5.5 | 100.0% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 7.8 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 8.0 | 165.2 | 5.5 | 97.8% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 9.9 | 247.4 | 5.5 | 97.8% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 5.9 | 28.0 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.8 | 104.6 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 7.9 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 247.4 | 5.5 | 97.1% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 4.6 | 9.0 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 125.1 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 8.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.8 | 247.5 | 5.5 | 97.1% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.2 | 23.3 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.6 | 80.9 | 5.5 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 8.0 | 82.8 | 5.5 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 73 | 1 | 0 | 8.0 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 73 | 1 | 0 | 7.0 | 165.1 | 5.5 | 98.1% | — | — |
| bayes-option | default | 73 | 1 | 0 | 9.8 | 247.5 | 5.5 | 98.1% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 63 | 0 | 0 | 42.0 | 101.0 | 3.0 | 100.0% | — | — |
| freeze | baseline | 72 | 1 | 0 | 6.9 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 72 | 1 | 0 | 7.0 | 165.0 | 5.5 | 99.4% | — | — |
| freeze | default | 72 | 1 | 0 | 9.7 | 247.5 | 5.5 | 99.4% | — | — |
| linear-v2 | baseline | 160 | 1 | 0 | 6.9 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 160 | 1 | 0 | 7.1 | 247.5 | 5.5 | 98.0% | — | — |
| near-miss-a | baseline | 72 | 1 | 0 | 6.5 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 72 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.4% | — | — |
| near-miss-a | default | 72 | 1 | 0 | 9.7 | 247.3 | 5.5 | 99.4% | — | — |
| near-miss-b | baseline | 72 | 1 | 0 | 6.8 | 246.7 | 5.5 | — | — | — |
| near-miss-b | bayes | 72 | 1 | 0 | 7.3 | 165.0 | 5.5 | 99.4% | — | — |
| near-miss-b | default | 72 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.6% | — | — |
| near-miss-c | baseline | 71 | 1 | 0 | 7.6 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 71 | 1 | 0 | 7.2 | 165.2 | 5.5 | 99.1% | — | — |
| near-miss-c | default | 71 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.1% | — | — |
| pfss-dhcs | baseline | 111 | 1 | 0 | 7.0 | 28.0 | 5.5 | — | — | — |
| pfss-dhcs | default | 111 | 1 | 0 | 9.9 | 137.2 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 113 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 113 | 1 | 0 | 42.8 | 247.4 | 5.5 | 99.3% | pfss ×112 | — |
| pfss-shadow-2 | baseline | 113 | 1 | 0 | 5.8 | 9.3 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 113 | 1 | 0 | 47.0 | 125.1 | 5.5 | 100.0% | pfss ×112 | — |
| pfss-shadow-3 | baseline | 113 | 1 | 0 | 6.1 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 113 | 1 | 0 | 9.8 | 247.5 | 5.5 | 99.3% | — | — |
| submitted | baseline | 64 | 0 | 0 | 7.3 | 246.7 | 5.5 | — | — | — |
| submitted | bayes | 64 | 0 | 0 | 7.1 | 164.9 | 5.5 | 99.5% | — | — |
| submitted | default | 64 | 0 | 0 | 7.7 | 165.7 | 5.5 | 99.5% | — | — |

## Schedule

Last cycle: 2026-12-05 12:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261202T180000Z | near-miss-c | bayes | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261202T180000Z | near-miss-c | default | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261203T180000Z | bayes-option | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261203T180000Z | bayes-option | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261203T180000Z | linear-v2 | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261203T180000Z | near-miss-c | bayes | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261203T180000Z | near-miss-c | default | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T000000Z | near-miss-a | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T000000Z | near-miss-a | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T060000Z | freeze | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T060000Z | freeze | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T060000Z | linear-v2 | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T120000Z | bayes-option | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T120000Z | bayes-option | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T180000Z | pfss-shadow | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261205T060000Z | pfss-shadow-3 | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 27

