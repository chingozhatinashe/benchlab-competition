# Staging report 2026-12-22

Generated 2026-12-22 10:43 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-22 09:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 128 | 1 | 69.2 | 0.761 | 68.3 | 71.7 | 44.2 | 75.5 | 91.0 | 93.9 |
| bayes-option | bayes | 128 | 1 | 73.9 | 0.813 | 67.8 | 81.8 | 25.6 | 82.2 | 91.0 | 93.9 |
| bayes-option | default | 128 | 1 | 74.2 | 0.816 | 68.1 | 82.2 | 25.4 | 82.0 | 91.0 | 93.9 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 118 | 0 | 73.2 | 0.790 | 70.1 | 77.7 | 30.2 | 80.2 | 92.7 | 96.1 |
| freeze | baseline | 127 | 1 | 69.6 | 0.764 | 69.3 | 71.4 | 45.5 | 75.3 | 91.0 | 94.0 |
| freeze | bayes | 127 | 1 | 74.6 | 0.820 | 68.6 | 82.4 | 26.8 | 83.2 | 91.0 | 94.0 |
| freeze | default | 127 | 1 | 74.9 | 0.823 | 68.9 | 82.8 | 26.6 | 83.4 | 91.0 | 94.0 |
| linear-v2 | baseline | 215 | 1 | 101.2 | 0.818 | 76.3 | 134.7 | 37.3 | 124.9 | 123.7 | 124.4 |
| linear-v2 | default | 215 | 1 | 91.5 | 0.740 | 72.9 | 115.9 | 26.8 | 118.1 | 123.7 | 124.4 |
| near-miss-a | baseline | 127 | 1 | 70.3 | 0.773 | 69.8 | 72.5 | 45.6 | 75.3 | 91.0 | 94.0 |
| near-miss-a | bayes | 127 | 1 | 75.4 | 0.828 | 69.1 | 83.4 | 26.9 | 83.3 | 91.0 | 94.0 |
| near-miss-a | default | 127 | 1 | 77.0 | 0.846 | 71.9 | 83.7 | 29.4 | 86.6 | 91.0 | 94.0 |
| near-miss-b | baseline | 127 | 1 | 70.5 | 0.775 | 70.2 | 72.4 | 46.1 | 76.2 | 91.0 | 94.0 |
| near-miss-b | bayes | 127 | 1 | 75.6 | 0.831 | 69.7 | 83.3 | 27.3 | 84.1 | 91.0 | 94.0 |
| near-miss-b | default | 127 | 1 | 72.7 | 0.799 | 69.4 | 77.5 | 30.2 | 79.3 | 91.0 | 94.0 |
| near-miss-c | baseline | 126 | 1 | 70.1 | 0.770 | 69.4 | 72.4 | 45.0 | 74.1 | 91.1 | 94.2 |
| near-miss-c | bayes | 126 | 1 | 72.1 | 0.791 | 68.7 | 76.8 | 29.9 | 77.5 | 91.1 | 94.2 |
| near-miss-c | default | 126 | 1 | 72.5 | 0.796 | 69.0 | 77.5 | 29.6 | 77.6 | 91.1 | 94.2 |
| pfss-dhcs | baseline | 166 | 1 | 71.0 | 0.803 | 70.9 | 72.0 | 45.5 | 78.2 | 88.4 | 98.1 |
| pfss-dhcs | default | 166 | 1 | 73.2 | 0.827 | 68.9 | 78.0 | 30.9 | 86.1 | 88.4 | 98.1 |
| pfss-shadow | baseline | 168 | 1 | 80.4 | 0.873 | 72.0 | 91.3 | 42.4 | 82.1 | 92.0 | 103.4 |
| pfss-shadow | default | 168 | 1 | 78.3 | 0.851 | 72.5 | 85.2 | 34.4 | 95.4 | 92.0 | 103.4 |
| pfss-shadow-2 | baseline | 168 | 1 | 80.7 | 0.877 | 72.6 | 91.3 | 43.0 | 81.7 | 92.0 | 103.4 |
| pfss-shadow-2 | default | 168 | 1 | 78.6 | 0.854 | 73.0 | 85.2 | 35.1 | 95.0 | 92.0 | 103.4 |
| pfss-shadow-3 | baseline | 168 | 1 | 80.8 | 0.878 | 72.7 | 91.5 | 42.8 | 82.7 | 92.0 | 103.4 |
| pfss-shadow-3 | default | 168 | 1 | 78.7 | 0.855 | 72.9 | 85.4 | 34.9 | 95.5 | 92.0 | 103.4 |
| submitted | baseline | 119 | 0 | 71.5 | 0.772 | 71.2 | 73.3 | 46.3 | 76.9 | 92.6 | 95.8 |
| submitted | bayes | 119 | 0 | 73.3 | 0.792 | 70.1 | 77.8 | 30.3 | 80.2 | 92.6 | 95.8 |
| submitted | default | 119 | 0 | 73.3 | 0.792 | 70.1 | 77.8 | 30.3 | 80.2 | 92.6 | 95.8 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 118 | 0 | 70.6 | 0.761 | 69.5 | 73.1 | 44.7 | 76.5 | 92.7 | 96.1 |
| bayes-option | bayes | 118 | 0 | 75.2 | 0.811 | 68.8 | 83.3 | 25.2 | 83.1 | 92.7 | 96.1 |
| bayes-option | default | 118 | 0 | 75.5 | 0.815 | 69.1 | 83.7 | 25.0 | 83.0 | 92.7 | 96.1 |
| benchlab | live | 118 | 0 | 73.2 | 0.790 | 70.1 | 77.7 | 30.2 | 80.2 | 92.7 | 96.1 |
| freeze | baseline | 118 | 0 | 70.7 | 0.762 | 70.4 | 72.5 | 46.0 | 76.1 | 92.7 | 96.1 |
| freeze | bayes | 118 | 0 | 75.7 | 0.816 | 69.5 | 83.6 | 26.2 | 83.9 | 92.7 | 96.1 |
| freeze | default | 118 | 0 | 76.1 | 0.820 | 69.8 | 84.1 | 25.9 | 84.2 | 92.7 | 96.1 |
| linear-v2 | baseline | 118 | 0 | 70.3 | 0.759 | 69.8 | 72.4 | 45.3 | 74.9 | 92.7 | 96.1 |
| linear-v2 | default | 118 | 0 | 80.4 | 0.867 | 72.1 | 90.9 | 29.3 | 91.4 | 92.7 | 96.1 |
| near-miss-a | baseline | 118 | 0 | 71.4 | 0.770 | 70.9 | 73.5 | 46.0 | 76.0 | 92.7 | 96.1 |
| near-miss-a | bayes | 118 | 0 | 76.5 | 0.825 | 70.0 | 84.6 | 26.2 | 84.0 | 92.7 | 96.1 |
| near-miss-a | default | 118 | 0 | 78.1 | 0.842 | 72.8 | 84.9 | 28.5 | 87.4 | 92.7 | 96.1 |
| near-miss-b | baseline | 118 | 0 | 71.6 | 0.772 | 71.3 | 73.4 | 46.6 | 77.0 | 92.7 | 96.1 |
| near-miss-b | bayes | 118 | 0 | 76.7 | 0.827 | 70.6 | 84.5 | 26.7 | 84.9 | 92.7 | 96.1 |
| near-miss-b | default | 118 | 0 | 73.8 | 0.796 | 70.3 | 78.7 | 29.8 | 80.0 | 92.7 | 96.1 |
| near-miss-c | baseline | 118 | 0 | 71.1 | 0.767 | 70.3 | 73.4 | 45.2 | 74.8 | 92.7 | 96.1 |
| near-miss-c | bayes | 118 | 0 | 72.9 | 0.787 | 69.4 | 77.8 | 29.2 | 78.0 | 92.7 | 96.1 |
| near-miss-c | default | 118 | 0 | 73.4 | 0.792 | 69.7 | 78.6 | 28.8 | 78.2 | 92.7 | 96.1 |
| pfss-dhcs | baseline | 118 | 0 | 71.5 | 0.771 | 71.2 | 73.4 | 46.4 | 76.8 | 92.7 | 96.1 |
| pfss-dhcs | default | 118 | 0 | 76.9 | 0.830 | 70.7 | 84.9 | 26.3 | 85.0 | 92.7 | 96.1 |
| pfss-shadow | baseline | 118 | 0 | 70.9 | 0.765 | 70.2 | 73.2 | 45.3 | 77.4 | 92.7 | 96.1 |
| pfss-shadow | default | 118 | 0 | 81.0 | 0.874 | 72.7 | 91.5 | 29.1 | 93.5 | 92.7 | 96.1 |
| pfss-shadow-2 | baseline | 118 | 0 | 71.4 | 0.770 | 71.0 | 73.3 | 46.2 | 76.6 | 92.7 | 96.1 |
| pfss-shadow-2 | default | 118 | 0 | 81.4 | 0.878 | 73.3 | 91.5 | 30.1 | 92.8 | 92.7 | 96.1 |
| pfss-shadow-3 | baseline | 118 | 0 | 71.6 | 0.772 | 71.0 | 73.8 | 45.9 | 78.1 | 92.7 | 96.1 |
| pfss-shadow-3 | default | 118 | 0 | 81.5 | 0.879 | 73.3 | 91.9 | 29.7 | 93.7 | 92.7 | 96.1 |
| submitted | baseline | 118 | 0 | 71.6 | 0.772 | 71.3 | 73.4 | 46.4 | 76.9 | 92.7 | 96.1 |
| submitted | bayes | 118 | 0 | 73.3 | 0.790 | 70.1 | 77.8 | 30.1 | 79.9 | 92.7 | 96.1 |
| submitted | default | 118 | 0 | 73.3 | 0.790 | 70.1 | 77.8 | 30.1 | 79.9 | 92.7 | 96.1 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 4.4 | 246.9 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 12.6 | 165.2 | 5.4 | 95.2% | — | — |
| bayes-option | default | 28 | 0 | 0 | 19.8 | 247.5 | 5.4 | 95.2% | — | — |
| benchlab | live | 28 | 0 | 0 | 55.0 | 157.0 | 2.8 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 7.0 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 17.1 | 165.3 | 5.5 | 92.0% | — | — |
| freeze | default | 28 | 0 | 0 | 15.1 | 247.9 | 5.5 | 92.0% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 6.3 | 247.0 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 8.9 | 247.5 | 5.4 | 88.4% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 5.0 | 247.0 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 14.3 | 165.3 | 5.4 | 92.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 18.1 | 247.7 | 5.4 | 92.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 24.6 | 265.5 | 5.5 | 92.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 36.0 | 247.8 | 5.5 | 94.5% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 5.9 | 246.9 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 14.8 | 166.2 | 5.4 | 96.7% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 12.8 | 247.6 | 5.4 | 96.7% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 4.3 | 246.9 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 10.8 | 247.7 | 5.4 | 96.8% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 6.2 | 247.0 | 5.4 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.9 | 247.0 | 5.4 | 97.1% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 5.3 | 246.7 | 5.4 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 47.0 | 247.2 | 5.4 | 97.1% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 7.3 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 10.8 | 247.5 | 5.5 | 88.4% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.1 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 10.0 | 165.2 | 5.5 | 95.6% | — | — |
| submitted | default | 28 | 0 | 0 | 8.4 | 165.8 | 5.5 | 95.6% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 140 | 1 | 0 | 7.3 | 246.9 | 5.5 | — | — | — |
| bayes-option | bayes | 140 | 1 | 0 | 7.4 | 165.2 | 5.5 | 97.7% | — | — |
| bayes-option | default | 140 | 1 | 0 | 10.0 | 247.5 | 5.5 | 97.7% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 130 | 0 | 0 | 44.0 | 157.0 | 3.0 | 99.5% | — | — |
| freeze | baseline | 139 | 1 | 0 | 6.7 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 139 | 1 | 0 | 7.5 | 165.3 | 5.5 | 98.1% | — | — |
| freeze | default | 139 | 1 | 0 | 9.8 | 247.9 | 5.5 | 98.1% | — | — |
| linear-v2 | baseline | 227 | 1 | 0 | 6.9 | 247.0 | 5.5 | — | — | — |
| linear-v2 | default | 227 | 1 | 0 | 7.2 | 247.5 | 5.5 | 96.8% | — | — |
| near-miss-a | baseline | 139 | 1 | 0 | 6.3 | 247.0 | 5.5 | — | — | — |
| near-miss-a | bayes | 139 | 1 | 0 | 7.3 | 165.3 | 5.5 | 98.1% | — | — |
| near-miss-a | default | 139 | 1 | 0 | 9.8 | 247.7 | 5.5 | 98.1% | — | — |
| near-miss-b | baseline | 139 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 139 | 1 | 0 | 8.3 | 265.5 | 5.5 | 97.7% | — | — |
| near-miss-b | default | 139 | 1 | 0 | 9.9 | 247.8 | 5.5 | 98.4% | — | — |
| near-miss-c | baseline | 138 | 1 | 0 | 7.2 | 246.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 138 | 1 | 0 | 7.5 | 166.2 | 5.5 | 98.9% | — | — |
| near-miss-c | default | 138 | 1 | 0 | 10.0 | 247.6 | 5.5 | 98.9% | — | — |
| pfss-dhcs | baseline | 178 | 1 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| pfss-dhcs | default | 178 | 1 | 0 | 10.0 | 247.7 | 5.5 | 99.2% | — | — |
| pfss-shadow | baseline | 180 | 1 | 0 | 7.0 | 247.0 | 5.5 | — | — | — |
| pfss-shadow | default | 180 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.6% | pfss ×179 | — |
| pfss-shadow-2 | baseline | 180 | 1 | 0 | 6.3 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 180 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.2% | pfss ×179 | — |
| pfss-shadow-3 | baseline | 180 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 180 | 1 | 0 | 10.0 | 247.7 | 5.5 | 96.4% | — | — |
| submitted | baseline | 131 | 0 | 0 | 6.6 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 131 | 0 | 0 | 7.3 | 165.2 | 5.5 | 98.8% | — | — |
| submitted | default | 131 | 0 | 0 | 7.8 | 165.8 | 5.5 | 98.8% | — | — |

## Schedule

Last cycle: 2026-12-22 06:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261217T120000Z | benchlab | live | differs from staging | max |live - staging| 34.92 km/s |
| 20261220T060000Z | benchlab | live | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261220T060000Z | benchlab | live | differs from staging | max |live - staging| 41.76 km/s |
| 20261221T120000Z | benchlab | live | differs from staging | max |live - staging| 54.69 km/s |
| 20261222T000000Z | benchlab | live | differs from staging | max |live - staging| 74.64 km/s |

## Other events, last 7 days (counts; details in events/)

SDO unreachable from runner: 62, source not ok: 56, vs staging: 24

