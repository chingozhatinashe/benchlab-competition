# Staging report 2026-12-14

Generated 2026-12-14 19:58 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-14 17:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 97 | 1 | 72.7 | 0.755 | 71.8 | 75.0 | 45.1 | 78.8 | 96.2 | 100.7 |
| bayes-option | bayes | 97 | 1 | 77.0 | 0.800 | 71.0 | 84.7 | 25.7 | 84.8 | 96.2 | 100.7 |
| bayes-option | default | 97 | 1 | 77.2 | 0.802 | 71.1 | 85.1 | 25.4 | 84.4 | 96.2 | 100.7 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 88 | 0 | 75.1 | 0.768 | 71.8 | 79.6 | 30.1 | 80.9 | 97.8 | 103.3 |
| freeze | baseline | 96 | 1 | 73.0 | 0.759 | 72.9 | 74.6 | 46.5 | 78.6 | 96.3 | 101.0 |
| freeze | bayes | 96 | 1 | 77.9 | 0.809 | 72.0 | 85.3 | 26.9 | 86.0 | 96.3 | 101.0 |
| freeze | default | 96 | 1 | 78.1 | 0.811 | 72.1 | 85.7 | 26.6 | 86.0 | 96.3 | 101.0 |
| linear-v2 | baseline | 184 | 1 | 103.8 | 0.811 | 79.3 | 136.4 | 36.4 | 127.9 | 128.0 | 129.3 |
| linear-v2 | default | 184 | 1 | 93.1 | 0.727 | 74.8 | 116.9 | 25.4 | 120.1 | 128.0 | 129.3 |
| near-miss-a | baseline | 96 | 1 | 73.7 | 0.766 | 73.3 | 75.6 | 46.4 | 78.3 | 96.3 | 101.0 |
| near-miss-a | bayes | 96 | 1 | 78.8 | 0.818 | 72.7 | 86.4 | 26.9 | 86.2 | 96.3 | 101.0 |
| near-miss-a | default | 96 | 1 | 80.2 | 0.833 | 75.2 | 86.7 | 29.6 | 89.5 | 96.3 | 101.0 |
| near-miss-b | baseline | 96 | 1 | 74.2 | 0.771 | 74.3 | 75.7 | 47.4 | 80.0 | 96.3 | 101.0 |
| near-miss-b | bayes | 96 | 1 | 79.1 | 0.822 | 73.4 | 86.3 | 27.7 | 87.4 | 96.3 | 101.0 |
| near-miss-b | default | 96 | 1 | 74.3 | 0.772 | 70.3 | 79.7 | 29.5 | 79.7 | 96.3 | 101.0 |
| near-miss-c | baseline | 95 | 1 | 73.8 | 0.765 | 73.3 | 75.7 | 46.2 | 77.5 | 96.4 | 101.2 |
| near-miss-c | bayes | 95 | 1 | 73.8 | 0.765 | 69.7 | 79.1 | 29.3 | 77.7 | 96.4 | 101.2 |
| near-miss-c | default | 95 | 1 | 74.0 | 0.767 | 69.6 | 79.7 | 28.7 | 77.4 | 96.4 | 101.2 |
| pfss-dhcs | baseline | 135 | 1 | 73.2 | 0.795 | 74.1 | 73.0 | 46.3 | 80.6 | 92.1 | 102.8 |
| pfss-dhcs | default | 135 | 1 | 74.9 | 0.814 | 71.4 | 79.0 | 32.0 | 87.9 | 92.1 | 102.8 |
| pfss-shadow | baseline | 137 | 1 | 82.8 | 0.865 | 75.6 | 92.3 | 42.5 | 84.5 | 95.7 | 108.2 |
| pfss-shadow | default | 137 | 1 | 80.3 | 0.839 | 75.3 | 86.2 | 34.5 | 97.8 | 95.7 | 108.2 |
| pfss-shadow-2 | baseline | 137 | 1 | 83.1 | 0.869 | 76.2 | 92.3 | 43.2 | 84.1 | 95.7 | 108.2 |
| pfss-shadow-2 | default | 137 | 1 | 80.6 | 0.842 | 75.8 | 86.2 | 35.1 | 97.5 | 95.7 | 108.2 |
| pfss-shadow-3 | baseline | 137 | 1 | 83.0 | 0.867 | 75.8 | 92.4 | 42.7 | 84.5 | 95.7 | 108.2 |
| pfss-shadow-3 | default | 137 | 1 | 80.5 | 0.841 | 75.6 | 86.3 | 34.8 | 97.8 | 95.7 | 108.2 |
| submitted | baseline | 88 | 0 | 75.3 | 0.770 | 75.7 | 76.3 | 48.1 | 80.6 | 97.8 | 103.3 |
| submitted | bayes | 88 | 0 | 75.1 | 0.768 | 71.7 | 79.6 | 29.9 | 80.6 | 97.8 | 103.3 |
| submitted | default | 88 | 0 | 75.1 | 0.768 | 71.7 | 79.6 | 29.9 | 80.6 | 97.8 | 103.3 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 88 | 0 | 74.0 | 0.756 | 73.5 | 75.8 | 46.0 | 79.8 | 97.8 | 103.3 |
| bayes-option | bayes | 88 | 0 | 78.3 | 0.801 | 72.5 | 85.6 | 25.5 | 85.9 | 97.8 | 103.3 |
| bayes-option | default | 88 | 0 | 78.5 | 0.802 | 72.5 | 86.0 | 25.2 | 85.6 | 97.8 | 103.3 |
| benchlab | live | 88 | 0 | 75.1 | 0.768 | 71.8 | 79.6 | 30.1 | 80.9 | 97.8 | 103.3 |
| freeze | baseline | 88 | 0 | 74.1 | 0.758 | 74.4 | 75.3 | 47.2 | 79.4 | 97.8 | 103.3 |
| freeze | bayes | 88 | 0 | 78.9 | 0.807 | 73.3 | 86.0 | 26.4 | 86.8 | 97.8 | 103.3 |
| freeze | default | 88 | 0 | 79.2 | 0.809 | 73.4 | 86.4 | 26.0 | 86.9 | 97.8 | 103.3 |
| linear-v2 | baseline | 88 | 0 | 73.7 | 0.754 | 73.7 | 75.1 | 46.6 | 77.9 | 97.8 | 103.3 |
| linear-v2 | default | 88 | 0 | 83.6 | 0.855 | 75.8 | 93.4 | 28.1 | 94.3 | 97.8 | 103.3 |
| near-miss-a | baseline | 88 | 0 | 74.8 | 0.765 | 74.8 | 76.3 | 47.1 | 79.1 | 97.8 | 103.3 |
| near-miss-a | bayes | 88 | 0 | 79.8 | 0.816 | 74.0 | 87.1 | 26.4 | 87.0 | 97.8 | 103.3 |
| near-miss-a | default | 88 | 0 | 81.2 | 0.831 | 76.5 | 87.3 | 28.8 | 90.3 | 97.8 | 103.3 |
| near-miss-b | baseline | 88 | 0 | 75.4 | 0.771 | 75.8 | 76.4 | 48.2 | 80.8 | 97.8 | 103.3 |
| near-miss-b | bayes | 88 | 0 | 80.2 | 0.820 | 74.8 | 87.0 | 27.2 | 88.3 | 97.8 | 103.3 |
| near-miss-b | default | 88 | 0 | 75.4 | 0.771 | 71.6 | 80.4 | 29.2 | 80.5 | 97.8 | 103.3 |
| near-miss-c | baseline | 88 | 0 | 74.7 | 0.764 | 74.6 | 76.2 | 46.7 | 78.1 | 97.8 | 103.3 |
| near-miss-c | bayes | 88 | 0 | 74.6 | 0.763 | 70.8 | 79.6 | 28.7 | 78.1 | 97.8 | 103.3 |
| near-miss-c | default | 88 | 0 | 74.7 | 0.764 | 70.6 | 80.1 | 28.1 | 77.9 | 97.8 | 103.3 |
| pfss-dhcs | baseline | 88 | 0 | 75.3 | 0.771 | 75.8 | 76.3 | 48.2 | 80.7 | 97.8 | 103.3 |
| pfss-dhcs | default | 88 | 0 | 80.3 | 0.821 | 74.7 | 87.3 | 26.8 | 88.1 | 97.8 | 103.3 |
| pfss-shadow | baseline | 88 | 0 | 74.6 | 0.763 | 74.6 | 76.1 | 47.0 | 81.4 | 97.8 | 103.3 |
| pfss-shadow | default | 88 | 0 | 84.5 | 0.864 | 76.8 | 94.2 | 28.2 | 97.2 | 97.8 | 103.3 |
| pfss-shadow-2 | baseline | 88 | 0 | 75.2 | 0.769 | 75.6 | 76.3 | 47.9 | 80.5 | 97.8 | 103.3 |
| pfss-shadow-2 | default | 88 | 0 | 85.0 | 0.870 | 77.6 | 94.4 | 29.0 | 96.6 | 97.8 | 103.3 |
| pfss-shadow-3 | baseline | 88 | 0 | 75.1 | 0.768 | 75.1 | 76.6 | 47.2 | 81.5 | 97.8 | 103.3 |
| pfss-shadow-3 | default | 88 | 0 | 84.9 | 0.869 | 77.3 | 94.6 | 28.6 | 97.2 | 97.8 | 103.3 |
| submitted | baseline | 88 | 0 | 75.3 | 0.770 | 75.7 | 76.3 | 48.1 | 80.6 | 97.8 | 103.3 |
| submitted | bayes | 88 | 0 | 75.1 | 0.768 | 71.7 | 79.6 | 29.9 | 80.6 | 97.8 | 103.3 |
| submitted | default | 88 | 0 | 75.1 | 0.768 | 71.7 | 79.6 | 29.9 | 80.6 | 97.8 | 103.3 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 7.2 | 26.3 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 8.3 | 84.6 | 5.5 | 100.0% | — | — |
| bayes-option | default | 28 | 0 | 0 | 10.8 | 132.4 | 5.5 | 100.0% | — | — |
| benchlab | live | 28 | 0 | 0 | 43.5 | 148.0 | 3.8 | 100.0% | — | — |
| freeze | baseline | 28 | 0 | 0 | 4.7 | 23.2 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.8 | 66.7 | 5.5 | 100.0% | — | — |
| freeze | default | 28 | 0 | 0 | 9.8 | 101.7 | 5.5 | 100.0% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 4.8 | 246.9 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 5.8 | 247.4 | 5.5 | 97.1% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.8 | 24.7 | 5.5 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 8.2 | 75.7 | 5.5 | 100.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 10.2 | 66.5 | 5.5 | 100.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 7.2 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 9.4 | 165.2 | 5.5 | 98.4% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 10.9 | 247.4 | 5.5 | 98.9% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 8.1 | 11.6 | 5.5 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 7.3 | 62.2 | 5.5 | 100.0% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 10.4 | 102.7 | 5.5 | 100.0% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 7.6 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 10.1 | 247.6 | 5.5 | 98.4% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 4.8 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.9 | 247.2 | 5.5 | 97.1% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 7.3 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 47.0 | 247.5 | 5.5 | 91.3% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 5.6 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 10.5 | 247.6 | 5.5 | 94.2% | — | — |
| submitted | baseline | 28 | 0 | 0 | 5.2 | 24.7 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.5 | 124.1 | 5.4 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 7.8 | 117.5 | 5.4 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 110 | 1 | 0 | 7.7 | 246.8 | 5.5 | — | — | — |
| bayes-option | bayes | 110 | 1 | 0 | 7.0 | 165.1 | 5.5 | 98.8% | — | — |
| bayes-option | default | 110 | 1 | 0 | 9.7 | 247.5 | 5.5 | 98.8% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 101 | 0 | 0 | 42.0 | 148.0 | 3.0 | 99.7% | — | — |
| freeze | baseline | 109 | 1 | 0 | 6.5 | 246.8 | 5.5 | — | — | — |
| freeze | bayes | 109 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.6% | — | — |
| freeze | default | 109 | 1 | 0 | 9.7 | 247.5 | 5.5 | 99.6% | — | — |
| linear-v2 | baseline | 197 | 1 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| linear-v2 | default | 197 | 1 | 0 | 7.1 | 247.5 | 5.5 | 97.9% | — | — |
| near-miss-a | baseline | 109 | 1 | 0 | 6.6 | 246.8 | 5.5 | — | — | — |
| near-miss-a | bayes | 109 | 1 | 0 | 7.1 | 165.0 | 5.5 | 99.6% | — | — |
| near-miss-a | default | 109 | 1 | 0 | 9.6 | 247.3 | 5.5 | 99.6% | — | — |
| near-miss-b | baseline | 109 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 109 | 1 | 0 | 7.5 | 165.2 | 5.5 | 99.2% | — | — |
| near-miss-b | default | 109 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.4% | — | — |
| near-miss-c | baseline | 108 | 1 | 0 | 7.4 | 246.8 | 5.5 | — | — | — |
| near-miss-c | bayes | 108 | 1 | 0 | 7.2 | 165.2 | 5.5 | 99.4% | — | — |
| near-miss-c | default | 108 | 1 | 0 | 9.9 | 247.4 | 5.5 | 99.4% | — | — |
| pfss-dhcs | baseline | 148 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-dhcs | default | 148 | 1 | 0 | 9.9 | 247.6 | 5.5 | 99.7% | — | — |
| pfss-shadow | baseline | 150 | 1 | 0 | 7.0 | 246.8 | 5.5 | — | — | — |
| pfss-shadow | default | 150 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.9% | pfss ×149 | — |
| pfss-shadow-2 | baseline | 150 | 1 | 0 | 6.5 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 150 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.4% | pfss ×149 | — |
| pfss-shadow-3 | baseline | 150 | 1 | 0 | 5.9 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 150 | 1 | 0 | 9.8 | 247.6 | 5.5 | 98.4% | — | — |
| submitted | baseline | 101 | 0 | 0 | 6.5 | 246.7 | 5.5 | — | — | — |
| submitted | bayes | 101 | 0 | 0 | 7.1 | 164.9 | 5.5 | 99.7% | — | — |
| submitted | default | 101 | 0 | 0 | 7.7 | 165.7 | 5.5 | 99.7% | — | — |

## Schedule

Last cycle: 2026-12-14 18:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261208T000000Z | pfss-shadow | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261211T120000Z | pfss-dhcs | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261212T120000Z | near-miss-b | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261212T120000Z | near-miss-b | default | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 28, SDO unreachable from runner: 6

