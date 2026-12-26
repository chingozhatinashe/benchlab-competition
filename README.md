# Staging report 2026-12-26

Generated 2026-12-26 10:33 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-26 09:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 144 | 1 | 95.8 | 0.821 | 74.7 | 123.6 | 37.8 | 112.4 | 116.7 | 121.8 |
| bayes-option | bayes | 144 | 1 | 82.3 | 0.705 | 70.1 | 97.4 | 23.7 | 89.0 | 116.7 | 121.8 |
| bayes-option | default | 144 | 1 | 82.6 | 0.708 | 70.5 | 97.7 | 23.6 | 89.3 | 116.7 | 121.8 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 134 | 0 | 82.7 | 0.702 | 71.7 | 95.9 | 26.8 | 92.6 | 117.9 | 123.7 |
| freeze | baseline | 143 | 1 | 96.2 | 0.825 | 75.5 | 123.4 | 38.9 | 112.7 | 116.7 | 121.9 |
| freeze | bayes | 143 | 1 | 82.7 | 0.709 | 70.8 | 97.5 | 24.8 | 89.6 | 116.7 | 121.9 |
| freeze | default | 143 | 1 | 83.1 | 0.712 | 71.2 | 97.8 | 24.7 | 90.1 | 116.7 | 121.9 |
| linear-v2 | baseline | 231 | 1 | 105.9 | 0.816 | 79.7 | 141.2 | 33.6 | 130.5 | 129.8 | 131.4 |
| linear-v2 | default | 231 | 1 | 94.3 | 0.726 | 75.1 | 119.2 | 25.2 | 120.0 | 129.8 | 131.4 |
| near-miss-a | baseline | 143 | 1 | 97.3 | 0.834 | 76.0 | 125.2 | 38.8 | 114.3 | 116.7 | 121.9 |
| near-miss-a | bayes | 143 | 1 | 82.8 | 0.709 | 71.2 | 97.2 | 24.9 | 87.9 | 116.7 | 121.9 |
| near-miss-a | default | 143 | 1 | 84.4 | 0.723 | 73.7 | 97.5 | 27.1 | 93.1 | 116.7 | 121.9 |
| near-miss-b | baseline | 143 | 1 | 96.9 | 0.830 | 76.3 | 123.6 | 39.7 | 113.5 | 116.7 | 121.9 |
| near-miss-b | bayes | 143 | 1 | 84.1 | 0.721 | 71.9 | 99.2 | 25.1 | 91.8 | 116.7 | 121.9 |
| near-miss-b | default | 143 | 1 | 84.5 | 0.724 | 71.7 | 100.0 | 26.9 | 96.9 | 116.7 | 121.9 |
| near-miss-c | baseline | 142 | 1 | 97.1 | 0.832 | 75.8 | 125.0 | 38.4 | 113.6 | 116.8 | 122.1 |
| near-miss-c | bayes | 142 | 1 | 82.0 | 0.702 | 70.5 | 95.9 | 26.8 | 91.2 | 116.8 | 122.1 |
| near-miss-c | default | 142 | 1 | 83.2 | 0.712 | 71.1 | 97.9 | 26.5 | 92.7 | 116.8 | 122.1 |
| pfss-dhcs | baseline | 182 | 1 | 89.2 | 0.836 | 75.9 | 105.0 | 40.0 | 109.0 | 106.6 | 118.3 |
| pfss-dhcs | default | 182 | 1 | 77.0 | 0.722 | 70.8 | 83.9 | 29.0 | 88.8 | 106.6 | 118.3 |
| pfss-shadow | baseline | 184 | 1 | 93.3 | 0.865 | 76.8 | 113.8 | 37.2 | 107.0 | 107.9 | 120.0 |
| pfss-shadow | default | 184 | 1 | 83.2 | 0.771 | 74.9 | 92.7 | 31.9 | 100.1 | 107.9 | 120.0 |
| pfss-shadow-2 | baseline | 184 | 1 | 93.7 | 0.868 | 77.4 | 113.9 | 37.9 | 106.9 | 107.9 | 120.0 |
| pfss-shadow-2 | default | 184 | 1 | 83.5 | 0.773 | 75.4 | 92.8 | 32.6 | 100.0 | 107.9 | 120.0 |
| pfss-shadow-3 | baseline | 184 | 1 | 93.2 | 0.863 | 77.1 | 113.1 | 37.7 | 105.9 | 107.9 | 120.0 |
| pfss-shadow-3 | default | 184 | 1 | 84.1 | 0.779 | 75.5 | 93.9 | 32.2 | 102.1 | 107.9 | 120.0 |
| submitted | baseline | 135 | 0 | 96.9 | 0.824 | 77.0 | 122.7 | 39.4 | 111.9 | 117.7 | 123.5 |
| submitted | bayes | 135 | 0 | 84.4 | 0.717 | 72.2 | 99.1 | 26.6 | 97.9 | 117.7 | 123.5 |
| submitted | default | 135 | 0 | 84.4 | 0.717 | 72.2 | 99.2 | 26.7 | 97.9 | 117.7 | 123.5 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 134 | 0 | 96.7 | 0.820 | 76.0 | 123.6 | 37.9 | 113.0 | 117.9 | 123.7 |
| bayes-option | bayes | 134 | 0 | 82.9 | 0.704 | 71.1 | 97.6 | 23.2 | 89.5 | 117.9 | 123.7 |
| bayes-option | default | 134 | 0 | 83.3 | 0.707 | 71.5 | 98.0 | 23.1 | 89.7 | 117.9 | 123.7 |
| benchlab | live | 134 | 0 | 82.7 | 0.702 | 71.7 | 95.9 | 26.8 | 92.6 | 117.9 | 123.7 |
| freeze | baseline | 134 | 0 | 97.0 | 0.823 | 76.7 | 123.4 | 39.0 | 113.3 | 117.9 | 123.7 |
| freeze | bayes | 134 | 0 | 83.3 | 0.707 | 71.7 | 97.7 | 24.1 | 89.9 | 117.9 | 123.7 |
| freeze | default | 134 | 0 | 83.7 | 0.711 | 72.1 | 98.0 | 24.0 | 90.5 | 117.9 | 123.7 |
| linear-v2 | baseline | 134 | 0 | 96.7 | 0.821 | 76.3 | 123.4 | 38.4 | 112.3 | 117.9 | 123.7 |
| linear-v2 | default | 134 | 0 | 90.3 | 0.767 | 75.5 | 108.9 | 26.5 | 101.4 | 117.9 | 123.7 |
| near-miss-a | baseline | 134 | 0 | 98.1 | 0.832 | 77.2 | 125.2 | 38.8 | 114.8 | 117.9 | 123.7 |
| near-miss-a | bayes | 134 | 0 | 83.4 | 0.708 | 72.0 | 97.5 | 24.2 | 88.2 | 117.9 | 123.7 |
| near-miss-a | default | 134 | 0 | 85.0 | 0.721 | 74.5 | 97.8 | 26.2 | 93.4 | 117.9 | 123.7 |
| near-miss-b | baseline | 134 | 0 | 97.7 | 0.829 | 77.6 | 123.6 | 39.8 | 114.1 | 117.9 | 123.7 |
| near-miss-b | bayes | 134 | 0 | 84.8 | 0.719 | 72.8 | 99.5 | 24.5 | 92.1 | 117.9 | 123.7 |
| near-miss-b | default | 134 | 0 | 85.1 | 0.722 | 72.6 | 100.2 | 26.3 | 97.1 | 117.9 | 123.7 |
| near-miss-c | baseline | 134 | 0 | 97.8 | 0.830 | 76.9 | 125.0 | 38.3 | 114.0 | 117.9 | 123.7 |
| near-miss-c | bayes | 134 | 0 | 82.5 | 0.700 | 71.2 | 96.1 | 26.0 | 91.2 | 117.9 | 123.7 |
| near-miss-c | default | 134 | 0 | 83.7 | 0.710 | 71.8 | 98.0 | 25.7 | 92.7 | 117.9 | 123.7 |
| pfss-dhcs | baseline | 134 | 0 | 98.1 | 0.832 | 77.4 | 124.9 | 39.1 | 115.4 | 117.9 | 123.7 |
| pfss-dhcs | default | 134 | 0 | 83.9 | 0.712 | 72.8 | 97.6 | 24.4 | 89.5 | 117.9 | 123.7 |
| pfss-shadow | baseline | 134 | 0 | 97.6 | 0.828 | 76.6 | 124.9 | 38.1 | 115.8 | 117.9 | 123.7 |
| pfss-shadow | default | 134 | 0 | 90.2 | 0.765 | 75.7 | 108.3 | 26.3 | 101.3 | 117.9 | 123.7 |
| pfss-shadow-2 | baseline | 134 | 0 | 98.1 | 0.833 | 77.3 | 125.1 | 39.0 | 115.7 | 117.9 | 123.7 |
| pfss-shadow-2 | default | 134 | 0 | 90.6 | 0.769 | 76.3 | 108.4 | 27.4 | 101.1 | 117.9 | 123.7 |
| pfss-shadow-3 | baseline | 134 | 0 | 97.4 | 0.826 | 77.0 | 123.8 | 38.7 | 114.2 | 117.9 | 123.7 |
| pfss-shadow-3 | default | 134 | 0 | 91.4 | 0.776 | 76.4 | 110.2 | 26.7 | 104.2 | 117.9 | 123.7 |
| submitted | baseline | 134 | 0 | 97.0 | 0.823 | 77.1 | 122.6 | 39.4 | 111.9 | 117.9 | 123.7 |
| submitted | bayes | 134 | 0 | 84.4 | 0.716 | 72.2 | 99.1 | 26.4 | 97.7 | 117.9 | 123.7 |
| submitted | default | 134 | 0 | 84.4 | 0.716 | 72.2 | 99.1 | 26.5 | 97.7 | 117.9 | 123.7 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 4.8 | 246.9 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 9.0 | 165.2 | 5.4 | 96.8% | — | — |
| bayes-option | default | 28 | 0 | 0 | 10.1 | 247.5 | 5.4 | 96.8% | — | — |
| benchlab | live | 28 | 0 | 0 | 35.0 | 78.0 | 2.5 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.7 | 165.2 | 5.5 | 93.6% | — | — |
| freeze | default | 28 | 0 | 0 | 9.7 | 247.6 | 5.5 | 93.6% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 7.3 | 247.0 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 7.7 | 247.5 | 5.4 | 94.2% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 7.0 | 247.0 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 8.1 | 165.3 | 5.4 | 98.4% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 10.1 | 247.7 | 5.4 | 98.4% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 7.3 | 247.1 | 5.4 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 9.4 | 165.6 | 5.4 | 92.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 10.0 | 247.6 | 5.4 | 94.5% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 4.8 | 246.9 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 8.5 | 166.2 | 5.4 | 97.8% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 9.6 | 247.6 | 5.4 | 97.8% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 4.8 | 246.9 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 8.7 | 247.6 | 5.4 | 98.4% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 5.2 | 247.0 | 5.4 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 247.0 | 5.4 | 97.1% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 4.3 | 246.7 | 5.4 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 247.2 | 5.4 | 97.1% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 6.0 | 246.8 | 5.4 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.5 | 247.5 | 5.4 | 97.1% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.1 | 246.9 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.4 | 165.2 | 5.4 | 97.8% | — | — |
| submitted | default | 28 | 0 | 0 | 7.8 | 165.8 | 5.4 | 97.8% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 156 | 1 | 0 | 7.2 | 246.9 | 5.5 | — | — | — |
| bayes-option | bayes | 156 | 1 | 0 | 7.5 | 165.2 | 5.5 | 98.0% | — | — |
| bayes-option | default | 156 | 1 | 0 | 10.0 | 247.5 | 5.5 | 98.0% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 146 | 0 | 0 | 42.0 | 157.0 | 3.0 | 99.6% | — | — |
| freeze | baseline | 155 | 1 | 0 | 6.9 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 155 | 1 | 0 | 7.5 | 165.3 | 5.5 | 97.7% | — | — |
| freeze | default | 155 | 1 | 0 | 9.8 | 247.9 | 5.5 | 97.7% | — | — |
| linear-v2 | baseline | 243 | 1 | 0 | 6.9 | 247.0 | 5.5 | — | — | — |
| linear-v2 | default | 243 | 1 | 0 | 7.2 | 247.5 | 5.5 | 97.0% | — | — |
| near-miss-a | baseline | 155 | 1 | 0 | 6.6 | 247.0 | 5.5 | — | — | — |
| near-miss-a | bayes | 155 | 1 | 0 | 7.4 | 165.3 | 5.5 | 98.3% | — | — |
| near-miss-a | default | 155 | 1 | 0 | 9.8 | 247.7 | 5.5 | 98.3% | — | — |
| near-miss-b | baseline | 155 | 1 | 0 | 6.8 | 247.1 | 5.5 | — | — | — |
| near-miss-b | bayes | 155 | 1 | 0 | 8.3 | 265.5 | 5.5 | 97.7% | — | — |
| near-miss-b | default | 155 | 1 | 0 | 9.9 | 247.8 | 5.5 | 98.4% | — | — |
| near-miss-c | baseline | 154 | 1 | 0 | 7.0 | 246.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 154 | 1 | 0 | 7.5 | 166.2 | 5.5 | 99.0% | — | — |
| near-miss-c | default | 154 | 1 | 0 | 9.9 | 247.6 | 5.5 | 99.0% | — | — |
| pfss-dhcs | baseline | 194 | 1 | 0 | 6.8 | 246.9 | 5.5 | — | — | — |
| pfss-dhcs | default | 194 | 1 | 0 | 9.9 | 247.7 | 5.5 | 99.3% | — | — |
| pfss-shadow | baseline | 196 | 1 | 0 | 6.9 | 247.0 | 5.5 | — | — | — |
| pfss-shadow | default | 196 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.8% | pfss ×195 | — |
| pfss-shadow-2 | baseline | 196 | 1 | 0 | 6.1 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 196 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.3% | pfss ×195 | — |
| pfss-shadow-3 | baseline | 196 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 196 | 1 | 0 | 9.9 | 247.7 | 5.5 | 96.7% | — | — |
| submitted | baseline | 147 | 0 | 0 | 6.6 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 147 | 0 | 0 | 7.3 | 165.2 | 5.5 | 98.9% | — | — |
| submitted | default | 147 | 0 | 0 | 7.7 | 165.8 | 5.5 | 98.9% | — | — |

## Schedule

Last cycle: 2026-12-26 06:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261220T060000Z | benchlab | live | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261220T060000Z | benchlab | live | differs from staging | max |live - staging| 41.76 km/s |
| 20261221T120000Z | benchlab | live | differs from staging | max |live - staging| 54.69 km/s |
| 20261222T000000Z | benchlab | live | differs from staging | max |live - staging| 74.64 km/s |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, SDO unreachable from runner: 38, vs staging: 25

