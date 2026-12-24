# Staging report 2026-12-24

Generated 2026-12-24 10:52 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-24 09:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 136 | 1 | 69.8 | 0.772 | 68.5 | 72.6 | 44.7 | 78.0 | 90.5 | 93.8 |
| bayes-option | bayes | 136 | 1 | 74.0 | 0.817 | 68.1 | 81.6 | 27.1 | 83.0 | 90.5 | 93.8 |
| bayes-option | default | 136 | 1 | 74.3 | 0.821 | 68.4 | 82.0 | 27.0 | 82.9 | 90.5 | 93.8 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 126 | 0 | 72.7 | 0.796 | 70.0 | 76.7 | 31.1 | 80.1 | 91.3 | 95.6 |
| freeze | baseline | 135 | 1 | 70.0 | 0.774 | 69.4 | 72.0 | 46.0 | 77.7 | 90.4 | 93.9 |
| freeze | bayes | 135 | 1 | 74.5 | 0.824 | 68.9 | 81.9 | 28.3 | 83.9 | 90.4 | 93.9 |
| freeze | default | 135 | 1 | 74.9 | 0.828 | 69.2 | 82.3 | 28.1 | 84.2 | 90.4 | 93.9 |
| linear-v2 | baseline | 223 | 1 | 101.0 | 0.822 | 76.1 | 134.5 | 37.9 | 124.9 | 122.9 | 123.7 |
| linear-v2 | default | 223 | 1 | 91.6 | 0.746 | 73.2 | 115.8 | 28.0 | 118.5 | 122.9 | 123.7 |
| near-miss-a | baseline | 135 | 1 | 70.4 | 0.778 | 69.8 | 72.5 | 46.0 | 76.6 | 90.4 | 93.9 |
| near-miss-a | bayes | 135 | 1 | 75.4 | 0.834 | 69.4 | 83.0 | 28.3 | 84.2 | 90.4 | 93.9 |
| near-miss-a | default | 135 | 1 | 77.1 | 0.853 | 72.3 | 83.4 | 30.8 | 87.6 | 90.4 | 93.9 |
| near-miss-b | baseline | 135 | 1 | 70.7 | 0.782 | 70.5 | 72.4 | 46.8 | 77.7 | 90.4 | 93.9 |
| near-miss-b | bayes | 135 | 1 | 75.5 | 0.836 | 69.9 | 82.9 | 28.7 | 84.9 | 90.4 | 93.9 |
| near-miss-b | default | 135 | 1 | 72.7 | 0.804 | 69.5 | 77.3 | 31.3 | 80.1 | 90.4 | 93.9 |
| near-miss-c | baseline | 134 | 1 | 70.3 | 0.777 | 69.6 | 72.4 | 45.6 | 75.6 | 90.4 | 94.0 |
| near-miss-c | bayes | 134 | 1 | 72.0 | 0.796 | 68.8 | 76.6 | 30.8 | 78.3 | 90.4 | 94.0 |
| near-miss-c | default | 134 | 1 | 72.5 | 0.801 | 69.1 | 77.3 | 30.6 | 78.5 | 90.4 | 94.0 |
| pfss-dhcs | baseline | 174 | 1 | 71.2 | 0.811 | 70.9 | 72.5 | 45.9 | 79.4 | 87.8 | 98.0 |
| pfss-dhcs | default | 174 | 1 | 73.3 | 0.835 | 69.3 | 77.9 | 32.0 | 86.8 | 87.8 | 98.0 |
| pfss-shadow | baseline | 176 | 1 | 80.6 | 0.882 | 72.0 | 91.9 | 42.9 | 83.7 | 91.4 | 103.0 |
| pfss-shadow | default | 176 | 1 | 78.3 | 0.857 | 72.7 | 84.9 | 35.6 | 95.7 | 91.4 | 103.0 |
| pfss-shadow-2 | baseline | 176 | 1 | 81.0 | 0.886 | 72.6 | 91.8 | 43.6 | 83.4 | 91.4 | 103.0 |
| pfss-shadow-2 | default | 176 | 1 | 78.7 | 0.860 | 73.3 | 85.0 | 36.4 | 95.4 | 91.4 | 103.0 |
| pfss-shadow-3 | baseline | 176 | 1 | 81.0 | 0.886 | 72.5 | 92.1 | 43.2 | 84.2 | 91.4 | 103.0 |
| pfss-shadow-3 | default | 176 | 1 | 78.7 | 0.860 | 73.2 | 85.1 | 36.0 | 95.9 | 91.4 | 103.0 |
| submitted | baseline | 127 | 0 | 71.4 | 0.784 | 71.0 | 73.2 | 46.6 | 78.7 | 91.1 | 95.4 |
| submitted | bayes | 127 | 0 | 72.7 | 0.798 | 70.1 | 76.7 | 31.2 | 80.3 | 91.1 | 95.4 |
| submitted | default | 127 | 0 | 72.7 | 0.799 | 70.1 | 76.7 | 31.3 | 80.3 | 91.1 | 95.4 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 126 | 0 | 70.6 | 0.774 | 69.7 | 73.0 | 45.3 | 78.5 | 91.3 | 95.6 |
| bayes-option | bayes | 126 | 0 | 74.7 | 0.818 | 69.0 | 82.0 | 26.8 | 83.4 | 91.3 | 95.6 |
| bayes-option | default | 126 | 0 | 75.0 | 0.822 | 69.4 | 82.4 | 26.7 | 83.3 | 91.3 | 95.6 |
| benchlab | live | 126 | 0 | 72.7 | 0.796 | 70.0 | 76.7 | 31.1 | 80.1 | 91.3 | 95.6 |
| freeze | baseline | 126 | 0 | 70.7 | 0.774 | 70.4 | 72.4 | 46.4 | 78.1 | 91.3 | 95.6 |
| freeze | bayes | 126 | 0 | 75.2 | 0.824 | 69.7 | 82.3 | 27.8 | 84.2 | 91.3 | 95.6 |
| freeze | default | 126 | 0 | 75.6 | 0.828 | 70.1 | 82.7 | 27.6 | 84.5 | 91.3 | 95.6 |
| linear-v2 | baseline | 126 | 0 | 70.0 | 0.767 | 69.9 | 71.7 | 45.8 | 75.9 | 91.3 | 95.6 |
| linear-v2 | default | 126 | 0 | 79.9 | 0.875 | 72.6 | 89.2 | 31.2 | 91.6 | 91.3 | 95.6 |
| near-miss-a | baseline | 126 | 0 | 71.1 | 0.779 | 70.9 | 72.9 | 46.5 | 77.0 | 91.3 | 95.6 |
| near-miss-a | bayes | 126 | 0 | 76.0 | 0.833 | 70.3 | 83.5 | 27.8 | 84.5 | 91.3 | 95.6 |
| near-miss-a | default | 126 | 0 | 77.8 | 0.852 | 73.2 | 83.9 | 30.1 | 87.9 | 91.3 | 95.6 |
| near-miss-b | baseline | 126 | 0 | 71.5 | 0.783 | 71.6 | 72.8 | 47.3 | 78.1 | 91.3 | 95.6 |
| near-miss-b | bayes | 126 | 0 | 76.2 | 0.835 | 70.8 | 83.3 | 28.3 | 85.3 | 91.3 | 95.6 |
| near-miss-b | default | 126 | 0 | 73.4 | 0.804 | 70.4 | 77.8 | 30.9 | 80.4 | 91.3 | 95.6 |
| near-miss-c | baseline | 126 | 0 | 70.9 | 0.777 | 70.5 | 72.8 | 45.9 | 75.9 | 91.3 | 95.6 |
| near-miss-c | bayes | 126 | 0 | 72.6 | 0.795 | 69.5 | 77.0 | 30.3 | 78.4 | 91.3 | 95.6 |
| near-miss-c | default | 126 | 0 | 73.0 | 0.800 | 69.8 | 77.7 | 30.0 | 78.6 | 91.3 | 95.6 |
| pfss-dhcs | baseline | 126 | 0 | 71.2 | 0.780 | 71.2 | 72.7 | 46.8 | 77.7 | 91.3 | 95.6 |
| pfss-dhcs | default | 126 | 0 | 76.5 | 0.838 | 71.0 | 83.7 | 27.9 | 85.4 | 91.3 | 95.6 |
| pfss-shadow | baseline | 126 | 0 | 70.9 | 0.777 | 70.2 | 73.1 | 45.8 | 79.3 | 91.3 | 95.6 |
| pfss-shadow | default | 126 | 0 | 80.3 | 0.880 | 73.0 | 89.7 | 30.9 | 93.3 | 91.3 | 95.6 |
| pfss-shadow-2 | baseline | 126 | 0 | 71.4 | 0.783 | 71.1 | 73.3 | 46.6 | 78.7 | 91.3 | 95.6 |
| pfss-shadow-2 | default | 126 | 0 | 80.8 | 0.885 | 73.7 | 89.8 | 32.0 | 92.8 | 91.3 | 95.6 |
| pfss-shadow-3 | baseline | 126 | 0 | 71.6 | 0.784 | 70.9 | 73.8 | 46.1 | 80.0 | 91.3 | 95.6 |
| pfss-shadow-3 | default | 126 | 0 | 80.8 | 0.885 | 73.5 | 90.2 | 31.4 | 93.6 | 91.3 | 95.6 |
| submitted | baseline | 126 | 0 | 71.5 | 0.783 | 71.2 | 73.4 | 46.6 | 78.8 | 91.3 | 95.6 |
| submitted | bayes | 126 | 0 | 72.8 | 0.797 | 70.1 | 76.8 | 31.1 | 80.0 | 91.3 | 95.6 |
| submitted | default | 126 | 0 | 72.8 | 0.797 | 70.1 | 76.8 | 31.1 | 80.0 | 91.3 | 95.6 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 4.7 | 246.9 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 9.4 | 165.2 | 5.4 | 96.8% | — | — |
| bayes-option | default | 28 | 0 | 0 | 10.4 | 247.5 | 5.4 | 96.8% | — | — |
| benchlab | live | 28 | 0 | 0 | 39.0 | 103.0 | 2.6 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 5.4 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 8.4 | 165.3 | 5.5 | 93.6% | — | — |
| freeze | default | 28 | 0 | 0 | 9.9 | 247.9 | 5.5 | 93.6% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 6.7 | 247.0 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 7.8 | 247.5 | 5.4 | 94.2% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.2 | 247.0 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 8.3 | 165.3 | 5.4 | 93.6% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 10.2 | 247.7 | 5.4 | 93.6% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 7.1 | 247.1 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 9.8 | 165.6 | 5.5 | 90.4% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 10.7 | 247.8 | 5.5 | 93.4% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 6.0 | 246.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 9.1 | 166.2 | 5.5 | 96.7% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 10.1 | 247.6 | 5.5 | 96.7% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 5.0 | 246.9 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.2 | 247.7 | 5.4 | 96.8% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 5.4 | 247.0 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 247.0 | 5.5 | 97.1% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 4.8 | 246.7 | 5.4 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 47.0 | 247.2 | 5.4 | 97.1% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 4.4 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.9 | 247.5 | 5.5 | 97.1% | — | — |
| submitted | baseline | 28 | 0 | 0 | 4.9 | 246.9 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.7 | 165.2 | 5.4 | 96.7% | — | — |
| submitted | default | 28 | 0 | 0 | 8.0 | 165.8 | 5.4 | 96.7% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 148 | 1 | 0 | 7.2 | 246.9 | 5.5 | — | — | — |
| bayes-option | bayes | 148 | 1 | 0 | 7.4 | 165.2 | 5.5 | 97.9% | — | — |
| bayes-option | default | 148 | 1 | 0 | 10.0 | 247.5 | 5.5 | 97.9% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 138 | 0 | 0 | 43.0 | 157.0 | 3.0 | 99.6% | — | — |
| freeze | baseline | 147 | 1 | 0 | 6.5 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 147 | 1 | 0 | 7.5 | 165.3 | 5.5 | 98.2% | — | — |
| freeze | default | 147 | 1 | 0 | 9.8 | 247.9 | 5.5 | 98.2% | — | — |
| linear-v2 | baseline | 235 | 1 | 0 | 6.9 | 247.0 | 5.5 | — | — | — |
| linear-v2 | default | 235 | 1 | 0 | 7.3 | 247.5 | 5.5 | 96.9% | — | — |
| near-miss-a | baseline | 147 | 1 | 0 | 6.3 | 247.0 | 5.5 | — | — | — |
| near-miss-a | bayes | 147 | 1 | 0 | 7.3 | 165.3 | 5.5 | 98.2% | — | — |
| near-miss-a | default | 147 | 1 | 0 | 9.7 | 247.7 | 5.5 | 98.2% | — | — |
| near-miss-b | baseline | 147 | 1 | 0 | 6.8 | 247.1 | 5.5 | — | — | — |
| near-miss-b | bayes | 147 | 1 | 0 | 8.2 | 265.5 | 5.5 | 97.5% | — | — |
| near-miss-b | default | 147 | 1 | 0 | 9.8 | 247.8 | 5.5 | 98.3% | — | — |
| near-miss-c | baseline | 146 | 1 | 0 | 7.1 | 246.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 146 | 1 | 0 | 7.5 | 166.2 | 5.5 | 98.9% | — | — |
| near-miss-c | default | 146 | 1 | 0 | 9.9 | 247.6 | 5.5 | 98.9% | — | — |
| pfss-dhcs | baseline | 186 | 1 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| pfss-dhcs | default | 186 | 1 | 0 | 9.9 | 247.7 | 5.5 | 99.3% | — | — |
| pfss-shadow | baseline | 188 | 1 | 0 | 7.0 | 247.0 | 5.5 | — | — | — |
| pfss-shadow | default | 188 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.7% | pfss ×187 | — |
| pfss-shadow-2 | baseline | 188 | 1 | 0 | 6.1 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 188 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.3% | pfss ×187 | — |
| pfss-shadow-3 | baseline | 188 | 1 | 0 | 6.0 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 188 | 1 | 0 | 9.9 | 247.7 | 5.5 | 96.5% | — | — |
| submitted | baseline | 139 | 0 | 0 | 6.5 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 139 | 0 | 0 | 7.4 | 165.2 | 5.5 | 98.9% | — | — |
| submitted | default | 139 | 0 | 0 | 7.8 | 165.8 | 5.5 | 98.9% | — | — |

## Schedule

Last cycle: 2026-12-24 06:00 UTC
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

source not ok: 56, SDO unreachable from runner: 51, vs staging: 24

