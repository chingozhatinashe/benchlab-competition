# Staging report 2026-12-15

Generated 2026-12-15 23:45 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-15 20:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 102 | 1 | 71.9 | 0.753 | 70.8 | 74.4 | 44.7 | 77.4 | 95.5 | 99.5 |
| bayes-option | bayes | 102 | 1 | 76.3 | 0.799 | 70.1 | 84.2 | 25.5 | 83.7 | 95.5 | 99.5 |
| bayes-option | default | 102 | 1 | 76.5 | 0.801 | 70.2 | 84.5 | 25.2 | 83.3 | 95.5 | 99.5 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 93 | 0 | 74.3 | 0.765 | 70.7 | 79.1 | 29.5 | 79.8 | 97.1 | 102.1 |
| freeze | baseline | 101 | 1 | 72.1 | 0.756 | 71.8 | 73.9 | 46.0 | 77.1 | 95.4 | 99.7 |
| freeze | bayes | 101 | 1 | 77.0 | 0.807 | 71.1 | 84.5 | 26.7 | 84.7 | 95.4 | 99.7 |
| freeze | default | 101 | 1 | 77.2 | 0.809 | 71.2 | 85.0 | 26.3 | 84.7 | 95.4 | 99.7 |
| linear-v2 | baseline | 189 | 1 | 103.2 | 0.811 | 78.7 | 136.0 | 36.3 | 126.9 | 127.3 | 128.4 |
| linear-v2 | default | 189 | 1 | 92.7 | 0.728 | 74.2 | 116.8 | 25.5 | 119.2 | 127.3 | 128.4 |
| near-miss-a | baseline | 101 | 1 | 72.8 | 0.763 | 72.3 | 74.9 | 45.9 | 76.9 | 95.4 | 99.7 |
| near-miss-a | bayes | 101 | 1 | 77.9 | 0.816 | 71.7 | 85.6 | 26.7 | 84.9 | 95.4 | 99.7 |
| near-miss-a | default | 101 | 1 | 79.3 | 0.831 | 74.2 | 85.9 | 29.0 | 88.2 | 95.4 | 99.7 |
| near-miss-b | baseline | 101 | 1 | 73.4 | 0.769 | 73.4 | 74.9 | 47.0 | 78.5 | 95.4 | 99.7 |
| near-miss-b | bayes | 101 | 1 | 78.2 | 0.820 | 72.5 | 85.5 | 27.5 | 86.0 | 95.4 | 99.7 |
| near-miss-b | default | 101 | 1 | 73.5 | 0.771 | 69.4 | 79.0 | 29.0 | 78.6 | 95.4 | 99.7 |
| near-miss-c | baseline | 100 | 1 | 72.9 | 0.763 | 72.3 | 74.8 | 45.7 | 76.0 | 95.5 | 99.9 |
| near-miss-c | bayes | 100 | 1 | 72.9 | 0.764 | 68.8 | 78.3 | 28.7 | 76.6 | 95.5 | 99.9 |
| near-miss-c | default | 100 | 1 | 73.1 | 0.766 | 68.7 | 78.9 | 28.1 | 76.4 | 95.5 | 99.9 |
| pfss-dhcs | baseline | 140 | 1 | 72.7 | 0.794 | 73.3 | 72.8 | 45.9 | 79.6 | 91.5 | 102.0 |
| pfss-dhcs | default | 140 | 1 | 74.4 | 0.814 | 70.8 | 78.7 | 31.6 | 87.1 | 91.5 | 102.0 |
| pfss-shadow | baseline | 142 | 1 | 82.3 | 0.866 | 74.8 | 92.1 | 42.2 | 83.6 | 95.1 | 107.4 |
| pfss-shadow | default | 142 | 1 | 79.7 | 0.838 | 74.4 | 85.8 | 34.2 | 96.7 | 95.1 | 107.4 |
| pfss-shadow-2 | baseline | 142 | 1 | 82.6 | 0.869 | 75.4 | 92.1 | 42.9 | 83.2 | 95.1 | 107.4 |
| pfss-shadow-2 | default | 142 | 1 | 80.0 | 0.841 | 75.0 | 85.8 | 34.8 | 96.4 | 95.1 | 107.4 |
| pfss-shadow-3 | baseline | 142 | 1 | 82.5 | 0.868 | 75.0 | 92.3 | 42.4 | 83.7 | 95.1 | 107.4 |
| pfss-shadow-3 | default | 142 | 1 | 79.9 | 0.840 | 74.7 | 85.9 | 34.5 | 96.7 | 95.1 | 107.4 |
| submitted | baseline | 93 | 0 | 74.4 | 0.766 | 74.5 | 75.8 | 47.4 | 79.0 | 97.1 | 102.1 |
| submitted | bayes | 93 | 0 | 74.3 | 0.765 | 70.7 | 79.2 | 29.3 | 79.5 | 97.1 | 102.1 |
| submitted | default | 93 | 0 | 74.3 | 0.765 | 70.7 | 79.2 | 29.3 | 79.5 | 97.1 | 102.1 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 93 | 0 | 73.2 | 0.753 | 72.3 | 75.4 | 45.4 | 78.4 | 97.1 | 102.1 |
| bayes-option | bayes | 93 | 0 | 77.5 | 0.798 | 71.4 | 85.3 | 25.3 | 84.7 | 97.1 | 102.1 |
| bayes-option | default | 93 | 0 | 77.7 | 0.800 | 71.5 | 85.6 | 25.0 | 84.4 | 97.1 | 102.1 |
| benchlab | live | 93 | 0 | 74.3 | 0.765 | 70.7 | 79.1 | 29.5 | 79.8 | 97.1 | 102.1 |
| freeze | baseline | 93 | 0 | 73.3 | 0.755 | 73.2 | 74.8 | 46.6 | 77.9 | 97.1 | 102.1 |
| freeze | bayes | 93 | 0 | 78.1 | 0.805 | 72.2 | 85.6 | 26.1 | 85.5 | 97.1 | 102.1 |
| freeze | default | 93 | 0 | 78.4 | 0.807 | 72.4 | 86.0 | 25.7 | 85.7 | 97.1 | 102.1 |
| linear-v2 | baseline | 93 | 0 | 72.9 | 0.750 | 72.5 | 74.6 | 46.0 | 76.4 | 97.1 | 102.1 |
| linear-v2 | default | 93 | 0 | 82.7 | 0.852 | 74.5 | 93.1 | 28.0 | 92.8 | 97.1 | 102.1 |
| near-miss-a | baseline | 93 | 0 | 74.0 | 0.762 | 73.6 | 75.8 | 46.5 | 77.6 | 97.1 | 102.1 |
| near-miss-a | bayes | 93 | 0 | 79.0 | 0.814 | 72.9 | 86.7 | 26.1 | 85.7 | 97.1 | 102.1 |
| near-miss-a | default | 93 | 0 | 80.4 | 0.828 | 75.3 | 86.9 | 28.1 | 89.1 | 97.1 | 102.1 |
| near-miss-b | baseline | 93 | 0 | 74.6 | 0.768 | 74.8 | 75.9 | 47.7 | 79.3 | 97.1 | 102.1 |
| near-miss-b | bayes | 93 | 0 | 79.4 | 0.817 | 73.7 | 86.6 | 27.0 | 86.9 | 97.1 | 102.1 |
| near-miss-b | default | 93 | 0 | 74.7 | 0.769 | 70.6 | 80.0 | 28.6 | 79.5 | 97.1 | 102.1 |
| near-miss-c | baseline | 93 | 0 | 73.9 | 0.761 | 73.4 | 75.7 | 46.1 | 76.7 | 97.1 | 102.1 |
| near-miss-c | bayes | 93 | 0 | 73.9 | 0.760 | 69.8 | 79.2 | 28.2 | 77.2 | 97.1 | 102.1 |
| near-miss-c | default | 93 | 0 | 74.1 | 0.763 | 69.7 | 79.8 | 27.5 | 77.1 | 97.1 | 102.1 |
| pfss-dhcs | baseline | 93 | 0 | 74.5 | 0.767 | 74.6 | 75.8 | 47.5 | 79.1 | 97.1 | 102.1 |
| pfss-dhcs | default | 93 | 0 | 79.5 | 0.818 | 73.6 | 87.0 | 26.5 | 86.9 | 97.1 | 102.1 |
| pfss-shadow | baseline | 93 | 0 | 73.8 | 0.760 | 73.4 | 75.6 | 46.4 | 79.8 | 97.1 | 102.1 |
| pfss-shadow | default | 93 | 0 | 83.6 | 0.861 | 75.5 | 93.8 | 28.0 | 95.6 | 97.1 | 102.1 |
| pfss-shadow-2 | baseline | 93 | 0 | 74.3 | 0.765 | 74.4 | 75.7 | 47.2 | 79.0 | 97.1 | 102.1 |
| pfss-shadow-2 | default | 93 | 0 | 84.1 | 0.866 | 76.2 | 94.0 | 28.8 | 95.1 | 97.1 | 102.1 |
| pfss-shadow-3 | baseline | 93 | 0 | 74.3 | 0.765 | 73.9 | 76.1 | 46.6 | 79.9 | 97.1 | 102.1 |
| pfss-shadow-3 | default | 93 | 0 | 84.0 | 0.865 | 75.9 | 94.2 | 28.4 | 95.6 | 97.1 | 102.1 |
| submitted | baseline | 93 | 0 | 74.4 | 0.766 | 74.5 | 75.8 | 47.4 | 79.0 | 97.1 | 102.1 |
| submitted | bayes | 93 | 0 | 74.3 | 0.765 | 70.7 | 79.2 | 29.3 | 79.5 | 97.1 | 102.1 |
| submitted | default | 93 | 0 | 74.3 | 0.765 | 70.7 | 79.2 | 29.3 | 79.5 | 97.1 | 102.1 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 5.3 | 246.7 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 8.8 | 165.0 | 5.5 | 98.4% | — | — |
| bayes-option | default | 28 | 0 | 0 | 10.9 | 247.2 | 5.5 | 98.4% | — | — |
| benchlab | live | 27 | 0 | 0 | 46.0 | 148.0 | 2.5 | 100.0% | — | — |
| freeze | baseline | 28 | 0 | 0 | 4.9 | 25.0 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 9.6 | 106.3 | 5.5 | 100.0% | — | — |
| freeze | default | 28 | 0 | 0 | 10.8 | 101.7 | 5.5 | 100.0% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 4.2 | 246.9 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 5.7 | 247.4 | 5.5 | 97.1% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.8 | 246.8 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 8.5 | 165.0 | 5.4 | 98.4% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 10.2 | 247.6 | 5.4 | 98.4% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 9.8 | 265.5 | 5.5 | 98.4% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 11.1 | 247.4 | 5.5 | 98.9% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 8.1 | 10.5 | 5.5 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 7.5 | 134.2 | 5.5 | 100.0% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 10.4 | 102.7 | 5.5 | 100.0% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 7.5 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 10.6 | 247.6 | 5.5 | 98.4% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 5.0 | 9.3 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 149.5 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 7.3 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 47.0 | 247.5 | 5.5 | 91.3% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 10.9 | 247.7 | 5.5 | 88.4% | — | — |
| submitted | baseline | 28 | 0 | 0 | 5.5 | 246.8 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 8.4 | 165.0 | 5.4 | 98.9% | — | — |
| submitted | default | 28 | 0 | 0 | 8.6 | 165.8 | 5.4 | 98.9% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 114 | 1 | 0 | 7.6 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 114 | 1 | 0 | 7.0 | 165.1 | 5.5 | 98.4% | — | — |
| bayes-option | default | 114 | 1 | 0 | 9.8 | 247.5 | 5.5 | 98.4% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 104 | 0 | 0 | 42.0 | 148.0 | 3.0 | 99.7% | — | — |
| freeze | baseline | 113 | 1 | 0 | 6.7 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 113 | 1 | 0 | 7.2 | 165.0 | 5.5 | 99.6% | — | — |
| freeze | default | 113 | 1 | 0 | 9.8 | 247.5 | 5.5 | 99.6% | — | — |
| linear-v2 | baseline | 201 | 1 | 0 | 6.8 | 246.9 | 5.5 | — | — | — |
| linear-v2 | default | 201 | 1 | 0 | 7.1 | 247.5 | 5.5 | 98.0% | — | — |
| near-miss-a | baseline | 113 | 1 | 0 | 6.6 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 113 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.2% | — | — |
| near-miss-a | default | 113 | 1 | 0 | 9.7 | 247.6 | 5.5 | 99.2% | — | — |
| near-miss-b | baseline | 113 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 113 | 1 | 0 | 7.7 | 265.5 | 5.5 | 99.2% | — | — |
| near-miss-b | default | 113 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.4% | — | — |
| near-miss-c | baseline | 112 | 1 | 0 | 7.4 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 112 | 1 | 0 | 7.3 | 165.2 | 5.5 | 99.4% | — | — |
| near-miss-c | default | 112 | 1 | 0 | 9.9 | 247.4 | 5.5 | 99.4% | — | — |
| pfss-dhcs | baseline | 152 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 152 | 1 | 0 | 10.0 | 247.6 | 5.5 | 99.7% | — | — |
| pfss-shadow | baseline | 154 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 154 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.9% | pfss ×153 | — |
| pfss-shadow-2 | baseline | 154 | 1 | 0 | 6.5 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 154 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.4% | pfss ×153 | — |
| pfss-shadow-3 | baseline | 154 | 1 | 0 | 5.9 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 154 | 1 | 0 | 9.8 | 247.7 | 5.5 | 97.3% | — | — |
| submitted | baseline | 105 | 0 | 0 | 6.6 | 246.8 | 5.5 | — | — | — |
| submitted | bayes | 105 | 0 | 0 | 7.1 | 165.0 | 5.5 | 99.4% | — | — |
| submitted | default | 105 | 0 | 0 | 7.7 | 165.8 | 5.5 | 99.4% | — | — |

## Schedule

Last cycle: 2026-12-15 18:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261211T120000Z | pfss-dhcs | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261212T120000Z | near-miss-b | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261212T120000Z | near-miss-b | default | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261215T000000Z | benchlab | live | no log | no run log 3:00:00 after the run |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 27, SDO unreachable from runner: 14

