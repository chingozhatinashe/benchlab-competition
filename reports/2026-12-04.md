# Staging report 2026-12-04

Generated 2026-12-04 04:45 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-04 02:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 55 | 1 | 75.3 | 0.740 | 70.4 | 84.2 | 51.4 | 82.1 | 101.8 | 75.6 |
| bayes-option | bayes | 55 | 1 | 75.9 | 0.746 | 62.9 | 94.6 | 29.9 | 85.1 | 101.8 | 75.6 |
| bayes-option | default | 55 | 1 | 76.9 | 0.756 | 63.4 | 96.4 | 29.6 | 85.8 | 101.8 | 75.6 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 46 | 0 | 71.8 | 0.687 | 61.0 | 86.5 | 29.2 | 81.3 | 104.4 | 78.9 |
| freeze | baseline | 54 | 1 | 75.0 | 0.738 | 70.9 | 83.0 | 52.3 | 80.3 | 101.6 | 75.8 |
| freeze | bayes | 54 | 1 | 76.7 | 0.754 | 63.6 | 95.3 | 31.0 | 86.5 | 101.6 | 75.8 |
| freeze | default | 54 | 1 | 77.9 | 0.766 | 64.2 | 97.3 | 30.6 | 87.6 | 101.6 | 75.8 |
| linear-v2 | baseline | 142 | 1 | 106.6 | 0.809 | 81.0 | 140.7 | 36.0 | 134.1 | 131.7 | 123.6 |
| linear-v2 | default | 142 | 1 | 92.8 | 0.704 | 73.3 | 118.3 | 27.7 | 123.6 | 131.7 | 123.6 |
| near-miss-a | baseline | 54 | 1 | 75.0 | 0.738 | 70.9 | 83.0 | 52.3 | 80.3 | 101.6 | 75.8 |
| near-miss-a | bayes | 54 | 1 | 76.7 | 0.754 | 63.6 | 95.3 | 31.0 | 86.5 | 101.6 | 75.8 |
| near-miss-a | default | 54 | 1 | 77.0 | 0.757 | 64.6 | 94.3 | 31.9 | 89.8 | 101.6 | 75.8 |
| near-miss-b | baseline | 54 | 1 | 75.3 | 0.741 | 71.3 | 83.2 | 52.7 | 81.0 | 101.6 | 75.8 |
| near-miss-b | bayes | 54 | 1 | 76.9 | 0.757 | 63.9 | 95.4 | 31.3 | 86.9 | 101.6 | 75.8 |
| near-miss-b | default | 54 | 1 | 72.3 | 0.711 | 60.3 | 88.9 | 29.6 | 81.9 | 101.6 | 75.8 |
| near-miss-c | baseline | 53 | 1 | 75.2 | 0.739 | 71.3 | 83.0 | 52.7 | 80.5 | 101.8 | 76.1 |
| near-miss-c | bayes | 53 | 1 | 70.7 | 0.695 | 59.7 | 85.9 | 30.2 | 80.9 | 101.8 | 76.1 |
| near-miss-c | default | 53 | 1 | 72.4 | 0.712 | 60.5 | 89.0 | 29.8 | 82.0 | 101.8 | 76.1 |
| pfss-dhcs | baseline | 93 | 1 | 72.0 | 0.794 | 71.9 | 73.4 | 48.0 | 80.2 | 90.8 | 86.3 |
| pfss-dhcs | default | 93 | 1 | 70.4 | 0.775 | 64.1 | 77.7 | 36.4 | 86.2 | 90.8 | 86.3 |
| pfss-shadow | baseline | 95 | 1 | 84.1 | 0.877 | 75.4 | 95.7 | 43.3 | 85.3 | 95.8 | 94.3 |
| pfss-shadow | default | 95 | 1 | 78.7 | 0.821 | 72.2 | 86.5 | 41.4 | 100.1 | 95.8 | 94.3 |
| pfss-shadow-2 | baseline | 95 | 1 | 84.1 | 0.877 | 75.4 | 95.7 | 43.3 | 85.3 | 95.8 | 94.3 |
| pfss-shadow-2 | default | 95 | 1 | 78.7 | 0.821 | 72.2 | 86.5 | 41.4 | 100.1 | 95.8 | 94.3 |
| pfss-shadow-3 | baseline | 95 | 1 | 84.1 | 0.877 | 75.4 | 95.7 | 43.3 | 85.3 | 95.8 | 94.3 |
| pfss-shadow-3 | default | 95 | 1 | 78.7 | 0.821 | 72.2 | 86.5 | 41.4 | 100.1 | 95.8 | 94.3 |
| submitted | baseline | 46 | 0 | 76.9 | 0.736 | 73.8 | 83.6 | 54.4 | 81.5 | 104.4 | 78.9 |
| submitted | bayes | 46 | 0 | 71.8 | 0.688 | 61.0 | 86.5 | 29.3 | 81.1 | 104.4 | 78.9 |
| submitted | default | 46 | 0 | 71.8 | 0.688 | 61.0 | 86.5 | 29.3 | 81.1 | 104.4 | 78.9 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 46 | 0 | 77.3 | 0.740 | 73.4 | 84.7 | 53.6 | 83.4 | 104.4 | 78.9 |
| bayes-option | bayes | 46 | 0 | 77.4 | 0.741 | 65.0 | 95.1 | 29.9 | 86.2 | 104.4 | 78.9 |
| bayes-option | default | 46 | 0 | 78.5 | 0.752 | 65.6 | 96.9 | 29.6 | 87.1 | 104.4 | 78.9 |
| benchlab | live | 46 | 0 | 71.8 | 0.687 | 61.0 | 86.5 | 29.2 | 81.3 | 104.4 | 78.9 |
| freeze | baseline | 46 | 0 | 76.7 | 0.735 | 73.6 | 83.5 | 54.1 | 81.4 | 104.4 | 78.9 |
| freeze | bayes | 46 | 0 | 78.0 | 0.747 | 65.4 | 95.8 | 30.3 | 87.3 | 104.4 | 78.9 |
| freeze | default | 46 | 0 | 79.3 | 0.760 | 66.1 | 97.9 | 29.9 | 88.6 | 104.4 | 78.9 |
| linear-v2 | baseline | 46 | 0 | 76.9 | 0.737 | 73.9 | 83.6 | 54.6 | 81.9 | 104.4 | 78.9 |
| linear-v2 | default | 46 | 0 | 89.7 | 0.859 | 74.1 | 112.0 | 35.8 | 105.7 | 104.4 | 78.9 |
| near-miss-a | baseline | 46 | 0 | 76.7 | 0.735 | 73.6 | 83.5 | 54.1 | 81.4 | 104.4 | 78.9 |
| near-miss-a | bayes | 46 | 0 | 78.0 | 0.747 | 65.4 | 95.8 | 30.3 | 87.3 | 104.4 | 78.9 |
| near-miss-a | default | 46 | 0 | 78.1 | 0.748 | 66.1 | 94.8 | 30.4 | 90.4 | 104.4 | 78.9 |
| near-miss-b | baseline | 46 | 0 | 77.1 | 0.738 | 74.0 | 83.7 | 54.6 | 82.1 | 104.4 | 78.9 |
| near-miss-b | bayes | 46 | 0 | 78.3 | 0.750 | 65.7 | 95.9 | 30.6 | 87.8 | 104.4 | 78.9 |
| near-miss-b | default | 46 | 0 | 73.6 | 0.705 | 61.9 | 89.5 | 28.7 | 82.6 | 104.4 | 78.9 |
| near-miss-c | baseline | 46 | 0 | 76.7 | 0.735 | 73.6 | 83.5 | 54.1 | 81.4 | 104.4 | 78.9 |
| near-miss-c | bayes | 46 | 0 | 71.7 | 0.687 | 60.9 | 86.5 | 29.2 | 81.2 | 104.4 | 78.9 |
| near-miss-c | default | 46 | 0 | 73.5 | 0.704 | 61.8 | 89.5 | 28.6 | 82.5 | 104.4 | 78.9 |
| pfss-dhcs | baseline | 46 | 0 | 76.7 | 0.735 | 73.6 | 83.5 | 54.1 | 81.4 | 104.4 | 78.9 |
| pfss-dhcs | default | 46 | 0 | 79.3 | 0.760 | 66.1 | 97.9 | 29.9 | 88.6 | 104.4 | 78.9 |
| pfss-shadow | baseline | 46 | 0 | 76.7 | 0.735 | 73.6 | 83.5 | 54.1 | 81.4 | 104.4 | 78.9 |
| pfss-shadow | default | 46 | 0 | 89.5 | 0.857 | 73.8 | 112.0 | 34.8 | 105.3 | 104.4 | 78.9 |
| pfss-shadow-2 | baseline | 46 | 0 | 76.7 | 0.735 | 73.6 | 83.5 | 54.1 | 81.4 | 104.4 | 78.9 |
| pfss-shadow-2 | default | 46 | 0 | 89.5 | 0.857 | 73.8 | 112.0 | 34.8 | 105.3 | 104.4 | 78.9 |
| pfss-shadow-3 | baseline | 46 | 0 | 76.7 | 0.735 | 73.6 | 83.5 | 54.1 | 81.4 | 104.4 | 78.9 |
| pfss-shadow-3 | default | 46 | 0 | 89.5 | 0.857 | 73.8 | 112.0 | 34.8 | 105.3 | 104.4 | 78.9 |
| submitted | baseline | 46 | 0 | 76.9 | 0.736 | 73.8 | 83.6 | 54.4 | 81.5 | 104.4 | 78.9 |
| submitted | bayes | 46 | 0 | 71.8 | 0.688 | 61.0 | 86.5 | 29.3 | 81.1 | 104.4 | 78.9 |
| submitted | default | 46 | 0 | 71.8 | 0.688 | 61.0 | 86.5 | 29.3 | 81.1 | 104.4 | 78.9 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 8.0 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 7.0 | 165.0 | 5.5 | 98.4% | — | — |
| bayes-option | default | 28 | 0 | 0 | 10.1 | 247.2 | 5.5 | 98.4% | — | — |
| benchlab | live | 28 | 0 | 0 | 42.0 | 101.0 | 3.7 | 100.0% | — | — |
| freeze | baseline | 28 | 0 | 0 | 6.7 | 9.4 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.0 | 127.7 | 5.5 | 100.0% | — | — |
| freeze | default | 28 | 0 | 0 | 9.2 | 67.6 | 5.5 | 100.0% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 7.7 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 8.4 | 247.2 | 5.5 | 97.1% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.8 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 7.0 | 165.0 | 5.5 | 98.4% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.6 | 247.3 | 5.5 | 98.4% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 5.5 | 9.4 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 8.3 | 121.0 | 5.5 | 100.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.4 | 130.0 | 5.5 | 100.0% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 7.3 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 8.1 | 165.2 | 5.5 | 97.8% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 9.9 | 247.4 | 5.5 | 97.8% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 5.6 | 28.0 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.7 | 104.6 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 7.2 | 8.6 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 152.9 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 4.8 | 8.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 125.1 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 8.0 | 28.2 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.8 | 100.3 | 5.5 | 100.0% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.0 | 23.3 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.4 | 80.9 | 5.5 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 7.7 | 82.8 | 5.5 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 67 | 1 | 0 | 7.9 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 67 | 1 | 0 | 7.0 | 165.1 | 5.5 | 98.6% | — | — |
| bayes-option | default | 67 | 1 | 0 | 9.9 | 247.2 | 5.5 | 98.6% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 58 | 0 | 0 | 42.0 | 101.0 | 3.0 | 100.0% | — | — |
| freeze | baseline | 66 | 1 | 0 | 6.9 | 25.9 | 5.5 | — | — | — |
| freeze | bayes | 66 | 1 | 0 | 7.0 | 127.7 | 5.5 | 100.0% | — | — |
| freeze | default | 66 | 1 | 0 | 9.6 | 67.6 | 5.5 | 100.0% | — | — |
| linear-v2 | baseline | 154 | 1 | 0 | 6.9 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 154 | 1 | 0 | 7.1 | 247.2 | 5.5 | 98.4% | — | — |
| near-miss-a | baseline | 66 | 1 | 0 | 6.5 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 66 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.3% | — | — |
| near-miss-a | default | 66 | 1 | 0 | 9.7 | 247.3 | 5.5 | 99.3% | — | — |
| near-miss-b | baseline | 66 | 1 | 0 | 6.7 | 246.7 | 5.5 | — | — | — |
| near-miss-b | bayes | 66 | 1 | 0 | 7.2 | 165.0 | 5.5 | 99.3% | — | — |
| near-miss-b | default | 66 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.5% | — | — |
| near-miss-c | baseline | 65 | 1 | 0 | 7.3 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 65 | 1 | 0 | 7.2 | 165.2 | 5.5 | 99.0% | — | — |
| near-miss-c | default | 65 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.0% | — | — |
| pfss-dhcs | baseline | 105 | 1 | 0 | 7.0 | 28.0 | 5.5 | — | — | — |
| pfss-dhcs | default | 105 | 1 | 0 | 9.9 | 137.2 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 107 | 1 | 0 | 7.0 | 23.2 | 5.5 | — | — | — |
| pfss-shadow | default | 107 | 1 | 0 | 42.8 | 152.9 | 5.5 | 100.0% | pfss ×106 | — |
| pfss-shadow-2 | baseline | 107 | 1 | 0 | 6.1 | 9.3 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 107 | 1 | 0 | 47.0 | 125.1 | 5.5 | 100.0% | pfss ×106 | — |
| pfss-shadow-3 | baseline | 107 | 1 | 0 | 6.0 | 28.2 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 107 | 1 | 0 | 9.8 | 100.3 | 5.5 | 100.0% | — | — |
| submitted | baseline | 58 | 0 | 0 | 7.2 | 246.7 | 5.5 | — | — | — |
| submitted | bayes | 58 | 0 | 0 | 7.1 | 164.9 | 5.5 | 99.5% | — | — |
| submitted | default | 58 | 0 | 0 | 7.7 | 165.7 | 5.5 | 99.5% | — | — |

## Schedule

Last cycle: 2026-12-04 00:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261202T180000Z | near-miss-c | bayes | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261202T180000Z | near-miss-c | default | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261203T180000Z | bayes-option | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261203T180000Z | bayes-option | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261203T180000Z | linear-v2 | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261203T180000Z | near-miss-c | bayes | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261203T180000Z | near-miss-c | default | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T000000Z | near-miss-a | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T000000Z | near-miss-a | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 28

