# Staging report 2026-11-29

Generated 2026-11-29 12:30 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-11-29 11:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 36 | 1 | 59.6 | 1.075 | 70.2 | 51.7 | 59.1 | 86.0 | 55.5 | 53.0 |
| bayes-option | bayes | 36 | 1 | 56.6 | 1.021 | 61.2 | 53.6 | 40.9 | 84.7 | 55.5 | 53.0 |
| bayes-option | default | 36 | 1 | 56.7 | 1.023 | 61.5 | 53.5 | 40.9 | 84.7 | 55.5 | 53.0 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 27 | 0 | 57.4 | 1.076 | 60.2 | 55.8 | 38.3 | 85.8 | 53.4 | 58.8 |
| freeze | baseline | 35 | 1 | 60.0 | 1.118 | 71.0 | 51.4 | 60.6 | 84.9 | 53.7 | 53.0 |
| freeze | bayes | 35 | 1 | 57.7 | 1.074 | 62.2 | 54.7 | 42.7 | 86.7 | 53.7 | 53.0 |
| freeze | default | 35 | 1 | 58.0 | 1.080 | 62.6 | 55.0 | 42.6 | 87.2 | 53.7 | 53.0 |
| linear-v2 | baseline | 123 | 1 | 107.5 | 0.828 | 82.7 | 140.5 | 35.6 | 137.1 | 129.9 | 125.3 |
| linear-v2 | default | 123 | 1 | 92.1 | 0.709 | 73.4 | 116.5 | 31.3 | 125.3 | 129.9 | 125.3 |
| near-miss-a | baseline | 35 | 1 | 60.0 | 1.118 | 71.0 | 51.4 | 60.6 | 84.9 | 53.7 | 53.0 |
| near-miss-a | bayes | 35 | 1 | 57.7 | 1.074 | 62.2 | 54.7 | 42.7 | 86.7 | 53.7 | 53.0 |
| near-miss-a | default | 35 | 1 | 59.5 | 1.108 | 64.2 | 56.1 | 44.5 | 91.2 | 53.7 | 53.0 |
| near-miss-b | baseline | 35 | 1 | 60.7 | 1.130 | 71.6 | 52.0 | 61.3 | 86.0 | 53.7 | 53.0 |
| near-miss-b | bayes | 35 | 1 | 58.1 | 1.082 | 62.7 | 55.1 | 43.1 | 87.3 | 53.7 | 53.0 |
| near-miss-b | default | 35 | 1 | 54.9 | 1.023 | 58.6 | 52.4 | 38.2 | 83.1 | 53.7 | 53.0 |
| near-miss-c | baseline | 34 | 1 | 60.9 | 1.156 | 71.6 | 52.4 | 61.3 | 85.4 | 52.7 | 53.3 |
| near-miss-c | bayes | 34 | 1 | 54.9 | 1.043 | 58.3 | 52.7 | 38.4 | 83.3 | 52.7 | 53.3 |
| near-miss-c | default | 34 | 1 | 55.4 | 1.053 | 58.9 | 53.1 | 38.8 | 83.7 | 52.7 | 53.3 |
| pfss-dhcs | baseline | 74 | 1 | 71.0 | 0.882 | 73.1 | 70.4 | 50.7 | 83.3 | 80.6 | 84.4 |
| pfss-dhcs | default | 74 | 1 | 68.4 | 0.849 | 63.9 | 73.7 | 44.9 | 89.1 | 80.6 | 84.4 |
| pfss-shadow | baseline | 76 | 1 | 85.0 | 0.963 | 77.5 | 95.5 | 44.2 | 88.5 | 88.3 | 93.8 |
| pfss-shadow | default | 76 | 1 | 76.9 | 0.871 | 72.5 | 82.4 | 51.5 | 102.4 | 88.3 | 93.8 |
| pfss-shadow-2 | baseline | 76 | 1 | 85.0 | 0.963 | 77.5 | 95.5 | 44.2 | 88.5 | 88.3 | 93.8 |
| pfss-shadow-2 | default | 76 | 1 | 76.9 | 0.871 | 72.5 | 82.4 | 51.5 | 102.4 | 88.3 | 93.8 |
| pfss-shadow-3 | baseline | 76 | 1 | 85.0 | 0.963 | 77.5 | 95.5 | 44.2 | 88.5 | 88.3 | 93.8 |
| pfss-shadow-3 | default | 76 | 1 | 76.9 | 0.871 | 72.5 | 82.4 | 51.5 | 102.4 | 88.3 | 93.8 |
| submitted | baseline | 27 | 0 | 65.8 | 1.233 | 75.5 | 57.9 | 65.7 | 88.7 | 53.4 | 58.8 |
| submitted | bayes | 27 | 0 | 57.7 | 1.080 | 60.3 | 56.1 | 38.5 | 85.6 | 53.4 | 58.8 |
| submitted | default | 27 | 0 | 57.7 | 1.080 | 60.3 | 56.1 | 38.5 | 85.6 | 53.4 | 58.8 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 27 | 0 | 65.1 | 1.220 | 74.9 | 57.5 | 64.3 | 90.7 | 53.4 | 58.8 |
| bayes-option | bayes | 27 | 0 | 59.4 | 1.113 | 64.1 | 56.4 | 43.4 | 88.3 | 53.4 | 58.8 |
| bayes-option | default | 27 | 0 | 59.6 | 1.116 | 64.5 | 56.4 | 43.3 | 88.4 | 53.4 | 58.8 |
| benchlab | live | 27 | 0 | 57.4 | 1.076 | 60.2 | 55.8 | 38.3 | 85.8 | 53.4 | 58.8 |
| freeze | baseline | 27 | 0 | 65.2 | 1.221 | 75.2 | 57.1 | 65.2 | 88.5 | 53.4 | 58.8 |
| freeze | bayes | 27 | 0 | 60.8 | 1.139 | 64.8 | 58.4 | 44.0 | 89.9 | 53.4 | 58.8 |
| freeze | default | 27 | 0 | 61.2 | 1.145 | 65.3 | 58.7 | 43.8 | 90.6 | 53.4 | 58.8 |
| linear-v2 | baseline | 27 | 0 | 65.7 | 1.230 | 75.7 | 57.5 | 65.9 | 89.4 | 53.4 | 58.8 |
| linear-v2 | default | 27 | 0 | 69.3 | 1.298 | 74.2 | 66.5 | 55.6 | 106.0 | 53.4 | 58.8 |
| near-miss-a | baseline | 27 | 0 | 65.2 | 1.221 | 75.2 | 57.1 | 65.2 | 88.5 | 53.4 | 58.8 |
| near-miss-a | bayes | 27 | 0 | 60.8 | 1.139 | 64.8 | 58.4 | 44.0 | 89.9 | 53.4 | 58.8 |
| near-miss-a | default | 27 | 0 | 62.4 | 1.168 | 66.6 | 59.5 | 44.7 | 94.2 | 53.4 | 58.8 |
| near-miss-b | baseline | 27 | 0 | 66.0 | 1.237 | 75.9 | 58.0 | 66.0 | 89.8 | 53.4 | 58.8 |
| near-miss-b | bayes | 27 | 0 | 61.4 | 1.151 | 65.4 | 59.0 | 44.5 | 90.6 | 53.4 | 58.8 |
| near-miss-b | default | 27 | 0 | 58.1 | 1.088 | 61.0 | 56.4 | 38.7 | 86.4 | 53.4 | 58.8 |
| near-miss-c | baseline | 27 | 0 | 65.2 | 1.221 | 75.2 | 57.1 | 65.2 | 88.5 | 53.4 | 58.8 |
| near-miss-c | bayes | 27 | 0 | 57.3 | 1.074 | 60.1 | 55.7 | 38.2 | 85.8 | 53.4 | 58.8 |
| near-miss-c | default | 27 | 0 | 57.8 | 1.083 | 60.8 | 56.1 | 38.5 | 86.2 | 53.4 | 58.8 |
| pfss-dhcs | baseline | 27 | 0 | 65.2 | 1.221 | 75.2 | 57.1 | 65.2 | 88.5 | 53.4 | 58.8 |
| pfss-dhcs | default | 27 | 0 | 61.2 | 1.146 | 65.3 | 58.7 | 43.8 | 90.6 | 53.4 | 58.8 |
| pfss-shadow | baseline | 27 | 0 | 65.2 | 1.221 | 75.2 | 57.1 | 65.2 | 88.5 | 53.4 | 58.8 |
| pfss-shadow | default | 27 | 0 | 69.1 | 1.294 | 73.8 | 66.5 | 53.9 | 105.2 | 53.4 | 58.8 |
| pfss-shadow-2 | baseline | 27 | 0 | 65.2 | 1.221 | 75.2 | 57.1 | 65.2 | 88.5 | 53.4 | 58.8 |
| pfss-shadow-2 | default | 27 | 0 | 69.1 | 1.294 | 73.8 | 66.5 | 53.9 | 105.2 | 53.4 | 58.8 |
| pfss-shadow-3 | baseline | 27 | 0 | 65.2 | 1.221 | 75.2 | 57.1 | 65.2 | 88.5 | 53.4 | 58.8 |
| pfss-shadow-3 | default | 27 | 0 | 69.1 | 1.294 | 73.8 | 66.5 | 53.9 | 105.2 | 53.4 | 58.8 |
| submitted | baseline | 27 | 0 | 65.8 | 1.233 | 75.5 | 57.9 | 65.7 | 88.7 | 53.4 | 58.8 |
| submitted | bayes | 27 | 0 | 57.7 | 1.080 | 60.3 | 56.1 | 38.5 | 85.6 | 53.4 | 58.8 |
| submitted | default | 27 | 0 | 57.7 | 1.080 | 60.3 | 56.1 | 38.5 | 85.6 | 53.4 | 58.8 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 7.8 | 246.7 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 7.0 | 165.1 | 5.5 | 98.4% | — | — |
| bayes-option | default | 28 | 0 | 0 | 9.7 | 247.1 | 5.5 | 98.4% | — | — |
| benchlab | live | 27 | 0 | 0 | 41.0 | 101.0 | 2.8 | 100.0% | — | — |
| freeze | baseline | 28 | 0 | 0 | 6.0 | 9.3 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.0 | 10.3 | 5.5 | 100.0% | — | — |
| freeze | default | 28 | 0 | 0 | 9.6 | 11.6 | 5.5 | 100.0% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 8.0 | 246.7 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 8.5 | 247.2 | 5.5 | 94.2% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 7.0 | 30.5 | 5.5 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 7.0 | 10.6 | 5.5 | 100.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.8 | 11.4 | 5.5 | 100.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.3 | 8.6 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 7.2 | 10.0 | 5.5 | 100.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.9 | 25.4 | 5.5 | 100.0% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 5.8 | 23.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 7.1 | 23.5 | 5.5 | 100.0% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 8.6 | 15.6 | 5.5 | 100.0% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 8.0 | 9.9 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.7 | 18.3 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 6.7 | 9.6 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 43.2 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 6.8 | 9.3 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 47.0 | 47.7 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 5.1 | 21.3 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.6 | 11.6 | 5.5 | 100.0% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.3 | 23.3 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 6.9 | 22.4 | 5.5 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 7.6 | 10.6 | 5.5 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 49 | 1 | 0 | 7.8 | 246.7 | 5.5 | — | — | — |
| bayes-option | bayes | 49 | 1 | 0 | 7.0 | 165.1 | 5.5 | 99.1% | — | — |
| bayes-option | default | 49 | 1 | 0 | 9.8 | 247.1 | 5.5 | 99.1% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 39 | 0 | 0 | 42.0 | 101.0 | 2.7 | 100.0% | — | — |
| freeze | baseline | 48 | 1 | 0 | 7.0 | 25.9 | 5.5 | — | — | — |
| freeze | bayes | 48 | 1 | 0 | 7.1 | 10.6 | 5.5 | 100.0% | — | — |
| freeze | default | 48 | 1 | 0 | 9.7 | 11.6 | 5.5 | 100.0% | — | — |
| linear-v2 | baseline | 136 | 1 | 0 | 6.8 | 246.7 | 5.5 | — | — | — |
| linear-v2 | default | 136 | 1 | 0 | 7.1 | 247.2 | 5.5 | 98.8% | — | — |
| near-miss-a | baseline | 48 | 1 | 0 | 6.1 | 30.5 | 5.5 | — | — | — |
| near-miss-a | bayes | 48 | 1 | 0 | 7.0 | 10.7 | 5.5 | 100.0% | — | — |
| near-miss-a | default | 48 | 1 | 0 | 9.7 | 11.7 | 5.5 | 100.0% | — | — |
| near-miss-b | baseline | 48 | 1 | 0 | 6.9 | 246.7 | 5.5 | — | — | — |
| near-miss-b | bayes | 48 | 1 | 0 | 7.0 | 165.0 | 5.5 | 99.0% | — | — |
| near-miss-b | default | 48 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.3% | — | — |
| near-miss-c | baseline | 47 | 1 | 0 | 7.3 | 23.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 47 | 1 | 0 | 7.1 | 23.5 | 5.5 | 100.0% | — | — |
| near-miss-c | default | 47 | 1 | 0 | 9.6 | 15.6 | 5.5 | 100.0% | — | — |
| pfss-dhcs | baseline | 87 | 1 | 0 | 7.0 | 22.4 | 5.5 | — | — | — |
| pfss-dhcs | default | 87 | 1 | 0 | 9.9 | 137.2 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 89 | 1 | 0 | 7.0 | 23.2 | 5.5 | — | — | — |
| pfss-shadow | default | 89 | 1 | 0 | 42.8 | 95.1 | 5.5 | 100.0% | pfss ×88 | — |
| pfss-shadow-2 | baseline | 89 | 1 | 0 | 6.4 | 9.3 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 89 | 1 | 0 | 47.0 | 105.6 | 5.5 | 100.0% | pfss ×88 | — |
| pfss-shadow-3 | baseline | 89 | 1 | 0 | 5.7 | 21.3 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 89 | 1 | 0 | 9.7 | 81.6 | 5.5 | 100.0% | — | — |
| submitted | baseline | 40 | 0 | 0 | 7.4 | 246.7 | 5.5 | — | — | — |
| submitted | bayes | 40 | 0 | 0 | 7.0 | 164.9 | 5.5 | 99.2% | — | — |
| submitted | default | 40 | 0 | 0 | 7.6 | 165.7 | 5.5 | 99.2% | — | — |

## Schedule

Last cycle: 2026-11-29 12:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261123T060000Z | linear-v2 | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261124T000000Z | linear-v2 | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261126T060000Z | bayes-option | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261126T060000Z | bayes-option | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 27

