# Staging report 2026-12-13

Generated 2026-12-13 18:22 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-13 16:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 93 | 1 | 73.7 | 0.756 | 73.0 | 75.7 | 46.4 | 79.3 | 97.5 | 102.2 |
| bayes-option | bayes | 93 | 1 | 77.9 | 0.799 | 72.0 | 85.4 | 27.0 | 85.6 | 97.5 | 102.2 |
| bayes-option | default | 93 | 1 | 78.1 | 0.801 | 72.0 | 85.8 | 26.8 | 85.2 | 97.5 | 102.2 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 84 | 0 | 75.7 | 0.767 | 72.6 | 80.0 | 31.2 | 81.3 | 98.8 | 105.0 |
| freeze | baseline | 92 | 1 | 74.0 | 0.759 | 74.1 | 75.3 | 47.8 | 79.2 | 97.5 | 102.4 |
| freeze | bayes | 92 | 1 | 78.7 | 0.808 | 73.1 | 85.9 | 28.3 | 86.9 | 97.5 | 102.4 |
| freeze | default | 92 | 1 | 78.9 | 0.810 | 73.1 | 86.3 | 28.0 | 86.9 | 97.5 | 102.4 |
| linear-v2 | baseline | 180 | 1 | 104.3 | 0.811 | 80.1 | 136.4 | 36.9 | 128.2 | 128.6 | 129.9 |
| linear-v2 | default | 180 | 1 | 93.5 | 0.727 | 75.4 | 117.0 | 26.2 | 120.6 | 128.6 | 129.9 |
| near-miss-a | baseline | 92 | 1 | 74.7 | 0.767 | 74.6 | 76.3 | 47.7 | 78.9 | 97.5 | 102.4 |
| near-miss-a | bayes | 92 | 1 | 79.6 | 0.817 | 73.8 | 87.0 | 28.3 | 87.1 | 97.5 | 102.4 |
| near-miss-a | default | 92 | 1 | 81.0 | 0.832 | 76.3 | 87.2 | 30.9 | 90.3 | 97.5 | 102.4 |
| near-miss-b | baseline | 92 | 1 | 75.2 | 0.772 | 75.5 | 76.4 | 48.8 | 80.6 | 97.5 | 102.4 |
| near-miss-b | bayes | 92 | 1 | 80.0 | 0.821 | 74.5 | 86.9 | 29.1 | 88.3 | 97.5 | 102.4 |
| near-miss-b | default | 92 | 1 | 74.9 | 0.769 | 71.0 | 80.2 | 30.5 | 80.0 | 97.5 | 102.4 |
| near-miss-c | baseline | 91 | 1 | 74.8 | 0.767 | 74.6 | 76.3 | 47.6 | 78.1 | 97.5 | 102.7 |
| near-miss-c | bayes | 91 | 1 | 74.3 | 0.762 | 70.4 | 79.5 | 30.3 | 78.0 | 97.5 | 102.7 |
| near-miss-c | default | 91 | 1 | 74.5 | 0.764 | 70.3 | 80.1 | 29.7 | 77.7 | 97.5 | 102.7 |
| pfss-dhcs | baseline | 131 | 1 | 73.6 | 0.793 | 74.9 | 73.2 | 47.0 | 80.9 | 92.8 | 103.5 |
| pfss-dhcs | default | 131 | 1 | 75.4 | 0.812 | 72.0 | 79.2 | 33.0 | 88.3 | 92.8 | 103.5 |
| pfss-shadow | baseline | 133 | 1 | 83.3 | 0.864 | 76.5 | 92.3 | 43.3 | 84.8 | 96.4 | 109.0 |
| pfss-shadow | default | 133 | 1 | 80.9 | 0.839 | 76.1 | 86.4 | 35.8 | 98.4 | 96.4 | 109.0 |
| pfss-shadow-2 | baseline | 133 | 1 | 83.7 | 0.868 | 77.1 | 92.3 | 44.0 | 84.4 | 96.4 | 109.0 |
| pfss-shadow-2 | default | 133 | 1 | 81.2 | 0.843 | 76.7 | 86.5 | 36.4 | 98.1 | 96.4 | 109.0 |
| pfss-shadow-3 | baseline | 133 | 1 | 83.5 | 0.867 | 76.8 | 92.5 | 43.5 | 84.8 | 96.4 | 109.0 |
| pfss-shadow-3 | default | 133 | 1 | 81.1 | 0.841 | 76.4 | 86.6 | 36.1 | 98.4 | 96.4 | 109.0 |
| submitted | baseline | 84 | 0 | 76.4 | 0.773 | 77.1 | 77.0 | 49.6 | 81.2 | 98.8 | 105.0 |
| submitted | bayes | 84 | 0 | 75.8 | 0.767 | 72.6 | 80.1 | 31.0 | 80.9 | 98.8 | 105.0 |
| submitted | default | 84 | 0 | 75.8 | 0.767 | 72.6 | 80.1 | 31.0 | 80.9 | 98.8 | 105.0 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 84 | 0 | 75.0 | 0.759 | 74.8 | 76.5 | 47.4 | 80.4 | 98.8 | 105.0 |
| bayes-option | bayes | 84 | 0 | 79.1 | 0.801 | 73.6 | 86.1 | 26.9 | 86.8 | 98.8 | 105.0 |
| bayes-option | default | 84 | 0 | 79.3 | 0.803 | 73.7 | 86.5 | 26.6 | 86.4 | 98.8 | 105.0 |
| benchlab | live | 84 | 0 | 75.7 | 0.767 | 72.6 | 80.0 | 31.2 | 81.3 | 98.8 | 105.0 |
| freeze | baseline | 84 | 0 | 75.2 | 0.761 | 75.7 | 76.0 | 48.7 | 80.1 | 98.8 | 105.0 |
| freeze | bayes | 84 | 0 | 79.8 | 0.808 | 74.5 | 86.5 | 27.8 | 87.7 | 98.8 | 105.0 |
| freeze | default | 84 | 0 | 80.0 | 0.810 | 74.6 | 86.9 | 27.5 | 87.8 | 98.8 | 105.0 |
| linear-v2 | baseline | 84 | 0 | 74.7 | 0.756 | 75.0 | 75.7 | 48.1 | 78.5 | 98.8 | 105.0 |
| linear-v2 | default | 84 | 0 | 84.6 | 0.857 | 77.2 | 94.0 | 29.7 | 95.3 | 98.8 | 105.0 |
| near-miss-a | baseline | 84 | 0 | 75.9 | 0.768 | 76.2 | 77.0 | 48.6 | 79.8 | 98.8 | 105.0 |
| near-miss-a | bayes | 84 | 0 | 80.7 | 0.817 | 75.2 | 87.7 | 27.8 | 87.9 | 98.8 | 105.0 |
| near-miss-a | default | 84 | 0 | 82.1 | 0.831 | 77.7 | 87.9 | 30.1 | 91.1 | 98.8 | 105.0 |
| near-miss-b | baseline | 84 | 0 | 76.5 | 0.774 | 77.2 | 77.1 | 49.7 | 81.5 | 98.8 | 105.0 |
| near-miss-b | bayes | 84 | 0 | 81.1 | 0.821 | 76.0 | 87.6 | 28.7 | 89.2 | 98.8 | 105.0 |
| near-miss-b | default | 84 | 0 | 76.0 | 0.770 | 72.5 | 80.8 | 30.2 | 80.9 | 98.8 | 105.0 |
| near-miss-c | baseline | 84 | 0 | 75.7 | 0.767 | 76.0 | 76.9 | 48.1 | 78.7 | 98.8 | 105.0 |
| near-miss-c | bayes | 84 | 0 | 75.2 | 0.761 | 71.6 | 80.0 | 29.8 | 78.4 | 98.8 | 105.0 |
| near-miss-c | default | 84 | 0 | 75.4 | 0.763 | 71.4 | 80.6 | 29.1 | 78.2 | 98.8 | 105.0 |
| pfss-dhcs | baseline | 84 | 0 | 76.3 | 0.772 | 77.0 | 77.0 | 49.4 | 81.2 | 98.8 | 105.0 |
| pfss-dhcs | default | 84 | 0 | 81.1 | 0.821 | 75.8 | 87.9 | 28.0 | 88.9 | 98.8 | 105.0 |
| pfss-shadow | baseline | 84 | 0 | 75.7 | 0.766 | 76.0 | 76.7 | 48.5 | 82.1 | 98.8 | 105.0 |
| pfss-shadow | default | 84 | 0 | 85.6 | 0.866 | 78.3 | 94.7 | 29.7 | 98.2 | 98.8 | 105.0 |
| pfss-shadow-2 | baseline | 84 | 0 | 76.3 | 0.772 | 77.0 | 77.0 | 49.4 | 81.2 | 98.8 | 105.0 |
| pfss-shadow-2 | default | 84 | 0 | 86.1 | 0.871 | 79.1 | 95.0 | 30.6 | 97.6 | 98.8 | 105.0 |
| pfss-shadow-3 | baseline | 84 | 0 | 76.2 | 0.771 | 76.4 | 77.3 | 48.7 | 82.1 | 98.8 | 105.0 |
| pfss-shadow-3 | default | 84 | 0 | 86.0 | 0.870 | 78.7 | 95.2 | 30.2 | 98.2 | 98.8 | 105.0 |
| submitted | baseline | 84 | 0 | 76.4 | 0.773 | 77.1 | 77.0 | 49.6 | 81.2 | 98.8 | 105.0 |
| submitted | bayes | 84 | 0 | 75.8 | 0.767 | 72.6 | 80.1 | 31.0 | 80.9 | 98.8 | 105.0 |
| submitted | default | 84 | 0 | 75.8 | 0.767 | 72.6 | 80.1 | 31.0 | 80.9 | 98.8 | 105.0 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 7.3 | 26.3 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 7.3 | 30.1 | 5.5 | 100.0% | — | — |
| bayes-option | default | 28 | 0 | 0 | 9.6 | 46.3 | 5.5 | 100.0% | — | — |
| benchlab | live | 27 | 0 | 0 | 41.0 | 55.0 | 3.9 | 100.0% | — | — |
| freeze | baseline | 28 | 0 | 0 | 5.0 | 23.2 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.5 | 29.0 | 5.5 | 100.0% | — | — |
| freeze | default | 28 | 0 | 0 | 9.7 | 41.6 | 5.5 | 100.0% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 5.8 | 25.5 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 5.6 | 49.5 | 5.5 | 100.0% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.0 | 24.7 | 5.5 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 7.0 | 28.0 | 5.5 | 100.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.4 | 64.0 | 5.5 | 100.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 7.7 | 165.2 | 5.5 | 98.4% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.8 | 247.4 | 5.5 | 98.9% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 7.3 | 11.6 | 5.5 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 7.1 | 38.6 | 5.5 | 100.0% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 10.1 | 66.9 | 5.5 | 100.0% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 8.0 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.6 | 247.6 | 5.5 | 98.4% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 4.8 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 247.2 | 5.5 | 97.1% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 7.8 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 47.0 | 247.5 | 5.5 | 94.2% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 5.2 | 26.3 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.9 | 47.5 | 5.5 | 100.0% | — | — |
| submitted | baseline | 28 | 0 | 0 | 4.9 | 24.7 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.1 | 83.0 | 5.5 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 7.6 | 55.0 | 5.5 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 106 | 1 | 0 | 7.9 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 106 | 1 | 0 | 7.0 | 165.1 | 5.5 | 98.7% | — | — |
| bayes-option | default | 106 | 1 | 0 | 9.7 | 247.5 | 5.5 | 98.7% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 96 | 0 | 0 | 42.0 | 101.0 | 3.0 | 99.7% | — | — |
| freeze | baseline | 105 | 1 | 0 | 6.7 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 105 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.6% | — | — |
| freeze | default | 105 | 1 | 0 | 9.7 | 247.5 | 5.5 | 99.6% | — | — |
| linear-v2 | baseline | 193 | 1 | 0 | 6.9 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 193 | 1 | 0 | 7.1 | 247.5 | 5.5 | 98.3% | — | — |
| near-miss-a | baseline | 105 | 1 | 0 | 6.5 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 105 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.6% | — | — |
| near-miss-a | default | 105 | 1 | 0 | 9.6 | 247.3 | 5.5 | 99.6% | — | — |
| near-miss-b | baseline | 105 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 105 | 1 | 0 | 7.5 | 165.2 | 5.5 | 99.1% | — | — |
| near-miss-b | default | 105 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.4% | — | — |
| near-miss-c | baseline | 104 | 1 | 0 | 7.4 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 104 | 1 | 0 | 7.2 | 165.2 | 5.5 | 99.4% | — | — |
| near-miss-c | default | 104 | 1 | 0 | 9.8 | 247.4 | 5.5 | 99.4% | — | — |
| pfss-dhcs | baseline | 144 | 1 | 0 | 7.2 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 144 | 1 | 0 | 9.9 | 247.6 | 5.5 | 99.7% | — | — |
| pfss-shadow | baseline | 146 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 146 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.9% | pfss ×145 | — |
| pfss-shadow-2 | baseline | 146 | 1 | 0 | 6.3 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 146 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.9% | pfss ×145 | — |
| pfss-shadow-3 | baseline | 146 | 1 | 0 | 5.9 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 146 | 1 | 0 | 9.8 | 247.5 | 5.5 | 99.4% | — | — |
| submitted | baseline | 97 | 0 | 0 | 6.5 | 246.7 | 5.5 | — | — | — |
| submitted | bayes | 97 | 0 | 0 | 7.1 | 164.9 | 5.5 | 99.7% | — | — |
| submitted | default | 97 | 0 | 0 | 7.6 | 165.7 | 5.5 | 99.7% | — | — |

## Schedule

Last cycle: 2026-12-13 18:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261208T000000Z | pfss-shadow | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261211T120000Z | pfss-dhcs | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261212T120000Z | near-miss-b | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261212T120000Z | near-miss-b | default | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 27, SDO unreachable from runner: 2

