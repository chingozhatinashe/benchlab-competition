# Staging report 2026-12-20

Generated 2026-12-20 09:42 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-20 08:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 120 | 1 | 70.4 | 0.759 | 69.3 | 72.9 | 44.7 | 77.2 | 92.7 | 95.3 |
| bayes-option | bayes | 120 | 1 | 75.3 | 0.812 | 69.2 | 83.1 | 27.1 | 84.1 | 92.7 | 95.3 |
| bayes-option | default | 120 | 1 | 75.6 | 0.815 | 69.4 | 83.5 | 26.9 | 83.9 | 92.7 | 95.3 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 110 | 0 | 74.5 | 0.790 | 71.6 | 78.8 | 31.8 | 82.1 | 94.3 | 97.7 |
| freeze | baseline | 119 | 1 | 70.5 | 0.760 | 70.2 | 72.3 | 45.7 | 76.7 | 92.7 | 95.4 |
| freeze | bayes | 119 | 1 | 75.9 | 0.819 | 70.0 | 83.4 | 28.1 | 85.0 | 92.7 | 95.4 |
| freeze | default | 119 | 1 | 76.2 | 0.822 | 70.3 | 83.8 | 27.9 | 85.2 | 92.7 | 95.4 |
| linear-v2 | baseline | 207 | 1 | 102.0 | 0.817 | 77.2 | 135.4 | 37.3 | 126.2 | 125.0 | 125.6 |
| linear-v2 | default | 207 | 1 | 92.3 | 0.739 | 73.9 | 116.4 | 27.5 | 119.5 | 125.0 | 125.6 |
| near-miss-a | baseline | 119 | 1 | 71.1 | 0.767 | 70.5 | 73.2 | 45.6 | 76.5 | 92.7 | 95.4 |
| near-miss-a | bayes | 119 | 1 | 76.6 | 0.827 | 70.5 | 84.4 | 28.0 | 85.1 | 92.7 | 95.4 |
| near-miss-a | default | 119 | 1 | 78.3 | 0.845 | 73.4 | 84.7 | 30.7 | 88.6 | 92.7 | 95.4 |
| near-miss-b | baseline | 119 | 1 | 71.5 | 0.771 | 71.3 | 73.2 | 46.5 | 77.7 | 92.7 | 95.4 |
| near-miss-b | bayes | 119 | 1 | 76.9 | 0.830 | 71.2 | 84.3 | 28.7 | 86.1 | 92.7 | 95.4 |
| near-miss-b | default | 119 | 1 | 73.9 | 0.797 | 70.7 | 78.4 | 31.7 | 81.2 | 92.7 | 95.4 |
| near-miss-c | baseline | 118 | 1 | 71.0 | 0.766 | 70.4 | 73.2 | 45.4 | 75.6 | 92.7 | 95.6 |
| near-miss-c | bayes | 118 | 1 | 73.1 | 0.789 | 70.0 | 77.6 | 31.3 | 79.3 | 92.7 | 95.6 |
| near-miss-c | default | 118 | 1 | 73.6 | 0.794 | 70.2 | 78.4 | 31.0 | 79.5 | 92.7 | 95.6 |
| pfss-dhcs | baseline | 158 | 1 | 71.5 | 0.800 | 71.7 | 72.2 | 45.8 | 79.1 | 89.4 | 99.1 |
| pfss-dhcs | default | 158 | 1 | 73.9 | 0.827 | 70.0 | 78.3 | 32.2 | 87.2 | 89.4 | 99.1 |
| pfss-shadow | baseline | 160 | 1 | 80.9 | 0.870 | 73.0 | 91.4 | 42.6 | 83.1 | 92.9 | 104.4 |
| pfss-shadow | default | 160 | 1 | 79.1 | 0.851 | 73.7 | 85.3 | 35.6 | 96.7 | 92.9 | 104.4 |
| pfss-shadow-2 | baseline | 160 | 1 | 81.2 | 0.874 | 73.6 | 91.3 | 43.3 | 82.7 | 92.9 | 104.4 |
| pfss-shadow-2 | default | 160 | 1 | 79.3 | 0.854 | 74.2 | 85.4 | 36.4 | 96.3 | 92.9 | 104.4 |
| pfss-shadow-3 | baseline | 160 | 1 | 81.3 | 0.875 | 73.6 | 91.5 | 43.1 | 83.6 | 92.9 | 104.4 |
| pfss-shadow-3 | default | 160 | 1 | 79.4 | 0.854 | 74.2 | 85.5 | 36.1 | 96.9 | 92.9 | 104.4 |
| submitted | baseline | 111 | 0 | 72.6 | 0.771 | 72.3 | 74.6 | 46.9 | 78.5 | 94.2 | 97.4 |
| submitted | bayes | 111 | 0 | 74.5 | 0.791 | 71.5 | 78.9 | 31.8 | 82.1 | 94.2 | 97.4 |
| submitted | default | 111 | 0 | 74.5 | 0.791 | 71.6 | 78.9 | 31.9 | 82.1 | 94.2 | 97.4 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 110 | 0 | 71.7 | 0.760 | 70.7 | 74.3 | 45.4 | 78.2 | 94.3 | 97.7 |
| bayes-option | bayes | 110 | 0 | 76.5 | 0.811 | 70.4 | 84.4 | 26.8 | 85.0 | 94.3 | 97.7 |
| bayes-option | default | 110 | 0 | 76.8 | 0.814 | 70.6 | 84.9 | 26.6 | 84.8 | 94.3 | 97.7 |
| benchlab | live | 110 | 0 | 74.5 | 0.790 | 71.6 | 78.8 | 31.8 | 82.1 | 94.3 | 97.7 |
| freeze | baseline | 110 | 0 | 71.7 | 0.760 | 71.4 | 73.7 | 46.3 | 77.5 | 94.3 | 97.7 |
| freeze | bayes | 110 | 0 | 77.0 | 0.817 | 71.1 | 84.7 | 27.6 | 85.7 | 94.3 | 97.7 |
| freeze | default | 110 | 0 | 77.4 | 0.820 | 71.3 | 85.2 | 27.3 | 86.0 | 94.3 | 97.7 |
| linear-v2 | baseline | 110 | 0 | 71.5 | 0.758 | 71.1 | 73.6 | 46.0 | 76.5 | 94.3 | 97.7 |
| linear-v2 | default | 110 | 0 | 82.0 | 0.869 | 73.9 | 92.3 | 30.8 | 93.6 | 94.3 | 97.7 |
| near-miss-a | baseline | 110 | 0 | 72.4 | 0.767 | 71.7 | 74.6 | 46.1 | 77.3 | 94.3 | 97.7 |
| near-miss-a | bayes | 110 | 0 | 77.8 | 0.825 | 71.6 | 85.8 | 27.5 | 85.8 | 94.3 | 97.7 |
| near-miss-a | default | 110 | 0 | 79.5 | 0.842 | 74.4 | 86.1 | 29.9 | 89.3 | 94.3 | 97.7 |
| near-miss-b | baseline | 110 | 0 | 72.8 | 0.772 | 72.6 | 74.6 | 47.1 | 78.6 | 94.3 | 97.7 |
| near-miss-b | bayes | 110 | 0 | 78.1 | 0.828 | 72.3 | 85.7 | 28.2 | 86.8 | 94.3 | 97.7 |
| near-miss-b | default | 110 | 0 | 75.1 | 0.796 | 71.8 | 79.8 | 31.3 | 82.0 | 94.3 | 97.7 |
| near-miss-c | baseline | 110 | 0 | 72.2 | 0.765 | 71.4 | 74.6 | 45.7 | 76.3 | 94.3 | 97.7 |
| near-miss-c | bayes | 110 | 0 | 74.2 | 0.786 | 70.8 | 78.9 | 30.7 | 79.8 | 94.3 | 97.7 |
| near-miss-c | default | 110 | 0 | 74.6 | 0.791 | 71.0 | 79.7 | 30.3 | 80.0 | 94.3 | 97.7 |
| pfss-dhcs | baseline | 110 | 0 | 72.7 | 0.770 | 72.4 | 74.6 | 46.9 | 78.4 | 94.3 | 97.7 |
| pfss-dhcs | default | 110 | 0 | 78.3 | 0.830 | 72.3 | 86.1 | 27.8 | 86.9 | 94.3 | 97.7 |
| pfss-shadow | baseline | 110 | 0 | 72.1 | 0.764 | 71.4 | 74.4 | 45.9 | 79.1 | 94.3 | 97.7 |
| pfss-shadow | default | 110 | 0 | 82.6 | 0.875 | 74.5 | 92.9 | 30.5 | 95.7 | 94.3 | 97.7 |
| pfss-shadow-2 | baseline | 110 | 0 | 72.6 | 0.769 | 72.3 | 74.5 | 46.9 | 78.3 | 94.3 | 97.7 |
| pfss-shadow-2 | default | 110 | 0 | 82.9 | 0.879 | 75.1 | 93.0 | 31.6 | 95.0 | 94.3 | 97.7 |
| pfss-shadow-3 | baseline | 110 | 0 | 72.8 | 0.772 | 72.3 | 75.0 | 46.6 | 79.9 | 94.3 | 97.7 |
| pfss-shadow-3 | default | 110 | 0 | 83.1 | 0.881 | 75.1 | 93.4 | 31.1 | 95.9 | 94.3 | 97.7 |
| submitted | baseline | 110 | 0 | 72.7 | 0.771 | 72.4 | 74.6 | 46.9 | 78.5 | 94.3 | 97.7 |
| submitted | bayes | 110 | 0 | 74.5 | 0.790 | 71.5 | 78.9 | 31.6 | 81.8 | 94.3 | 97.7 |
| submitted | default | 110 | 0 | 74.5 | 0.790 | 71.6 | 78.9 | 31.7 | 81.8 | 94.3 | 97.7 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 4.6 | 246.8 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 26.8 | 165.1 | 5.4 | 96.8% | — | — |
| bayes-option | default | 28 | 0 | 0 | 27.8 | 247.2 | 5.4 | 96.8% | — | — |
| benchlab | live | 27 | 0 | 0 | 65.0 | 157.0 | 3.7 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 5.0 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 26.6 | 165.3 | 5.5 | 95.2% | — | — |
| freeze | default | 28 | 0 | 0 | 21.6 | 247.9 | 5.5 | 95.2% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 4.8 | 246.9 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 17.1 | 247.4 | 5.4 | 91.3% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 5.3 | 246.9 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 28.6 | 165.2 | 5.4 | 93.6% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 30.7 | 247.6 | 5.4 | 93.6% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.6 | 246.9 | 5.4 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 23.4 | 265.5 | 5.4 | 98.4% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 28.4 | 247.8 | 5.4 | 98.9% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 6.3 | 246.7 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 23.8 | 165.1 | 5.4 | 98.9% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 21.0 | 247.4 | 5.4 | 98.9% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 4.7 | 246.8 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 21.9 | 247.7 | 5.4 | 98.4% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 5.2 | 13.7 | 5.4 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.9 | 149.5 | 5.4 | 100.0% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 7.3 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 247.2 | 5.5 | 94.2% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 7.8 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 41.4 | 247.7 | 5.5 | 82.6% | — | — |
| submitted | baseline | 28 | 0 | 0 | 4.8 | 246.9 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 19.7 | 165.0 | 5.4 | 97.8% | — | — |
| submitted | default | 28 | 0 | 0 | 33.9 | 165.8 | 5.4 | 97.8% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 132 | 1 | 0 | 7.4 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 132 | 1 | 0 | 7.3 | 165.1 | 5.5 | 98.3% | — | — |
| bayes-option | default | 132 | 1 | 0 | 9.9 | 247.5 | 5.5 | 98.3% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 122 | 0 | 0 | 45.0 | 157.0 | 3.0 | 99.5% | — | — |
| freeze | baseline | 131 | 1 | 0 | 6.5 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 131 | 1 | 0 | 7.4 | 165.3 | 5.5 | 98.6% | — | — |
| freeze | default | 131 | 1 | 0 | 9.8 | 247.9 | 5.5 | 98.6% | — | — |
| linear-v2 | baseline | 219 | 1 | 0 | 6.8 | 246.9 | 5.5 | — | — | — |
| linear-v2 | default | 219 | 1 | 0 | 7.2 | 247.5 | 5.5 | 97.4% | — | — |
| near-miss-a | baseline | 131 | 1 | 0 | 6.2 | 246.9 | 5.5 | — | — | — |
| near-miss-a | bayes | 131 | 1 | 0 | 7.2 | 165.2 | 5.5 | 98.3% | — | — |
| near-miss-a | default | 131 | 1 | 0 | 9.8 | 247.6 | 5.5 | 98.3% | — | — |
| near-miss-b | baseline | 131 | 1 | 0 | 6.7 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 131 | 1 | 0 | 8.2 | 265.5 | 5.5 | 99.0% | — | — |
| near-miss-b | default | 131 | 1 | 0 | 9.8 | 247.8 | 5.5 | 99.3% | — | — |
| near-miss-c | baseline | 130 | 1 | 0 | 7.3 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 130 | 1 | 0 | 7.4 | 165.2 | 5.5 | 99.3% | — | — |
| near-miss-c | default | 130 | 1 | 0 | 9.9 | 247.4 | 5.5 | 99.3% | — | — |
| pfss-dhcs | baseline | 170 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 170 | 1 | 0 | 10.0 | 247.7 | 5.5 | 99.5% | — | — |
| pfss-shadow | baseline | 172 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 172 | 1 | 0 | 42.8 | 247.4 | 5.5 | 99.0% | pfss ×171 | — |
| pfss-shadow-2 | baseline | 172 | 1 | 0 | 6.5 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 172 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.1% | pfss ×171 | — |
| pfss-shadow-3 | baseline | 172 | 1 | 0 | 6.0 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 172 | 1 | 0 | 10.0 | 247.7 | 5.5 | 96.7% | — | — |
| submitted | baseline | 123 | 0 | 0 | 6.5 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 123 | 0 | 0 | 7.3 | 165.0 | 5.5 | 99.2% | — | — |
| submitted | default | 123 | 0 | 0 | 7.7 | 165.8 | 5.5 | 99.2% | — | — |

## Schedule

Last cycle: 2026-12-20 06:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261215T000000Z | benchlab | live | no log | no run log 3:00:00 after the run |
| 20261217T120000Z | benchlab | live | differs from staging | max |live - staging| 34.92 km/s |
| 20261220T060000Z | benchlab | live | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261220T060000Z | benchlab | live | differs from staging | max |live - staging| 41.76 km/s |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, SDO unreachable from runner: 38, vs staging: 25

