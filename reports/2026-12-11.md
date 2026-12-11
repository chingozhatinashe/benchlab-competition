# Staging report 2026-12-11

Generated 2026-12-11 20:02 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-11 18:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 86 | 1 | 75.5 | 0.755 | 75.5 | 76.8 | 47.8 | 81.8 | 99.9 | 105.7 |
| bayes-option | bayes | 86 | 1 | 80.1 | 0.801 | 74.9 | 86.7 | 29.8 | 88.3 | 99.9 | 105.7 |
| bayes-option | default | 86 | 1 | 80.2 | 0.802 | 74.9 | 87.0 | 29.6 | 87.8 | 99.9 | 105.7 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 77 | 0 | 78.3 | 0.768 | 75.6 | 82.0 | 33.6 | 83.9 | 101.9 | 109.1 |
| freeze | baseline | 85 | 1 | 75.9 | 0.760 | 76.7 | 76.5 | 49.3 | 81.7 | 100.0 | 106.0 |
| freeze | bayes | 85 | 1 | 81.0 | 0.810 | 76.0 | 87.3 | 31.2 | 89.5 | 100.0 | 106.0 |
| freeze | default | 85 | 1 | 81.1 | 0.812 | 76.1 | 87.6 | 31.0 | 89.5 | 100.0 | 106.0 |
| linear-v2 | baseline | 173 | 1 | 105.6 | 0.809 | 81.6 | 137.2 | 37.1 | 129.9 | 130.5 | 131.9 |
| linear-v2 | default | 173 | 1 | 94.9 | 0.727 | 77.1 | 117.9 | 27.3 | 122.4 | 130.5 | 131.9 |
| near-miss-a | baseline | 85 | 1 | 76.7 | 0.767 | 77.2 | 77.6 | 49.2 | 81.4 | 100.0 | 106.0 |
| near-miss-a | bayes | 85 | 1 | 81.9 | 0.819 | 76.8 | 88.5 | 31.2 | 89.8 | 100.0 | 106.0 |
| near-miss-a | default | 85 | 1 | 83.4 | 0.834 | 79.3 | 88.7 | 34.2 | 93.2 | 100.0 | 106.0 |
| near-miss-b | baseline | 85 | 1 | 77.3 | 0.773 | 78.2 | 77.7 | 50.4 | 83.2 | 100.0 | 106.0 |
| near-miss-b | bayes | 85 | 1 | 82.3 | 0.823 | 77.6 | 88.4 | 32.0 | 91.1 | 100.0 | 106.0 |
| near-miss-b | default | 85 | 1 | 77.1 | 0.771 | 73.7 | 81.6 | 32.7 | 82.4 | 100.0 | 106.0 |
| near-miss-c | baseline | 84 | 1 | 76.8 | 0.767 | 77.3 | 77.6 | 49.0 | 80.5 | 100.1 | 106.3 |
| near-miss-c | bayes | 84 | 1 | 76.5 | 0.764 | 73.2 | 81.0 | 32.4 | 80.2 | 100.1 | 106.3 |
| near-miss-c | default | 84 | 1 | 76.6 | 0.766 | 73.0 | 81.5 | 31.8 | 79.9 | 100.1 | 106.3 |
| pfss-dhcs | baseline | 124 | 1 | 75.3 | 0.796 | 76.8 | 74.6 | 48.0 | 82.7 | 94.6 | 106.4 |
| pfss-dhcs | default | 124 | 1 | 76.8 | 0.812 | 74.1 | 80.0 | 35.5 | 90.2 | 94.6 | 106.4 |
| pfss-shadow | baseline | 126 | 1 | 84.9 | 0.862 | 78.5 | 93.4 | 44.0 | 86.5 | 98.5 | 111.5 |
| pfss-shadow | default | 126 | 1 | 82.6 | 0.839 | 78.4 | 87.5 | 37.9 | 100.7 | 98.5 | 111.5 |
| pfss-shadow-2 | baseline | 126 | 1 | 85.3 | 0.866 | 79.1 | 93.4 | 44.7 | 86.0 | 98.5 | 111.5 |
| pfss-shadow-2 | default | 126 | 1 | 83.0 | 0.842 | 79.0 | 87.6 | 38.6 | 100.3 | 98.5 | 111.5 |
| pfss-shadow-3 | baseline | 126 | 1 | 85.1 | 0.864 | 78.7 | 93.6 | 44.1 | 86.5 | 98.5 | 111.5 |
| pfss-shadow-3 | default | 126 | 1 | 82.8 | 0.841 | 78.7 | 87.7 | 38.2 | 100.6 | 98.5 | 111.5 |
| submitted | baseline | 77 | 0 | 78.8 | 0.773 | 80.1 | 78.8 | 51.4 | 84.0 | 101.9 | 109.1 |
| submitted | bayes | 77 | 0 | 78.3 | 0.768 | 75.6 | 82.1 | 33.3 | 83.6 | 101.9 | 109.1 |
| submitted | default | 77 | 0 | 78.3 | 0.768 | 75.6 | 82.1 | 33.3 | 83.6 | 101.9 | 109.1 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 77 | 0 | 77.3 | 0.758 | 77.7 | 78.2 | 49.0 | 83.1 | 101.9 | 109.1 |
| bayes-option | bayes | 77 | 0 | 81.7 | 0.802 | 76.8 | 88.0 | 29.9 | 89.7 | 101.9 | 109.1 |
| bayes-option | default | 77 | 0 | 81.9 | 0.803 | 76.9 | 88.3 | 29.7 | 89.2 | 101.9 | 109.1 |
| benchlab | live | 77 | 0 | 78.3 | 0.768 | 75.6 | 82.0 | 33.6 | 83.9 | 101.9 | 109.1 |
| freeze | baseline | 77 | 0 | 77.5 | 0.760 | 78.7 | 77.7 | 50.4 | 82.8 | 101.9 | 109.1 |
| freeze | bayes | 77 | 0 | 82.4 | 0.809 | 77.8 | 88.4 | 30.9 | 90.6 | 101.9 | 109.1 |
| freeze | default | 77 | 0 | 82.6 | 0.811 | 77.8 | 88.8 | 30.7 | 90.7 | 101.9 | 109.1 |
| linear-v2 | baseline | 77 | 0 | 77.0 | 0.755 | 77.9 | 77.4 | 49.7 | 81.0 | 101.9 | 109.1 |
| linear-v2 | default | 77 | 0 | 87.4 | 0.858 | 80.7 | 95.9 | 32.4 | 98.7 | 101.9 | 109.1 |
| near-miss-a | baseline | 77 | 0 | 78.2 | 0.768 | 79.2 | 78.7 | 50.3 | 82.4 | 101.9 | 109.1 |
| near-miss-a | bayes | 77 | 0 | 83.4 | 0.818 | 78.6 | 89.6 | 30.9 | 90.8 | 101.9 | 109.1 |
| near-miss-a | default | 77 | 0 | 84.8 | 0.833 | 81.1 | 89.9 | 33.6 | 94.2 | 101.9 | 109.1 |
| near-miss-b | baseline | 77 | 0 | 78.9 | 0.774 | 80.3 | 78.9 | 51.5 | 84.3 | 101.9 | 109.1 |
| near-miss-b | bayes | 77 | 0 | 83.8 | 0.823 | 79.4 | 89.6 | 31.8 | 92.2 | 101.9 | 109.1 |
| near-miss-b | default | 77 | 0 | 78.5 | 0.771 | 75.5 | 82.8 | 32.6 | 83.5 | 101.9 | 109.1 |
| near-miss-c | baseline | 77 | 0 | 78.1 | 0.766 | 78.9 | 78.6 | 49.8 | 81.3 | 101.9 | 109.1 |
| near-miss-c | bayes | 77 | 0 | 77.7 | 0.762 | 74.5 | 81.9 | 32.0 | 80.9 | 101.9 | 109.1 |
| near-miss-c | default | 77 | 0 | 77.8 | 0.764 | 74.4 | 82.4 | 31.3 | 80.6 | 101.9 | 109.1 |
| pfss-dhcs | baseline | 77 | 0 | 78.7 | 0.772 | 80.0 | 78.8 | 51.2 | 84.0 | 101.9 | 109.1 |
| pfss-dhcs | default | 77 | 0 | 83.8 | 0.822 | 79.1 | 89.8 | 31.3 | 91.9 | 101.9 | 109.1 |
| pfss-shadow | baseline | 77 | 0 | 78.0 | 0.766 | 78.9 | 78.5 | 50.2 | 84.9 | 101.9 | 109.1 |
| pfss-shadow | default | 77 | 0 | 88.4 | 0.868 | 81.8 | 96.7 | 32.4 | 101.8 | 101.9 | 109.1 |
| pfss-shadow-2 | baseline | 77 | 0 | 78.7 | 0.772 | 80.0 | 78.8 | 51.2 | 84.0 | 101.9 | 109.1 |
| pfss-shadow-2 | default | 77 | 0 | 89.0 | 0.873 | 82.7 | 97.0 | 33.4 | 101.1 | 101.9 | 109.1 |
| pfss-shadow-3 | baseline | 77 | 0 | 78.5 | 0.771 | 79.4 | 79.1 | 50.4 | 85.0 | 101.9 | 109.1 |
| pfss-shadow-3 | default | 77 | 0 | 88.9 | 0.872 | 82.3 | 97.2 | 32.9 | 101.7 | 101.9 | 109.1 |
| submitted | baseline | 77 | 0 | 78.8 | 0.773 | 80.1 | 78.8 | 51.4 | 84.0 | 101.9 | 109.1 |
| submitted | bayes | 77 | 0 | 78.3 | 0.768 | 75.6 | 82.1 | 33.3 | 83.6 | 101.9 | 109.1 |
| submitted | default | 77 | 0 | 78.3 | 0.768 | 75.6 | 82.1 | 33.3 | 83.6 | 101.9 | 109.1 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 7.5 | 26.3 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 7.1 | 10.3 | 5.5 | 100.0% | — | — |
| bayes-option | default | 28 | 0 | 0 | 9.4 | 16.3 | 5.5 | 100.0% | — | — |
| benchlab | live | 28 | 0 | 0 | 41.5 | 55.0 | 3.9 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 5.8 | 23.2 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.5 | 10.5 | 5.5 | 100.0% | — | — |
| freeze | default | 28 | 0 | 0 | 9.7 | 13.1 | 5.5 | 100.0% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 7.2 | 25.5 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 7.1 | 8.9 | 5.5 | 100.0% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.6 | 24.7 | 5.5 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 7.1 | 22.0 | 5.5 | 100.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.1 | 13.9 | 5.5 | 100.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 5.6 | 23.3 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 7.5 | 11.3 | 5.5 | 100.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.8 | 12.3 | 5.5 | 100.0% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 7.7 | 11.6 | 5.6 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 7.2 | 10.7 | 5.6 | 100.0% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 10.1 | 14.4 | 5.6 | 100.0% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 7.7 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.6 | 247.6 | 5.5 | 98.4% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 7.2 | 246.8 | 5.6 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.7 | 247.2 | 5.6 | 97.1% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 6.7 | 9.8 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 47.0 | 47.2 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 5.8 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.8 | 247.5 | 5.5 | 97.1% | — | — |
| submitted | baseline | 28 | 0 | 0 | 5.3 | 12.0 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.1 | 10.7 | 5.5 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 7.6 | 11.0 | 5.5 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 98 | 1 | 0 | 7.9 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 98 | 1 | 0 | 7.0 | 165.1 | 5.5 | 98.6% | — | — |
| bayes-option | default | 98 | 1 | 0 | 9.7 | 247.5 | 5.5 | 98.6% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 89 | 0 | 0 | 42.0 | 101.0 | 3.0 | 99.7% | — | — |
| freeze | baseline | 97 | 1 | 0 | 6.9 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 97 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.5% | — | — |
| freeze | default | 97 | 1 | 0 | 9.7 | 247.5 | 5.5 | 99.5% | — | — |
| linear-v2 | baseline | 185 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 185 | 1 | 0 | 7.2 | 247.5 | 5.5 | 98.2% | — | — |
| near-miss-a | baseline | 97 | 1 | 0 | 6.6 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 97 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.5% | — | — |
| near-miss-a | default | 97 | 1 | 0 | 9.6 | 247.3 | 5.5 | 99.5% | — | — |
| near-miss-b | baseline | 97 | 1 | 0 | 6.7 | 246.7 | 5.5 | — | — | — |
| near-miss-b | bayes | 97 | 1 | 0 | 7.4 | 165.0 | 5.5 | 99.5% | — | — |
| near-miss-b | default | 97 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.7% | — | — |
| near-miss-c | baseline | 96 | 1 | 0 | 7.5 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 96 | 1 | 0 | 7.2 | 165.2 | 5.5 | 99.3% | — | — |
| near-miss-c | default | 96 | 1 | 0 | 9.8 | 247.4 | 5.5 | 99.3% | — | — |
| pfss-dhcs | baseline | 136 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 136 | 1 | 0 | 9.9 | 247.6 | 5.5 | 99.7% | — | — |
| pfss-shadow | baseline | 138 | 1 | 0 | 7.1 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 138 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.8% | pfss ×137 | — |
| pfss-shadow-2 | baseline | 138 | 1 | 0 | 6.1 | 9.8 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 138 | 1 | 0 | 47.0 | 125.1 | 5.5 | 100.0% | pfss ×137 | — |
| pfss-shadow-3 | baseline | 138 | 1 | 0 | 5.9 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 138 | 1 | 0 | 9.8 | 247.5 | 5.5 | 99.4% | — | — |
| submitted | baseline | 89 | 0 | 0 | 6.5 | 246.7 | 5.5 | — | — | — |
| submitted | bayes | 89 | 0 | 0 | 7.1 | 164.9 | 5.5 | 99.7% | — | — |
| submitted | default | 89 | 0 | 0 | 7.6 | 165.7 | 5.5 | 99.7% | — | — |

## Schedule

Last cycle: 2026-12-11 18:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261205T060000Z | pfss-shadow-3 | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261206T060000Z | benchlab | live | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261206T060000Z | benchlab | live | differs from staging | max |live - staging| 56.85 km/s |
| 20261208T000000Z | pfss-shadow | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261211T120000Z | pfss-dhcs | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 27

