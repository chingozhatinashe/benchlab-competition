# Staging report 2026-12-29

Generated 2026-12-29 11:34 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-29 08:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 156 | 1 | 99.2 | 0.806 | 76.7 | 128.6 | 35.2 | 109.9 | 123.1 | 130.8 |
| bayes-option | bayes | 156 | 1 | 79.6 | 0.647 | 70.3 | 90.4 | 24.3 | 87.5 | 123.1 | 130.8 |
| bayes-option | default | 156 | 1 | 80.3 | 0.652 | 70.8 | 91.3 | 24.1 | 87.7 | 123.1 | 130.8 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 146 | 0 | 80.8 | 0.649 | 72.0 | 90.8 | 27.4 | 90.9 | 124.6 | 132.8 |
| freeze | baseline | 155 | 1 | 99.7 | 0.810 | 77.5 | 128.6 | 36.3 | 110.5 | 123.2 | 131.0 |
| freeze | bayes | 155 | 1 | 80.1 | 0.651 | 71.0 | 90.7 | 25.4 | 88.1 | 123.2 | 131.0 |
| freeze | default | 155 | 1 | 80.9 | 0.657 | 71.6 | 91.7 | 25.2 | 88.6 | 123.2 | 131.0 |
| linear-v2 | baseline | 243 | 1 | 107.6 | 0.804 | 80.8 | 143.5 | 32.1 | 128.7 | 133.8 | 135.0 |
| linear-v2 | default | 243 | 1 | 94.0 | 0.703 | 75.2 | 118.2 | 25.3 | 118.7 | 133.8 | 135.0 |
| near-miss-a | baseline | 155 | 1 | 100.5 | 0.816 | 77.9 | 129.9 | 36.1 | 111.8 | 123.2 | 131.0 |
| near-miss-a | bayes | 155 | 1 | 79.9 | 0.649 | 71.3 | 90.0 | 25.5 | 86.3 | 123.2 | 131.0 |
| near-miss-a | default | 155 | 1 | 81.9 | 0.665 | 73.7 | 91.4 | 27.4 | 91.1 | 123.2 | 131.0 |
| near-miss-b | baseline | 155 | 1 | 100.1 | 0.812 | 78.2 | 128.3 | 36.9 | 111.0 | 123.2 | 131.0 |
| near-miss-b | bayes | 155 | 1 | 81.6 | 0.662 | 72.1 | 92.6 | 25.7 | 90.2 | 123.2 | 131.0 |
| near-miss-b | default | 155 | 1 | 82.4 | 0.669 | 72.0 | 94.5 | 27.4 | 95.1 | 123.2 | 131.0 |
| near-miss-c | baseline | 154 | 1 | 100.4 | 0.814 | 77.7 | 129.8 | 35.7 | 111.1 | 123.3 | 131.1 |
| near-miss-c | bayes | 154 | 1 | 80.0 | 0.649 | 70.9 | 90.4 | 27.3 | 89.5 | 123.3 | 131.1 |
| near-miss-c | default | 154 | 1 | 81.0 | 0.657 | 71.3 | 92.0 | 27.0 | 90.9 | 123.3 | 131.1 |
| pfss-dhcs | baseline | 194 | 1 | 92.1 | 0.814 | 77.5 | 109.5 | 37.8 | 106.9 | 113.1 | 122.9 |
| pfss-dhcs | default | 194 | 1 | 76.8 | 0.679 | 71.1 | 83.2 | 29.1 | 87.5 | 113.1 | 122.9 |
| pfss-shadow | baseline | 196 | 1 | 95.7 | 0.841 | 78.4 | 117.1 | 35.1 | 105.2 | 113.8 | 124.3 |
| pfss-shadow | default | 196 | 1 | 83.0 | 0.729 | 75.0 | 92.0 | 31.6 | 98.8 | 113.8 | 124.3 |
| pfss-shadow-2 | baseline | 196 | 1 | 96.0 | 0.844 | 78.9 | 117.2 | 35.7 | 105.1 | 113.8 | 124.3 |
| pfss-shadow-2 | default | 196 | 1 | 83.3 | 0.732 | 75.5 | 92.0 | 32.4 | 98.6 | 113.8 | 124.3 |
| pfss-shadow-3 | baseline | 196 | 1 | 95.5 | 0.839 | 78.7 | 116.3 | 35.6 | 104.1 | 113.8 | 124.3 |
| pfss-shadow-3 | default | 196 | 1 | 83.8 | 0.737 | 75.6 | 93.2 | 31.9 | 100.7 | 113.8 | 124.3 |
| submitted | baseline | 147 | 0 | 100.3 | 0.807 | 78.8 | 128.0 | 36.5 | 109.5 | 124.3 | 132.5 |
| submitted | bayes | 147 | 0 | 82.4 | 0.663 | 72.4 | 93.9 | 27.2 | 96.0 | 124.3 | 132.5 |
| submitted | default | 147 | 0 | 82.4 | 0.663 | 72.5 | 93.9 | 27.3 | 96.0 | 124.3 | 132.5 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 146 | 0 | 100.2 | 0.804 | 78.0 | 129.1 | 35.1 | 110.6 | 124.6 | 132.8 |
| bayes-option | bayes | 146 | 0 | 80.3 | 0.645 | 71.2 | 90.9 | 23.9 | 87.9 | 124.6 | 132.8 |
| bayes-option | default | 146 | 0 | 81.0 | 0.650 | 71.7 | 91.9 | 23.6 | 88.2 | 124.6 | 132.8 |
| benchlab | live | 146 | 0 | 80.8 | 0.649 | 72.0 | 90.8 | 27.4 | 90.9 | 124.6 | 132.8 |
| freeze | baseline | 146 | 0 | 100.6 | 0.808 | 78.7 | 129.1 | 36.2 | 111.0 | 124.6 | 132.8 |
| freeze | bayes | 146 | 0 | 80.8 | 0.649 | 71.8 | 91.2 | 24.8 | 88.5 | 124.6 | 132.8 |
| freeze | default | 146 | 0 | 81.6 | 0.655 | 72.4 | 92.2 | 24.6 | 89.0 | 124.6 | 132.8 |
| linear-v2 | baseline | 146 | 0 | 100.3 | 0.805 | 78.2 | 128.9 | 35.6 | 109.9 | 124.6 | 132.8 |
| linear-v2 | default | 146 | 0 | 87.8 | 0.705 | 75.5 | 102.2 | 26.6 | 99.7 | 124.6 | 132.8 |
| near-miss-a | baseline | 146 | 0 | 101.4 | 0.814 | 79.0 | 130.4 | 36.0 | 112.3 | 124.6 | 132.8 |
| near-miss-a | bayes | 146 | 0 | 80.6 | 0.647 | 72.1 | 90.5 | 24.9 | 86.6 | 124.6 | 132.8 |
| near-miss-a | default | 146 | 0 | 82.6 | 0.663 | 74.5 | 91.9 | 26.6 | 91.5 | 124.6 | 132.8 |
| near-miss-b | baseline | 146 | 0 | 101.0 | 0.811 | 79.4 | 128.8 | 36.9 | 111.6 | 124.6 | 132.8 |
| near-miss-b | bayes | 146 | 0 | 82.3 | 0.660 | 72.9 | 93.1 | 25.1 | 90.6 | 124.6 | 132.8 |
| near-miss-b | default | 146 | 0 | 83.1 | 0.667 | 72.8 | 95.0 | 26.8 | 95.5 | 124.6 | 132.8 |
| near-miss-c | baseline | 146 | 0 | 101.2 | 0.812 | 78.7 | 130.3 | 35.5 | 111.6 | 124.6 | 132.8 |
| near-miss-c | bayes | 146 | 0 | 80.5 | 0.647 | 71.5 | 90.8 | 26.7 | 89.7 | 124.6 | 132.8 |
| near-miss-c | default | 146 | 0 | 81.5 | 0.654 | 72.0 | 92.5 | 26.3 | 91.1 | 124.6 | 132.8 |
| pfss-dhcs | baseline | 146 | 0 | 101.5 | 0.815 | 79.3 | 130.3 | 36.3 | 112.8 | 124.6 | 132.8 |
| pfss-dhcs | default | 146 | 0 | 81.6 | 0.655 | 72.9 | 91.6 | 24.8 | 87.9 | 124.6 | 132.8 |
| pfss-shadow | baseline | 146 | 0 | 101.1 | 0.812 | 78.6 | 130.4 | 35.4 | 113.2 | 124.6 | 132.8 |
| pfss-shadow | default | 146 | 0 | 87.6 | 0.703 | 75.7 | 101.6 | 26.5 | 99.6 | 124.6 | 132.8 |
| pfss-shadow-2 | baseline | 146 | 0 | 101.6 | 0.815 | 79.2 | 130.5 | 36.1 | 113.1 | 124.6 | 132.8 |
| pfss-shadow-2 | default | 146 | 0 | 88.0 | 0.706 | 76.3 | 101.7 | 27.4 | 99.3 | 124.6 | 132.8 |
| pfss-shadow-3 | baseline | 146 | 0 | 100.9 | 0.810 | 78.9 | 129.3 | 35.9 | 111.7 | 124.6 | 132.8 |
| pfss-shadow-3 | default | 146 | 0 | 88.8 | 0.713 | 76.4 | 103.5 | 26.8 | 102.3 | 124.6 | 132.8 |
| submitted | baseline | 146 | 0 | 100.5 | 0.806 | 79.0 | 128.2 | 36.5 | 109.5 | 124.6 | 132.8 |
| submitted | bayes | 146 | 0 | 82.4 | 0.662 | 72.5 | 94.0 | 27.1 | 95.8 | 124.6 | 132.8 |
| submitted | default | 146 | 0 | 82.5 | 0.662 | 72.5 | 94.0 | 27.1 | 95.8 | 124.6 | 132.8 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 5.3 | 13.6 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 7.7 | 11.3 | 5.4 | 100.0% | — | — |
| bayes-option | default | 28 | 0 | 0 | 9.7 | 12.5 | 5.4 | 100.0% | — | — |
| benchlab | live | 28 | 0 | 0 | 26.0 | 94.0 | 3.3 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 6.7 | 246.9 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.0 | 165.2 | 5.5 | 95.2% | — | — |
| freeze | default | 28 | 0 | 0 | 9.7 | 247.6 | 5.5 | 95.2% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 4.5 | 16.3 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 5.8 | 18.0 | 5.4 | 100.0% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 5.2 | 9.2 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 7.8 | 10.2 | 5.4 | 100.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 10.0 | 11.6 | 5.4 | 100.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.1 | 247.1 | 5.4 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 8.1 | 165.6 | 5.4 | 98.4% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.6 | 247.5 | 5.4 | 98.9% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 4.0 | 8.3 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 8.4 | 10.5 | 5.4 | 100.0% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 9.6 | 14.3 | 5.4 | 100.0% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 4.5 | 8.5 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 8.9 | 23.3 | 5.4 | 100.0% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 4.6 | 8.7 | 5.4 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 62.3 | 5.4 | 100.0% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 4.5 | 246.9 | 5.4 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 247.1 | 5.4 | 94.2% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 6.0 | 13.5 | 5.4 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.6 | 23.4 | 5.4 | 100.0% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.2 | 8.6 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.8 | 21.5 | 5.4 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 7.9 | 10.9 | 5.4 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 168 | 1 | 0 | 7.0 | 246.9 | 5.5 | — | — | — |
| bayes-option | bayes | 168 | 1 | 0 | 7.4 | 165.2 | 5.5 | 98.1% | — | — |
| bayes-option | default | 168 | 1 | 0 | 10.0 | 247.5 | 5.5 | 98.1% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 158 | 0 | 0 | 42.0 | 157.0 | 3.0 | 99.4% | — | — |
| freeze | baseline | 167 | 1 | 0 | 6.7 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 167 | 1 | 0 | 7.4 | 165.3 | 5.5 | 97.6% | — | — |
| freeze | default | 167 | 1 | 0 | 9.8 | 247.9 | 5.5 | 97.6% | — | — |
| linear-v2 | baseline | 255 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| linear-v2 | default | 255 | 1 | 0 | 7.2 | 247.5 | 5.5 | 97.1% | — | — |
| near-miss-a | baseline | 167 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| near-miss-a | bayes | 167 | 1 | 0 | 7.5 | 165.3 | 5.5 | 98.4% | — | — |
| near-miss-a | default | 167 | 1 | 0 | 9.8 | 247.7 | 5.5 | 98.4% | — | — |
| near-miss-b | baseline | 167 | 1 | 0 | 6.8 | 247.1 | 5.5 | — | — | — |
| near-miss-b | bayes | 167 | 1 | 0 | 8.3 | 265.5 | 5.5 | 97.8% | — | — |
| near-miss-b | default | 167 | 1 | 0 | 9.8 | 247.8 | 5.5 | 98.5% | — | — |
| near-miss-c | baseline | 166 | 1 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 166 | 1 | 0 | 7.7 | 166.2 | 5.5 | 99.1% | — | — |
| near-miss-c | default | 166 | 1 | 0 | 9.9 | 247.6 | 5.5 | 99.1% | — | — |
| pfss-dhcs | baseline | 206 | 1 | 0 | 6.4 | 246.9 | 5.5 | — | — | — |
| pfss-dhcs | default | 206 | 1 | 0 | 9.9 | 247.7 | 5.5 | 99.3% | — | — |
| pfss-shadow | baseline | 208 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| pfss-shadow | default | 208 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.8% | pfss ×207 | — |
| pfss-shadow-2 | baseline | 208 | 1 | 0 | 6.1 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 208 | 1 | 0 | 47.0 | 247.5 | 5.5 | 97.6% | pfss ×207 | — |
| pfss-shadow-3 | baseline | 208 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 208 | 1 | 0 | 9.9 | 247.7 | 5.5 | 96.9% | — | — |
| submitted | baseline | 159 | 0 | 0 | 6.8 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 159 | 0 | 0 | 7.4 | 165.2 | 5.5 | 99.0% | — | — |
| submitted | default | 159 | 0 | 0 | 7.8 | 165.8 | 5.5 | 99.0% | — | — |

## Schedule

Last cycle: 2026-12-29 06:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261227T060000Z | benchlab | live | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 28, SDO unreachable from runner: 10

