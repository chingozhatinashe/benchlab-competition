# Staging report 2026-12-07

Generated 2026-12-07 14:08 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-07 12:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 69 | 1 | 78.4 | 0.741 | 74.4 | 84.9 | 45.5 | 90.0 | 105.7 | 103.9 |
| bayes-option | bayes | 69 | 1 | 84.2 | 0.797 | 73.8 | 97.9 | 25.6 | 100.0 | 105.7 | 103.9 |
| bayes-option | default | 69 | 1 | 84.3 | 0.797 | 73.9 | 97.9 | 25.6 | 99.3 | 105.7 | 103.9 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 60 | 0 | 81.6 | 0.753 | 74.3 | 91.5 | 28.5 | 93.4 | 108.4 | 108.1 |
| freeze | baseline | 68 | 1 | 78.9 | 0.746 | 75.9 | 84.3 | 47.4 | 90.0 | 105.7 | 104.3 |
| freeze | bayes | 68 | 1 | 85.3 | 0.806 | 75.2 | 98.4 | 27.4 | 101.5 | 105.7 | 104.3 |
| freeze | default | 68 | 1 | 85.4 | 0.807 | 75.4 | 98.5 | 27.3 | 101.4 | 105.7 | 104.3 |
| linear-v2 | baseline | 156 | 1 | 106.4 | 0.805 | 81.8 | 138.8 | 34.7 | 133.7 | 132.2 | 129.9 |
| linear-v2 | default | 156 | 1 | 95.2 | 0.720 | 76.7 | 119.0 | 25.5 | 125.9 | 132.2 | 129.9 |
| near-miss-a | baseline | 68 | 1 | 80.0 | 0.756 | 76.6 | 85.9 | 47.3 | 89.6 | 105.7 | 104.3 |
| near-miss-a | bayes | 68 | 1 | 86.5 | 0.819 | 76.2 | 100.1 | 27.4 | 101.7 | 105.7 | 104.3 |
| near-miss-a | default | 68 | 1 | 87.1 | 0.824 | 78.0 | 99.1 | 29.9 | 104.1 | 105.7 | 104.3 |
| near-miss-b | baseline | 68 | 1 | 80.7 | 0.763 | 77.8 | 86.0 | 48.8 | 91.9 | 105.7 | 104.3 |
| near-miss-b | bayes | 68 | 1 | 87.0 | 0.823 | 77.1 | 99.9 | 28.4 | 103.4 | 105.7 | 104.3 |
| near-miss-b | default | 68 | 1 | 79.9 | 0.756 | 72.3 | 90.1 | 28.9 | 91.5 | 105.7 | 104.3 |
| near-miss-c | baseline | 67 | 1 | 80.1 | 0.756 | 76.7 | 86.0 | 47.0 | 88.3 | 105.9 | 104.7 |
| near-miss-c | bayes | 67 | 1 | 79.3 | 0.749 | 71.4 | 90.0 | 27.7 | 88.3 | 105.9 | 104.7 |
| near-miss-c | default | 67 | 1 | 79.5 | 0.751 | 71.5 | 90.2 | 27.7 | 88.2 | 105.9 | 104.7 |
| pfss-dhcs | baseline | 107 | 1 | 76.5 | 0.790 | 76.5 | 77.8 | 46.1 | 88.2 | 96.8 | 103.9 |
| pfss-dhcs | default | 107 | 1 | 77.9 | 0.804 | 73.3 | 83.1 | 33.7 | 97.3 | 96.8 | 103.9 |
| pfss-shadow | baseline | 109 | 1 | 87.1 | 0.863 | 79.2 | 97.7 | 42.2 | 91.3 | 100.9 | 109.4 |
| pfss-shadow | default | 109 | 1 | 84.1 | 0.833 | 79.1 | 90.0 | 37.8 | 107.0 | 100.9 | 109.4 |
| pfss-shadow-2 | baseline | 109 | 1 | 87.1 | 0.863 | 79.2 | 97.7 | 42.2 | 91.3 | 100.9 | 109.4 |
| pfss-shadow-2 | default | 109 | 1 | 84.0 | 0.832 | 79.0 | 90.0 | 37.7 | 106.8 | 100.9 | 109.4 |
| pfss-shadow-3 | baseline | 109 | 1 | 87.1 | 0.863 | 79.2 | 97.7 | 42.2 | 91.3 | 100.9 | 109.4 |
| pfss-shadow-3 | default | 109 | 1 | 84.0 | 0.832 | 79.0 | 90.0 | 37.7 | 106.8 | 100.9 | 109.4 |
| submitted | baseline | 60 | 0 | 82.7 | 0.763 | 80.2 | 87.6 | 50.0 | 93.6 | 108.4 | 108.1 |
| submitted | bayes | 60 | 0 | 81.7 | 0.754 | 74.3 | 91.5 | 28.6 | 93.3 | 108.4 | 108.1 |
| submitted | default | 60 | 0 | 81.7 | 0.754 | 74.3 | 91.5 | 28.6 | 93.3 | 108.4 | 108.1 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 60 | 0 | 80.7 | 0.744 | 77.2 | 86.5 | 46.9 | 92.2 | 108.4 | 108.1 |
| bayes-option | bayes | 60 | 0 | 86.4 | 0.798 | 76.3 | 99.7 | 25.4 | 102.5 | 108.4 | 108.1 |
| bayes-option | default | 60 | 0 | 86.5 | 0.799 | 76.4 | 99.8 | 25.4 | 101.8 | 108.4 | 108.1 |
| benchlab | live | 60 | 0 | 81.6 | 0.753 | 74.3 | 91.5 | 28.5 | 93.4 | 108.4 | 108.1 |
| freeze | baseline | 60 | 0 | 81.0 | 0.747 | 78.4 | 85.9 | 48.7 | 92.0 | 108.4 | 108.1 |
| freeze | bayes | 60 | 0 | 87.3 | 0.806 | 77.4 | 100.1 | 26.7 | 103.6 | 108.4 | 108.1 |
| freeze | default | 60 | 0 | 87.4 | 0.807 | 77.6 | 100.2 | 26.6 | 103.5 | 108.4 | 108.1 |
| linear-v2 | baseline | 60 | 0 | 80.3 | 0.741 | 77.5 | 85.6 | 47.8 | 89.7 | 108.4 | 108.1 |
| linear-v2 | default | 60 | 0 | 93.0 | 0.858 | 81.2 | 108.3 | 29.4 | 112.0 | 108.4 | 108.1 |
| near-miss-a | baseline | 60 | 0 | 82.0 | 0.757 | 79.1 | 87.5 | 48.5 | 91.6 | 108.4 | 108.1 |
| near-miss-a | bayes | 60 | 0 | 88.6 | 0.818 | 78.5 | 101.9 | 26.7 | 103.8 | 108.4 | 108.1 |
| near-miss-a | default | 60 | 0 | 89.1 | 0.822 | 80.2 | 100.9 | 28.8 | 106.2 | 108.4 | 108.1 |
| near-miss-b | baseline | 60 | 0 | 82.8 | 0.764 | 80.4 | 87.7 | 50.1 | 93.9 | 108.4 | 108.1 |
| near-miss-b | bayes | 60 | 0 | 89.2 | 0.823 | 79.5 | 101.8 | 27.9 | 105.6 | 108.4 | 108.1 |
| near-miss-b | default | 60 | 0 | 81.9 | 0.756 | 74.5 | 91.9 | 28.4 | 93.5 | 108.4 | 108.1 |
| near-miss-c | baseline | 60 | 0 | 81.9 | 0.756 | 78.8 | 87.4 | 47.9 | 89.9 | 108.4 | 108.1 |
| near-miss-c | bayes | 60 | 0 | 80.9 | 0.747 | 73.1 | 91.4 | 26.8 | 89.8 | 108.4 | 108.1 |
| near-miss-c | default | 60 | 0 | 81.1 | 0.748 | 73.2 | 91.6 | 26.7 | 89.8 | 108.4 | 108.1 |
| pfss-dhcs | baseline | 60 | 0 | 82.6 | 0.762 | 80.1 | 87.5 | 49.7 | 93.5 | 108.4 | 108.1 |
| pfss-dhcs | default | 60 | 0 | 89.0 | 0.821 | 79.3 | 101.7 | 27.4 | 105.0 | 108.4 | 108.1 |
| pfss-shadow | baseline | 60 | 0 | 82.6 | 0.762 | 80.1 | 87.5 | 49.7 | 93.5 | 108.4 | 108.1 |
| pfss-shadow | default | 60 | 0 | 95.2 | 0.878 | 83.9 | 109.9 | 30.8 | 115.6 | 108.4 | 108.1 |
| pfss-shadow-2 | baseline | 60 | 0 | 82.6 | 0.762 | 80.1 | 87.5 | 49.7 | 93.5 | 108.4 | 108.1 |
| pfss-shadow-2 | default | 60 | 0 | 95.0 | 0.877 | 83.7 | 109.8 | 30.7 | 115.1 | 108.4 | 108.1 |
| pfss-shadow-3 | baseline | 60 | 0 | 82.6 | 0.762 | 80.1 | 87.5 | 49.7 | 93.5 | 108.4 | 108.1 |
| pfss-shadow-3 | default | 60 | 0 | 95.0 | 0.877 | 83.7 | 109.8 | 30.7 | 115.1 | 108.4 | 108.1 |
| submitted | baseline | 60 | 0 | 82.7 | 0.763 | 80.2 | 87.6 | 50.0 | 93.6 | 108.4 | 108.1 |
| submitted | bayes | 60 | 0 | 81.7 | 0.754 | 74.3 | 91.5 | 28.6 | 93.3 | 108.4 | 108.1 |
| submitted | default | 60 | 0 | 81.7 | 0.754 | 74.3 | 91.5 | 28.6 | 93.3 | 108.4 | 108.1 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 8.0 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 7.0 | 165.1 | 5.5 | 96.8% | — | — |
| bayes-option | default | 28 | 0 | 0 | 9.6 | 247.5 | 5.5 | 96.8% | — | — |
| benchlab | live | 28 | 0 | 0 | 43.5 | 52.0 | 3.7 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 6.8 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.0 | 165.0 | 5.5 | 98.4% | — | — |
| freeze | default | 28 | 0 | 0 | 9.7 | 247.5 | 5.5 | 98.4% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 7.6 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 8.2 | 247.5 | 5.5 | 94.2% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.9 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 7.2 | 165.0 | 5.5 | 98.4% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.1 | 247.3 | 5.5 | 98.4% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.1 | 23.3 | 5.4 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 7.8 | 121.0 | 5.4 | 100.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.6 | 130.0 | 5.4 | 100.0% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 7.6 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 7.9 | 165.2 | 5.5 | 97.8% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 9.9 | 247.4 | 5.5 | 97.8% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 7.7 | 28.0 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.9 | 104.6 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 8.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 247.4 | 5.5 | 97.1% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 6.3 | 9.1 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 125.1 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 7.7 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.8 | 247.5 | 5.5 | 97.1% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.1 | 9.7 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.6 | 80.9 | 5.5 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 8.1 | 82.8 | 5.5 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 81 | 1 | 0 | 8.0 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 81 | 1 | 0 | 7.0 | 165.1 | 5.5 | 98.3% | — | — |
| bayes-option | default | 81 | 1 | 0 | 9.7 | 247.5 | 5.5 | 98.3% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 72 | 0 | 0 | 42.0 | 101.0 | 3.0 | 99.6% | — | — |
| freeze | baseline | 80 | 1 | 0 | 6.9 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 80 | 1 | 0 | 7.0 | 165.0 | 5.5 | 99.4% | — | — |
| freeze | default | 80 | 1 | 0 | 9.6 | 247.5 | 5.5 | 99.4% | — | — |
| linear-v2 | baseline | 168 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 168 | 1 | 0 | 7.2 | 247.5 | 5.5 | 98.1% | — | — |
| near-miss-a | baseline | 80 | 1 | 0 | 6.5 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 80 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.4% | — | — |
| near-miss-a | default | 80 | 1 | 0 | 9.6 | 247.3 | 5.5 | 99.4% | — | — |
| near-miss-b | baseline | 80 | 1 | 0 | 6.8 | 246.7 | 5.5 | — | — | — |
| near-miss-b | bayes | 80 | 1 | 0 | 7.3 | 165.0 | 5.5 | 99.4% | — | — |
| near-miss-b | default | 80 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.6% | — | — |
| near-miss-c | baseline | 79 | 1 | 0 | 7.4 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 79 | 1 | 0 | 7.2 | 165.2 | 5.5 | 99.2% | — | — |
| near-miss-c | default | 79 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.2% | — | — |
| pfss-dhcs | baseline | 119 | 1 | 0 | 7.0 | 28.0 | 5.5 | — | — | — |
| pfss-dhcs | default | 119 | 1 | 0 | 9.9 | 137.2 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 121 | 1 | 0 | 7.2 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 121 | 1 | 0 | 42.8 | 247.4 | 5.5 | 99.3% | pfss ×120 | — |
| pfss-shadow-2 | baseline | 121 | 1 | 0 | 6.2 | 9.3 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 121 | 1 | 0 | 47.0 | 125.1 | 5.5 | 100.0% | pfss ×120 | — |
| pfss-shadow-3 | baseline | 121 | 1 | 0 | 6.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 121 | 1 | 0 | 9.8 | 247.5 | 5.5 | 99.3% | — | — |
| submitted | baseline | 72 | 0 | 0 | 7.2 | 246.7 | 5.5 | — | — | — |
| submitted | bayes | 72 | 0 | 0 | 7.1 | 164.9 | 5.5 | 99.6% | — | — |
| submitted | default | 72 | 0 | 0 | 7.7 | 165.7 | 5.5 | 99.6% | — | — |

## Schedule

Last cycle: 2026-12-07 12:00 UTC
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

source not ok: 56, vs staging: 27

