# Staging report 2026-12-09

Generated 2026-12-09 17:17 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-09 14:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 77 | 1 | 77.9 | 0.766 | 77.3 | 80.5 | 47.1 | 83.3 | 101.7 | 111.9 |
| bayes-option | bayes | 77 | 1 | 83.3 | 0.819 | 77.1 | 91.6 | 27.9 | 90.6 | 101.7 | 111.9 |
| bayes-option | default | 77 | 1 | 83.3 | 0.819 | 76.9 | 91.7 | 27.6 | 89.8 | 101.7 | 111.9 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 68 | 0 | 81.5 | 0.786 | 78.0 | 86.6 | 31.6 | 85.9 | 103.6 | 116.0 |
| freeze | baseline | 76 | 1 | 78.4 | 0.771 | 78.7 | 80.1 | 48.8 | 83.3 | 101.7 | 112.2 |
| freeze | bayes | 76 | 1 | 84.2 | 0.828 | 78.4 | 92.1 | 29.5 | 91.9 | 101.7 | 112.2 |
| freeze | default | 76 | 1 | 84.2 | 0.828 | 78.2 | 92.3 | 29.1 | 91.7 | 101.7 | 112.2 |
| linear-v2 | baseline | 164 | 1 | 106.5 | 0.812 | 82.9 | 137.4 | 36.0 | 131.1 | 131.1 | 133.9 |
| linear-v2 | default | 164 | 1 | 95.5 | 0.728 | 78.0 | 118.0 | 26.0 | 123.0 | 131.1 | 133.9 |
| near-miss-a | baseline | 76 | 1 | 79.3 | 0.780 | 79.2 | 81.5 | 48.7 | 82.9 | 101.7 | 112.2 |
| near-miss-a | bayes | 76 | 1 | 85.3 | 0.839 | 79.2 | 93.5 | 29.5 | 92.1 | 101.7 | 112.2 |
| near-miss-a | default | 76 | 1 | 86.4 | 0.850 | 81.4 | 93.5 | 32.1 | 94.8 | 101.7 | 112.2 |
| near-miss-b | baseline | 76 | 1 | 80.0 | 0.787 | 80.4 | 81.6 | 50.0 | 85.0 | 101.7 | 112.2 |
| near-miss-b | bayes | 76 | 1 | 85.8 | 0.844 | 80.1 | 93.4 | 30.5 | 93.6 | 101.7 | 112.2 |
| near-miss-b | default | 76 | 1 | 79.8 | 0.785 | 75.6 | 85.9 | 30.8 | 83.8 | 101.7 | 112.2 |
| near-miss-c | baseline | 75 | 1 | 79.5 | 0.780 | 79.3 | 81.6 | 48.5 | 82.0 | 101.9 | 112.7 |
| near-miss-c | bayes | 75 | 1 | 79.5 | 0.780 | 75.1 | 85.6 | 30.4 | 81.6 | 101.9 | 112.7 |
| near-miss-c | default | 75 | 1 | 79.4 | 0.779 | 74.8 | 85.9 | 29.8 | 81.1 | 101.9 | 112.7 |
| pfss-dhcs | baseline | 115 | 1 | 77.0 | 0.814 | 78.3 | 76.7 | 47.3 | 84.7 | 94.7 | 109.7 |
| pfss-dhcs | default | 115 | 1 | 78.0 | 0.824 | 75.6 | 80.8 | 34.6 | 91.9 | 94.7 | 109.7 |
| pfss-shadow | baseline | 117 | 1 | 87.2 | 0.878 | 80.1 | 96.7 | 43.0 | 88.4 | 99.3 | 115.2 |
| pfss-shadow | default | 117 | 1 | 83.6 | 0.841 | 80.0 | 87.9 | 37.2 | 101.9 | 99.3 | 115.2 |
| pfss-shadow-2 | baseline | 117 | 1 | 87.6 | 0.882 | 80.7 | 96.7 | 43.7 | 88.0 | 99.3 | 115.2 |
| pfss-shadow-2 | default | 117 | 1 | 83.8 | 0.844 | 80.5 | 87.9 | 37.7 | 101.5 | 99.3 | 115.2 |
| pfss-shadow-3 | baseline | 117 | 1 | 87.4 | 0.880 | 80.3 | 96.8 | 43.1 | 88.5 | 99.3 | 115.2 |
| pfss-shadow-3 | default | 117 | 1 | 83.7 | 0.843 | 80.2 | 88.0 | 37.3 | 101.8 | 99.3 | 115.2 |
| submitted | baseline | 68 | 0 | 81.7 | 0.789 | 82.7 | 82.6 | 51.2 | 86.2 | 103.6 | 116.0 |
| submitted | bayes | 68 | 0 | 81.5 | 0.786 | 77.9 | 86.7 | 31.3 | 85.4 | 103.6 | 116.0 |
| submitted | default | 68 | 0 | 81.5 | 0.786 | 77.9 | 86.7 | 31.3 | 85.4 | 103.6 | 116.0 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 68 | 0 | 79.8 | 0.771 | 79.9 | 81.6 | 48.4 | 84.9 | 103.6 | 116.0 |
| bayes-option | bayes | 68 | 0 | 85.1 | 0.822 | 79.5 | 92.7 | 27.9 | 92.4 | 103.6 | 116.0 |
| bayes-option | default | 68 | 0 | 85.1 | 0.821 | 79.3 | 92.9 | 27.5 | 91.6 | 103.6 | 116.0 |
| benchlab | live | 68 | 0 | 81.5 | 0.786 | 78.0 | 86.6 | 31.6 | 85.9 | 103.6 | 116.0 |
| freeze | baseline | 68 | 0 | 80.2 | 0.774 | 81.0 | 81.2 | 50.0 | 84.8 | 103.6 | 116.0 |
| freeze | bayes | 68 | 0 | 85.9 | 0.829 | 80.5 | 93.2 | 29.0 | 93.3 | 103.6 | 116.0 |
| freeze | default | 68 | 0 | 85.9 | 0.829 | 80.4 | 93.3 | 28.6 | 93.2 | 103.6 | 116.0 |
| linear-v2 | baseline | 68 | 0 | 79.6 | 0.768 | 80.2 | 80.9 | 49.2 | 82.7 | 103.6 | 116.0 |
| linear-v2 | default | 68 | 0 | 90.6 | 0.874 | 83.1 | 100.3 | 30.1 | 100.4 | 103.6 | 116.0 |
| near-miss-a | baseline | 68 | 0 | 81.1 | 0.783 | 81.6 | 82.5 | 49.9 | 84.4 | 103.6 | 116.0 |
| near-miss-a | bayes | 68 | 0 | 87.1 | 0.840 | 81.4 | 94.7 | 29.0 | 93.6 | 103.6 | 116.0 |
| near-miss-a | default | 68 | 0 | 88.1 | 0.851 | 83.5 | 94.7 | 31.3 | 96.3 | 103.6 | 116.0 |
| near-miss-b | baseline | 68 | 0 | 81.8 | 0.790 | 82.9 | 82.7 | 51.4 | 86.6 | 103.6 | 116.0 |
| near-miss-b | bayes | 68 | 0 | 87.5 | 0.845 | 82.3 | 94.6 | 30.1 | 95.2 | 103.6 | 116.0 |
| near-miss-b | default | 68 | 0 | 81.5 | 0.787 | 77.7 | 87.1 | 30.5 | 85.2 | 103.6 | 116.0 |
| near-miss-c | baseline | 68 | 0 | 80.9 | 0.781 | 81.3 | 82.4 | 49.3 | 83.0 | 103.6 | 116.0 |
| near-miss-c | bayes | 68 | 0 | 80.8 | 0.780 | 76.8 | 86.5 | 29.8 | 82.4 | 103.6 | 116.0 |
| near-miss-c | default | 68 | 0 | 80.7 | 0.779 | 76.4 | 86.7 | 29.0 | 81.9 | 103.6 | 116.0 |
| pfss-dhcs | baseline | 68 | 0 | 81.6 | 0.788 | 82.5 | 82.6 | 51.0 | 86.1 | 103.6 | 116.0 |
| pfss-dhcs | default | 68 | 0 | 87.3 | 0.842 | 81.9 | 94.6 | 29.3 | 94.5 | 103.6 | 116.0 |
| pfss-shadow | baseline | 68 | 0 | 80.9 | 0.780 | 81.4 | 82.2 | 49.9 | 87.0 | 103.6 | 116.0 |
| pfss-shadow | default | 68 | 0 | 91.9 | 0.887 | 84.6 | 101.4 | 30.6 | 104.2 | 103.6 | 116.0 |
| pfss-shadow-2 | baseline | 68 | 0 | 81.6 | 0.788 | 82.5 | 82.6 | 51.0 | 86.1 | 103.6 | 116.0 |
| pfss-shadow-2 | default | 68 | 0 | 92.4 | 0.892 | 85.4 | 101.7 | 31.3 | 103.3 | 103.6 | 116.0 |
| pfss-shadow-3 | baseline | 68 | 0 | 81.4 | 0.785 | 81.9 | 82.8 | 50.0 | 87.1 | 103.6 | 116.0 |
| pfss-shadow-3 | default | 68 | 0 | 92.2 | 0.890 | 84.9 | 101.8 | 30.7 | 103.9 | 103.6 | 116.0 |
| submitted | baseline | 68 | 0 | 81.7 | 0.789 | 82.7 | 82.6 | 51.2 | 86.2 | 103.6 | 116.0 |
| submitted | bayes | 68 | 0 | 81.5 | 0.786 | 77.9 | 86.7 | 31.3 | 85.4 | 103.6 | 116.0 |
| submitted | default | 68 | 0 | 81.5 | 0.786 | 77.9 | 86.7 | 31.3 | 85.4 | 103.6 | 116.0 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 8.0 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 7.0 | 165.1 | 5.5 | 96.8% | — | — |
| bayes-option | default | 28 | 0 | 0 | 9.6 | 247.5 | 5.5 | 96.8% | — | — |
| benchlab | live | 28 | 0 | 0 | 44.0 | 55.0 | 3.0 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 7.9 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.1 | 165.0 | 5.5 | 98.4% | — | — |
| freeze | default | 28 | 0 | 0 | 9.8 | 247.5 | 5.5 | 98.4% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 7.8 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 7.7 | 247.5 | 5.5 | 94.2% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.3 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 7.5 | 165.0 | 5.5 | 98.4% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.1 | 247.3 | 5.5 | 98.4% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.8 | 23.3 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 7.7 | 121.0 | 5.5 | 100.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.8 | 130.0 | 5.5 | 100.0% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 7.7 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 7.6 | 165.2 | 5.5 | 97.8% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 10.0 | 247.4 | 5.5 | 97.8% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 8.0 | 28.0 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 10.0 | 104.6 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 8.1 | 246.8 | 5.6 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 247.4 | 5.6 | 94.2% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 7.0 | 9.8 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 47.0 | 125.1 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 6.3 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.6 | 247.5 | 5.5 | 97.1% | — | — |
| submitted | baseline | 28 | 0 | 0 | 6.2 | 12.0 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.2 | 80.9 | 5.5 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 7.8 | 82.8 | 5.5 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 89 | 1 | 0 | 8.0 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 89 | 1 | 0 | 7.0 | 165.1 | 5.5 | 98.5% | — | — |
| bayes-option | default | 89 | 1 | 0 | 9.7 | 247.5 | 5.5 | 98.5% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 80 | 0 | 0 | 42.0 | 101.0 | 3.0 | 99.6% | — | — |
| freeze | baseline | 88 | 1 | 0 | 6.9 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 88 | 1 | 0 | 7.0 | 165.0 | 5.5 | 99.5% | — | — |
| freeze | default | 88 | 1 | 0 | 9.7 | 247.5 | 5.5 | 99.5% | — | — |
| linear-v2 | baseline | 176 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| linear-v2 | default | 176 | 1 | 0 | 7.1 | 247.5 | 5.5 | 98.1% | — | — |
| near-miss-a | baseline | 88 | 1 | 0 | 6.2 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 88 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.5% | — | — |
| near-miss-a | default | 88 | 1 | 0 | 9.6 | 247.3 | 5.5 | 99.5% | — | — |
| near-miss-b | baseline | 88 | 1 | 0 | 6.8 | 246.7 | 5.5 | — | — | — |
| near-miss-b | bayes | 88 | 1 | 0 | 7.3 | 165.0 | 5.5 | 99.5% | — | — |
| near-miss-b | default | 88 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.6% | — | — |
| near-miss-c | baseline | 87 | 1 | 0 | 7.3 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 87 | 1 | 0 | 7.2 | 165.2 | 5.5 | 99.3% | — | — |
| near-miss-c | default | 87 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.3% | — | — |
| pfss-dhcs | baseline | 127 | 1 | 0 | 7.0 | 28.0 | 5.5 | — | — | — |
| pfss-dhcs | default | 127 | 1 | 0 | 9.9 | 137.2 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 129 | 1 | 0 | 7.2 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 129 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.7% | pfss ×128 | — |
| pfss-shadow-2 | baseline | 129 | 1 | 0 | 6.2 | 9.8 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 129 | 1 | 0 | 47.0 | 125.1 | 5.5 | 100.0% | pfss ×128 | — |
| pfss-shadow-3 | baseline | 129 | 1 | 0 | 5.9 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 129 | 1 | 0 | 9.8 | 247.5 | 5.5 | 99.4% | — | — |
| submitted | baseline | 80 | 0 | 0 | 6.8 | 246.7 | 5.5 | — | — | — |
| submitted | bayes | 80 | 0 | 0 | 7.1 | 164.9 | 5.5 | 99.6% | — | — |
| submitted | default | 80 | 0 | 0 | 7.6 | 165.7 | 5.5 | 99.6% | — | — |

## Schedule

Last cycle: 2026-12-09 12:00 UTC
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

