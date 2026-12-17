# Staging report 2026-12-17

Generated 2026-12-17 10:28 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-17 09:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 108 | 1 | 70.8 | 0.745 | 69.3 | 73.9 | 42.6 | 76.3 | 95.1 | 98.4 |
| bayes-option | bayes | 108 | 1 | 75.7 | 0.796 | 69.1 | 84.0 | 22.9 | 82.8 | 95.1 | 98.4 |
| bayes-option | default | 108 | 1 | 75.9 | 0.798 | 69.2 | 84.4 | 22.5 | 82.5 | 95.1 | 98.4 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 99 | 0 | 73.5 | 0.765 | 69.8 | 78.5 | 26.5 | 79.1 | 96.0 | 100.6 |
| freeze | baseline | 107 | 1 | 71.1 | 0.748 | 70.3 | 73.3 | 43.8 | 76.0 | 95.0 | 98.5 |
| freeze | bayes | 107 | 1 | 76.3 | 0.804 | 70.1 | 84.3 | 23.9 | 83.8 | 95.0 | 98.5 |
| freeze | default | 107 | 1 | 76.6 | 0.807 | 70.2 | 84.8 | 23.5 | 84.0 | 95.0 | 98.5 |
| linear-v2 | baseline | 195 | 1 | 102.5 | 0.809 | 77.7 | 135.9 | 35.4 | 126.0 | 126.7 | 127.8 |
| linear-v2 | default | 195 | 1 | 92.1 | 0.727 | 73.5 | 116.6 | 24.2 | 118.5 | 126.7 | 127.8 |
| near-miss-a | baseline | 107 | 1 | 71.7 | 0.755 | 70.7 | 74.3 | 43.7 | 75.7 | 95.0 | 98.5 |
| near-miss-a | bayes | 107 | 1 | 77.2 | 0.812 | 70.7 | 85.4 | 23.9 | 84.0 | 95.0 | 98.5 |
| near-miss-a | default | 107 | 1 | 78.6 | 0.828 | 73.2 | 85.6 | 26.2 | 87.5 | 95.0 | 98.5 |
| near-miss-b | baseline | 107 | 1 | 72.3 | 0.761 | 71.8 | 74.3 | 44.8 | 77.3 | 95.0 | 98.5 |
| near-miss-b | bayes | 107 | 1 | 77.5 | 0.816 | 71.4 | 85.2 | 24.7 | 85.1 | 95.0 | 98.5 |
| near-miss-b | default | 107 | 1 | 73.1 | 0.769 | 68.7 | 78.9 | 26.2 | 78.3 | 95.0 | 98.5 |
| near-miss-c | baseline | 106 | 1 | 71.8 | 0.755 | 70.7 | 74.3 | 43.5 | 74.9 | 95.1 | 98.7 |
| near-miss-c | bayes | 106 | 1 | 72.4 | 0.762 | 68.0 | 78.2 | 26.0 | 76.3 | 95.1 | 98.7 |
| near-miss-c | default | 106 | 1 | 72.7 | 0.765 | 68.0 | 78.9 | 25.4 | 76.2 | 95.1 | 98.7 |
| pfss-dhcs | baseline | 146 | 1 | 71.9 | 0.791 | 72.1 | 72.4 | 44.3 | 78.7 | 90.9 | 101.3 |
| pfss-dhcs | default | 146 | 1 | 73.9 | 0.813 | 70.0 | 78.4 | 29.2 | 86.4 | 90.9 | 101.3 |
| pfss-shadow | baseline | 148 | 1 | 81.4 | 0.861 | 73.5 | 91.7 | 40.8 | 82.6 | 94.5 | 106.6 |
| pfss-shadow | default | 148 | 1 | 79.0 | 0.836 | 73.5 | 85.4 | 32.3 | 95.7 | 94.5 | 106.6 |
| pfss-shadow-2 | baseline | 148 | 1 | 81.7 | 0.865 | 74.2 | 91.7 | 41.6 | 82.2 | 94.5 | 106.6 |
| pfss-shadow-2 | default | 148 | 1 | 79.2 | 0.838 | 73.9 | 85.4 | 33.0 | 95.2 | 94.5 | 106.6 |
| pfss-shadow-3 | baseline | 148 | 1 | 81.6 | 0.863 | 73.8 | 91.8 | 40.9 | 82.6 | 94.5 | 106.6 |
| pfss-shadow-3 | default | 148 | 1 | 79.2 | 0.838 | 73.8 | 85.6 | 32.5 | 95.6 | 94.5 | 106.6 |
| submitted | baseline | 99 | 0 | 73.0 | 0.760 | 72.8 | 74.6 | 45.0 | 77.6 | 96.0 | 100.6 |
| submitted | bayes | 99 | 0 | 73.5 | 0.766 | 69.8 | 78.6 | 26.3 | 78.8 | 96.0 | 100.6 |
| submitted | default | 99 | 0 | 73.5 | 0.766 | 69.8 | 78.6 | 26.3 | 78.8 | 96.0 | 100.6 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 99 | 0 | 71.8 | 0.747 | 70.7 | 74.2 | 43.1 | 76.9 | 96.0 | 100.6 |
| bayes-option | bayes | 99 | 0 | 76.5 | 0.797 | 70.3 | 84.4 | 22.5 | 83.5 | 96.0 | 100.6 |
| bayes-option | default | 99 | 0 | 76.8 | 0.799 | 70.5 | 84.8 | 22.1 | 83.3 | 96.0 | 100.6 |
| benchlab | live | 99 | 0 | 73.5 | 0.765 | 69.8 | 78.5 | 26.5 | 79.1 | 96.0 | 100.6 |
| freeze | baseline | 99 | 0 | 71.9 | 0.748 | 71.5 | 73.7 | 44.2 | 76.5 | 96.0 | 100.6 |
| freeze | bayes | 99 | 0 | 77.1 | 0.803 | 71.1 | 84.7 | 23.2 | 84.4 | 96.0 | 100.6 |
| freeze | default | 99 | 0 | 77.4 | 0.806 | 71.3 | 85.2 | 22.8 | 84.6 | 96.0 | 100.6 |
| linear-v2 | baseline | 99 | 0 | 71.5 | 0.744 | 70.9 | 73.5 | 43.7 | 75.1 | 96.0 | 100.6 |
| linear-v2 | default | 99 | 0 | 81.4 | 0.848 | 73.1 | 91.9 | 25.6 | 91.3 | 96.0 | 100.6 |
| near-miss-a | baseline | 99 | 0 | 72.6 | 0.756 | 72.0 | 74.7 | 44.1 | 76.2 | 96.0 | 100.6 |
| near-miss-a | bayes | 99 | 0 | 78.0 | 0.812 | 71.8 | 85.8 | 23.2 | 84.5 | 96.0 | 100.6 |
| near-miss-a | default | 99 | 0 | 79.4 | 0.827 | 74.2 | 86.1 | 25.2 | 88.1 | 96.0 | 100.6 |
| near-miss-b | baseline | 99 | 0 | 73.2 | 0.762 | 73.0 | 74.7 | 45.3 | 77.9 | 96.0 | 100.6 |
| near-miss-b | bayes | 99 | 0 | 78.3 | 0.815 | 72.5 | 85.7 | 24.1 | 85.7 | 96.0 | 100.6 |
| near-miss-b | default | 99 | 0 | 73.9 | 0.769 | 69.8 | 79.4 | 25.7 | 78.9 | 96.0 | 100.6 |
| near-miss-c | baseline | 99 | 0 | 72.4 | 0.754 | 71.7 | 74.6 | 43.8 | 75.3 | 96.0 | 100.6 |
| near-miss-c | bayes | 99 | 0 | 73.1 | 0.761 | 68.9 | 78.5 | 25.3 | 76.5 | 96.0 | 100.6 |
| near-miss-c | default | 99 | 0 | 73.3 | 0.764 | 68.9 | 79.2 | 24.6 | 76.6 | 96.0 | 100.6 |
| pfss-dhcs | baseline | 99 | 0 | 73.0 | 0.760 | 72.9 | 74.7 | 45.1 | 77.7 | 96.0 | 100.6 |
| pfss-dhcs | default | 99 | 0 | 78.4 | 0.817 | 72.5 | 86.0 | 23.5 | 85.7 | 96.0 | 100.6 |
| pfss-shadow | baseline | 99 | 0 | 72.4 | 0.754 | 71.8 | 74.4 | 44.0 | 78.4 | 96.0 | 100.6 |
| pfss-shadow | default | 99 | 0 | 82.3 | 0.857 | 74.1 | 92.6 | 25.6 | 94.0 | 96.0 | 100.6 |
| pfss-shadow-2 | baseline | 99 | 0 | 72.9 | 0.759 | 72.7 | 74.6 | 45.1 | 77.5 | 96.0 | 100.6 |
| pfss-shadow-2 | default | 99 | 0 | 82.7 | 0.861 | 74.7 | 92.7 | 26.6 | 93.3 | 96.0 | 100.6 |
| pfss-shadow-3 | baseline | 99 | 0 | 72.8 | 0.758 | 72.2 | 75.0 | 44.2 | 78.4 | 96.0 | 100.6 |
| pfss-shadow-3 | default | 99 | 0 | 82.7 | 0.861 | 74.5 | 93.0 | 26.0 | 94.0 | 96.0 | 100.6 |
| submitted | baseline | 99 | 0 | 73.0 | 0.760 | 72.8 | 74.6 | 45.0 | 77.6 | 96.0 | 100.6 |
| submitted | bayes | 99 | 0 | 73.5 | 0.766 | 69.8 | 78.6 | 26.3 | 78.8 | 96.0 | 100.6 |
| submitted | default | 99 | 0 | 73.5 | 0.766 | 69.8 | 78.6 | 26.3 | 78.8 | 96.0 | 100.6 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 5.3 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 10.1 | 165.1 | 5.5 | 96.8% | — | — |
| bayes-option | default | 28 | 0 | 0 | 14.9 | 247.2 | 5.5 | 96.8% | — | — |
| benchlab | live | 27 | 0 | 0 | 46.0 | 157.0 | 3.9 | 100.0% | — | — |
| freeze | baseline | 28 | 0 | 0 | 5.2 | 246.7 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 10.4 | 165.1 | 5.5 | 98.4% | — | — |
| freeze | default | 28 | 0 | 0 | 12.5 | 247.3 | 5.5 | 98.4% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 5.4 | 246.9 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 7.8 | 247.4 | 5.4 | 91.3% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 5.8 | 246.8 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 9.9 | 165.0 | 5.4 | 98.4% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 12.6 | 247.6 | 5.4 | 98.4% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 13.2 | 265.5 | 5.5 | 98.4% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 11.9 | 247.4 | 5.5 | 98.9% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 7.0 | 10.5 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 10.3 | 134.2 | 5.4 | 100.0% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 12.0 | 102.7 | 5.4 | 100.0% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 6.0 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 13.1 | 247.6 | 5.5 | 98.4% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 5.0 | 9.2 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 43.0 | 149.5 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 7.6 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 247.5 | 5.5 | 91.3% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 7.3 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 25.5 | 247.7 | 5.5 | 82.6% | — | — |
| submitted | baseline | 28 | 0 | 0 | 6.4 | 246.8 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 10.3 | 165.0 | 5.4 | 98.9% | — | — |
| submitted | default | 28 | 0 | 0 | 10.5 | 165.8 | 5.4 | 98.9% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 120 | 1 | 0 | 7.6 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 120 | 1 | 0 | 7.1 | 165.1 | 5.5 | 98.1% | — | — |
| bayes-option | default | 120 | 1 | 0 | 9.9 | 247.5 | 5.5 | 98.1% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 110 | 0 | 0 | 44.0 | 157.0 | 3.0 | 99.7% | — | — |
| freeze | baseline | 119 | 1 | 0 | 6.7 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 119 | 1 | 0 | 7.2 | 165.1 | 5.5 | 99.2% | — | — |
| freeze | default | 119 | 1 | 0 | 9.8 | 247.5 | 5.5 | 99.2% | — | — |
| linear-v2 | baseline | 207 | 1 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| linear-v2 | default | 207 | 1 | 0 | 7.2 | 247.5 | 5.5 | 97.2% | — | — |
| near-miss-a | baseline | 119 | 1 | 0 | 6.3 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 119 | 1 | 0 | 7.2 | 165.0 | 5.5 | 99.2% | — | — |
| near-miss-a | default | 119 | 1 | 0 | 9.7 | 247.6 | 5.5 | 99.2% | — | — |
| near-miss-b | baseline | 119 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 119 | 1 | 0 | 7.8 | 265.5 | 5.5 | 99.2% | — | — |
| near-miss-b | default | 119 | 1 | 0 | 9.8 | 247.4 | 5.5 | 99.5% | — | — |
| near-miss-c | baseline | 118 | 1 | 0 | 7.3 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 118 | 1 | 0 | 7.4 | 165.2 | 5.5 | 99.5% | — | — |
| near-miss-c | default | 118 | 1 | 0 | 9.9 | 247.4 | 5.5 | 99.5% | — | — |
| pfss-dhcs | baseline | 158 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 158 | 1 | 0 | 10.0 | 247.6 | 5.5 | 99.7% | — | — |
| pfss-shadow | baseline | 160 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 160 | 1 | 0 | 42.8 | 247.4 | 5.5 | 99.0% | pfss ×159 | — |
| pfss-shadow-2 | baseline | 160 | 1 | 0 | 6.5 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 160 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.5% | pfss ×159 | — |
| pfss-shadow-3 | baseline | 160 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 160 | 1 | 0 | 9.9 | 247.7 | 5.5 | 96.4% | — | — |
| submitted | baseline | 111 | 0 | 0 | 6.6 | 246.8 | 5.5 | — | — | — |
| submitted | bayes | 111 | 0 | 0 | 7.3 | 165.0 | 5.5 | 99.4% | — | — |
| submitted | default | 111 | 0 | 0 | 7.7 | 165.8 | 5.5 | 99.4% | — | — |

## Schedule

Last cycle: 2026-12-17 06:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261211T120000Z | pfss-dhcs | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261212T120000Z | near-miss-b | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261212T120000Z | near-miss-b | default | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261215T000000Z | benchlab | live | no log | no run log 3:00:00 after the run |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 27, SDO unreachable from runner: 22

