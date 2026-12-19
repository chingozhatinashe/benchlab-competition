# Staging report 2026-12-19

Generated 2026-12-19 09:36 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-19 08:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 116 | 1 | 70.3 | 0.751 | 68.9 | 73.3 | 43.6 | 76.9 | 93.6 | 96.2 |
| bayes-option | bayes | 116 | 1 | 75.5 | 0.806 | 69.2 | 83.6 | 25.7 | 84.2 | 93.6 | 96.2 |
| bayes-option | default | 116 | 1 | 75.8 | 0.810 | 69.4 | 84.0 | 25.6 | 84.1 | 93.6 | 96.2 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 106 | 0 | 74.1 | 0.782 | 71.0 | 78.7 | 29.9 | 81.6 | 94.8 | 98.5 |
| freeze | baseline | 115 | 1 | 70.7 | 0.753 | 69.7 | 73.2 | 44.6 | 76.4 | 93.8 | 96.5 |
| freeze | bayes | 115 | 1 | 76.3 | 0.813 | 70.0 | 84.4 | 26.8 | 85.2 | 93.8 | 96.5 |
| freeze | default | 115 | 1 | 76.7 | 0.817 | 70.3 | 84.9 | 26.5 | 85.4 | 93.8 | 96.5 |
| linear-v2 | baseline | 203 | 1 | 102.0 | 0.813 | 77.1 | 135.4 | 36.4 | 125.8 | 125.4 | 126.2 |
| linear-v2 | default | 203 | 1 | 92.3 | 0.735 | 73.8 | 116.4 | 26.5 | 119.4 | 125.4 | 126.2 |
| near-miss-a | baseline | 115 | 1 | 71.4 | 0.761 | 70.3 | 74.2 | 44.6 | 76.3 | 93.8 | 96.5 |
| near-miss-a | bayes | 115 | 1 | 77.1 | 0.822 | 70.6 | 85.5 | 26.7 | 85.4 | 93.8 | 96.5 |
| near-miss-a | default | 115 | 1 | 78.6 | 0.838 | 73.2 | 85.7 | 29.2 | 88.8 | 93.8 | 96.5 |
| near-miss-b | baseline | 115 | 1 | 71.8 | 0.766 | 71.1 | 74.2 | 45.6 | 77.6 | 93.8 | 96.5 |
| near-miss-b | bayes | 115 | 1 | 77.4 | 0.825 | 71.3 | 85.3 | 27.5 | 86.3 | 93.8 | 96.5 |
| near-miss-b | default | 115 | 1 | 73.9 | 0.788 | 70.1 | 79.4 | 29.8 | 81.2 | 93.8 | 96.5 |
| near-miss-c | baseline | 114 | 1 | 71.4 | 0.761 | 70.1 | 74.3 | 44.4 | 75.4 | 93.9 | 96.7 |
| near-miss-c | bayes | 114 | 1 | 73.2 | 0.780 | 69.3 | 78.6 | 29.5 | 79.2 | 93.9 | 96.7 |
| near-miss-c | default | 114 | 1 | 73.7 | 0.785 | 69.5 | 79.4 | 29.1 | 79.4 | 93.9 | 96.7 |
| pfss-dhcs | baseline | 154 | 1 | 71.5 | 0.797 | 71.6 | 72.4 | 44.9 | 78.9 | 89.8 | 99.7 |
| pfss-dhcs | default | 154 | 1 | 73.9 | 0.823 | 70.1 | 78.3 | 31.2 | 87.3 | 89.8 | 99.7 |
| pfss-shadow | baseline | 156 | 1 | 81.0 | 0.867 | 72.9 | 91.7 | 41.7 | 82.8 | 93.4 | 105.0 |
| pfss-shadow | default | 156 | 1 | 79.1 | 0.847 | 73.7 | 85.5 | 34.6 | 96.8 | 93.4 | 105.0 |
| pfss-shadow-2 | baseline | 156 | 1 | 81.4 | 0.871 | 73.5 | 91.7 | 42.4 | 82.5 | 93.4 | 105.0 |
| pfss-shadow-2 | default | 156 | 1 | 79.4 | 0.850 | 74.2 | 85.5 | 35.4 | 96.5 | 93.4 | 105.0 |
| pfss-shadow-3 | baseline | 156 | 1 | 81.4 | 0.871 | 73.4 | 91.9 | 42.1 | 83.3 | 93.4 | 105.0 |
| pfss-shadow-3 | default | 156 | 1 | 79.4 | 0.850 | 74.1 | 85.6 | 35.1 | 96.9 | 93.4 | 105.0 |
| submitted | baseline | 107 | 0 | 72.5 | 0.766 | 72.1 | 74.5 | 45.9 | 78.0 | 94.6 | 98.2 |
| submitted | bayes | 107 | 0 | 74.1 | 0.784 | 70.9 | 78.7 | 29.9 | 81.6 | 94.6 | 98.2 |
| submitted | default | 107 | 0 | 74.2 | 0.784 | 70.9 | 78.7 | 30.0 | 81.6 | 94.6 | 98.2 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 106 | 0 | 71.5 | 0.754 | 70.3 | 74.2 | 44.2 | 77.5 | 94.8 | 98.5 |
| bayes-option | bayes | 106 | 0 | 76.5 | 0.807 | 70.4 | 84.3 | 25.4 | 84.8 | 94.8 | 98.5 |
| bayes-option | default | 106 | 0 | 76.8 | 0.810 | 70.7 | 84.8 | 25.2 | 84.7 | 94.8 | 98.5 |
| benchlab | live | 106 | 0 | 74.1 | 0.782 | 71.0 | 78.7 | 29.9 | 81.6 | 94.8 | 98.5 |
| freeze | baseline | 106 | 0 | 71.5 | 0.754 | 71.0 | 73.5 | 45.1 | 76.9 | 94.8 | 98.5 |
| freeze | bayes | 106 | 0 | 77.0 | 0.813 | 71.1 | 84.6 | 26.1 | 85.6 | 94.8 | 98.5 |
| freeze | default | 106 | 0 | 77.4 | 0.816 | 71.4 | 85.1 | 25.8 | 85.9 | 94.8 | 98.5 |
| linear-v2 | baseline | 106 | 0 | 71.3 | 0.752 | 70.6 | 73.5 | 44.8 | 75.8 | 94.8 | 98.5 |
| linear-v2 | default | 106 | 0 | 81.9 | 0.863 | 73.8 | 92.1 | 29.2 | 93.2 | 94.8 | 98.5 |
| near-miss-a | baseline | 106 | 0 | 72.3 | 0.762 | 71.5 | 74.5 | 45.1 | 76.8 | 94.8 | 98.5 |
| near-miss-a | bayes | 106 | 0 | 77.8 | 0.821 | 71.7 | 85.7 | 26.1 | 85.8 | 94.8 | 98.5 |
| near-miss-a | default | 106 | 0 | 79.4 | 0.837 | 74.3 | 86.0 | 28.2 | 89.2 | 94.8 | 98.5 |
| near-miss-b | baseline | 106 | 0 | 72.7 | 0.767 | 72.4 | 74.6 | 46.1 | 78.1 | 94.8 | 98.5 |
| near-miss-b | bayes | 106 | 0 | 78.2 | 0.824 | 72.4 | 85.6 | 26.8 | 86.8 | 94.8 | 98.5 |
| near-miss-b | default | 106 | 0 | 74.7 | 0.787 | 71.1 | 79.7 | 29.3 | 81.5 | 94.8 | 98.5 |
| near-miss-c | baseline | 106 | 0 | 72.1 | 0.760 | 71.2 | 74.5 | 44.7 | 75.7 | 94.8 | 98.5 |
| near-miss-c | bayes | 106 | 0 | 73.8 | 0.778 | 70.2 | 78.7 | 28.8 | 79.3 | 94.8 | 98.5 |
| near-miss-c | default | 106 | 0 | 74.2 | 0.782 | 70.4 | 79.5 | 28.3 | 79.5 | 94.8 | 98.5 |
| pfss-dhcs | baseline | 106 | 0 | 72.6 | 0.766 | 72.2 | 74.5 | 45.9 | 78.0 | 94.8 | 98.5 |
| pfss-dhcs | default | 106 | 0 | 78.4 | 0.827 | 72.5 | 86.0 | 26.4 | 86.9 | 94.8 | 98.5 |
| pfss-shadow | baseline | 106 | 0 | 72.0 | 0.759 | 71.2 | 74.3 | 44.9 | 78.7 | 94.8 | 98.5 |
| pfss-shadow | default | 106 | 0 | 82.5 | 0.870 | 74.5 | 92.7 | 29.0 | 95.6 | 94.8 | 98.5 |
| pfss-shadow-2 | baseline | 106 | 0 | 72.5 | 0.765 | 72.1 | 74.4 | 45.9 | 77.9 | 94.8 | 98.5 |
| pfss-shadow-2 | default | 106 | 0 | 82.9 | 0.875 | 75.2 | 92.8 | 30.1 | 94.9 | 94.8 | 98.5 |
| pfss-shadow-3 | baseline | 106 | 0 | 72.6 | 0.766 | 71.9 | 74.9 | 45.4 | 79.2 | 94.8 | 98.5 |
| pfss-shadow-3 | default | 106 | 0 | 83.0 | 0.876 | 75.1 | 93.2 | 29.6 | 95.7 | 94.8 | 98.5 |
| submitted | baseline | 106 | 0 | 72.6 | 0.766 | 72.3 | 74.5 | 45.9 | 78.0 | 94.8 | 98.5 |
| submitted | bayes | 106 | 0 | 74.2 | 0.782 | 70.9 | 78.8 | 29.7 | 81.4 | 94.8 | 98.5 |
| submitted | default | 106 | 0 | 74.2 | 0.782 | 70.9 | 78.8 | 29.7 | 81.3 | 94.8 | 98.5 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 4.8 | 246.8 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 26.8 | 165.1 | 5.4 | 96.8% | — | — |
| bayes-option | default | 28 | 0 | 0 | 27.8 | 247.2 | 5.4 | 96.8% | — | — |
| benchlab | live | 27 | 0 | 0 | 65.0 | 157.0 | 3.7 | 100.0% | — | — |
| freeze | baseline | 28 | 0 | 0 | 5.2 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 26.6 | 165.3 | 5.5 | 95.2% | — | — |
| freeze | default | 28 | 0 | 0 | 21.6 | 247.9 | 5.5 | 95.2% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 5.0 | 246.9 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 17.1 | 247.4 | 5.4 | 91.3% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 5.3 | 246.9 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 28.6 | 165.2 | 5.4 | 93.6% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 30.7 | 247.6 | 5.4 | 93.6% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 7.2 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 25.4 | 265.5 | 5.5 | 96.8% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 32.5 | 247.8 | 5.5 | 97.8% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 6.3 | 246.7 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 23.8 | 165.1 | 5.4 | 98.9% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 21.0 | 247.4 | 5.4 | 98.9% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 4.7 | 246.8 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 21.9 | 247.7 | 5.4 | 98.4% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 5.9 | 13.7 | 5.4 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 43.0 | 149.5 | 5.4 | 100.0% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 7.7 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 247.5 | 5.5 | 91.3% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 7.9 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 41.4 | 247.7 | 5.5 | 82.6% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.4 | 246.9 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 19.7 | 165.0 | 5.4 | 97.8% | — | — |
| submitted | default | 28 | 0 | 0 | 33.9 | 165.8 | 5.4 | 97.8% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 128 | 1 | 0 | 7.4 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 128 | 1 | 0 | 7.3 | 165.1 | 5.5 | 98.2% | — | — |
| bayes-option | default | 128 | 1 | 0 | 9.9 | 247.5 | 5.5 | 98.2% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 118 | 0 | 0 | 45.0 | 157.0 | 3.0 | 99.7% | — | — |
| freeze | baseline | 127 | 1 | 0 | 6.9 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 127 | 1 | 0 | 7.4 | 165.3 | 5.5 | 98.6% | — | — |
| freeze | default | 127 | 1 | 0 | 9.8 | 247.9 | 5.5 | 98.6% | — | — |
| linear-v2 | baseline | 215 | 1 | 0 | 6.8 | 246.9 | 5.5 | — | — | — |
| linear-v2 | default | 215 | 1 | 0 | 7.2 | 247.5 | 5.5 | 97.3% | — | — |
| near-miss-a | baseline | 127 | 1 | 0 | 6.3 | 246.9 | 5.5 | — | — | — |
| near-miss-a | bayes | 127 | 1 | 0 | 7.2 | 165.2 | 5.5 | 98.2% | — | — |
| near-miss-a | default | 127 | 1 | 0 | 9.8 | 247.6 | 5.5 | 98.2% | — | — |
| near-miss-b | baseline | 127 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 127 | 1 | 0 | 8.1 | 265.5 | 5.5 | 98.9% | — | — |
| near-miss-b | default | 127 | 1 | 0 | 9.8 | 247.8 | 5.5 | 99.3% | — | — |
| near-miss-c | baseline | 126 | 1 | 0 | 7.3 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 126 | 1 | 0 | 7.5 | 165.2 | 5.5 | 99.3% | — | — |
| near-miss-c | default | 126 | 1 | 0 | 10.0 | 247.4 | 5.5 | 99.3% | — | — |
| pfss-dhcs | baseline | 166 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 166 | 1 | 0 | 10.1 | 247.7 | 5.5 | 99.5% | — | — |
| pfss-shadow | baseline | 168 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 168 | 1 | 0 | 42.8 | 247.4 | 5.5 | 99.0% | pfss ×167 | — |
| pfss-shadow-2 | baseline | 168 | 1 | 0 | 6.5 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 168 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.5% | pfss ×167 | — |
| pfss-shadow-3 | baseline | 168 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 168 | 1 | 0 | 10.0 | 247.7 | 5.5 | 96.6% | — | — |
| submitted | baseline | 119 | 0 | 0 | 6.5 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 119 | 0 | 0 | 7.3 | 165.0 | 5.5 | 99.2% | — | — |
| submitted | default | 119 | 0 | 0 | 7.7 | 165.8 | 5.5 | 99.2% | — | — |

## Schedule

Last cycle: 2026-12-19 06:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261212T120000Z | near-miss-b | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261212T120000Z | near-miss-b | default | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261215T000000Z | benchlab | live | no log | no run log 3:00:00 after the run |
| 20261217T120000Z | benchlab | live | differs from staging | max |live - staging| 34.92 km/s |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, SDO unreachable from runner: 39, vs staging: 26

