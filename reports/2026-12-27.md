# Staging report 2026-12-27

Generated 2026-12-27 10:40 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-27 08:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 148 | 1 | 101.4 | 0.828 | 77.2 | 133.8 | 34.5 | 110.8 | 122.4 | 131.4 |
| bayes-option | bayes | 148 | 1 | 80.8 | 0.660 | 70.2 | 93.5 | 22.8 | 88.1 | 122.4 | 131.4 |
| bayes-option | default | 148 | 1 | 81.5 | 0.666 | 70.7 | 94.6 | 22.5 | 88.3 | 122.4 | 131.4 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 138 | 0 | 81.4 | 0.658 | 71.7 | 92.7 | 25.9 | 91.6 | 123.7 | 133.3 |
| freeze | baseline | 147 | 1 | 101.9 | 0.832 | 77.9 | 133.8 | 35.6 | 111.2 | 122.4 | 131.5 |
| freeze | bayes | 147 | 1 | 81.3 | 0.664 | 70.9 | 93.7 | 23.8 | 88.7 | 122.4 | 131.5 |
| freeze | default | 147 | 1 | 82.0 | 0.670 | 71.4 | 94.8 | 23.5 | 89.2 | 122.4 | 131.5 |
| linear-v2 | baseline | 235 | 1 | 108.4 | 0.815 | 81.2 | 145.0 | 31.5 | 129.8 | 133.1 | 134.9 |
| linear-v2 | default | 235 | 1 | 94.5 | 0.710 | 75.3 | 119.3 | 24.3 | 119.6 | 133.1 | 134.9 |
| near-miss-a | baseline | 147 | 1 | 102.7 | 0.839 | 78.4 | 135.2 | 35.4 | 112.7 | 122.4 | 131.5 |
| near-miss-a | bayes | 147 | 1 | 81.2 | 0.663 | 71.2 | 93.1 | 23.9 | 86.9 | 122.4 | 131.5 |
| near-miss-a | default | 147 | 1 | 83.1 | 0.679 | 73.7 | 94.4 | 25.9 | 91.9 | 122.4 | 131.5 |
| near-miss-b | baseline | 147 | 1 | 102.3 | 0.835 | 78.7 | 133.4 | 36.3 | 112.0 | 122.4 | 131.5 |
| near-miss-b | bayes | 147 | 1 | 82.8 | 0.677 | 72.1 | 95.8 | 24.2 | 90.9 | 122.4 | 131.5 |
| near-miss-b | default | 147 | 1 | 83.3 | 0.681 | 71.8 | 97.1 | 26.0 | 95.8 | 122.4 | 131.5 |
| near-miss-c | baseline | 146 | 1 | 102.6 | 0.838 | 78.3 | 135.1 | 35.0 | 112.1 | 122.5 | 131.7 |
| near-miss-c | bayes | 146 | 1 | 80.7 | 0.658 | 70.6 | 92.6 | 25.8 | 90.2 | 122.5 | 131.7 |
| near-miss-c | default | 146 | 1 | 81.9 | 0.668 | 71.1 | 94.6 | 25.5 | 91.6 | 122.5 | 131.7 |
| pfss-dhcs | baseline | 186 | 1 | 92.8 | 0.831 | 77.9 | 110.7 | 37.3 | 107.8 | 111.7 | 122.6 |
| pfss-dhcs | default | 186 | 1 | 77.1 | 0.690 | 71.0 | 83.9 | 28.0 | 88.1 | 111.7 | 122.6 |
| pfss-shadow | baseline | 188 | 1 | 96.4 | 0.858 | 78.8 | 118.3 | 34.6 | 106.1 | 112.4 | 124.0 |
| pfss-shadow | default | 188 | 1 | 83.5 | 0.743 | 75.2 | 93.0 | 30.5 | 99.5 | 112.4 | 124.0 |
| pfss-shadow-2 | baseline | 188 | 1 | 96.7 | 0.861 | 79.3 | 118.4 | 35.2 | 106.0 | 112.4 | 124.0 |
| pfss-shadow-2 | default | 188 | 1 | 83.8 | 0.745 | 75.6 | 93.0 | 31.3 | 99.3 | 112.4 | 124.0 |
| pfss-shadow-3 | baseline | 188 | 1 | 96.2 | 0.856 | 79.1 | 117.6 | 35.0 | 105.0 | 112.4 | 124.0 |
| pfss-shadow-3 | default | 188 | 1 | 84.3 | 0.751 | 75.7 | 94.2 | 30.8 | 101.5 | 112.4 | 124.0 |
| submitted | baseline | 139 | 0 | 102.5 | 0.830 | 79.4 | 133.0 | 35.9 | 110.4 | 123.5 | 133.0 |
| submitted | bayes | 139 | 0 | 83.0 | 0.672 | 72.2 | 95.9 | 25.7 | 96.7 | 123.5 | 133.0 |
| submitted | default | 139 | 0 | 83.1 | 0.673 | 72.2 | 95.9 | 25.7 | 96.7 | 123.5 | 133.0 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 138 | 0 | 102.4 | 0.827 | 78.5 | 134.0 | 34.4 | 111.6 | 123.7 | 133.3 |
| bayes-option | bayes | 138 | 0 | 81.5 | 0.659 | 71.1 | 93.9 | 22.3 | 88.5 | 123.7 | 133.3 |
| bayes-option | default | 138 | 0 | 82.2 | 0.665 | 71.6 | 95.0 | 21.9 | 88.8 | 123.7 | 133.3 |
| benchlab | live | 138 | 0 | 81.4 | 0.658 | 71.7 | 92.7 | 25.9 | 91.6 | 123.7 | 133.3 |
| freeze | baseline | 138 | 0 | 102.7 | 0.830 | 79.2 | 133.9 | 35.4 | 111.9 | 123.7 | 133.3 |
| freeze | bayes | 138 | 0 | 81.9 | 0.662 | 71.7 | 94.0 | 23.1 | 89.0 | 123.7 | 133.3 |
| freeze | default | 138 | 0 | 82.7 | 0.668 | 72.3 | 95.1 | 22.8 | 89.6 | 123.7 | 133.3 |
| linear-v2 | baseline | 138 | 0 | 102.4 | 0.828 | 78.8 | 133.8 | 34.9 | 110.9 | 123.7 | 133.3 |
| linear-v2 | default | 138 | 0 | 89.3 | 0.722 | 75.7 | 105.9 | 24.9 | 100.4 | 123.7 | 133.3 |
| near-miss-a | baseline | 138 | 0 | 103.6 | 0.837 | 79.6 | 135.3 | 35.3 | 113.4 | 123.7 | 133.3 |
| near-miss-a | bayes | 138 | 0 | 81.8 | 0.661 | 72.1 | 93.5 | 23.2 | 87.3 | 123.7 | 133.3 |
| near-miss-a | default | 138 | 0 | 83.7 | 0.677 | 74.5 | 94.7 | 25.0 | 92.3 | 123.7 | 133.3 |
| near-miss-b | baseline | 138 | 0 | 103.1 | 0.834 | 80.0 | 133.6 | 36.2 | 112.7 | 123.7 | 133.3 |
| near-miss-b | bayes | 138 | 0 | 83.5 | 0.675 | 72.9 | 96.1 | 23.5 | 91.3 | 123.7 | 133.3 |
| near-miss-b | default | 138 | 0 | 84.0 | 0.679 | 72.7 | 97.3 | 25.3 | 96.2 | 123.7 | 133.3 |
| near-miss-c | baseline | 138 | 0 | 103.4 | 0.835 | 79.3 | 135.2 | 34.8 | 112.6 | 123.7 | 133.3 |
| near-miss-c | bayes | 138 | 0 | 81.2 | 0.656 | 71.2 | 92.8 | 25.1 | 90.3 | 123.7 | 133.3 |
| near-miss-c | default | 138 | 0 | 82.3 | 0.665 | 71.8 | 94.8 | 24.7 | 91.7 | 123.7 | 133.3 |
| pfss-dhcs | baseline | 138 | 0 | 103.7 | 0.838 | 79.9 | 135.2 | 35.6 | 113.9 | 123.7 | 133.3 |
| pfss-dhcs | default | 138 | 0 | 82.8 | 0.669 | 72.9 | 94.6 | 23.2 | 88.6 | 123.7 | 133.3 |
| pfss-shadow | baseline | 138 | 0 | 103.3 | 0.835 | 79.1 | 135.3 | 34.6 | 114.3 | 123.7 | 133.3 |
| pfss-shadow | default | 138 | 0 | 89.1 | 0.720 | 75.9 | 105.3 | 24.8 | 100.3 | 123.7 | 133.3 |
| pfss-shadow-2 | baseline | 138 | 0 | 103.7 | 0.839 | 79.8 | 135.4 | 35.4 | 114.2 | 123.7 | 133.3 |
| pfss-shadow-2 | default | 138 | 0 | 89.5 | 0.724 | 76.5 | 105.3 | 25.8 | 100.0 | 123.7 | 133.3 |
| pfss-shadow-3 | baseline | 138 | 0 | 103.0 | 0.833 | 79.5 | 134.2 | 35.2 | 112.7 | 123.7 | 133.3 |
| pfss-shadow-3 | default | 138 | 0 | 90.4 | 0.730 | 76.6 | 107.1 | 25.1 | 103.1 | 123.7 | 133.3 |
| submitted | baseline | 138 | 0 | 102.6 | 0.830 | 79.6 | 133.0 | 35.8 | 110.5 | 123.7 | 133.3 |
| submitted | bayes | 138 | 0 | 83.1 | 0.671 | 72.2 | 95.9 | 25.5 | 96.6 | 123.7 | 133.3 |
| submitted | default | 138 | 0 | 83.1 | 0.671 | 72.2 | 95.9 | 25.5 | 96.6 | 123.7 | 133.3 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 5.1 | 246.9 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 8.9 | 165.2 | 5.4 | 96.8% | — | — |
| bayes-option | default | 28 | 0 | 0 | 10.1 | 247.5 | 5.4 | 96.8% | — | — |
| benchlab | live | 28 | 0 | 0 | 32.5 | 78.0 | 2.8 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 7.0 | 246.9 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 8.1 | 165.2 | 5.5 | 92.0% | — | — |
| freeze | default | 28 | 0 | 0 | 9.8 | 247.6 | 5.5 | 92.0% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 7.2 | 247.0 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 7.5 | 247.5 | 5.4 | 94.2% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 7.0 | 247.0 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 8.1 | 165.3 | 5.4 | 98.4% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 10.0 | 247.7 | 5.4 | 98.4% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 7.5 | 247.1 | 5.4 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 9.4 | 165.6 | 5.4 | 92.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 10.0 | 247.6 | 5.4 | 94.5% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 5.3 | 246.9 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 9.1 | 166.2 | 5.4 | 97.8% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 10.3 | 247.6 | 5.4 | 97.8% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 4.7 | 246.9 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 8.7 | 247.6 | 5.4 | 98.4% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 5.7 | 247.0 | 5.4 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 247.0 | 5.4 | 97.1% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 4.3 | 246.9 | 5.4 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 247.0 | 5.4 | 97.1% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 6.0 | 246.8 | 5.4 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.5 | 247.5 | 5.4 | 97.1% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.2 | 246.9 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.6 | 165.2 | 5.4 | 97.8% | — | — |
| submitted | default | 28 | 0 | 0 | 7.9 | 165.8 | 5.4 | 97.8% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 160 | 1 | 0 | 7.1 | 246.9 | 5.5 | — | — | — |
| bayes-option | bayes | 160 | 1 | 0 | 7.4 | 165.2 | 5.5 | 98.0% | — | — |
| bayes-option | default | 160 | 1 | 0 | 9.9 | 247.5 | 5.5 | 98.0% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 150 | 0 | 0 | 42.0 | 157.0 | 3.0 | 99.4% | — | — |
| freeze | baseline | 159 | 1 | 0 | 6.9 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 159 | 1 | 0 | 7.5 | 165.3 | 5.5 | 97.4% | — | — |
| freeze | default | 159 | 1 | 0 | 9.8 | 247.9 | 5.5 | 97.4% | — | — |
| linear-v2 | baseline | 247 | 1 | 0 | 6.9 | 247.0 | 5.5 | — | — | — |
| linear-v2 | default | 247 | 1 | 0 | 7.2 | 247.5 | 5.5 | 97.0% | — | — |
| near-miss-a | baseline | 159 | 1 | 0 | 6.5 | 247.0 | 5.5 | — | — | — |
| near-miss-a | bayes | 159 | 1 | 0 | 7.4 | 165.3 | 5.5 | 98.3% | — | — |
| near-miss-a | default | 159 | 1 | 0 | 9.8 | 247.7 | 5.5 | 98.3% | — | — |
| near-miss-b | baseline | 159 | 1 | 0 | 6.8 | 247.1 | 5.5 | — | — | — |
| near-miss-b | bayes | 159 | 1 | 0 | 8.3 | 265.5 | 5.5 | 97.7% | — | — |
| near-miss-b | default | 159 | 1 | 0 | 9.9 | 247.8 | 5.5 | 98.4% | — | — |
| near-miss-c | baseline | 158 | 1 | 0 | 7.0 | 246.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 158 | 1 | 0 | 7.5 | 166.2 | 5.5 | 99.0% | — | — |
| near-miss-c | default | 158 | 1 | 0 | 9.9 | 247.6 | 5.5 | 99.0% | — | — |
| pfss-dhcs | baseline | 198 | 1 | 0 | 6.8 | 246.9 | 5.5 | — | — | — |
| pfss-dhcs | default | 198 | 1 | 0 | 9.9 | 247.7 | 5.5 | 99.3% | — | — |
| pfss-shadow | baseline | 200 | 1 | 0 | 6.9 | 247.0 | 5.5 | — | — | — |
| pfss-shadow | default | 200 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.8% | pfss ×199 | — |
| pfss-shadow-2 | baseline | 200 | 1 | 0 | 5.5 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 200 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.0% | pfss ×199 | — |
| pfss-shadow-3 | baseline | 200 | 1 | 0 | 6.0 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 200 | 1 | 0 | 9.9 | 247.7 | 5.5 | 96.7% | — | — |
| submitted | baseline | 151 | 0 | 0 | 6.6 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 151 | 0 | 0 | 7.4 | 165.2 | 5.5 | 99.0% | — | — |
| submitted | default | 151 | 0 | 0 | 7.8 | 165.8 | 5.5 | 99.0% | — | — |

## Schedule

Last cycle: 2026-12-27 06:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261221T120000Z | benchlab | live | differs from staging | max |live - staging| 54.69 km/s |
| 20261222T000000Z | benchlab | live | differs from staging | max |live - staging| 74.64 km/s |
| 20261227T060000Z | benchlab | live | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, SDO unreachable from runner: 40, vs staging: 26

