# Staging report 2026-11-30

Generated 2026-11-30 14:20 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-11-30 13:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 41 | 1 | 65.8 | 0.772 | 68.8 | 65.1 | 52.9 | 83.9 | 85.3 | 69.8 |
| bayes-option | bayes | 41 | 1 | 67.8 | 0.795 | 62.2 | 76.3 | 33.2 | 88.7 | 85.3 | 69.8 |
| bayes-option | default | 41 | 1 | 68.7 | 0.806 | 62.7 | 77.8 | 32.8 | 89.3 | 85.3 | 69.8 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 32 | 0 | 66.9 | 0.748 | 61.2 | 74.8 | 30.8 | 87.3 | 89.5 | 75.5 |
| freeze | baseline | 40 | 1 | 66.1 | 0.776 | 69.5 | 64.9 | 54.1 | 83.2 | 85.2 | 70.1 |
| freeze | bayes | 40 | 1 | 69.1 | 0.810 | 63.1 | 78.0 | 34.6 | 91.3 | 85.2 | 70.1 |
| freeze | default | 40 | 1 | 70.1 | 0.823 | 63.6 | 79.8 | 34.2 | 92.3 | 85.2 | 70.1 |
| linear-v2 | baseline | 128 | 1 | 106.8 | 0.815 | 81.8 | 139.9 | 34.5 | 135.9 | 131.1 | 125.5 |
| linear-v2 | default | 128 | 1 | 92.6 | 0.707 | 73.8 | 117.1 | 28.3 | 125.4 | 131.1 | 125.5 |
| near-miss-a | baseline | 40 | 1 | 66.1 | 0.776 | 69.5 | 64.9 | 54.1 | 83.2 | 85.2 | 70.1 |
| near-miss-a | bayes | 40 | 1 | 69.1 | 0.810 | 63.1 | 78.0 | 34.6 | 91.3 | 85.2 | 70.1 |
| near-miss-a | default | 40 | 1 | 71.3 | 0.837 | 65.3 | 80.0 | 36.2 | 95.2 | 85.2 | 70.1 |
| near-miss-b | baseline | 40 | 1 | 66.6 | 0.782 | 70.1 | 65.3 | 54.7 | 84.2 | 85.2 | 70.1 |
| near-miss-b | bayes | 40 | 1 | 69.4 | 0.814 | 63.5 | 78.2 | 35.0 | 91.8 | 85.2 | 70.1 |
| near-miss-b | default | 40 | 1 | 66.1 | 0.776 | 60.0 | 74.7 | 31.6 | 86.5 | 85.2 | 70.1 |
| near-miss-c | baseline | 39 | 1 | 66.6 | 0.780 | 70.0 | 65.4 | 54.6 | 83.9 | 85.4 | 70.3 |
| near-miss-c | bayes | 39 | 1 | 65.1 | 0.763 | 59.4 | 73.1 | 32.1 | 86.1 | 85.4 | 70.3 |
| near-miss-c | default | 39 | 1 | 66.5 | 0.779 | 60.2 | 75.3 | 31.9 | 87.2 | 85.4 | 70.3 |
| pfss-dhcs | baseline | 79 | 1 | 71.4 | 0.824 | 72.0 | 72.1 | 48.1 | 82.6 | 86.7 | 87.2 |
| pfss-dhcs | default | 79 | 1 | 69.6 | 0.803 | 64.2 | 76.0 | 40.1 | 89.4 | 86.7 | 87.2 |
| pfss-shadow | baseline | 81 | 1 | 84.2 | 0.907 | 76.1 | 95.1 | 42.2 | 87.3 | 92.8 | 95.6 |
| pfss-shadow | default | 81 | 1 | 78.6 | 0.847 | 73.1 | 85.4 | 45.4 | 103.5 | 92.8 | 95.6 |
| pfss-shadow-2 | baseline | 81 | 1 | 84.2 | 0.907 | 76.1 | 95.1 | 42.2 | 87.3 | 92.8 | 95.6 |
| pfss-shadow-2 | default | 81 | 1 | 78.6 | 0.847 | 73.1 | 85.4 | 45.4 | 103.5 | 92.8 | 95.6 |
| pfss-shadow-3 | baseline | 81 | 1 | 84.2 | 0.907 | 76.1 | 95.1 | 42.2 | 87.3 | 92.8 | 95.6 |
| pfss-shadow-3 | default | 81 | 1 | 78.6 | 0.847 | 73.1 | 85.4 | 45.4 | 103.5 | 92.8 | 95.6 |
| submitted | baseline | 32 | 0 | 69.5 | 0.776 | 73.2 | 67.8 | 57.2 | 85.4 | 89.5 | 75.5 |
| submitted | bayes | 32 | 0 | 67.0 | 0.749 | 61.2 | 74.9 | 30.9 | 87.1 | 89.5 | 75.5 |
| submitted | default | 32 | 0 | 67.0 | 0.749 | 61.2 | 74.9 | 30.9 | 87.1 | 89.5 | 75.5 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 32 | 0 | 69.6 | 0.778 | 72.7 | 68.7 | 56.0 | 87.2 | 89.5 | 75.5 |
| bayes-option | bayes | 32 | 0 | 70.8 | 0.791 | 64.9 | 79.6 | 33.5 | 92.2 | 89.5 | 75.5 |
| bayes-option | default | 32 | 0 | 71.8 | 0.802 | 65.5 | 81.2 | 33.1 | 93.0 | 89.5 | 75.5 |
| benchlab | live | 32 | 0 | 66.9 | 0.748 | 61.2 | 74.8 | 30.8 | 87.3 | 89.5 | 75.5 |
| freeze | baseline | 32 | 0 | 69.2 | 0.773 | 72.9 | 67.5 | 56.8 | 85.3 | 89.5 | 75.5 |
| freeze | bayes | 32 | 0 | 71.5 | 0.800 | 65.5 | 80.4 | 34.0 | 93.5 | 89.5 | 75.5 |
| freeze | default | 32 | 0 | 72.7 | 0.813 | 66.2 | 82.3 | 33.5 | 94.8 | 89.5 | 75.5 |
| linear-v2 | baseline | 32 | 0 | 69.5 | 0.777 | 73.4 | 67.7 | 57.4 | 86.0 | 89.5 | 75.5 |
| linear-v2 | default | 32 | 0 | 84.2 | 0.942 | 75.8 | 96.9 | 41.1 | 113.8 | 89.5 | 75.5 |
| near-miss-a | baseline | 32 | 0 | 69.2 | 0.773 | 72.9 | 67.5 | 56.8 | 85.3 | 89.5 | 75.5 |
| near-miss-a | bayes | 32 | 0 | 71.5 | 0.800 | 65.5 | 80.4 | 34.0 | 93.5 | 89.5 | 75.5 |
| near-miss-a | default | 32 | 0 | 73.6 | 0.823 | 67.6 | 82.3 | 34.7 | 97.3 | 89.5 | 75.5 |
| near-miss-b | baseline | 32 | 0 | 69.7 | 0.780 | 73.6 | 68.0 | 57.5 | 86.4 | 89.5 | 75.5 |
| near-miss-b | bayes | 32 | 0 | 71.9 | 0.804 | 66.0 | 80.6 | 34.5 | 94.1 | 89.5 | 75.5 |
| near-miss-b | default | 32 | 0 | 68.5 | 0.765 | 62.3 | 77.0 | 30.5 | 88.7 | 89.5 | 75.5 |
| near-miss-c | baseline | 32 | 0 | 69.2 | 0.773 | 72.9 | 67.5 | 56.8 | 85.3 | 89.5 | 75.5 |
| near-miss-c | bayes | 32 | 0 | 66.9 | 0.747 | 61.1 | 74.8 | 30.7 | 87.2 | 89.5 | 75.5 |
| near-miss-c | default | 32 | 0 | 68.3 | 0.764 | 62.1 | 77.0 | 30.3 | 88.4 | 89.5 | 75.5 |
| pfss-dhcs | baseline | 32 | 0 | 69.2 | 0.773 | 72.9 | 67.5 | 56.8 | 85.3 | 89.5 | 75.5 |
| pfss-dhcs | default | 32 | 0 | 72.7 | 0.813 | 66.2 | 82.3 | 33.5 | 94.8 | 89.5 | 75.5 |
| pfss-shadow | baseline | 32 | 0 | 69.2 | 0.773 | 72.9 | 67.5 | 56.8 | 85.3 | 89.5 | 75.5 |
| pfss-shadow | default | 32 | 0 | 84.0 | 0.939 | 75.4 | 96.8 | 39.6 | 113.2 | 89.5 | 75.5 |
| pfss-shadow-2 | baseline | 32 | 0 | 69.2 | 0.773 | 72.9 | 67.5 | 56.8 | 85.3 | 89.5 | 75.5 |
| pfss-shadow-2 | default | 32 | 0 | 84.0 | 0.939 | 75.4 | 96.8 | 39.6 | 113.2 | 89.5 | 75.5 |
| pfss-shadow-3 | baseline | 32 | 0 | 69.2 | 0.773 | 72.9 | 67.5 | 56.8 | 85.3 | 89.5 | 75.5 |
| pfss-shadow-3 | default | 32 | 0 | 84.0 | 0.939 | 75.4 | 96.8 | 39.6 | 113.2 | 89.5 | 75.5 |
| submitted | baseline | 32 | 0 | 69.5 | 0.776 | 73.2 | 67.8 | 57.2 | 85.4 | 89.5 | 75.5 |
| submitted | bayes | 32 | 0 | 67.0 | 0.749 | 61.2 | 74.9 | 30.9 | 87.1 | 89.5 | 75.5 |
| submitted | default | 32 | 0 | 67.0 | 0.749 | 61.2 | 74.9 | 30.9 | 87.1 | 89.5 | 75.5 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 7.8 | 246.7 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 6.9 | 165.1 | 5.5 | 98.4% | — | — |
| bayes-option | default | 28 | 0 | 0 | 9.7 | 247.1 | 5.5 | 98.4% | — | — |
| benchlab | live | 28 | 0 | 0 | 41.0 | 101.0 | 2.9 | 100.0% | — | — |
| freeze | baseline | 28 | 0 | 0 | 5.2 | 9.3 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 6.9 | 10.2 | 5.5 | 100.0% | — | — |
| freeze | default | 28 | 0 | 0 | 9.2 | 11.6 | 5.5 | 100.0% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 8.0 | 246.7 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 8.4 | 247.0 | 5.5 | 97.1% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 5.8 | 30.5 | 5.5 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 7.0 | 20.8 | 5.5 | 100.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.8 | 11.4 | 5.5 | 100.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.8 | 8.6 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 7.6 | 10.0 | 5.5 | 100.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.7 | 25.4 | 5.5 | 100.0% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 7.4 | 23.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 7.2 | 23.5 | 5.5 | 100.0% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 9.5 | 15.6 | 5.5 | 100.0% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 8.0 | 9.9 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.8 | 18.3 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 6.9 | 9.6 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 43.2 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 5.7 | 9.3 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 47.0 | 47.7 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 5.4 | 22.5 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.6 | 11.6 | 5.5 | 100.0% | — | — |
| submitted | baseline | 28 | 0 | 0 | 6.8 | 23.3 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.0 | 22.4 | 5.5 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 7.5 | 10.6 | 5.5 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 53 | 1 | 0 | 7.7 | 246.7 | 5.5 | — | — | — |
| bayes-option | bayes | 53 | 1 | 0 | 7.0 | 165.1 | 5.5 | 99.1% | — | — |
| bayes-option | default | 53 | 1 | 0 | 9.8 | 247.1 | 5.5 | 99.1% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 44 | 0 | 0 | 41.5 | 101.0 | 2.8 | 100.0% | — | — |
| freeze | baseline | 52 | 1 | 0 | 6.9 | 25.9 | 5.5 | — | — | — |
| freeze | bayes | 52 | 1 | 0 | 7.1 | 10.6 | 5.5 | 100.0% | — | — |
| freeze | default | 52 | 1 | 0 | 9.6 | 11.6 | 5.5 | 100.0% | — | — |
| linear-v2 | baseline | 140 | 1 | 0 | 6.8 | 246.7 | 5.5 | — | — | — |
| linear-v2 | default | 140 | 1 | 0 | 7.1 | 247.2 | 5.5 | 98.8% | — | — |
| near-miss-a | baseline | 52 | 1 | 0 | 6.0 | 30.5 | 5.5 | — | — | — |
| near-miss-a | bayes | 52 | 1 | 0 | 7.0 | 20.8 | 5.5 | 100.0% | — | — |
| near-miss-a | default | 52 | 1 | 0 | 9.7 | 11.7 | 5.5 | 100.0% | — | — |
| near-miss-b | baseline | 52 | 1 | 0 | 6.9 | 246.7 | 5.5 | — | — | — |
| near-miss-b | bayes | 52 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.1% | — | — |
| near-miss-b | default | 52 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.4% | — | — |
| near-miss-c | baseline | 51 | 1 | 0 | 7.3 | 23.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 51 | 1 | 0 | 7.1 | 23.5 | 5.5 | 100.0% | — | — |
| near-miss-c | default | 51 | 1 | 0 | 9.6 | 15.6 | 5.5 | 100.0% | — | — |
| pfss-dhcs | baseline | 91 | 1 | 0 | 7.0 | 22.4 | 5.5 | — | — | — |
| pfss-dhcs | default | 91 | 1 | 0 | 9.9 | 137.2 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 93 | 1 | 0 | 7.0 | 23.2 | 5.5 | — | — | — |
| pfss-shadow | default | 93 | 1 | 0 | 42.8 | 95.1 | 5.5 | 100.0% | pfss ×92 | — |
| pfss-shadow-2 | baseline | 93 | 1 | 0 | 6.1 | 9.3 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 93 | 1 | 0 | 47.0 | 105.6 | 5.5 | 100.0% | pfss ×92 | — |
| pfss-shadow-3 | baseline | 93 | 1 | 0 | 5.8 | 22.5 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 93 | 1 | 0 | 9.7 | 81.6 | 5.5 | 100.0% | — | — |
| submitted | baseline | 44 | 0 | 0 | 7.2 | 246.7 | 5.5 | — | — | — |
| submitted | bayes | 44 | 0 | 0 | 7.0 | 164.9 | 5.5 | 99.3% | — | — |
| submitted | default | 44 | 0 | 0 | 7.6 | 165.7 | 5.5 | 99.3% | — | — |

## Schedule

Last cycle: 2026-11-30 12:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261124T000000Z | linear-v2 | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261126T060000Z | bayes-option | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261126T060000Z | bayes-option | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 28

