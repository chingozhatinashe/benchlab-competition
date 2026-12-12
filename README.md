# Staging report 2026-12-12

Generated 2026-12-12 18:52 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-12 17:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 89 | 1 | 74.7 | 0.756 | 74.4 | 76.3 | 47.4 | 80.5 | 98.8 | 104.0 |
| bayes-option | bayes | 89 | 1 | 79.0 | 0.800 | 73.5 | 86.0 | 28.8 | 87.0 | 98.8 | 104.0 |
| bayes-option | default | 89 | 1 | 79.1 | 0.801 | 73.5 | 86.3 | 28.6 | 86.5 | 98.8 | 104.0 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 80 | 0 | 77.0 | 0.767 | 74.2 | 80.8 | 32.5 | 82.4 | 100.3 | 107.1 |
| freeze | baseline | 88 | 1 | 75.1 | 0.760 | 75.6 | 75.9 | 48.9 | 80.4 | 98.8 | 104.3 |
| freeze | bayes | 88 | 1 | 79.8 | 0.808 | 74.6 | 86.5 | 30.1 | 88.1 | 98.8 | 104.3 |
| freeze | default | 88 | 1 | 80.0 | 0.810 | 74.7 | 86.8 | 29.9 | 88.1 | 98.8 | 104.3 |
| linear-v2 | baseline | 176 | 1 | 104.9 | 0.810 | 81.0 | 136.3 | 37.1 | 129.0 | 129.5 | 130.9 |
| linear-v2 | default | 176 | 1 | 94.1 | 0.727 | 76.4 | 117.1 | 27.0 | 121.4 | 129.5 | 130.9 |
| near-miss-a | baseline | 88 | 1 | 75.8 | 0.768 | 76.1 | 76.9 | 48.8 | 80.1 | 98.8 | 104.3 |
| near-miss-a | bayes | 88 | 1 | 80.8 | 0.818 | 75.4 | 87.6 | 30.1 | 88.3 | 98.8 | 104.3 |
| near-miss-a | default | 88 | 1 | 82.2 | 0.832 | 77.9 | 87.8 | 32.9 | 91.6 | 98.8 | 104.3 |
| near-miss-b | baseline | 88 | 1 | 76.4 | 0.773 | 77.1 | 77.0 | 49.9 | 81.8 | 98.8 | 104.3 |
| near-miss-b | bayes | 88 | 1 | 81.1 | 0.821 | 76.1 | 87.5 | 31.0 | 89.6 | 98.8 | 104.3 |
| near-miss-b | default | 88 | 1 | 76.0 | 0.769 | 72.4 | 80.8 | 31.7 | 81.0 | 98.8 | 104.3 |
| near-miss-c | baseline | 87 | 1 | 75.9 | 0.767 | 76.1 | 77.0 | 48.6 | 79.2 | 98.9 | 104.6 |
| near-miss-c | bayes | 87 | 1 | 75.4 | 0.763 | 71.8 | 80.1 | 31.4 | 78.9 | 98.9 | 104.6 |
| near-miss-c | default | 87 | 1 | 75.6 | 0.764 | 71.7 | 80.7 | 30.8 | 78.6 | 98.9 | 104.6 |
| pfss-dhcs | baseline | 127 | 1 | 74.5 | 0.793 | 76.0 | 73.9 | 47.8 | 81.7 | 94.0 | 105.0 |
| pfss-dhcs | default | 127 | 1 | 76.2 | 0.811 | 73.2 | 79.7 | 34.5 | 89.2 | 94.0 | 105.0 |
| pfss-shadow | baseline | 129 | 1 | 84.1 | 0.863 | 77.6 | 92.7 | 43.9 | 85.7 | 97.5 | 110.2 |
| pfss-shadow | default | 129 | 1 | 81.8 | 0.839 | 77.4 | 86.9 | 37.2 | 99.6 | 97.5 | 110.2 |
| pfss-shadow-2 | baseline | 129 | 1 | 84.5 | 0.867 | 78.3 | 92.7 | 44.6 | 85.2 | 97.5 | 110.2 |
| pfss-shadow-2 | default | 129 | 1 | 82.1 | 0.842 | 78.0 | 86.9 | 37.8 | 99.3 | 97.5 | 110.2 |
| pfss-shadow-3 | baseline | 129 | 1 | 84.4 | 0.866 | 77.9 | 92.9 | 44.1 | 85.7 | 97.5 | 110.2 |
| pfss-shadow-3 | default | 129 | 1 | 82.0 | 0.841 | 77.7 | 87.0 | 37.5 | 99.5 | 97.5 | 110.2 |
| submitted | baseline | 80 | 0 | 77.6 | 0.774 | 78.9 | 77.8 | 50.9 | 82.6 | 100.3 | 107.1 |
| submitted | bayes | 80 | 0 | 77.0 | 0.767 | 74.1 | 80.9 | 32.3 | 82.0 | 100.3 | 107.1 |
| submitted | default | 80 | 0 | 77.0 | 0.767 | 74.1 | 80.9 | 32.3 | 82.0 | 100.3 | 107.1 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 80 | 0 | 76.2 | 0.759 | 76.5 | 77.1 | 48.6 | 81.7 | 100.3 | 107.1 |
| bayes-option | bayes | 80 | 0 | 80.4 | 0.801 | 75.3 | 86.8 | 28.8 | 88.2 | 100.3 | 107.1 |
| bayes-option | default | 80 | 0 | 80.5 | 0.803 | 75.4 | 87.1 | 28.6 | 87.8 | 100.3 | 107.1 |
| benchlab | live | 80 | 0 | 77.0 | 0.767 | 74.2 | 80.8 | 32.5 | 82.4 | 100.3 | 107.1 |
| freeze | baseline | 80 | 0 | 76.4 | 0.762 | 77.4 | 76.7 | 49.9 | 81.4 | 100.3 | 107.1 |
| freeze | bayes | 80 | 0 | 81.1 | 0.808 | 76.2 | 87.2 | 29.8 | 89.1 | 100.3 | 107.1 |
| freeze | default | 80 | 0 | 81.3 | 0.810 | 76.3 | 87.6 | 29.5 | 89.2 | 100.3 | 107.1 |
| linear-v2 | baseline | 80 | 0 | 75.9 | 0.757 | 76.7 | 76.4 | 49.2 | 79.7 | 100.3 | 107.1 |
| linear-v2 | default | 80 | 0 | 86.0 | 0.858 | 79.1 | 94.7 | 31.5 | 97.0 | 100.3 | 107.1 |
| near-miss-a | baseline | 80 | 0 | 77.1 | 0.769 | 77.9 | 77.7 | 49.8 | 81.1 | 100.3 | 107.1 |
| near-miss-a | bayes | 80 | 0 | 82.0 | 0.818 | 77.0 | 88.4 | 29.8 | 89.3 | 100.3 | 107.1 |
| near-miss-a | default | 80 | 0 | 83.5 | 0.832 | 79.5 | 88.7 | 32.2 | 92.7 | 100.3 | 107.1 |
| near-miss-b | baseline | 80 | 0 | 77.7 | 0.775 | 79.0 | 77.9 | 51.0 | 82.9 | 100.3 | 107.1 |
| near-miss-b | bayes | 80 | 0 | 82.4 | 0.822 | 77.8 | 88.4 | 30.6 | 90.7 | 100.3 | 107.1 |
| near-miss-b | default | 80 | 0 | 77.2 | 0.770 | 74.0 | 81.6 | 31.5 | 82.0 | 100.3 | 107.1 |
| near-miss-c | baseline | 80 | 0 | 77.0 | 0.768 | 77.7 | 77.6 | 49.3 | 79.9 | 100.3 | 107.1 |
| near-miss-c | bayes | 80 | 0 | 76.4 | 0.762 | 73.1 | 80.8 | 31.0 | 79.4 | 100.3 | 107.1 |
| near-miss-c | default | 80 | 0 | 76.5 | 0.763 | 72.9 | 81.3 | 30.3 | 79.2 | 100.3 | 107.1 |
| pfss-dhcs | baseline | 80 | 0 | 77.6 | 0.773 | 78.7 | 77.8 | 50.7 | 82.5 | 100.3 | 107.1 |
| pfss-dhcs | default | 80 | 0 | 82.4 | 0.821 | 77.6 | 88.6 | 30.1 | 90.4 | 100.3 | 107.1 |
| pfss-shadow | baseline | 80 | 0 | 76.9 | 0.767 | 77.7 | 77.5 | 49.7 | 83.4 | 100.3 | 107.1 |
| pfss-shadow | default | 80 | 0 | 87.0 | 0.867 | 80.2 | 95.4 | 31.5 | 100.0 | 100.3 | 107.1 |
| pfss-shadow-2 | baseline | 80 | 0 | 77.6 | 0.773 | 78.7 | 77.8 | 50.7 | 82.5 | 100.3 | 107.1 |
| pfss-shadow-2 | default | 80 | 0 | 87.5 | 0.873 | 81.0 | 95.7 | 32.5 | 99.4 | 100.3 | 107.1 |
| pfss-shadow-3 | baseline | 80 | 0 | 77.4 | 0.772 | 78.2 | 78.1 | 49.9 | 83.5 | 100.3 | 107.1 |
| pfss-shadow-3 | default | 80 | 0 | 87.4 | 0.872 | 80.7 | 95.9 | 32.0 | 99.9 | 100.3 | 107.1 |
| submitted | baseline | 80 | 0 | 77.6 | 0.774 | 78.9 | 77.8 | 50.9 | 82.6 | 100.3 | 107.1 |
| submitted | bayes | 80 | 0 | 77.0 | 0.767 | 74.1 | 80.9 | 32.3 | 82.0 | 100.3 | 107.1 |
| submitted | default | 80 | 0 | 77.0 | 0.767 | 74.1 | 80.9 | 32.3 | 82.0 | 100.3 | 107.1 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 7.3 | 26.3 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 7.1 | 10.3 | 5.5 | 100.0% | — | — |
| bayes-option | default | 28 | 0 | 0 | 9.4 | 16.3 | 5.5 | 100.0% | — | — |
| benchlab | live | 28 | 0 | 0 | 41.0 | 55.0 | 3.8 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 5.2 | 23.2 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.5 | 12.1 | 5.5 | 100.0% | — | — |
| freeze | default | 28 | 0 | 0 | 9.7 | 13.1 | 5.5 | 100.0% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 6.3 | 25.5 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 6.0 | 8.9 | 5.5 | 100.0% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.6 | 24.7 | 5.5 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 7.1 | 22.0 | 5.5 | 100.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.4 | 13.9 | 5.5 | 100.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 5.6 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 7.7 | 165.2 | 5.5 | 98.4% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.8 | 247.4 | 5.5 | 98.9% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 7.2 | 11.6 | 5.6 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 7.2 | 10.7 | 5.6 | 100.0% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 9.9 | 14.4 | 5.6 | 100.0% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 7.8 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 10.4 | 247.6 | 5.5 | 98.4% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 7.2 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 247.2 | 5.5 | 97.1% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 7.0 | 9.8 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 47.2 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 5.2 | 26.3 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.8 | 11.7 | 5.5 | 100.0% | — | — |
| submitted | baseline | 28 | 0 | 0 | 5.3 | 24.7 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.0 | 10.7 | 5.5 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 7.6 | 11.0 | 5.5 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 102 | 1 | 0 | 7.9 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 102 | 1 | 0 | 7.0 | 165.1 | 5.5 | 98.7% | — | — |
| bayes-option | default | 102 | 1 | 0 | 9.7 | 247.5 | 5.5 | 98.7% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 93 | 0 | 0 | 42.0 | 101.0 | 3.0 | 99.7% | — | — |
| freeze | baseline | 101 | 1 | 0 | 6.9 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 101 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.6% | — | — |
| freeze | default | 101 | 1 | 0 | 9.7 | 247.5 | 5.5 | 99.6% | — | — |
| linear-v2 | baseline | 189 | 1 | 0 | 6.9 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 189 | 1 | 0 | 7.1 | 247.5 | 5.5 | 98.3% | — | — |
| near-miss-a | baseline | 101 | 1 | 0 | 6.6 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 101 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.6% | — | — |
| near-miss-a | default | 101 | 1 | 0 | 9.6 | 247.3 | 5.5 | 99.6% | — | — |
| near-miss-b | baseline | 101 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 101 | 1 | 0 | 7.5 | 165.2 | 5.5 | 99.1% | — | — |
| near-miss-b | default | 101 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.4% | — | — |
| near-miss-c | baseline | 100 | 1 | 0 | 7.4 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 100 | 1 | 0 | 7.2 | 165.2 | 5.5 | 99.4% | — | — |
| near-miss-c | default | 100 | 1 | 0 | 9.8 | 247.4 | 5.5 | 99.4% | — | — |
| pfss-dhcs | baseline | 140 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 140 | 1 | 0 | 9.9 | 247.6 | 5.5 | 99.7% | — | — |
| pfss-shadow | baseline | 142 | 1 | 0 | 7.1 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 142 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.8% | pfss ×141 | — |
| pfss-shadow-2 | baseline | 142 | 1 | 0 | 6.1 | 9.8 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 142 | 1 | 0 | 47.0 | 125.1 | 5.5 | 100.0% | pfss ×141 | — |
| pfss-shadow-3 | baseline | 142 | 1 | 0 | 5.9 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 142 | 1 | 0 | 9.8 | 247.5 | 5.5 | 99.4% | — | — |
| submitted | baseline | 93 | 0 | 0 | 6.5 | 246.7 | 5.5 | — | — | — |
| submitted | bayes | 93 | 0 | 0 | 7.1 | 164.9 | 5.5 | 99.7% | — | — |
| submitted | default | 93 | 0 | 0 | 7.6 | 165.7 | 5.5 | 99.7% | — | — |

## Schedule

Last cycle: 2026-12-12 18:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261206T060000Z | benchlab | live | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261206T060000Z | benchlab | live | differs from staging | max |live - staging| 56.85 km/s |
| 20261208T000000Z | pfss-shadow | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261211T120000Z | pfss-dhcs | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261212T120000Z | near-miss-b | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261212T120000Z | near-miss-b | default | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 27

