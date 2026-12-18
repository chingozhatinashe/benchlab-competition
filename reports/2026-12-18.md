# Staging report 2026-12-18

Generated 2026-12-18 09:59 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-18 08:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 112 | 1 | 70.6 | 0.748 | 68.8 | 73.8 | 42.6 | 76.5 | 94.3 | 97.3 |
| bayes-option | bayes | 112 | 1 | 75.5 | 0.801 | 68.9 | 84.0 | 23.9 | 83.5 | 94.3 | 97.3 |
| bayes-option | default | 112 | 1 | 75.8 | 0.804 | 69.1 | 84.4 | 23.7 | 83.3 | 94.3 | 97.3 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 102 | 0 | 73.5 | 0.771 | 69.8 | 78.4 | 27.4 | 80.0 | 95.2 | 99.6 |
| freeze | baseline | 111 | 1 | 70.7 | 0.750 | 69.7 | 73.2 | 43.7 | 76.0 | 94.2 | 97.4 |
| freeze | bayes | 111 | 1 | 76.1 | 0.808 | 69.8 | 84.3 | 25.0 | 84.4 | 94.2 | 97.4 |
| freeze | default | 111 | 1 | 76.5 | 0.812 | 70.0 | 84.8 | 24.6 | 84.7 | 94.2 | 97.4 |
| linear-v2 | baseline | 199 | 1 | 102.1 | 0.811 | 77.2 | 135.8 | 35.6 | 125.7 | 126.0 | 127.0 |
| linear-v2 | default | 199 | 1 | 92.1 | 0.731 | 73.5 | 116.5 | 25.2 | 118.8 | 126.0 | 127.0 |
| near-miss-a | baseline | 111 | 1 | 71.3 | 0.757 | 70.1 | 74.2 | 43.6 | 75.7 | 94.2 | 97.4 |
| near-miss-a | bayes | 111 | 1 | 77.0 | 0.817 | 70.4 | 85.3 | 25.0 | 84.6 | 94.2 | 97.4 |
| near-miss-a | default | 111 | 1 | 78.4 | 0.832 | 72.8 | 85.5 | 27.2 | 88.0 | 94.2 | 97.4 |
| near-miss-b | baseline | 111 | 1 | 71.9 | 0.763 | 71.1 | 74.2 | 44.7 | 77.2 | 94.2 | 97.4 |
| near-miss-b | bayes | 111 | 1 | 77.2 | 0.820 | 71.1 | 85.2 | 25.7 | 85.6 | 94.2 | 97.4 |
| near-miss-b | default | 111 | 1 | 73.2 | 0.777 | 68.8 | 79.0 | 27.4 | 79.6 | 94.2 | 97.4 |
| near-miss-c | baseline | 110 | 1 | 71.4 | 0.758 | 70.1 | 74.1 | 43.5 | 74.9 | 94.2 | 97.6 |
| near-miss-c | bayes | 110 | 1 | 72.5 | 0.769 | 68.2 | 78.2 | 27.1 | 77.6 | 94.2 | 97.6 |
| near-miss-c | default | 110 | 1 | 72.8 | 0.773 | 68.2 | 78.9 | 26.6 | 77.7 | 94.2 | 97.6 |
| pfss-dhcs | baseline | 150 | 1 | 71.5 | 0.793 | 71.6 | 72.3 | 44.2 | 78.6 | 90.2 | 100.4 |
| pfss-dhcs | default | 150 | 1 | 73.8 | 0.818 | 69.8 | 78.3 | 29.9 | 86.8 | 90.2 | 100.4 |
| pfss-shadow | baseline | 152 | 1 | 81.1 | 0.864 | 73.0 | 91.8 | 40.9 | 82.6 | 93.8 | 105.8 |
| pfss-shadow | default | 152 | 1 | 78.9 | 0.841 | 73.4 | 85.4 | 33.2 | 96.2 | 93.8 | 105.8 |
| pfss-shadow-2 | baseline | 152 | 1 | 81.5 | 0.868 | 73.6 | 91.8 | 41.6 | 82.2 | 93.8 | 105.8 |
| pfss-shadow-2 | default | 152 | 1 | 79.2 | 0.844 | 73.9 | 85.5 | 34.0 | 95.8 | 93.8 | 105.8 |
| pfss-shadow-3 | baseline | 152 | 1 | 81.4 | 0.867 | 73.3 | 91.9 | 41.1 | 82.7 | 93.8 | 105.8 |
| pfss-shadow-3 | default | 152 | 1 | 79.2 | 0.844 | 73.8 | 85.6 | 33.7 | 96.2 | 93.8 | 105.8 |
| submitted | baseline | 103 | 0 | 72.5 | 0.763 | 72.1 | 74.4 | 44.9 | 77.5 | 95.0 | 99.3 |
| submitted | bayes | 103 | 0 | 73.5 | 0.773 | 69.8 | 78.5 | 27.5 | 80.0 | 95.0 | 99.3 |
| submitted | default | 103 | 0 | 73.5 | 0.773 | 69.8 | 78.5 | 27.5 | 80.0 | 95.0 | 99.3 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 102 | 0 | 71.5 | 0.751 | 70.3 | 74.1 | 43.2 | 77.1 | 95.2 | 99.6 |
| bayes-option | bayes | 102 | 0 | 76.3 | 0.801 | 70.1 | 84.2 | 23.4 | 84.0 | 95.2 | 99.6 |
| bayes-option | default | 102 | 0 | 76.6 | 0.804 | 70.3 | 84.6 | 23.1 | 83.8 | 95.2 | 99.6 |
| benchlab | live | 102 | 0 | 73.5 | 0.771 | 69.8 | 78.4 | 27.4 | 80.0 | 95.2 | 99.6 |
| freeze | baseline | 102 | 0 | 71.5 | 0.751 | 71.0 | 73.5 | 44.2 | 76.5 | 95.2 | 99.6 |
| freeze | bayes | 102 | 0 | 76.9 | 0.807 | 70.9 | 84.5 | 24.1 | 84.8 | 95.2 | 99.6 |
| freeze | default | 102 | 0 | 77.2 | 0.811 | 71.1 | 85.0 | 23.8 | 85.1 | 95.2 | 99.6 |
| linear-v2 | baseline | 102 | 0 | 71.2 | 0.747 | 70.4 | 73.4 | 43.7 | 75.2 | 95.2 | 99.6 |
| linear-v2 | default | 102 | 0 | 81.5 | 0.856 | 73.2 | 91.9 | 27.0 | 92.1 | 95.2 | 99.6 |
| near-miss-a | baseline | 102 | 0 | 72.2 | 0.758 | 71.4 | 74.5 | 44.1 | 76.2 | 95.2 | 99.6 |
| near-miss-a | bayes | 102 | 0 | 77.7 | 0.816 | 71.5 | 85.6 | 24.1 | 85.0 | 95.2 | 99.6 |
| near-miss-a | default | 102 | 0 | 79.1 | 0.831 | 73.9 | 85.9 | 26.1 | 88.4 | 95.2 | 99.6 |
| near-miss-b | baseline | 102 | 0 | 72.8 | 0.764 | 72.5 | 74.5 | 45.2 | 77.8 | 95.2 | 99.6 |
| near-miss-b | bayes | 102 | 0 | 78.1 | 0.820 | 72.2 | 85.5 | 24.9 | 86.1 | 95.2 | 99.6 |
| near-miss-b | default | 102 | 0 | 73.9 | 0.776 | 69.8 | 79.4 | 26.7 | 79.9 | 95.2 | 99.6 |
| near-miss-c | baseline | 102 | 0 | 72.1 | 0.757 | 71.2 | 74.4 | 43.7 | 75.3 | 95.2 | 99.6 |
| near-miss-c | bayes | 102 | 0 | 73.0 | 0.767 | 68.9 | 78.5 | 26.2 | 77.6 | 95.2 | 99.6 |
| near-miss-c | default | 102 | 0 | 73.4 | 0.770 | 69.0 | 79.2 | 25.7 | 77.7 | 95.2 | 99.6 |
| pfss-dhcs | baseline | 102 | 0 | 72.6 | 0.763 | 72.3 | 74.5 | 45.0 | 77.6 | 95.2 | 99.6 |
| pfss-dhcs | default | 102 | 0 | 78.2 | 0.821 | 72.2 | 85.9 | 24.4 | 86.1 | 95.2 | 99.6 |
| pfss-shadow | baseline | 102 | 0 | 72.0 | 0.756 | 71.2 | 74.3 | 44.0 | 78.3 | 95.2 | 99.6 |
| pfss-shadow | default | 102 | 0 | 82.2 | 0.863 | 74.1 | 92.5 | 26.9 | 94.6 | 95.2 | 99.6 |
| pfss-shadow-2 | baseline | 102 | 0 | 72.6 | 0.762 | 72.2 | 74.4 | 45.0 | 77.5 | 95.2 | 99.6 |
| pfss-shadow-2 | default | 102 | 0 | 82.6 | 0.868 | 74.7 | 92.7 | 28.0 | 93.9 | 95.2 | 99.6 |
| pfss-shadow-3 | baseline | 102 | 0 | 72.5 | 0.761 | 71.7 | 74.8 | 44.2 | 78.5 | 95.2 | 99.6 |
| pfss-shadow-3 | default | 102 | 0 | 82.7 | 0.869 | 74.6 | 93.0 | 27.4 | 94.7 | 95.2 | 99.6 |
| submitted | baseline | 102 | 0 | 72.6 | 0.762 | 72.2 | 74.5 | 44.9 | 77.5 | 95.2 | 99.6 |
| submitted | bayes | 102 | 0 | 73.5 | 0.771 | 69.8 | 78.5 | 27.2 | 79.7 | 95.2 | 99.6 |
| submitted | default | 102 | 0 | 73.5 | 0.771 | 69.8 | 78.5 | 27.3 | 79.7 | 95.2 | 99.6 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 5.1 | 246.8 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 17.6 | 165.1 | 5.4 | 96.8% | — | — |
| bayes-option | default | 28 | 0 | 0 | 19.5 | 247.2 | 5.4 | 96.8% | — | — |
| benchlab | live | 27 | 0 | 0 | 56.0 | 157.0 | 3.6 | 100.0% | — | — |
| freeze | baseline | 28 | 0 | 0 | 5.0 | 247.1 | 5.4 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 17.3 | 165.1 | 5.4 | 96.8% | — | — |
| freeze | default | 28 | 0 | 0 | 15.1 | 247.6 | 5.4 | 96.8% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 5.2 | 246.9 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 8.0 | 247.4 | 5.4 | 91.3% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 5.8 | 246.8 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 27.1 | 165.1 | 5.4 | 95.2% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 26.6 | 247.6 | 5.4 | 95.2% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 7.2 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 20.4 | 265.5 | 5.5 | 98.4% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 26.6 | 247.4 | 5.5 | 98.9% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 6.7 | 246.7 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 14.8 | 165.1 | 5.4 | 98.9% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 14.2 | 247.4 | 5.4 | 98.9% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 4.8 | 246.8 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 19.4 | 247.6 | 5.4 | 98.4% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 5.2 | 9.2 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 43.0 | 149.5 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 7.6 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 247.5 | 5.5 | 91.3% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 7.8 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 41.4 | 247.7 | 5.5 | 82.6% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.4 | 246.9 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 13.3 | 165.0 | 5.4 | 97.8% | — | — |
| submitted | default | 28 | 0 | 0 | 22.2 | 165.8 | 5.4 | 97.8% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 124 | 1 | 0 | 7.4 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 124 | 1 | 0 | 7.2 | 165.1 | 5.5 | 98.2% | — | — |
| bayes-option | default | 124 | 1 | 0 | 9.9 | 247.5 | 5.5 | 98.2% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 114 | 0 | 0 | 44.0 | 157.0 | 3.0 | 99.7% | — | — |
| freeze | baseline | 123 | 1 | 0 | 6.7 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 123 | 1 | 0 | 7.3 | 165.1 | 5.5 | 98.9% | — | — |
| freeze | default | 123 | 1 | 0 | 9.8 | 247.6 | 5.5 | 98.9% | — | — |
| linear-v2 | baseline | 211 | 1 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| linear-v2 | default | 211 | 1 | 0 | 7.2 | 247.5 | 5.5 | 97.3% | — | — |
| near-miss-a | baseline | 123 | 1 | 0 | 6.3 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 123 | 1 | 0 | 7.2 | 165.1 | 5.5 | 98.5% | — | — |
| near-miss-a | default | 123 | 1 | 0 | 9.7 | 247.6 | 5.5 | 98.5% | — | — |
| near-miss-b | baseline | 123 | 1 | 0 | 6.7 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 123 | 1 | 0 | 7.9 | 265.5 | 5.5 | 99.3% | — | — |
| near-miss-b | default | 123 | 1 | 0 | 9.8 | 247.4 | 5.5 | 99.5% | — | — |
| near-miss-c | baseline | 122 | 1 | 0 | 7.3 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 122 | 1 | 0 | 7.4 | 165.2 | 5.5 | 99.2% | — | — |
| near-miss-c | default | 122 | 1 | 0 | 9.9 | 247.4 | 5.5 | 99.2% | — | — |
| pfss-dhcs | baseline | 162 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 162 | 1 | 0 | 10.1 | 247.6 | 5.5 | 99.7% | — | — |
| pfss-shadow | baseline | 164 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 164 | 1 | 0 | 42.8 | 247.4 | 5.5 | 99.0% | pfss ×163 | — |
| pfss-shadow-2 | baseline | 164 | 1 | 0 | 6.5 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 164 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.5% | pfss ×163 | — |
| pfss-shadow-3 | baseline | 164 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 164 | 1 | 0 | 9.9 | 247.7 | 5.5 | 96.5% | — | — |
| submitted | baseline | 115 | 0 | 0 | 6.6 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 115 | 0 | 0 | 7.3 | 165.0 | 5.5 | 99.2% | — | — |
| submitted | default | 115 | 0 | 0 | 7.7 | 165.8 | 5.5 | 99.2% | — | — |

## Schedule

Last cycle: 2026-12-18 06:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261211T120000Z | pfss-dhcs | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261212T120000Z | near-miss-b | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261212T120000Z | near-miss-b | default | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261215T000000Z | benchlab | live | no log | no run log 3:00:00 after the run |
| 20261217T120000Z | benchlab | live | differs from staging | max |live - staging| 34.92 km/s |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, SDO unreachable from runner: 32, vs staging: 26

