# Staging report 2026-12-16

Generated 2026-12-16 14:48 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-16 13:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 105 | 1 | 71.3 | 0.746 | 70.0 | 74.1 | 43.5 | 76.6 | 95.5 | 99.0 |
| bayes-option | bayes | 105 | 1 | 76.1 | 0.796 | 69.7 | 84.2 | 23.6 | 83.2 | 95.5 | 99.0 |
| bayes-option | default | 105 | 1 | 76.3 | 0.799 | 69.8 | 84.6 | 23.3 | 82.9 | 95.5 | 99.0 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 96 | 0 | 74.0 | 0.766 | 70.4 | 78.9 | 27.2 | 79.4 | 96.7 | 101.4 |
| freeze | baseline | 104 | 1 | 71.6 | 0.750 | 71.0 | 73.6 | 44.7 | 76.3 | 95.5 | 99.2 |
| freeze | bayes | 104 | 1 | 76.8 | 0.804 | 70.7 | 84.6 | 24.7 | 84.3 | 95.5 | 99.2 |
| freeze | default | 104 | 1 | 77.1 | 0.807 | 70.8 | 85.0 | 24.3 | 84.4 | 95.5 | 99.2 |
| linear-v2 | baseline | 192 | 1 | 102.9 | 0.809 | 78.1 | 136.0 | 35.8 | 126.4 | 127.1 | 128.2 |
| linear-v2 | default | 192 | 1 | 92.4 | 0.727 | 73.8 | 116.8 | 24.5 | 118.8 | 127.1 | 128.2 |
| near-miss-a | baseline | 104 | 1 | 72.2 | 0.757 | 71.4 | 74.6 | 44.6 | 76.0 | 95.5 | 99.2 |
| near-miss-a | bayes | 104 | 1 | 77.6 | 0.813 | 71.3 | 85.7 | 24.7 | 84.5 | 95.5 | 99.2 |
| near-miss-a | default | 104 | 1 | 79.1 | 0.829 | 73.8 | 86.0 | 26.7 | 87.9 | 95.5 | 99.2 |
| near-miss-b | baseline | 104 | 1 | 72.8 | 0.763 | 72.5 | 74.6 | 45.7 | 77.7 | 95.5 | 99.2 |
| near-miss-b | bayes | 104 | 1 | 78.0 | 0.817 | 72.0 | 85.5 | 25.5 | 85.6 | 95.5 | 99.2 |
| near-miss-b | default | 104 | 1 | 73.5 | 0.770 | 69.2 | 79.2 | 26.8 | 78.5 | 95.5 | 99.2 |
| near-miss-c | baseline | 103 | 1 | 72.3 | 0.757 | 71.4 | 74.6 | 44.4 | 75.3 | 95.5 | 99.5 |
| near-miss-c | bayes | 103 | 1 | 72.8 | 0.762 | 68.5 | 78.5 | 26.6 | 76.4 | 95.5 | 99.5 |
| near-miss-c | default | 103 | 1 | 73.1 | 0.765 | 68.5 | 79.2 | 25.9 | 76.4 | 95.5 | 99.5 |
| pfss-dhcs | baseline | 143 | 1 | 72.3 | 0.791 | 72.7 | 72.7 | 44.9 | 79.1 | 91.3 | 101.7 |
| pfss-dhcs | default | 143 | 1 | 74.3 | 0.813 | 70.5 | 78.7 | 29.9 | 86.8 | 91.3 | 101.7 |
| pfss-shadow | baseline | 145 | 1 | 81.8 | 0.862 | 74.1 | 92.0 | 41.4 | 83.0 | 94.9 | 107.0 |
| pfss-shadow | default | 145 | 1 | 79.4 | 0.836 | 74.0 | 85.7 | 32.8 | 96.1 | 94.9 | 107.0 |
| pfss-shadow-2 | baseline | 145 | 1 | 82.2 | 0.866 | 74.7 | 92.0 | 42.2 | 82.6 | 94.9 | 107.0 |
| pfss-shadow-2 | default | 145 | 1 | 79.6 | 0.839 | 74.4 | 85.7 | 33.6 | 95.7 | 94.9 | 107.0 |
| pfss-shadow-3 | baseline | 145 | 1 | 82.1 | 0.864 | 74.4 | 92.1 | 41.5 | 83.0 | 94.9 | 107.0 |
| pfss-shadow-3 | default | 145 | 1 | 79.6 | 0.838 | 74.3 | 85.8 | 33.0 | 96.1 | 94.9 | 107.0 |
| submitted | baseline | 96 | 0 | 73.6 | 0.761 | 73.5 | 75.1 | 46.0 | 78.0 | 96.7 | 101.4 |
| submitted | bayes | 96 | 0 | 74.1 | 0.766 | 70.3 | 79.1 | 27.0 | 79.1 | 96.7 | 101.4 |
| submitted | default | 96 | 0 | 74.1 | 0.766 | 70.3 | 79.1 | 27.0 | 79.1 | 96.7 | 101.4 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 96 | 0 | 72.4 | 0.748 | 71.4 | 74.7 | 44.1 | 77.3 | 96.7 | 101.4 |
| bayes-option | bayes | 96 | 0 | 77.1 | 0.797 | 71.0 | 84.8 | 23.3 | 84.1 | 96.7 | 101.4 |
| bayes-option | default | 96 | 0 | 77.3 | 0.800 | 71.1 | 85.2 | 22.9 | 83.8 | 96.7 | 101.4 |
| benchlab | live | 96 | 0 | 74.0 | 0.766 | 70.4 | 78.9 | 27.2 | 79.4 | 96.7 | 101.4 |
| freeze | baseline | 96 | 0 | 72.5 | 0.749 | 72.3 | 74.1 | 45.2 | 76.9 | 96.7 | 101.4 |
| freeze | bayes | 96 | 0 | 77.7 | 0.803 | 71.8 | 85.2 | 24.1 | 84.9 | 96.7 | 101.4 |
| freeze | default | 96 | 0 | 78.0 | 0.806 | 71.9 | 85.6 | 23.6 | 85.2 | 96.7 | 101.4 |
| linear-v2 | baseline | 96 | 0 | 72.1 | 0.745 | 71.6 | 73.9 | 44.6 | 75.4 | 96.7 | 101.4 |
| linear-v2 | default | 96 | 0 | 82.1 | 0.849 | 73.8 | 92.5 | 26.1 | 91.8 | 96.7 | 101.4 |
| near-miss-a | baseline | 96 | 0 | 73.2 | 0.757 | 72.7 | 75.1 | 45.1 | 76.6 | 96.7 | 101.4 |
| near-miss-a | bayes | 96 | 0 | 78.6 | 0.812 | 72.4 | 86.3 | 24.1 | 85.1 | 96.7 | 101.4 |
| near-miss-a | default | 96 | 0 | 80.1 | 0.828 | 74.9 | 86.6 | 25.8 | 88.6 | 96.7 | 101.4 |
| near-miss-b | baseline | 96 | 0 | 73.8 | 0.763 | 73.8 | 75.2 | 46.3 | 78.3 | 96.7 | 101.4 |
| near-miss-b | bayes | 96 | 0 | 78.9 | 0.816 | 73.2 | 86.2 | 24.9 | 86.3 | 96.7 | 101.4 |
| near-miss-b | default | 96 | 0 | 74.4 | 0.770 | 70.3 | 79.9 | 26.3 | 79.2 | 96.7 | 101.4 |
| near-miss-c | baseline | 96 | 0 | 73.1 | 0.755 | 72.5 | 75.0 | 44.7 | 75.6 | 96.7 | 101.4 |
| near-miss-c | bayes | 96 | 0 | 73.6 | 0.761 | 69.4 | 79.0 | 25.9 | 76.8 | 96.7 | 101.4 |
| near-miss-c | default | 96 | 0 | 73.9 | 0.764 | 69.4 | 79.7 | 25.2 | 76.8 | 96.7 | 101.4 |
| pfss-dhcs | baseline | 96 | 0 | 73.7 | 0.762 | 73.6 | 75.1 | 46.1 | 78.1 | 96.7 | 101.4 |
| pfss-dhcs | default | 96 | 0 | 79.0 | 0.817 | 73.1 | 86.6 | 24.3 | 86.3 | 96.7 | 101.4 |
| pfss-shadow | baseline | 96 | 0 | 73.0 | 0.755 | 72.5 | 74.9 | 45.0 | 78.8 | 96.7 | 101.4 |
| pfss-shadow | default | 96 | 0 | 82.9 | 0.858 | 74.8 | 93.2 | 26.1 | 94.6 | 96.7 | 101.4 |
| pfss-shadow-2 | baseline | 96 | 0 | 73.5 | 0.760 | 73.5 | 75.1 | 46.1 | 77.9 | 96.7 | 101.4 |
| pfss-shadow-2 | default | 96 | 0 | 83.3 | 0.862 | 75.4 | 93.3 | 27.2 | 93.8 | 96.7 | 101.4 |
| pfss-shadow-3 | baseline | 96 | 0 | 73.5 | 0.760 | 72.9 | 75.4 | 45.2 | 78.9 | 96.7 | 101.4 |
| pfss-shadow-3 | default | 96 | 0 | 83.3 | 0.862 | 75.2 | 93.6 | 26.5 | 94.6 | 96.7 | 101.4 |
| submitted | baseline | 96 | 0 | 73.6 | 0.761 | 73.5 | 75.1 | 46.0 | 78.0 | 96.7 | 101.4 |
| submitted | bayes | 96 | 0 | 74.1 | 0.766 | 70.3 | 79.1 | 27.0 | 79.1 | 96.7 | 101.4 |
| submitted | default | 96 | 0 | 74.1 | 0.766 | 70.3 | 79.1 | 27.0 | 79.1 | 96.7 | 101.4 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 5.3 | 246.7 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 9.9 | 165.0 | 5.5 | 98.4% | — | — |
| bayes-option | default | 28 | 0 | 0 | 11.3 | 247.2 | 5.5 | 98.4% | — | — |
| benchlab | live | 27 | 0 | 0 | 46.0 | 157.0 | 3.9 | 100.0% | — | — |
| freeze | baseline | 28 | 0 | 0 | 4.9 | 25.0 | 5.4 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 9.9 | 106.3 | 5.4 | 100.0% | — | — |
| freeze | default | 28 | 0 | 0 | 11.1 | 109.0 | 5.4 | 100.0% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 4.9 | 246.9 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 7.3 | 247.4 | 5.4 | 94.2% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.8 | 246.8 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 9.9 | 165.0 | 5.4 | 98.4% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 11.1 | 247.6 | 5.4 | 98.4% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 10.1 | 265.5 | 5.5 | 98.4% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 11.2 | 247.4 | 5.5 | 98.9% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 7.8 | 10.5 | 5.5 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 8.1 | 134.2 | 5.5 | 100.0% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 10.7 | 102.7 | 5.5 | 100.0% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 7.2 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 11.3 | 247.6 | 5.5 | 98.4% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 5.0 | 9.3 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 149.5 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 7.3 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 47.0 | 247.5 | 5.5 | 91.3% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 7.3 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 11.0 | 247.7 | 5.5 | 82.6% | — | — |
| submitted | baseline | 28 | 0 | 0 | 6.0 | 246.8 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 10.1 | 165.0 | 5.4 | 98.9% | — | — |
| submitted | default | 28 | 0 | 0 | 9.8 | 165.8 | 5.4 | 98.9% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 117 | 1 | 0 | 7.6 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 117 | 1 | 0 | 7.1 | 165.1 | 5.5 | 98.5% | — | — |
| bayes-option | default | 117 | 1 | 0 | 9.8 | 247.5 | 5.5 | 98.5% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 107 | 0 | 0 | 43.0 | 157.0 | 3.0 | 99.7% | — | — |
| freeze | baseline | 116 | 1 | 0 | 6.5 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 116 | 1 | 0 | 7.2 | 165.0 | 5.5 | 99.6% | — | — |
| freeze | default | 116 | 1 | 0 | 9.8 | 247.5 | 5.5 | 99.6% | — | — |
| linear-v2 | baseline | 204 | 1 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| linear-v2 | default | 204 | 1 | 0 | 7.2 | 247.5 | 5.5 | 97.6% | — | — |
| near-miss-a | baseline | 116 | 1 | 0 | 6.5 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 116 | 1 | 0 | 7.2 | 165.0 | 5.5 | 99.2% | — | — |
| near-miss-a | default | 116 | 1 | 0 | 9.7 | 247.6 | 5.5 | 99.2% | — | — |
| near-miss-b | baseline | 116 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 116 | 1 | 0 | 7.8 | 265.5 | 5.5 | 99.2% | — | — |
| near-miss-b | default | 116 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.5% | — | — |
| near-miss-c | baseline | 115 | 1 | 0 | 7.4 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 115 | 1 | 0 | 7.3 | 165.2 | 5.5 | 99.5% | — | — |
| near-miss-c | default | 115 | 1 | 0 | 9.9 | 247.4 | 5.5 | 99.5% | — | — |
| pfss-dhcs | baseline | 155 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 155 | 1 | 0 | 10.0 | 247.6 | 5.5 | 99.7% | — | — |
| pfss-shadow | baseline | 157 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 157 | 1 | 0 | 42.8 | 247.4 | 5.5 | 99.0% | pfss ×156 | — |
| pfss-shadow-2 | baseline | 157 | 1 | 0 | 6.5 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 157 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.4% | pfss ×156 | — |
| pfss-shadow-3 | baseline | 157 | 1 | 0 | 6.1 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 157 | 1 | 0 | 9.9 | 247.7 | 5.5 | 96.4% | — | — |
| submitted | baseline | 108 | 0 | 0 | 6.5 | 246.8 | 5.5 | — | — | — |
| submitted | bayes | 108 | 0 | 0 | 7.2 | 165.0 | 5.5 | 99.4% | — | — |
| submitted | default | 108 | 0 | 0 | 7.7 | 165.8 | 5.5 | 99.4% | — | — |

## Schedule

Last cycle: 2026-12-16 12:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261211T120000Z | pfss-dhcs | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261212T120000Z | near-miss-b | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261212T120000Z | near-miss-b | default | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261215T000000Z | benchlab | live | no log | no run log 3:00:00 after the run |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 27, SDO unreachable from runner: 17

