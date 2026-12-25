# Staging report 2026-12-25

Generated 2026-12-25 11:00 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-25 09:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 140 | 1 | 81.3 | 0.810 | 70.7 | 94.7 | 42.5 | 109.7 | 100.3 | 106.4 |
| bayes-option | bayes | 140 | 1 | 76.8 | 0.766 | 68.8 | 86.6 | 26.6 | 90.6 | 100.3 | 106.4 |
| bayes-option | default | 140 | 1 | 77.0 | 0.768 | 69.2 | 86.7 | 26.5 | 90.2 | 100.3 | 106.4 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 130 | 0 | 77.7 | 0.766 | 70.7 | 86.3 | 29.9 | 94.9 | 101.5 | 108.7 |
| freeze | baseline | 139 | 1 | 81.6 | 0.814 | 71.6 | 94.4 | 43.7 | 109.9 | 100.3 | 106.6 |
| freeze | bayes | 139 | 1 | 77.3 | 0.771 | 69.6 | 86.7 | 27.7 | 91.3 | 100.3 | 106.6 |
| freeze | default | 139 | 1 | 77.5 | 0.773 | 70.0 | 86.9 | 27.7 | 91.2 | 100.3 | 106.6 |
| linear-v2 | baseline | 227 | 1 | 102.7 | 0.825 | 77.4 | 136.8 | 36.6 | 129.7 | 124.5 | 126.5 |
| linear-v2 | default | 227 | 1 | 92.2 | 0.741 | 73.8 | 116.3 | 27.5 | 120.0 | 124.5 | 126.5 |
| near-miss-a | baseline | 139 | 1 | 83.0 | 0.827 | 72.2 | 96.9 | 43.5 | 111.9 | 100.3 | 106.6 |
| near-miss-a | bayes | 139 | 1 | 77.3 | 0.771 | 70.0 | 86.4 | 27.8 | 89.2 | 100.3 | 106.6 |
| near-miss-a | default | 139 | 1 | 79.4 | 0.792 | 72.7 | 87.7 | 30.1 | 94.2 | 100.3 | 106.6 |
| near-miss-b | baseline | 139 | 1 | 82.1 | 0.819 | 72.6 | 94.3 | 44.5 | 110.5 | 100.3 | 106.6 |
| near-miss-b | bayes | 139 | 1 | 79.0 | 0.788 | 70.7 | 89.2 | 28.1 | 93.8 | 100.3 | 106.6 |
| near-miss-b | default | 139 | 1 | 79.2 | 0.790 | 70.6 | 89.8 | 30.0 | 98.2 | 100.3 | 106.6 |
| near-miss-c | baseline | 138 | 1 | 82.9 | 0.827 | 72.0 | 97.0 | 43.1 | 111.2 | 100.3 | 106.7 |
| near-miss-c | bayes | 138 | 1 | 76.9 | 0.767 | 69.5 | 85.9 | 29.7 | 92.4 | 100.3 | 106.7 |
| near-miss-c | default | 138 | 1 | 77.6 | 0.774 | 69.9 | 87.0 | 29.5 | 93.2 | 100.3 | 106.7 |
| pfss-dhcs | baseline | 178 | 1 | 80.4 | 0.848 | 72.8 | 89.6 | 43.9 | 106.1 | 94.8 | 108.1 |
| pfss-dhcs | default | 178 | 1 | 74.3 | 0.783 | 69.8 | 79.4 | 31.5 | 89.2 | 94.8 | 108.1 |
| pfss-shadow | baseline | 180 | 1 | 87.7 | 0.895 | 73.9 | 104.8 | 41.0 | 104.3 | 98.0 | 112.3 |
| pfss-shadow | default | 180 | 1 | 79.7 | 0.813 | 73.4 | 87.1 | 34.8 | 99.4 | 98.0 | 112.3 |
| pfss-shadow-2 | baseline | 180 | 1 | 88.1 | 0.899 | 74.4 | 104.8 | 41.6 | 104.2 | 98.0 | 112.3 |
| pfss-shadow-2 | default | 180 | 1 | 80.0 | 0.817 | 73.9 | 87.1 | 35.6 | 99.2 | 98.0 | 112.3 |
| pfss-shadow-3 | baseline | 180 | 1 | 87.4 | 0.892 | 74.2 | 103.7 | 41.5 | 102.8 | 98.0 | 112.3 |
| pfss-shadow-3 | default | 180 | 1 | 80.7 | 0.824 | 74.0 | 88.6 | 35.1 | 101.8 | 98.0 | 112.3 |
| submitted | baseline | 131 | 0 | 82.4 | 0.815 | 73.1 | 94.1 | 44.3 | 109.1 | 101.1 | 108.2 |
| submitted | bayes | 131 | 0 | 79.6 | 0.787 | 71.2 | 89.9 | 29.7 | 100.4 | 101.1 | 108.2 |
| submitted | default | 131 | 0 | 79.6 | 0.787 | 71.2 | 89.9 | 29.7 | 100.4 | 101.1 | 108.2 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 130 | 0 | 82.4 | 0.812 | 72.0 | 95.8 | 42.8 | 111.4 | 101.5 | 108.7 |
| bayes-option | bayes | 130 | 0 | 77.8 | 0.767 | 69.8 | 87.5 | 26.3 | 92.0 | 101.5 | 108.7 |
| bayes-option | default | 130 | 0 | 78.0 | 0.769 | 70.2 | 87.6 | 26.2 | 91.6 | 101.5 | 108.7 |
| benchlab | live | 130 | 0 | 77.7 | 0.766 | 70.7 | 86.3 | 29.9 | 94.9 | 101.5 | 108.7 |
| freeze | baseline | 130 | 0 | 82.7 | 0.815 | 72.7 | 95.5 | 44.0 | 111.6 | 101.5 | 108.7 |
| freeze | bayes | 130 | 0 | 78.2 | 0.770 | 70.5 | 87.6 | 27.2 | 92.5 | 101.5 | 108.7 |
| freeze | default | 130 | 0 | 78.4 | 0.773 | 70.9 | 87.7 | 27.1 | 92.4 | 101.5 | 108.7 |
| linear-v2 | baseline | 130 | 0 | 82.5 | 0.813 | 72.3 | 95.8 | 43.4 | 110.8 | 101.5 | 108.7 |
| linear-v2 | default | 130 | 0 | 83.5 | 0.823 | 73.6 | 95.7 | 30.3 | 101.6 | 101.5 | 108.7 |
| near-miss-a | baseline | 130 | 0 | 84.1 | 0.829 | 73.3 | 98.1 | 43.8 | 113.7 | 101.5 | 108.7 |
| near-miss-a | bayes | 130 | 0 | 78.2 | 0.771 | 70.9 | 87.3 | 27.3 | 90.3 | 101.5 | 108.7 |
| near-miss-a | default | 130 | 0 | 80.3 | 0.791 | 73.5 | 88.6 | 29.3 | 95.4 | 101.5 | 108.7 |
| near-miss-b | baseline | 130 | 0 | 83.2 | 0.820 | 73.7 | 95.5 | 44.8 | 112.3 | 101.5 | 108.7 |
| near-miss-b | bayes | 130 | 0 | 79.9 | 0.787 | 71.6 | 90.0 | 27.6 | 94.9 | 101.5 | 108.7 |
| near-miss-b | default | 130 | 0 | 80.1 | 0.789 | 71.4 | 90.7 | 29.5 | 99.4 | 101.5 | 108.7 |
| near-miss-c | baseline | 130 | 0 | 84.0 | 0.827 | 72.9 | 98.2 | 43.2 | 112.8 | 101.5 | 108.7 |
| near-miss-c | bayes | 130 | 0 | 77.7 | 0.766 | 70.2 | 86.8 | 29.1 | 93.4 | 101.5 | 108.7 |
| near-miss-c | default | 130 | 0 | 78.4 | 0.773 | 70.6 | 87.9 | 28.9 | 94.3 | 101.5 | 108.7 |
| pfss-dhcs | baseline | 130 | 0 | 84.1 | 0.829 | 73.5 | 97.8 | 44.1 | 114.2 | 101.5 | 108.7 |
| pfss-dhcs | default | 130 | 0 | 78.6 | 0.775 | 71.6 | 87.2 | 27.5 | 91.1 | 101.5 | 108.7 |
| pfss-shadow | baseline | 130 | 0 | 83.5 | 0.823 | 72.6 | 97.5 | 43.1 | 114.7 | 101.5 | 108.7 |
| pfss-shadow | default | 130 | 0 | 83.2 | 0.820 | 73.7 | 94.9 | 30.1 | 101.3 | 101.5 | 108.7 |
| pfss-shadow-2 | baseline | 130 | 0 | 84.1 | 0.829 | 73.4 | 98.0 | 44.0 | 114.6 | 101.5 | 108.7 |
| pfss-shadow-2 | default | 130 | 0 | 83.7 | 0.825 | 74.4 | 95.2 | 31.1 | 101.0 | 101.5 | 108.7 |
| pfss-shadow-3 | baseline | 130 | 0 | 83.1 | 0.819 | 73.0 | 96.1 | 43.7 | 112.5 | 101.5 | 108.7 |
| pfss-shadow-3 | default | 130 | 0 | 84.8 | 0.836 | 74.5 | 97.5 | 30.4 | 104.9 | 101.5 | 108.7 |
| submitted | baseline | 130 | 0 | 82.7 | 0.815 | 73.2 | 94.7 | 44.4 | 109.8 | 101.5 | 108.7 |
| submitted | bayes | 130 | 0 | 79.8 | 0.787 | 71.2 | 90.5 | 29.5 | 100.9 | 101.5 | 108.7 |
| submitted | default | 130 | 0 | 79.8 | 0.787 | 71.2 | 90.5 | 29.5 | 100.9 | 101.5 | 108.7 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 4.7 | 246.9 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 9.3 | 165.2 | 5.4 | 96.8% | — | — |
| bayes-option | default | 28 | 0 | 0 | 10.4 | 247.5 | 5.4 | 96.8% | — | — |
| benchlab | live | 28 | 0 | 0 | 35.5 | 81.0 | 2.5 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 8.1 | 165.3 | 5.5 | 93.6% | — | — |
| freeze | default | 28 | 0 | 0 | 9.8 | 247.9 | 5.5 | 93.6% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 6.7 | 247.0 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 7.7 | 247.5 | 5.4 | 94.2% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 7.0 | 247.0 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 8.1 | 165.3 | 5.4 | 96.8% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 10.0 | 247.7 | 5.4 | 96.8% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 7.3 | 247.1 | 5.4 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 9.4 | 165.6 | 5.4 | 90.4% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 10.2 | 247.8 | 5.4 | 93.4% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 5.3 | 246.9 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 9.1 | 166.2 | 5.4 | 97.8% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 10.1 | 247.6 | 5.4 | 97.8% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 5.2 | 246.9 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 8.8 | 247.7 | 5.4 | 96.8% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 5.4 | 247.0 | 5.4 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 247.0 | 5.4 | 97.1% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 4.3 | 246.7 | 5.4 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 247.2 | 5.4 | 97.1% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 5.8 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.9 | 247.5 | 5.5 | 97.1% | — | — |
| submitted | baseline | 28 | 0 | 0 | 5.8 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.4 | 165.2 | 5.5 | 97.8% | — | — |
| submitted | default | 28 | 0 | 0 | 7.8 | 165.8 | 5.5 | 97.8% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 152 | 1 | 0 | 7.2 | 246.9 | 5.5 | — | — | — |
| bayes-option | bayes | 152 | 1 | 0 | 7.4 | 165.2 | 5.5 | 97.9% | — | — |
| bayes-option | default | 152 | 1 | 0 | 10.0 | 247.5 | 5.5 | 97.9% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 142 | 0 | 0 | 42.0 | 157.0 | 3.0 | 99.6% | — | — |
| freeze | baseline | 151 | 1 | 0 | 6.9 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 151 | 1 | 0 | 7.5 | 165.3 | 5.5 | 97.9% | — | — |
| freeze | default | 151 | 1 | 0 | 9.8 | 247.9 | 5.5 | 97.9% | — | — |
| linear-v2 | baseline | 239 | 1 | 0 | 6.9 | 247.0 | 5.5 | — | — | — |
| linear-v2 | default | 239 | 1 | 0 | 7.3 | 247.5 | 5.5 | 96.9% | — | — |
| near-miss-a | baseline | 151 | 1 | 0 | 6.5 | 247.0 | 5.5 | — | — | — |
| near-miss-a | bayes | 151 | 1 | 0 | 7.2 | 165.3 | 5.5 | 98.2% | — | — |
| near-miss-a | default | 151 | 1 | 0 | 9.8 | 247.7 | 5.5 | 98.2% | — | — |
| near-miss-b | baseline | 151 | 1 | 0 | 6.8 | 247.1 | 5.5 | — | — | — |
| near-miss-b | bayes | 151 | 1 | 0 | 8.3 | 265.5 | 5.5 | 97.6% | — | — |
| near-miss-b | default | 151 | 1 | 0 | 9.8 | 247.8 | 5.5 | 98.3% | — | — |
| near-miss-c | baseline | 150 | 1 | 0 | 7.0 | 246.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 150 | 1 | 0 | 7.5 | 166.2 | 5.5 | 99.0% | — | — |
| near-miss-c | default | 150 | 1 | 0 | 9.9 | 247.6 | 5.5 | 99.0% | — | — |
| pfss-dhcs | baseline | 190 | 1 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| pfss-dhcs | default | 190 | 1 | 0 | 9.9 | 247.7 | 5.5 | 99.3% | — | — |
| pfss-shadow | baseline | 192 | 1 | 0 | 7.0 | 247.0 | 5.5 | — | — | — |
| pfss-shadow | default | 192 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.7% | pfss ×191 | — |
| pfss-shadow-2 | baseline | 192 | 1 | 0 | 6.1 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 192 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.3% | pfss ×191 | — |
| pfss-shadow-3 | baseline | 192 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 192 | 1 | 0 | 9.9 | 247.7 | 5.5 | 96.6% | — | — |
| submitted | baseline | 143 | 0 | 0 | 6.6 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 143 | 0 | 0 | 7.3 | 165.2 | 5.5 | 98.9% | — | — |
| submitted | default | 143 | 0 | 0 | 7.7 | 165.8 | 5.5 | 98.9% | — | — |

## Schedule

Last cycle: 2026-12-25 06:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261220T060000Z | benchlab | live | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261220T060000Z | benchlab | live | differs from staging | max |live - staging| 41.76 km/s |
| 20261221T120000Z | benchlab | live | differs from staging | max |live - staging| 54.69 km/s |
| 20261222T000000Z | benchlab | live | differs from staging | max |live - staging| 74.64 km/s |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, SDO unreachable from runner: 43, vs staging: 25

