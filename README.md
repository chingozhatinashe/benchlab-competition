# Staging report 2026-12-03

Generated 2026-12-03 03:02 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-03 01:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 51 | 1 | 76.0 | 0.737 | 71.4 | 84.5 | 52.6 | 84.5 | 103.1 | 75.5 |
| bayes-option | bayes | 51 | 1 | 76.7 | 0.744 | 64.3 | 94.5 | 33.1 | 86.6 | 103.1 | 75.5 |
| bayes-option | default | 51 | 1 | 77.8 | 0.754 | 64.8 | 96.3 | 32.8 | 87.3 | 103.1 | 75.5 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 42 | 0 | 72.8 | 0.685 | 62.5 | 86.8 | 32.7 | 83.4 | 106.3 | 79.0 |
| freeze | baseline | 50 | 1 | 75.7 | 0.735 | 72.0 | 83.3 | 53.6 | 82.8 | 103.0 | 75.6 |
| freeze | bayes | 50 | 1 | 77.5 | 0.753 | 65.0 | 95.2 | 34.3 | 88.2 | 103.0 | 75.6 |
| freeze | default | 50 | 1 | 78.7 | 0.765 | 65.6 | 97.3 | 33.9 | 89.3 | 103.0 | 75.6 |
| linear-v2 | baseline | 138 | 1 | 107.1 | 0.808 | 81.7 | 140.8 | 35.9 | 135.3 | 132.5 | 124.3 |
| linear-v2 | default | 138 | 1 | 93.2 | 0.703 | 74.0 | 118.3 | 28.7 | 124.5 | 132.5 | 124.3 |
| near-miss-a | baseline | 50 | 1 | 75.7 | 0.735 | 72.0 | 83.3 | 53.6 | 82.8 | 103.0 | 75.6 |
| near-miss-a | bayes | 50 | 1 | 77.5 | 0.753 | 65.0 | 95.2 | 34.3 | 88.2 | 103.0 | 75.6 |
| near-miss-a | default | 50 | 1 | 77.7 | 0.754 | 65.9 | 94.0 | 36.2 | 91.0 | 103.0 | 75.6 |
| near-miss-b | baseline | 50 | 1 | 76.1 | 0.739 | 72.5 | 83.6 | 54.0 | 83.6 | 103.0 | 75.6 |
| near-miss-b | bayes | 50 | 1 | 77.8 | 0.755 | 65.3 | 95.4 | 34.6 | 88.6 | 103.0 | 75.6 |
| near-miss-b | default | 50 | 1 | 73.0 | 0.709 | 61.5 | 88.7 | 32.8 | 83.4 | 103.0 | 75.6 |
| near-miss-c | baseline | 49 | 1 | 76.0 | 0.737 | 72.4 | 83.4 | 54.0 | 83.0 | 103.2 | 75.9 |
| near-miss-c | bayes | 49 | 1 | 71.5 | 0.693 | 61.0 | 85.8 | 33.4 | 82.4 | 103.2 | 75.9 |
| near-miss-c | default | 49 | 1 | 73.2 | 0.709 | 61.8 | 88.8 | 33.1 | 83.5 | 103.2 | 75.9 |
| pfss-dhcs | baseline | 89 | 1 | 72.6 | 0.791 | 72.8 | 73.8 | 48.6 | 82.0 | 91.8 | 86.5 |
| pfss-dhcs | default | 89 | 1 | 71.1 | 0.775 | 65.1 | 78.2 | 39.0 | 87.6 | 91.8 | 86.5 |
| pfss-shadow | baseline | 91 | 1 | 84.7 | 0.875 | 76.4 | 96.0 | 43.5 | 86.8 | 96.8 | 94.6 |
| pfss-shadow | default | 91 | 1 | 79.5 | 0.822 | 73.4 | 86.9 | 43.7 | 101.6 | 96.8 | 94.6 |
| pfss-shadow-2 | baseline | 91 | 1 | 84.7 | 0.875 | 76.4 | 96.0 | 43.5 | 86.8 | 96.8 | 94.6 |
| pfss-shadow-2 | default | 91 | 1 | 79.5 | 0.822 | 73.4 | 86.9 | 43.7 | 101.6 | 96.8 | 94.6 |
| pfss-shadow-3 | baseline | 91 | 1 | 84.7 | 0.875 | 76.4 | 96.0 | 43.5 | 86.8 | 96.8 | 94.6 |
| pfss-shadow-3 | default | 91 | 1 | 79.5 | 0.822 | 73.4 | 86.9 | 43.7 | 101.6 | 96.8 | 94.6 |
| submitted | baseline | 42 | 0 | 78.0 | 0.734 | 75.3 | 84.5 | 56.1 | 84.7 | 106.3 | 79.0 |
| submitted | bayes | 42 | 0 | 72.8 | 0.685 | 62.5 | 86.8 | 32.8 | 83.2 | 106.3 | 79.0 |
| submitted | default | 42 | 0 | 72.8 | 0.685 | 62.5 | 86.8 | 32.8 | 83.2 | 106.3 | 79.0 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 42 | 0 | 78.4 | 0.737 | 74.9 | 85.5 | 55.2 | 86.6 | 106.3 | 79.0 |
| bayes-option | bayes | 42 | 0 | 78.7 | 0.740 | 66.6 | 95.6 | 33.5 | 88.5 | 106.3 | 79.0 |
| bayes-option | default | 42 | 0 | 79.8 | 0.751 | 67.3 | 97.5 | 33.2 | 89.4 | 106.3 | 79.0 |
| benchlab | live | 42 | 0 | 72.8 | 0.685 | 62.5 | 86.8 | 32.7 | 83.4 | 106.3 | 79.0 |
| freeze | baseline | 42 | 0 | 77.8 | 0.732 | 75.0 | 84.3 | 55.7 | 84.6 | 106.3 | 79.0 |
| freeze | bayes | 42 | 0 | 79.3 | 0.746 | 67.1 | 96.3 | 33.9 | 89.7 | 106.3 | 79.0 |
| freeze | default | 42 | 0 | 80.6 | 0.758 | 67.8 | 98.5 | 33.5 | 91.0 | 106.3 | 79.0 |
| linear-v2 | baseline | 42 | 0 | 78.1 | 0.734 | 75.4 | 84.4 | 56.2 | 85.1 | 106.3 | 79.0 |
| linear-v2 | default | 42 | 0 | 91.4 | 0.860 | 76.4 | 113.0 | 39.4 | 108.9 | 106.3 | 79.0 |
| near-miss-a | baseline | 42 | 0 | 77.8 | 0.732 | 75.0 | 84.3 | 55.7 | 84.6 | 106.3 | 79.0 |
| near-miss-a | bayes | 42 | 0 | 79.3 | 0.746 | 67.1 | 96.3 | 33.9 | 89.7 | 106.3 | 79.0 |
| near-miss-a | default | 42 | 0 | 79.2 | 0.745 | 67.8 | 94.9 | 35.1 | 92.3 | 106.3 | 79.0 |
| near-miss-b | baseline | 42 | 0 | 78.2 | 0.736 | 75.5 | 84.6 | 56.3 | 85.4 | 106.3 | 79.0 |
| near-miss-b | bayes | 42 | 0 | 79.6 | 0.748 | 67.5 | 96.5 | 34.2 | 90.1 | 106.3 | 79.0 |
| near-miss-b | default | 42 | 0 | 74.7 | 0.702 | 63.5 | 89.8 | 32.2 | 84.8 | 106.3 | 79.0 |
| near-miss-c | baseline | 42 | 0 | 77.8 | 0.732 | 75.0 | 84.3 | 55.7 | 84.6 | 106.3 | 79.0 |
| near-miss-c | bayes | 42 | 0 | 72.8 | 0.684 | 62.5 | 86.7 | 32.6 | 83.3 | 106.3 | 79.0 |
| near-miss-c | default | 42 | 0 | 74.5 | 0.701 | 63.3 | 89.7 | 32.1 | 84.6 | 106.3 | 79.0 |
| pfss-dhcs | baseline | 42 | 0 | 77.8 | 0.732 | 75.0 | 84.3 | 55.7 | 84.6 | 106.3 | 79.0 |
| pfss-dhcs | default | 42 | 0 | 80.6 | 0.758 | 67.8 | 98.5 | 33.5 | 91.0 | 106.3 | 79.0 |
| pfss-shadow | baseline | 42 | 0 | 77.8 | 0.732 | 75.0 | 84.3 | 55.7 | 84.6 | 106.3 | 79.0 |
| pfss-shadow | default | 42 | 0 | 91.2 | 0.858 | 76.1 | 113.0 | 38.3 | 108.5 | 106.3 | 79.0 |
| pfss-shadow-2 | baseline | 42 | 0 | 77.8 | 0.732 | 75.0 | 84.3 | 55.7 | 84.6 | 106.3 | 79.0 |
| pfss-shadow-2 | default | 42 | 0 | 91.2 | 0.858 | 76.1 | 113.0 | 38.3 | 108.5 | 106.3 | 79.0 |
| pfss-shadow-3 | baseline | 42 | 0 | 77.8 | 0.732 | 75.0 | 84.3 | 55.7 | 84.6 | 106.3 | 79.0 |
| pfss-shadow-3 | default | 42 | 0 | 91.2 | 0.858 | 76.1 | 113.0 | 38.3 | 108.5 | 106.3 | 79.0 |
| submitted | baseline | 42 | 0 | 78.0 | 0.734 | 75.3 | 84.5 | 56.1 | 84.7 | 106.3 | 79.0 |
| submitted | bayes | 42 | 0 | 72.8 | 0.685 | 62.5 | 86.8 | 32.8 | 83.2 | 106.3 | 79.0 |
| submitted | default | 42 | 0 | 72.8 | 0.685 | 62.5 | 86.8 | 32.8 | 83.2 | 106.3 | 79.0 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 7.9 | 246.7 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 7.0 | 165.1 | 5.5 | 98.4% | — | — |
| bayes-option | default | 28 | 0 | 0 | 9.9 | 247.1 | 5.5 | 98.4% | — | — |
| benchlab | live | 28 | 0 | 0 | 42.0 | 101.0 | 3.9 | 100.0% | — | — |
| freeze | baseline | 28 | 0 | 0 | 5.2 | 9.4 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 6.9 | 10.5 | 5.5 | 100.0% | — | — |
| freeze | default | 28 | 0 | 0 | 8.9 | 11.5 | 5.5 | 100.0% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 7.8 | 21.3 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 8.4 | 9.7 | 5.5 | 100.0% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.8 | 30.5 | 5.5 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 7.0 | 20.8 | 5.5 | 100.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.6 | 11.9 | 5.5 | 100.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.1 | 9.4 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 8.4 | 11.3 | 5.5 | 100.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 10.1 | 25.4 | 5.5 | 100.0% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 7.3 | 246.7 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 7.8 | 165.0 | 5.4 | 98.9% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 9.6 | 247.4 | 5.4 | 98.9% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 5.6 | 28.0 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.6 | 18.3 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 6.9 | 8.5 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 43.5 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 4.6 | 8.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 47.7 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 7.9 | 22.5 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.8 | 11.6 | 5.5 | 100.0% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.0 | 23.3 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.1 | 23.7 | 5.5 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 7.7 | 11.1 | 5.5 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 63 | 1 | 0 | 7.8 | 246.7 | 5.5 | — | — | — |
| bayes-option | bayes | 63 | 1 | 0 | 7.0 | 165.1 | 5.5 | 99.3% | — | — |
| bayes-option | default | 63 | 1 | 0 | 9.8 | 247.1 | 5.5 | 99.3% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 54 | 0 | 0 | 42.0 | 101.0 | 3.1 | 100.0% | — | — |
| freeze | baseline | 62 | 1 | 0 | 6.9 | 25.9 | 5.5 | — | — | — |
| freeze | bayes | 62 | 1 | 0 | 7.0 | 10.6 | 5.5 | 100.0% | — | — |
| freeze | default | 62 | 1 | 0 | 9.5 | 11.6 | 5.5 | 100.0% | — | — |
| linear-v2 | baseline | 150 | 1 | 0 | 6.9 | 246.7 | 5.5 | — | — | — |
| linear-v2 | default | 150 | 1 | 0 | 7.1 | 247.2 | 5.5 | 98.9% | — | — |
| near-miss-a | baseline | 62 | 1 | 0 | 6.5 | 30.5 | 5.5 | — | — | — |
| near-miss-a | bayes | 62 | 1 | 0 | 7.0 | 20.8 | 5.5 | 100.0% | — | — |
| near-miss-a | default | 62 | 1 | 0 | 9.7 | 11.9 | 5.5 | 100.0% | — | — |
| near-miss-b | baseline | 62 | 1 | 0 | 6.7 | 246.7 | 5.5 | — | — | — |
| near-miss-b | bayes | 62 | 1 | 0 | 7.2 | 165.0 | 5.5 | 99.3% | — | — |
| near-miss-b | default | 62 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.5% | — | — |
| near-miss-c | baseline | 61 | 1 | 0 | 7.3 | 246.7 | 5.5 | — | — | — |
| near-miss-c | bayes | 61 | 1 | 0 | 7.2 | 165.0 | 5.5 | 99.5% | — | — |
| near-miss-c | default | 61 | 1 | 0 | 9.6 | 247.4 | 5.5 | 99.5% | — | — |
| pfss-dhcs | baseline | 101 | 1 | 0 | 7.0 | 28.0 | 5.5 | — | — | — |
| pfss-dhcs | default | 101 | 1 | 0 | 9.9 | 137.2 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 103 | 1 | 0 | 7.0 | 23.2 | 5.5 | — | — | — |
| pfss-shadow | default | 103 | 1 | 0 | 42.8 | 95.1 | 5.5 | 100.0% | pfss ×102 | — |
| pfss-shadow-2 | baseline | 103 | 1 | 0 | 5.8 | 9.3 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 103 | 1 | 0 | 47.0 | 105.6 | 5.5 | 100.0% | pfss ×102 | — |
| pfss-shadow-3 | baseline | 103 | 1 | 0 | 5.9 | 22.5 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 103 | 1 | 0 | 9.8 | 81.6 | 5.5 | 100.0% | — | — |
| submitted | baseline | 54 | 0 | 0 | 7.2 | 246.7 | 5.5 | — | — | — |
| submitted | bayes | 54 | 0 | 0 | 7.1 | 164.9 | 5.5 | 99.4% | — | — |
| submitted | default | 54 | 0 | 0 | 7.7 | 165.7 | 5.5 | 99.4% | — | — |

## Schedule

Last cycle: 2026-12-03 00:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261126T060000Z | bayes-option | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261126T060000Z | bayes-option | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261202T180000Z | near-miss-c | bayes | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261202T180000Z | near-miss-c | default | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 28

