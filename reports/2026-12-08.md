# Staging report 2026-12-08

Generated 2026-12-08 14:51 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-08 13:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 73 | 1 | 80.0 | 0.776 | 78.3 | 83.7 | 48.2 | 85.4 | 103.0 | 111.1 |
| bayes-option | bayes | 73 | 1 | 85.5 | 0.830 | 78.1 | 95.2 | 29.2 | 94.0 | 103.0 | 111.1 |
| bayes-option | default | 73 | 1 | 85.3 | 0.828 | 77.9 | 95.1 | 29.0 | 93.2 | 103.0 | 111.1 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 64 | 0 | 83.5 | 0.794 | 79.0 | 89.9 | 32.4 | 88.5 | 105.3 | 115.6 |
| freeze | baseline | 72 | 1 | 80.5 | 0.782 | 79.7 | 83.3 | 50.1 | 85.5 | 103.0 | 111.5 |
| freeze | bayes | 72 | 1 | 86.5 | 0.840 | 79.5 | 95.8 | 30.9 | 95.3 | 103.0 | 111.5 |
| freeze | default | 72 | 1 | 86.4 | 0.838 | 79.3 | 95.6 | 30.6 | 95.1 | 103.0 | 111.5 |
| linear-v2 | baseline | 160 | 1 | 107.2 | 0.815 | 83.4 | 138.3 | 36.2 | 132.1 | 131.6 | 132.9 |
| linear-v2 | default | 160 | 1 | 95.9 | 0.729 | 78.3 | 118.5 | 26.9 | 124.2 | 131.6 | 132.9 |
| near-miss-a | baseline | 72 | 1 | 81.5 | 0.791 | 80.3 | 84.7 | 49.9 | 85.2 | 103.0 | 111.5 |
| near-miss-a | bayes | 72 | 1 | 87.7 | 0.851 | 80.4 | 97.3 | 30.9 | 95.6 | 103.0 | 111.5 |
| near-miss-a | default | 72 | 1 | 88.6 | 0.860 | 82.5 | 97.0 | 33.5 | 98.3 | 103.0 | 111.5 |
| near-miss-b | baseline | 72 | 1 | 82.2 | 0.797 | 81.5 | 84.8 | 51.3 | 87.3 | 103.0 | 111.5 |
| near-miss-b | bayes | 72 | 1 | 88.1 | 0.856 | 81.3 | 97.2 | 31.9 | 97.2 | 103.0 | 111.5 |
| near-miss-b | default | 72 | 1 | 81.4 | 0.790 | 76.4 | 88.3 | 32.1 | 86.5 | 103.0 | 111.5 |
| near-miss-c | baseline | 71 | 1 | 81.7 | 0.792 | 80.4 | 84.9 | 49.7 | 84.1 | 103.2 | 112.0 |
| near-miss-c | bayes | 71 | 1 | 81.3 | 0.788 | 75.9 | 88.6 | 31.3 | 84.0 | 103.2 | 112.0 |
| near-miss-c | default | 71 | 1 | 81.0 | 0.785 | 75.6 | 88.4 | 31.0 | 83.6 | 103.2 | 112.0 |
| pfss-dhcs | baseline | 111 | 1 | 77.8 | 0.816 | 79.0 | 77.6 | 48.0 | 85.8 | 95.3 | 108.3 |
| pfss-dhcs | default | 111 | 1 | 78.9 | 0.828 | 76.2 | 82.1 | 35.9 | 93.7 | 95.3 | 108.3 |
| pfss-shadow | baseline | 113 | 1 | 87.9 | 0.881 | 80.8 | 97.4 | 43.5 | 89.6 | 99.8 | 113.7 |
| pfss-shadow | default | 113 | 1 | 84.3 | 0.845 | 80.6 | 88.8 | 38.9 | 103.8 | 99.8 | 113.7 |
| pfss-shadow-2 | baseline | 113 | 1 | 88.3 | 0.885 | 81.5 | 97.4 | 44.3 | 89.2 | 99.8 | 113.7 |
| pfss-shadow-2 | default | 113 | 1 | 84.6 | 0.848 | 81.1 | 88.9 | 39.4 | 103.4 | 99.8 | 113.7 |
| pfss-shadow-3 | baseline | 113 | 1 | 88.1 | 0.883 | 81.0 | 97.6 | 43.6 | 89.7 | 99.8 | 113.7 |
| pfss-shadow-3 | default | 113 | 1 | 84.5 | 0.846 | 80.8 | 88.9 | 39.0 | 103.7 | 99.8 | 113.7 |
| submitted | baseline | 64 | 0 | 84.1 | 0.799 | 84.0 | 86.3 | 52.7 | 88.9 | 105.3 | 115.6 |
| submitted | bayes | 64 | 0 | 83.5 | 0.794 | 79.0 | 89.9 | 32.4 | 88.4 | 105.3 | 115.6 |
| submitted | default | 64 | 0 | 83.5 | 0.794 | 79.0 | 89.9 | 32.4 | 88.4 | 105.3 | 115.6 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 64 | 0 | 82.2 | 0.781 | 81.1 | 85.2 | 49.7 | 87.4 | 105.3 | 115.6 |
| bayes-option | bayes | 64 | 0 | 87.7 | 0.833 | 80.7 | 96.9 | 29.3 | 96.1 | 105.3 | 115.6 |
| bayes-option | default | 64 | 0 | 87.5 | 0.831 | 80.5 | 96.7 | 29.1 | 95.3 | 105.3 | 115.6 |
| benchlab | live | 64 | 0 | 83.5 | 0.794 | 79.0 | 89.9 | 32.4 | 88.5 | 105.3 | 115.6 |
| freeze | baseline | 64 | 0 | 82.5 | 0.784 | 82.3 | 84.7 | 51.4 | 87.3 | 105.3 | 115.6 |
| freeze | bayes | 64 | 0 | 88.5 | 0.841 | 81.8 | 97.2 | 30.5 | 97.1 | 105.3 | 115.6 |
| freeze | default | 64 | 0 | 88.3 | 0.839 | 81.6 | 97.1 | 30.2 | 97.0 | 105.3 | 115.6 |
| linear-v2 | baseline | 64 | 0 | 81.9 | 0.778 | 81.4 | 84.3 | 50.6 | 85.1 | 105.3 | 115.6 |
| linear-v2 | default | 64 | 0 | 92.8 | 0.882 | 84.3 | 103.9 | 32.3 | 104.4 | 105.3 | 115.6 |
| near-miss-a | baseline | 64 | 0 | 83.5 | 0.793 | 82.9 | 86.2 | 51.3 | 86.9 | 105.3 | 115.6 |
| near-miss-a | bayes | 64 | 0 | 89.7 | 0.852 | 82.7 | 98.9 | 30.5 | 97.4 | 105.3 | 115.6 |
| near-miss-a | default | 64 | 0 | 90.6 | 0.861 | 84.8 | 98.6 | 32.7 | 100.1 | 105.3 | 115.6 |
| near-miss-b | baseline | 64 | 0 | 84.3 | 0.800 | 84.2 | 86.3 | 52.8 | 89.2 | 105.3 | 115.6 |
| near-miss-b | bayes | 64 | 0 | 90.2 | 0.857 | 83.7 | 98.8 | 31.6 | 99.1 | 105.3 | 115.6 |
| near-miss-b | default | 64 | 0 | 83.3 | 0.792 | 78.7 | 89.9 | 31.9 | 88.2 | 105.3 | 115.6 |
| near-miss-c | baseline | 64 | 0 | 83.3 | 0.792 | 82.6 | 86.1 | 50.7 | 85.4 | 105.3 | 115.6 |
| near-miss-c | bayes | 64 | 0 | 82.9 | 0.787 | 77.7 | 89.8 | 30.7 | 85.1 | 105.3 | 115.6 |
| near-miss-c | default | 64 | 0 | 82.5 | 0.784 | 77.4 | 89.7 | 30.3 | 84.8 | 105.3 | 115.6 |
| pfss-dhcs | baseline | 64 | 0 | 84.0 | 0.798 | 83.8 | 86.2 | 52.4 | 88.8 | 105.3 | 115.6 |
| pfss-dhcs | default | 64 | 0 | 89.8 | 0.853 | 83.1 | 98.5 | 31.0 | 98.4 | 105.3 | 115.6 |
| pfss-shadow | baseline | 64 | 0 | 83.3 | 0.791 | 82.7 | 85.8 | 51.3 | 89.7 | 105.3 | 115.6 |
| pfss-shadow | default | 64 | 0 | 94.2 | 0.895 | 85.9 | 105.1 | 32.8 | 108.4 | 105.3 | 115.6 |
| pfss-shadow-2 | baseline | 64 | 0 | 84.0 | 0.798 | 83.8 | 86.2 | 52.4 | 88.8 | 105.3 | 115.6 |
| pfss-shadow-2 | default | 64 | 0 | 94.8 | 0.900 | 86.6 | 105.4 | 33.6 | 107.5 | 105.3 | 115.6 |
| pfss-shadow-3 | baseline | 64 | 0 | 83.8 | 0.796 | 83.1 | 86.5 | 51.4 | 89.9 | 105.3 | 115.6 |
| pfss-shadow-3 | default | 64 | 0 | 94.6 | 0.898 | 86.2 | 105.5 | 33.0 | 108.1 | 105.3 | 115.6 |
| submitted | baseline | 64 | 0 | 84.1 | 0.799 | 84.0 | 86.3 | 52.7 | 88.9 | 105.3 | 115.6 |
| submitted | bayes | 64 | 0 | 83.5 | 0.794 | 79.0 | 89.9 | 32.4 | 88.4 | 105.3 | 115.6 |
| submitted | default | 64 | 0 | 83.5 | 0.794 | 79.0 | 89.9 | 32.4 | 88.4 | 105.3 | 115.6 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 8.0 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 7.0 | 165.1 | 5.5 | 96.8% | — | — |
| bayes-option | default | 28 | 0 | 0 | 9.6 | 247.5 | 5.5 | 96.8% | — | — |
| benchlab | live | 28 | 0 | 0 | 42.0 | 55.0 | 3.4 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 7.9 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.0 | 165.0 | 5.5 | 98.4% | — | — |
| freeze | default | 28 | 0 | 0 | 9.9 | 247.5 | 5.5 | 98.4% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 7.8 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 8.1 | 247.5 | 5.5 | 94.2% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.7 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 7.5 | 165.0 | 5.5 | 98.4% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.3 | 247.3 | 5.5 | 98.4% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.2 | 23.3 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 7.5 | 121.0 | 5.5 | 100.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.8 | 130.0 | 5.5 | 100.0% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 7.7 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 7.6 | 165.2 | 5.5 | 97.8% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 9.9 | 247.4 | 5.5 | 97.8% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 7.7 | 28.0 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.9 | 104.6 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 8.1 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 247.4 | 5.5 | 94.2% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 6.3 | 9.8 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 125.1 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 6.3 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.8 | 247.5 | 5.5 | 97.1% | — | — |
| submitted | baseline | 28 | 0 | 0 | 6.6 | 9.7 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.1 | 80.9 | 5.5 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 7.9 | 82.8 | 5.5 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 85 | 1 | 0 | 8.0 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 85 | 1 | 0 | 7.0 | 165.1 | 5.5 | 98.4% | — | — |
| bayes-option | default | 85 | 1 | 0 | 9.7 | 247.5 | 5.5 | 98.4% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 76 | 0 | 0 | 42.0 | 101.0 | 3.0 | 99.6% | — | — |
| freeze | baseline | 84 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 84 | 1 | 0 | 7.0 | 165.0 | 5.5 | 99.5% | — | — |
| freeze | default | 84 | 1 | 0 | 9.7 | 247.5 | 5.5 | 99.5% | — | — |
| linear-v2 | baseline | 172 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 172 | 1 | 0 | 7.2 | 247.5 | 5.5 | 98.1% | — | — |
| near-miss-a | baseline | 84 | 1 | 0 | 6.5 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 84 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.5% | — | — |
| near-miss-a | default | 84 | 1 | 0 | 9.6 | 247.3 | 5.5 | 99.5% | — | — |
| near-miss-b | baseline | 84 | 1 | 0 | 6.8 | 246.7 | 5.5 | — | — | — |
| near-miss-b | bayes | 84 | 1 | 0 | 7.3 | 165.0 | 5.5 | 99.5% | — | — |
| near-miss-b | default | 84 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.6% | — | — |
| near-miss-c | baseline | 83 | 1 | 0 | 7.3 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 83 | 1 | 0 | 7.2 | 165.2 | 5.5 | 99.2% | — | — |
| near-miss-c | default | 83 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.2% | — | — |
| pfss-dhcs | baseline | 123 | 1 | 0 | 7.0 | 28.0 | 5.5 | — | — | — |
| pfss-dhcs | default | 123 | 1 | 0 | 9.9 | 137.2 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 125 | 1 | 0 | 7.2 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 125 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.7% | pfss ×124 | — |
| pfss-shadow-2 | baseline | 125 | 1 | 0 | 6.1 | 9.8 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 125 | 1 | 0 | 47.0 | 125.1 | 5.5 | 100.0% | pfss ×124 | — |
| pfss-shadow-3 | baseline | 125 | 1 | 0 | 6.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 125 | 1 | 0 | 9.8 | 247.5 | 5.5 | 99.3% | — | — |
| submitted | baseline | 76 | 0 | 0 | 7.0 | 246.7 | 5.5 | — | — | — |
| submitted | bayes | 76 | 0 | 0 | 7.1 | 164.9 | 5.5 | 99.6% | — | — |
| submitted | default | 76 | 0 | 0 | 7.6 | 165.7 | 5.5 | 99.6% | — | — |

## Schedule

Last cycle: 2026-12-08 12:00 UTC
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
| 20261208T000000Z | pfss-shadow | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 27

