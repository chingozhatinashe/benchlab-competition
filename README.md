# Staging report 2026-12-06

Generated 2026-12-06 12:32 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-06 11:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 64 | 1 | 73.6 | 0.706 | 69.5 | 80.6 | 44.3 | 84.5 | 104.3 | 89.3 |
| bayes-option | bayes | 64 | 1 | 78.0 | 0.748 | 66.6 | 93.2 | 22.2 | 93.6 | 104.3 | 89.3 |
| bayes-option | default | 64 | 1 | 78.4 | 0.752 | 66.9 | 93.6 | 22.2 | 93.5 | 104.3 | 89.3 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 55 | 0 | 72.4 | 0.671 | 63.6 | 84.2 | 23.0 | 83.9 | 107.9 | 92.9 |
| freeze | baseline | 63 | 1 | 73.8 | 0.707 | 70.0 | 80.6 | 45.0 | 83.9 | 104.5 | 89.6 |
| freeze | bayes | 63 | 1 | 78.8 | 0.754 | 67.2 | 94.2 | 23.0 | 94.7 | 104.5 | 89.6 |
| freeze | default | 63 | 1 | 79.2 | 0.758 | 67.6 | 94.8 | 22.9 | 94.8 | 104.5 | 89.6 |
| linear-v2 | baseline | 151 | 1 | 105.1 | 0.799 | 80.0 | 138.5 | 33.7 | 132.9 | 131.6 | 125.2 |
| linear-v2 | default | 151 | 1 | 93.1 | 0.708 | 74.1 | 117.8 | 24.3 | 125.0 | 131.6 | 125.2 |
| near-miss-a | baseline | 63 | 1 | 73.8 | 0.707 | 70.0 | 80.6 | 45.0 | 83.9 | 104.5 | 89.6 |
| near-miss-a | bayes | 63 | 1 | 78.8 | 0.754 | 67.2 | 94.2 | 23.0 | 94.7 | 104.5 | 89.6 |
| near-miss-a | default | 63 | 1 | 77.8 | 0.745 | 67.7 | 91.1 | 24.9 | 95.6 | 104.5 | 89.6 |
| near-miss-b | baseline | 63 | 1 | 74.1 | 0.709 | 70.4 | 80.7 | 45.4 | 84.4 | 104.5 | 89.6 |
| near-miss-b | bayes | 63 | 1 | 79.0 | 0.756 | 67.5 | 94.3 | 23.3 | 95.0 | 104.5 | 89.6 |
| near-miss-b | default | 63 | 1 | 71.5 | 0.684 | 62.7 | 83.3 | 24.0 | 83.1 | 104.5 | 89.6 |
| near-miss-c | baseline | 62 | 1 | 74.4 | 0.710 | 70.2 | 81.5 | 44.8 | 83.2 | 104.8 | 90.0 |
| near-miss-c | bayes | 62 | 1 | 70.7 | 0.675 | 62.0 | 82.3 | 23.6 | 81.3 | 104.8 | 90.0 |
| near-miss-c | default | 62 | 1 | 71.5 | 0.683 | 62.6 | 83.5 | 23.7 | 81.6 | 104.8 | 90.0 |
| pfss-dhcs | baseline | 102 | 1 | 72.3 | 0.757 | 71.2 | 74.5 | 43.5 | 83.0 | 95.4 | 95.2 |
| pfss-dhcs | default | 102 | 1 | 72.5 | 0.760 | 66.5 | 79.6 | 30.3 | 91.6 | 95.4 | 95.2 |
| pfss-shadow | baseline | 104 | 1 | 83.4 | 0.838 | 74.4 | 95.4 | 39.5 | 86.6 | 99.5 | 101.3 |
| pfss-shadow | default | 104 | 1 | 79.9 | 0.802 | 73.6 | 87.3 | 35.0 | 103.3 | 99.5 | 101.3 |
| pfss-shadow-2 | baseline | 104 | 1 | 83.4 | 0.838 | 74.4 | 95.4 | 39.5 | 86.6 | 99.5 | 101.3 |
| pfss-shadow-2 | default | 104 | 1 | 79.9 | 0.803 | 73.6 | 87.3 | 35.0 | 103.3 | 99.5 | 101.3 |
| pfss-shadow-3 | baseline | 104 | 1 | 83.4 | 0.838 | 74.4 | 95.4 | 39.5 | 86.6 | 99.5 | 101.3 |
| pfss-shadow-3 | default | 104 | 1 | 79.9 | 0.802 | 73.6 | 87.3 | 35.0 | 103.3 | 99.5 | 101.3 |
| submitted | baseline | 55 | 0 | 76.3 | 0.707 | 72.4 | 83.3 | 46.3 | 85.6 | 107.9 | 92.9 |
| submitted | bayes | 55 | 0 | 72.4 | 0.671 | 63.6 | 84.2 | 23.0 | 83.8 | 107.9 | 92.9 |
| submitted | default | 55 | 0 | 72.4 | 0.671 | 63.6 | 84.2 | 23.0 | 83.8 | 107.9 | 92.9 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 55 | 0 | 76.4 | 0.708 | 72.1 | 83.9 | 45.6 | 86.8 | 107.9 | 92.9 |
| bayes-option | bayes | 55 | 0 | 80.6 | 0.747 | 68.7 | 96.7 | 21.5 | 95.9 | 107.9 | 92.9 |
| bayes-option | default | 55 | 0 | 81.0 | 0.750 | 69.1 | 97.1 | 21.5 | 95.9 | 107.9 | 92.9 |
| benchlab | live | 55 | 0 | 72.4 | 0.671 | 63.6 | 84.2 | 23.0 | 83.9 | 107.9 | 92.9 |
| freeze | baseline | 55 | 0 | 76.1 | 0.705 | 72.2 | 83.2 | 46.0 | 85.5 | 107.9 | 92.9 |
| freeze | bayes | 55 | 0 | 80.9 | 0.750 | 69.0 | 97.0 | 21.8 | 96.4 | 107.9 | 92.9 |
| freeze | default | 55 | 0 | 81.4 | 0.755 | 69.4 | 97.6 | 21.7 | 96.7 | 107.9 | 92.9 |
| linear-v2 | baseline | 55 | 0 | 76.3 | 0.707 | 72.5 | 83.3 | 46.4 | 85.9 | 107.9 | 92.9 |
| linear-v2 | default | 55 | 0 | 89.5 | 0.830 | 76.0 | 107.8 | 26.6 | 110.5 | 107.9 | 92.9 |
| near-miss-a | baseline | 55 | 0 | 76.1 | 0.705 | 72.2 | 83.2 | 46.0 | 85.5 | 107.9 | 92.9 |
| near-miss-a | bayes | 55 | 0 | 80.9 | 0.750 | 69.0 | 97.0 | 21.8 | 96.4 | 107.9 | 92.9 |
| near-miss-a | default | 55 | 0 | 79.7 | 0.739 | 69.3 | 93.6 | 23.1 | 97.2 | 107.9 | 92.9 |
| near-miss-b | baseline | 55 | 0 | 76.4 | 0.708 | 72.6 | 83.4 | 46.4 | 86.0 | 107.9 | 92.9 |
| near-miss-b | bayes | 55 | 0 | 81.1 | 0.752 | 69.3 | 97.0 | 22.1 | 96.7 | 107.9 | 92.9 |
| near-miss-b | default | 55 | 0 | 73.4 | 0.681 | 64.3 | 85.8 | 22.9 | 84.6 | 107.9 | 92.9 |
| near-miss-c | baseline | 55 | 0 | 76.2 | 0.707 | 72.1 | 83.6 | 45.4 | 84.6 | 107.9 | 92.9 |
| near-miss-c | bayes | 55 | 0 | 72.1 | 0.669 | 63.2 | 84.1 | 22.3 | 82.3 | 107.9 | 92.9 |
| near-miss-c | default | 55 | 0 | 73.0 | 0.677 | 63.8 | 85.5 | 22.2 | 82.8 | 107.9 | 92.9 |
| pfss-dhcs | baseline | 55 | 0 | 76.1 | 0.705 | 72.2 | 83.2 | 46.0 | 85.5 | 107.9 | 92.9 |
| pfss-dhcs | default | 55 | 0 | 81.4 | 0.755 | 69.4 | 97.6 | 21.7 | 96.7 | 107.9 | 92.9 |
| pfss-shadow | baseline | 55 | 0 | 76.1 | 0.705 | 72.2 | 83.2 | 46.0 | 85.5 | 107.9 | 92.9 |
| pfss-shadow | default | 55 | 0 | 89.4 | 0.828 | 75.8 | 107.8 | 25.7 | 110.1 | 107.9 | 92.9 |
| pfss-shadow-2 | baseline | 55 | 0 | 76.1 | 0.705 | 72.2 | 83.2 | 46.0 | 85.5 | 107.9 | 92.9 |
| pfss-shadow-2 | default | 55 | 0 | 89.4 | 0.828 | 75.8 | 107.8 | 25.7 | 110.2 | 107.9 | 92.9 |
| pfss-shadow-3 | baseline | 55 | 0 | 76.1 | 0.705 | 72.2 | 83.2 | 46.0 | 85.5 | 107.9 | 92.9 |
| pfss-shadow-3 | default | 55 | 0 | 89.4 | 0.828 | 75.8 | 107.8 | 25.7 | 110.1 | 107.9 | 92.9 |
| submitted | baseline | 55 | 0 | 76.3 | 0.707 | 72.4 | 83.3 | 46.3 | 85.6 | 107.9 | 92.9 |
| submitted | bayes | 55 | 0 | 72.4 | 0.671 | 63.6 | 84.2 | 23.0 | 83.8 | 107.9 | 92.9 |
| submitted | default | 55 | 0 | 72.4 | 0.671 | 63.6 | 84.2 | 23.0 | 83.8 | 107.9 | 92.9 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 8.0 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 7.0 | 165.1 | 5.5 | 96.8% | — | — |
| bayes-option | default | 28 | 0 | 0 | 9.6 | 247.5 | 5.5 | 96.8% | — | — |
| benchlab | live | 27 | 0 | 0 | 45.0 | 52.0 | 3.0 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 6.7 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.0 | 165.0 | 5.5 | 98.4% | — | — |
| freeze | default | 28 | 0 | 0 | 9.6 | 247.5 | 5.5 | 98.4% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 7.7 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 8.4 | 247.5 | 5.5 | 94.2% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.9 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 7.2 | 165.0 | 5.5 | 98.4% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.1 | 247.3 | 5.5 | 98.4% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.7 | 23.3 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 7.8 | 121.0 | 5.5 | 100.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.4 | 130.0 | 5.5 | 100.0% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 7.7 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 7.7 | 165.2 | 5.5 | 97.8% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 9.8 | 247.4 | 5.5 | 97.8% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 7.7 | 28.0 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.9 | 104.6 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 8.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 247.4 | 5.5 | 97.1% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 4.8 | 9.1 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 125.1 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 7.9 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 10.2 | 247.5 | 5.5 | 97.1% | — | — |
| submitted | baseline | 28 | 0 | 0 | 6.8 | 9.7 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.4 | 80.9 | 5.5 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 8.0 | 82.8 | 5.5 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 77 | 1 | 0 | 8.0 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 77 | 1 | 0 | 7.0 | 165.1 | 5.5 | 98.2% | — | — |
| bayes-option | default | 77 | 1 | 0 | 9.7 | 247.5 | 5.5 | 98.2% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 67 | 0 | 0 | 42.0 | 101.0 | 3.0 | 99.5% | — | — |
| freeze | baseline | 76 | 1 | 0 | 6.9 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 76 | 1 | 0 | 7.0 | 165.0 | 5.5 | 99.4% | — | — |
| freeze | default | 76 | 1 | 0 | 9.7 | 247.5 | 5.5 | 99.4% | — | — |
| linear-v2 | baseline | 164 | 1 | 0 | 6.9 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 164 | 1 | 0 | 7.2 | 247.5 | 5.5 | 98.0% | — | — |
| near-miss-a | baseline | 76 | 1 | 0 | 6.8 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 76 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.4% | — | — |
| near-miss-a | default | 76 | 1 | 0 | 9.7 | 247.3 | 5.5 | 99.4% | — | — |
| near-miss-b | baseline | 76 | 1 | 0 | 6.8 | 246.7 | 5.5 | — | — | — |
| near-miss-b | bayes | 76 | 1 | 0 | 7.3 | 165.0 | 5.5 | 99.4% | — | — |
| near-miss-b | default | 76 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.6% | — | — |
| near-miss-c | baseline | 75 | 1 | 0 | 7.6 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 75 | 1 | 0 | 7.2 | 165.2 | 5.5 | 99.2% | — | — |
| near-miss-c | default | 75 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.2% | — | — |
| pfss-dhcs | baseline | 115 | 1 | 0 | 7.0 | 28.0 | 5.5 | — | — | — |
| pfss-dhcs | default | 115 | 1 | 0 | 9.9 | 137.2 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 117 | 1 | 0 | 7.2 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 117 | 1 | 0 | 42.8 | 247.4 | 5.5 | 99.3% | pfss ×116 | — |
| pfss-shadow-2 | baseline | 117 | 1 | 0 | 5.8 | 9.3 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 117 | 1 | 0 | 47.0 | 125.1 | 5.5 | 100.0% | pfss ×116 | — |
| pfss-shadow-3 | baseline | 117 | 1 | 0 | 6.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 117 | 1 | 0 | 9.8 | 247.5 | 5.5 | 99.3% | — | — |
| submitted | baseline | 68 | 0 | 0 | 7.2 | 246.7 | 5.5 | — | — | — |
| submitted | bayes | 68 | 0 | 0 | 7.1 | 164.9 | 5.5 | 99.5% | — | — |
| submitted | default | 68 | 0 | 0 | 7.7 | 165.7 | 5.5 | 99.5% | — | — |

## Schedule

Last cycle: 2026-12-06 12:00 UTC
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
| 20261204T060000Z | freeze | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T060000Z | freeze | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T060000Z | linear-v2 | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T120000Z | bayes-option | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T120000Z | bayes-option | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261204T180000Z | pfss-shadow | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261205T060000Z | pfss-shadow-3 | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261206T060000Z | benchlab | live | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261206T060000Z | benchlab | live | differs from staging | max |live - staging| 56.85 km/s |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 26

