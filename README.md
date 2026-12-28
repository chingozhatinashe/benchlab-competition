# Staging report 2026-12-28

Generated 2026-12-28 12:20 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-28 10:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 152 | 1 | 99.4 | 0.815 | 76.8 | 129.1 | 34.6 | 110.6 | 121.9 | 131.2 |
| bayes-option | bayes | 152 | 1 | 79.8 | 0.654 | 70.4 | 90.7 | 23.9 | 88.2 | 121.9 | 131.2 |
| bayes-option | default | 152 | 1 | 80.5 | 0.660 | 70.9 | 91.7 | 23.7 | 88.4 | 121.9 | 131.2 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 142 | 0 | 80.9 | 0.656 | 72.1 | 91.1 | 27.2 | 91.7 | 123.3 | 133.1 |
| freeze | baseline | 151 | 1 | 100.0 | 0.820 | 77.6 | 129.2 | 35.7 | 111.0 | 122.0 | 131.4 |
| freeze | bayes | 151 | 1 | 80.3 | 0.658 | 71.1 | 91.0 | 24.9 | 88.8 | 122.0 | 131.4 |
| freeze | default | 151 | 1 | 81.1 | 0.665 | 71.7 | 92.0 | 24.7 | 89.3 | 122.0 | 131.4 |
| linear-v2 | baseline | 239 | 1 | 107.8 | 0.809 | 81.0 | 143.7 | 31.7 | 129.4 | 133.2 | 135.1 |
| linear-v2 | default | 239 | 1 | 94.2 | 0.707 | 75.3 | 118.4 | 25.0 | 119.4 | 133.2 | 135.1 |
| near-miss-a | baseline | 151 | 1 | 100.8 | 0.826 | 78.0 | 130.5 | 35.5 | 112.5 | 122.0 | 131.4 |
| near-miss-a | bayes | 151 | 1 | 80.2 | 0.657 | 71.4 | 90.4 | 25.1 | 87.0 | 122.0 | 131.4 |
| near-miss-a | default | 151 | 1 | 82.2 | 0.674 | 73.9 | 91.8 | 27.1 | 92.0 | 122.0 | 131.4 |
| near-miss-b | baseline | 151 | 1 | 100.3 | 0.823 | 78.4 | 128.9 | 36.4 | 111.8 | 122.0 | 131.4 |
| near-miss-b | bayes | 151 | 1 | 81.8 | 0.671 | 72.2 | 93.0 | 25.3 | 91.0 | 122.0 | 131.4 |
| near-miss-b | default | 151 | 1 | 82.6 | 0.677 | 72.1 | 94.8 | 27.2 | 95.8 | 122.0 | 131.4 |
| near-miss-c | baseline | 150 | 1 | 100.7 | 0.825 | 77.9 | 130.4 | 35.1 | 111.9 | 122.1 | 131.5 |
| near-miss-c | bayes | 150 | 1 | 80.1 | 0.656 | 70.9 | 90.7 | 27.1 | 90.2 | 122.1 | 131.5 |
| near-miss-c | default | 150 | 1 | 81.1 | 0.665 | 71.4 | 92.3 | 26.8 | 91.6 | 122.1 | 131.5 |
| pfss-dhcs | baseline | 190 | 1 | 92.2 | 0.822 | 77.6 | 109.7 | 37.3 | 107.6 | 112.2 | 123.1 |
| pfss-dhcs | default | 190 | 1 | 76.9 | 0.686 | 71.2 | 83.3 | 28.9 | 88.2 | 112.2 | 123.1 |
| pfss-shadow | baseline | 192 | 1 | 95.8 | 0.849 | 78.5 | 117.2 | 34.7 | 105.8 | 112.8 | 124.4 |
| pfss-shadow | default | 192 | 1 | 83.1 | 0.737 | 75.2 | 92.1 | 31.3 | 99.5 | 112.8 | 124.4 |
| pfss-shadow-2 | baseline | 192 | 1 | 96.1 | 0.852 | 79.0 | 117.3 | 35.3 | 105.7 | 112.8 | 124.4 |
| pfss-shadow-2 | default | 192 | 1 | 83.4 | 0.740 | 75.7 | 92.2 | 32.1 | 99.3 | 112.8 | 124.4 |
| pfss-shadow-3 | baseline | 192 | 1 | 95.6 | 0.848 | 78.8 | 116.4 | 35.1 | 104.8 | 112.8 | 124.4 |
| pfss-shadow-3 | default | 192 | 1 | 84.0 | 0.745 | 75.7 | 93.4 | 31.6 | 101.4 | 112.8 | 124.4 |
| submitted | baseline | 143 | 0 | 100.6 | 0.817 | 79.0 | 128.4 | 36.0 | 110.2 | 123.1 | 132.8 |
| submitted | bayes | 143 | 0 | 82.5 | 0.671 | 72.5 | 94.1 | 27.0 | 96.8 | 123.1 | 132.8 |
| submitted | default | 143 | 0 | 82.5 | 0.671 | 72.5 | 94.1 | 27.1 | 96.8 | 123.1 | 132.8 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 142 | 0 | 100.4 | 0.815 | 78.1 | 129.5 | 34.5 | 111.4 | 123.3 | 133.1 |
| bayes-option | bayes | 142 | 0 | 80.5 | 0.653 | 71.4 | 91.3 | 23.5 | 88.7 | 123.3 | 133.1 |
| bayes-option | default | 142 | 0 | 81.2 | 0.659 | 71.8 | 92.2 | 23.2 | 89.0 | 123.3 | 133.1 |
| benchlab | live | 142 | 0 | 80.9 | 0.656 | 72.1 | 91.1 | 27.2 | 91.7 | 123.3 | 133.1 |
| freeze | baseline | 142 | 0 | 100.8 | 0.818 | 78.8 | 129.4 | 35.6 | 111.7 | 123.3 | 133.1 |
| freeze | bayes | 142 | 0 | 81.0 | 0.657 | 72.0 | 91.5 | 24.3 | 89.2 | 123.3 | 133.1 |
| freeze | default | 142 | 0 | 81.7 | 0.663 | 72.5 | 92.5 | 24.1 | 89.8 | 123.3 | 133.1 |
| linear-v2 | baseline | 142 | 0 | 100.5 | 0.815 | 78.4 | 129.3 | 35.0 | 110.7 | 123.3 | 133.1 |
| linear-v2 | default | 142 | 0 | 88.0 | 0.714 | 75.8 | 102.6 | 26.1 | 100.5 | 123.3 | 133.1 |
| near-miss-a | baseline | 142 | 0 | 101.6 | 0.824 | 79.2 | 130.7 | 35.4 | 113.2 | 123.3 | 133.1 |
| near-miss-a | bayes | 142 | 0 | 80.9 | 0.656 | 72.3 | 90.8 | 24.5 | 87.4 | 123.3 | 133.1 |
| near-miss-a | default | 142 | 0 | 82.9 | 0.672 | 74.7 | 92.3 | 26.3 | 92.4 | 123.3 | 133.1 |
| near-miss-b | baseline | 142 | 0 | 101.2 | 0.821 | 79.6 | 129.2 | 36.3 | 112.5 | 123.3 | 133.1 |
| near-miss-b | bayes | 142 | 0 | 82.5 | 0.669 | 73.1 | 93.4 | 24.7 | 91.5 | 123.3 | 133.1 |
| near-miss-b | default | 142 | 0 | 83.3 | 0.675 | 73.0 | 95.3 | 26.6 | 96.3 | 123.3 | 133.1 |
| near-miss-c | baseline | 142 | 0 | 101.4 | 0.822 | 78.9 | 130.6 | 34.9 | 112.4 | 123.3 | 133.1 |
| near-miss-c | bayes | 142 | 0 | 80.7 | 0.654 | 71.6 | 91.1 | 26.5 | 90.4 | 123.3 | 133.1 |
| near-miss-c | default | 142 | 0 | 81.7 | 0.662 | 72.1 | 92.7 | 26.0 | 91.8 | 123.3 | 133.1 |
| pfss-dhcs | baseline | 142 | 0 | 101.8 | 0.825 | 79.4 | 130.7 | 35.7 | 113.7 | 123.3 | 133.1 |
| pfss-dhcs | default | 142 | 0 | 81.8 | 0.663 | 73.1 | 91.9 | 24.4 | 88.8 | 123.3 | 133.1 |
| pfss-shadow | baseline | 142 | 0 | 101.3 | 0.822 | 78.7 | 130.8 | 34.8 | 114.1 | 123.3 | 133.1 |
| pfss-shadow | default | 142 | 0 | 87.9 | 0.713 | 75.9 | 102.0 | 25.9 | 100.4 | 123.3 | 133.1 |
| pfss-shadow-2 | baseline | 142 | 0 | 101.8 | 0.826 | 79.4 | 130.9 | 35.6 | 114.0 | 123.3 | 133.1 |
| pfss-shadow-2 | default | 142 | 0 | 88.3 | 0.716 | 76.5 | 102.1 | 26.9 | 100.2 | 123.3 | 133.1 |
| pfss-shadow-3 | baseline | 142 | 0 | 101.1 | 0.820 | 79.1 | 129.6 | 35.3 | 112.5 | 123.3 | 133.1 |
| pfss-shadow-3 | default | 142 | 0 | 89.1 | 0.723 | 76.6 | 103.9 | 26.2 | 103.2 | 123.3 | 133.1 |
| submitted | baseline | 142 | 0 | 100.7 | 0.817 | 79.2 | 128.5 | 35.9 | 110.3 | 123.3 | 133.1 |
| submitted | bayes | 142 | 0 | 82.6 | 0.670 | 72.5 | 94.2 | 26.9 | 96.7 | 123.3 | 133.1 |
| submitted | default | 142 | 0 | 82.6 | 0.670 | 72.6 | 94.2 | 26.9 | 96.7 | 123.3 | 133.1 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 5.3 | 246.8 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 8.9 | 165.0 | 5.4 | 98.4% | — | — |
| bayes-option | default | 28 | 0 | 0 | 10.1 | 247.2 | 5.4 | 98.4% | — | — |
| benchlab | live | 27 | 0 | 0 | 29.0 | 94.0 | 3.0 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 6.8 | 246.9 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.0 | 165.2 | 5.5 | 93.6% | — | — |
| freeze | default | 28 | 0 | 0 | 9.7 | 247.6 | 5.5 | 93.6% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 4.5 | 16.3 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 5.8 | 87.0 | 5.4 | 100.0% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 7.0 | 9.2 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 8.3 | 85.8 | 5.4 | 100.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 10.1 | 73.8 | 5.4 | 100.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.1 | 247.1 | 5.4 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 8.8 | 165.6 | 5.4 | 96.8% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.8 | 247.6 | 5.4 | 97.8% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 5.0 | 9.8 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 8.4 | 47.5 | 5.4 | 100.0% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 9.6 | 75.2 | 5.4 | 100.0% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 4.3 | 8.5 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 8.7 | 51.8 | 5.4 | 100.0% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 4.9 | 9.0 | 5.4 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 64.0 | 5.4 | 100.0% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 4.3 | 246.9 | 5.4 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 247.0 | 5.4 | 97.1% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 6.0 | 246.8 | 5.4 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.9 | 247.5 | 5.4 | 97.1% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.0 | 246.9 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.8 | 165.2 | 5.4 | 98.9% | — | — |
| submitted | default | 28 | 0 | 0 | 8.0 | 165.8 | 5.4 | 98.9% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 165 | 1 | 0 | 7.0 | 246.9 | 5.5 | — | — | — |
| bayes-option | bayes | 165 | 1 | 0 | 7.6 | 165.2 | 5.5 | 98.1% | — | — |
| bayes-option | default | 165 | 1 | 0 | 10.0 | 247.5 | 5.5 | 98.1% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 154 | 0 | 0 | 42.0 | 157.0 | 3.0 | 99.4% | — | — |
| freeze | baseline | 164 | 1 | 0 | 6.8 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 164 | 1 | 0 | 7.4 | 165.3 | 5.5 | 97.5% | — | — |
| freeze | default | 164 | 1 | 0 | 9.8 | 247.9 | 5.5 | 97.5% | — | — |
| linear-v2 | baseline | 252 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| linear-v2 | default | 252 | 1 | 0 | 7.2 | 247.5 | 5.5 | 97.1% | — | — |
| near-miss-a | baseline | 164 | 1 | 0 | 6.5 | 247.0 | 5.5 | — | — | — |
| near-miss-a | bayes | 164 | 1 | 0 | 7.5 | 165.3 | 5.5 | 98.3% | — | — |
| near-miss-a | default | 164 | 1 | 0 | 9.8 | 247.7 | 5.5 | 98.3% | — | — |
| near-miss-b | baseline | 164 | 1 | 0 | 6.8 | 247.1 | 5.5 | — | — | — |
| near-miss-b | bayes | 164 | 1 | 0 | 8.3 | 265.5 | 5.5 | 97.8% | — | — |
| near-miss-b | default | 164 | 1 | 0 | 9.8 | 247.8 | 5.5 | 98.5% | — | — |
| near-miss-c | baseline | 163 | 1 | 0 | 7.0 | 246.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 163 | 1 | 0 | 7.5 | 166.2 | 5.5 | 99.0% | — | — |
| near-miss-c | default | 163 | 1 | 0 | 9.9 | 247.6 | 5.5 | 99.0% | — | — |
| pfss-dhcs | baseline | 203 | 1 | 0 | 6.5 | 246.9 | 5.5 | — | — | — |
| pfss-dhcs | default | 203 | 1 | 0 | 9.9 | 247.7 | 5.5 | 99.3% | — | — |
| pfss-shadow | baseline | 205 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| pfss-shadow | default | 205 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.8% | pfss ×204 | — |
| pfss-shadow-2 | baseline | 205 | 1 | 0 | 5.8 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 205 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.0% | pfss ×204 | — |
| pfss-shadow-3 | baseline | 205 | 1 | 0 | 6.1 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 205 | 1 | 0 | 9.9 | 247.7 | 5.5 | 96.8% | — | — |
| submitted | baseline | 156 | 0 | 0 | 6.7 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 156 | 0 | 0 | 7.4 | 165.2 | 5.5 | 99.0% | — | — |
| submitted | default | 156 | 0 | 0 | 7.8 | 165.8 | 5.5 | 99.0% | — | — |

## Schedule

Last cycle: 2026-12-28 12:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261222T000000Z | benchlab | live | differs from staging | max |live - staging| 74.64 km/s |
| 20261227T060000Z | benchlab | live | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 26, SDO unreachable from runner: 18

