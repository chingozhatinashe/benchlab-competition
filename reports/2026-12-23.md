# Staging report 2026-12-23

Generated 2026-12-23 10:48 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-23 09:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 132 | 1 | 69.1 | 0.763 | 68.2 | 71.4 | 44.4 | 76.0 | 90.6 | 93.3 |
| bayes-option | bayes | 132 | 1 | 73.7 | 0.814 | 67.6 | 81.6 | 25.9 | 82.7 | 90.6 | 93.3 |
| bayes-option | default | 132 | 1 | 74.0 | 0.817 | 67.9 | 81.9 | 25.7 | 82.5 | 90.6 | 93.3 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 122 | 0 | 73.0 | 0.789 | 69.6 | 77.7 | 29.9 | 80.0 | 92.4 | 95.5 |
| freeze | baseline | 131 | 1 | 69.3 | 0.766 | 69.2 | 70.9 | 45.6 | 75.8 | 90.5 | 93.4 |
| freeze | bayes | 131 | 1 | 74.3 | 0.821 | 68.4 | 81.8 | 27.1 | 83.6 | 90.5 | 93.4 |
| freeze | default | 131 | 1 | 74.6 | 0.825 | 68.7 | 82.2 | 26.9 | 83.8 | 90.5 | 93.4 |
| linear-v2 | baseline | 219 | 1 | 101.0 | 0.820 | 76.2 | 134.6 | 37.5 | 125.0 | 123.3 | 123.9 |
| linear-v2 | default | 219 | 1 | 91.4 | 0.742 | 72.8 | 115.9 | 27.2 | 118.3 | 123.3 | 123.9 |
| near-miss-a | baseline | 131 | 1 | 70.0 | 0.774 | 69.7 | 71.9 | 45.7 | 75.7 | 90.5 | 93.4 |
| near-miss-a | bayes | 131 | 1 | 75.0 | 0.829 | 68.9 | 82.9 | 27.2 | 83.7 | 90.5 | 93.4 |
| near-miss-a | default | 131 | 1 | 76.6 | 0.847 | 71.6 | 83.2 | 29.5 | 86.8 | 90.5 | 93.4 |
| near-miss-b | baseline | 131 | 1 | 70.2 | 0.776 | 70.1 | 71.8 | 46.2 | 76.6 | 90.5 | 93.4 |
| near-miss-b | bayes | 131 | 1 | 75.2 | 0.832 | 69.4 | 82.7 | 27.6 | 84.5 | 90.5 | 93.4 |
| near-miss-b | default | 131 | 1 | 72.2 | 0.798 | 69.0 | 76.9 | 30.1 | 79.3 | 90.5 | 93.4 |
| near-miss-c | baseline | 130 | 1 | 69.8 | 0.772 | 69.3 | 71.8 | 45.1 | 74.6 | 90.5 | 93.5 |
| near-miss-c | bayes | 130 | 1 | 71.6 | 0.791 | 68.3 | 76.2 | 29.7 | 77.4 | 90.5 | 93.5 |
| near-miss-c | default | 130 | 1 | 72.0 | 0.796 | 68.6 | 76.9 | 29.5 | 77.6 | 90.5 | 93.5 |
| pfss-dhcs | baseline | 170 | 1 | 70.9 | 0.805 | 70.8 | 72.0 | 45.6 | 78.6 | 88.1 | 97.6 |
| pfss-dhcs | default | 170 | 1 | 73.0 | 0.829 | 68.8 | 77.9 | 31.0 | 86.4 | 88.1 | 97.6 |
| pfss-shadow | baseline | 172 | 1 | 80.3 | 0.876 | 71.9 | 91.3 | 42.6 | 82.5 | 91.6 | 102.9 |
| pfss-shadow | default | 172 | 1 | 78.2 | 0.853 | 72.4 | 85.0 | 34.7 | 95.6 | 91.6 | 102.9 |
| pfss-shadow-2 | baseline | 172 | 1 | 80.7 | 0.880 | 72.6 | 91.3 | 43.4 | 82.2 | 91.6 | 102.9 |
| pfss-shadow-2 | default | 172 | 1 | 78.5 | 0.857 | 73.0 | 85.0 | 35.5 | 95.3 | 91.6 | 102.9 |
| pfss-shadow-3 | baseline | 172 | 1 | 80.7 | 0.881 | 72.5 | 91.5 | 43.0 | 83.0 | 91.6 | 102.9 |
| pfss-shadow-3 | default | 172 | 1 | 78.5 | 0.857 | 72.8 | 85.2 | 35.1 | 95.7 | 91.6 | 102.9 |
| submitted | baseline | 123 | 0 | 71.4 | 0.774 | 71.0 | 73.5 | 46.4 | 77.3 | 92.3 | 95.2 |
| submitted | bayes | 123 | 0 | 73.0 | 0.791 | 69.7 | 77.8 | 30.1 | 80.2 | 92.3 | 95.2 |
| submitted | default | 123 | 0 | 73.1 | 0.792 | 69.7 | 77.8 | 30.1 | 80.2 | 92.3 | 95.2 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 122 | 0 | 70.6 | 0.763 | 69.4 | 73.2 | 44.9 | 77.0 | 92.4 | 95.5 |
| bayes-option | bayes | 122 | 0 | 75.1 | 0.813 | 68.6 | 83.5 | 25.6 | 83.5 | 92.4 | 95.5 |
| bayes-option | default | 122 | 0 | 75.4 | 0.816 | 68.9 | 83.9 | 25.4 | 83.4 | 92.4 | 95.5 |
| benchlab | live | 122 | 0 | 73.0 | 0.789 | 69.6 | 77.7 | 29.9 | 80.0 | 92.4 | 95.5 |
| freeze | baseline | 122 | 0 | 70.7 | 0.764 | 70.2 | 72.6 | 46.1 | 76.6 | 92.4 | 95.5 |
| freeze | bayes | 122 | 0 | 75.6 | 0.818 | 69.3 | 83.7 | 26.5 | 84.3 | 92.4 | 95.5 |
| freeze | default | 122 | 0 | 76.0 | 0.822 | 69.6 | 84.2 | 26.3 | 84.6 | 92.4 | 95.5 |
| linear-v2 | baseline | 122 | 0 | 70.3 | 0.761 | 69.7 | 72.5 | 45.5 | 75.4 | 92.4 | 95.5 |
| linear-v2 | default | 122 | 0 | 80.4 | 0.870 | 72.0 | 91.1 | 29.9 | 91.9 | 92.4 | 95.5 |
| near-miss-a | baseline | 122 | 0 | 71.4 | 0.772 | 70.8 | 73.6 | 46.2 | 76.5 | 92.4 | 95.5 |
| near-miss-a | bayes | 122 | 0 | 76.4 | 0.826 | 69.8 | 84.7 | 26.6 | 84.4 | 92.4 | 95.5 |
| near-miss-a | default | 122 | 0 | 77.9 | 0.843 | 72.4 | 85.0 | 28.6 | 87.5 | 92.4 | 95.5 |
| near-miss-b | baseline | 122 | 0 | 71.6 | 0.774 | 71.2 | 73.5 | 46.7 | 77.4 | 92.4 | 95.5 |
| near-miss-b | bayes | 122 | 0 | 76.6 | 0.829 | 70.3 | 84.6 | 27.0 | 85.3 | 92.4 | 95.5 |
| near-miss-b | default | 122 | 0 | 73.5 | 0.796 | 69.9 | 78.7 | 29.6 | 80.1 | 92.4 | 95.5 |
| near-miss-c | baseline | 122 | 0 | 71.1 | 0.769 | 70.2 | 73.5 | 45.4 | 75.3 | 92.4 | 95.5 |
| near-miss-c | bayes | 122 | 0 | 72.7 | 0.787 | 69.0 | 77.9 | 29.1 | 78.1 | 92.4 | 95.5 |
| near-miss-c | default | 122 | 0 | 73.2 | 0.792 | 69.3 | 78.6 | 28.7 | 78.2 | 92.4 | 95.5 |
| pfss-dhcs | baseline | 122 | 0 | 71.5 | 0.773 | 71.0 | 73.5 | 46.5 | 77.3 | 92.4 | 95.5 |
| pfss-dhcs | default | 122 | 0 | 76.8 | 0.831 | 70.5 | 85.0 | 26.6 | 85.4 | 92.4 | 95.5 |
| pfss-shadow | baseline | 122 | 0 | 70.9 | 0.767 | 70.0 | 73.3 | 45.4 | 77.9 | 92.4 | 95.5 |
| pfss-shadow | default | 122 | 0 | 80.9 | 0.876 | 72.6 | 91.6 | 29.7 | 93.9 | 92.4 | 95.5 |
| pfss-shadow-2 | baseline | 122 | 0 | 71.5 | 0.773 | 71.0 | 73.5 | 46.5 | 77.3 | 92.4 | 95.5 |
| pfss-shadow-2 | default | 122 | 0 | 81.4 | 0.881 | 73.3 | 91.7 | 30.8 | 93.4 | 92.4 | 95.5 |
| pfss-shadow-3 | baseline | 122 | 0 | 71.6 | 0.774 | 70.8 | 73.9 | 46.0 | 78.6 | 92.4 | 95.5 |
| pfss-shadow-3 | default | 122 | 0 | 81.4 | 0.881 | 73.1 | 92.1 | 30.2 | 94.2 | 92.4 | 95.5 |
| submitted | baseline | 122 | 0 | 71.5 | 0.774 | 71.1 | 73.5 | 46.5 | 77.4 | 92.4 | 95.5 |
| submitted | bayes | 122 | 0 | 73.0 | 0.790 | 69.6 | 77.8 | 29.9 | 79.9 | 92.4 | 95.5 |
| submitted | default | 122 | 0 | 73.0 | 0.790 | 69.7 | 77.8 | 29.9 | 79.9 | 92.4 | 95.5 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 4.4 | 246.9 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 9.9 | 165.2 | 5.4 | 95.2% | — | — |
| bayes-option | default | 28 | 0 | 0 | 10.8 | 247.5 | 5.4 | 95.2% | — | — |
| benchlab | live | 28 | 0 | 0 | 47.0 | 103.0 | 2.8 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 5.2 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 8.8 | 165.3 | 5.5 | 92.0% | — | — |
| freeze | default | 28 | 0 | 0 | 10.4 | 247.9 | 5.5 | 92.0% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 7.2 | 247.0 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 8.8 | 247.5 | 5.5 | 91.3% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 5.0 | 247.0 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 8.6 | 165.3 | 5.4 | 93.6% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 10.6 | 247.7 | 5.4 | 93.6% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 5.0 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 11.3 | 165.3 | 5.5 | 92.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 17.9 | 247.8 | 5.5 | 94.5% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 5.5 | 246.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 9.8 | 166.2 | 5.5 | 96.7% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 11.1 | 247.6 | 5.5 | 96.7% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 4.9 | 246.9 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.6 | 247.7 | 5.4 | 96.8% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 5.5 | 247.0 | 5.4 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.9 | 247.0 | 5.4 | 97.1% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 5.0 | 246.7 | 5.4 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 47.0 | 247.2 | 5.4 | 97.1% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 10.4 | 247.5 | 5.5 | 94.2% | — | — |
| submitted | baseline | 28 | 0 | 0 | 5.8 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.8 | 165.2 | 5.5 | 96.7% | — | — |
| submitted | default | 28 | 0 | 0 | 8.1 | 165.8 | 5.5 | 96.7% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 144 | 1 | 0 | 7.1 | 246.9 | 5.5 | — | — | — |
| bayes-option | bayes | 144 | 1 | 0 | 7.4 | 165.2 | 5.5 | 97.8% | — | — |
| bayes-option | default | 144 | 1 | 0 | 10.0 | 247.5 | 5.5 | 97.8% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 134 | 0 | 0 | 43.0 | 157.0 | 3.0 | 99.5% | — | — |
| freeze | baseline | 143 | 1 | 0 | 6.5 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 143 | 1 | 0 | 7.5 | 165.3 | 5.5 | 98.1% | — | — |
| freeze | default | 143 | 1 | 0 | 9.8 | 247.9 | 5.5 | 98.1% | — | — |
| linear-v2 | baseline | 231 | 1 | 0 | 6.9 | 247.0 | 5.5 | — | — | — |
| linear-v2 | default | 231 | 1 | 0 | 7.3 | 247.5 | 5.5 | 96.8% | — | — |
| near-miss-a | baseline | 143 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| near-miss-a | bayes | 143 | 1 | 0 | 7.3 | 165.3 | 5.5 | 98.1% | — | — |
| near-miss-a | default | 143 | 1 | 0 | 9.7 | 247.7 | 5.5 | 98.1% | — | — |
| near-miss-b | baseline | 143 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 143 | 1 | 0 | 8.3 | 265.5 | 5.5 | 97.8% | — | — |
| near-miss-b | default | 143 | 1 | 0 | 9.8 | 247.8 | 5.5 | 98.5% | — | — |
| near-miss-c | baseline | 142 | 1 | 0 | 7.1 | 246.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 142 | 1 | 0 | 7.5 | 166.2 | 5.5 | 98.9% | — | — |
| near-miss-c | default | 142 | 1 | 0 | 9.9 | 247.6 | 5.5 | 98.9% | — | — |
| pfss-dhcs | baseline | 182 | 1 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| pfss-dhcs | default | 182 | 1 | 0 | 10.0 | 247.7 | 5.5 | 99.3% | — | — |
| pfss-shadow | baseline | 184 | 1 | 0 | 7.0 | 247.0 | 5.5 | — | — | — |
| pfss-shadow | default | 184 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.7% | pfss ×183 | — |
| pfss-shadow-2 | baseline | 184 | 1 | 0 | 6.2 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 184 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.2% | pfss ×183 | — |
| pfss-shadow-3 | baseline | 184 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 184 | 1 | 0 | 10.0 | 247.7 | 5.5 | 96.4% | — | — |
| submitted | baseline | 135 | 0 | 0 | 6.6 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 135 | 0 | 0 | 7.4 | 165.2 | 5.5 | 98.9% | — | — |
| submitted | default | 135 | 0 | 0 | 7.8 | 165.8 | 5.5 | 98.9% | — | — |

## Schedule

Last cycle: 2026-12-23 06:00 UTC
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

source not ok: 56, SDO unreachable from runner: 55, vs staging: 24

