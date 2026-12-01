# Staging report 2026-12-01

Generated 2026-12-01 21:54 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-01 20:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 46 | 1 | 74.6 | 0.740 | 70.3 | 83.2 | 50.2 | 83.8 | 100.8 | 76.0 |
| bayes-option | bayes | 46 | 1 | 76.6 | 0.760 | 64.8 | 93.8 | 31.7 | 87.6 | 100.8 | 76.0 |
| bayes-option | default | 46 | 1 | 77.7 | 0.772 | 65.4 | 95.6 | 31.5 | 88.3 | 100.8 | 76.0 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 37 | 0 | 74.2 | 0.704 | 63.5 | 89.2 | 31.5 | 85.8 | 105.4 | 80.5 |
| freeze | baseline | 45 | 1 | 74.5 | 0.739 | 70.9 | 82.2 | 51.2 | 82.3 | 100.7 | 76.3 |
| freeze | bayes | 45 | 1 | 77.6 | 0.770 | 65.6 | 94.7 | 33.0 | 89.5 | 100.7 | 76.3 |
| freeze | default | 45 | 1 | 78.9 | 0.783 | 66.3 | 96.8 | 32.7 | 90.6 | 100.7 | 76.3 |
| linear-v2 | baseline | 133 | 1 | 107.0 | 0.808 | 81.7 | 140.6 | 34.3 | 135.4 | 132.5 | 125.0 |
| linear-v2 | default | 133 | 1 | 93.4 | 0.705 | 74.4 | 118.2 | 27.8 | 125.0 | 132.5 | 125.0 |
| near-miss-a | baseline | 45 | 1 | 74.5 | 0.739 | 70.9 | 82.2 | 51.2 | 82.3 | 100.7 | 76.3 |
| near-miss-a | bayes | 45 | 1 | 77.6 | 0.770 | 65.6 | 94.7 | 33.0 | 89.5 | 100.7 | 76.3 |
| near-miss-a | default | 45 | 1 | 78.2 | 0.776 | 67.1 | 93.7 | 35.8 | 92.8 | 100.7 | 76.3 |
| near-miss-b | baseline | 45 | 1 | 74.9 | 0.743 | 71.4 | 82.5 | 51.7 | 83.2 | 100.7 | 76.3 |
| near-miss-b | bayes | 45 | 1 | 77.9 | 0.773 | 66.0 | 94.9 | 33.4 | 89.9 | 100.7 | 76.3 |
| near-miss-b | default | 45 | 1 | 73.2 | 0.727 | 62.3 | 88.4 | 31.8 | 84.7 | 100.7 | 76.3 |
| near-miss-c | baseline | 44 | 1 | 74.8 | 0.741 | 71.4 | 82.3 | 51.7 | 82.6 | 101.0 | 76.6 |
| near-miss-c | bayes | 44 | 1 | 71.7 | 0.711 | 61.7 | 85.7 | 32.6 | 83.8 | 101.0 | 76.6 |
| near-miss-c | default | 44 | 1 | 73.5 | 0.728 | 62.5 | 88.7 | 32.2 | 84.9 | 101.0 | 76.6 |
| pfss-dhcs | baseline | 84 | 1 | 72.5 | 0.795 | 72.4 | 73.8 | 46.9 | 81.9 | 91.2 | 87.2 |
| pfss-dhcs | default | 84 | 1 | 71.4 | 0.783 | 65.5 | 78.3 | 38.8 | 88.5 | 91.2 | 87.2 |
| pfss-shadow | baseline | 86 | 1 | 84.6 | 0.879 | 76.2 | 95.9 | 41.5 | 86.8 | 96.3 | 95.3 |
| pfss-shadow | default | 86 | 1 | 79.9 | 0.830 | 74.0 | 87.1 | 43.4 | 102.5 | 96.3 | 95.3 |
| pfss-shadow-2 | baseline | 86 | 1 | 84.6 | 0.879 | 76.2 | 95.9 | 41.5 | 86.8 | 96.3 | 95.3 |
| pfss-shadow-2 | default | 86 | 1 | 79.9 | 0.830 | 74.0 | 87.1 | 43.4 | 102.5 | 96.3 | 95.3 |
| pfss-shadow-3 | baseline | 86 | 1 | 84.6 | 0.879 | 76.2 | 95.9 | 41.5 | 86.8 | 96.3 | 95.3 |
| pfss-shadow-3 | default | 86 | 1 | 79.9 | 0.830 | 74.0 | 87.1 | 43.4 | 102.5 | 96.3 | 95.3 |
| submitted | baseline | 37 | 0 | 78.1 | 0.740 | 74.4 | 86.2 | 53.6 | 85.1 | 105.4 | 80.5 |
| submitted | bayes | 37 | 0 | 74.2 | 0.704 | 63.5 | 89.2 | 31.6 | 85.6 | 105.4 | 80.5 |
| submitted | default | 37 | 0 | 74.2 | 0.704 | 63.5 | 89.2 | 31.6 | 85.6 | 105.4 | 80.5 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 37 | 0 | 78.4 | 0.743 | 74.0 | 87.3 | 52.6 | 87.1 | 105.4 | 80.5 |
| bayes-option | bayes | 37 | 0 | 80.0 | 0.759 | 67.5 | 98.2 | 31.9 | 90.9 | 105.4 | 80.5 |
| bayes-option | default | 37 | 0 | 81.3 | 0.771 | 68.3 | 100.1 | 31.6 | 91.8 | 105.4 | 80.5 |
| benchlab | live | 37 | 0 | 74.2 | 0.704 | 63.5 | 89.2 | 31.5 | 85.8 | 105.4 | 80.5 |
| freeze | baseline | 37 | 0 | 77.8 | 0.738 | 74.1 | 86.1 | 53.2 | 85.0 | 105.4 | 80.5 |
| freeze | bayes | 37 | 0 | 80.7 | 0.766 | 68.0 | 98.9 | 32.4 | 92.1 | 105.4 | 80.5 |
| freeze | default | 37 | 0 | 82.1 | 0.779 | 68.8 | 101.1 | 31.9 | 93.5 | 105.4 | 80.5 |
| linear-v2 | baseline | 37 | 0 | 78.1 | 0.741 | 74.6 | 86.2 | 53.8 | 85.6 | 105.4 | 80.5 |
| linear-v2 | default | 37 | 0 | 93.6 | 0.888 | 77.9 | 116.5 | 37.7 | 111.9 | 105.4 | 80.5 |
| near-miss-a | baseline | 37 | 0 | 77.8 | 0.738 | 74.1 | 86.1 | 53.2 | 85.0 | 105.4 | 80.5 |
| near-miss-a | bayes | 37 | 0 | 80.7 | 0.766 | 68.1 | 98.9 | 32.4 | 92.1 | 105.4 | 80.5 |
| near-miss-a | default | 37 | 0 | 81.1 | 0.769 | 69.4 | 97.7 | 34.5 | 95.4 | 105.4 | 80.5 |
| near-miss-b | baseline | 37 | 0 | 78.3 | 0.743 | 74.7 | 86.4 | 53.8 | 86.0 | 105.4 | 80.5 |
| near-miss-b | bayes | 37 | 0 | 81.0 | 0.768 | 68.5 | 99.1 | 32.8 | 92.6 | 105.4 | 80.5 |
| near-miss-b | default | 37 | 0 | 76.2 | 0.722 | 64.6 | 92.3 | 31.0 | 87.2 | 105.4 | 80.5 |
| near-miss-c | baseline | 37 | 0 | 77.8 | 0.738 | 74.1 | 86.1 | 53.2 | 85.0 | 105.4 | 80.5 |
| near-miss-c | bayes | 37 | 0 | 74.2 | 0.704 | 63.4 | 89.2 | 31.4 | 85.7 | 105.4 | 80.5 |
| near-miss-c | default | 37 | 0 | 76.0 | 0.721 | 64.4 | 92.3 | 30.8 | 87.0 | 105.4 | 80.5 |
| pfss-dhcs | baseline | 37 | 0 | 77.8 | 0.738 | 74.1 | 86.1 | 53.2 | 85.0 | 105.4 | 80.5 |
| pfss-dhcs | default | 37 | 0 | 82.1 | 0.779 | 68.9 | 101.1 | 31.9 | 93.5 | 105.4 | 80.5 |
| pfss-shadow | baseline | 37 | 0 | 77.8 | 0.738 | 74.1 | 86.1 | 53.2 | 85.0 | 105.4 | 80.5 |
| pfss-shadow | default | 37 | 0 | 93.4 | 0.886 | 77.6 | 116.5 | 36.4 | 111.3 | 105.4 | 80.5 |
| pfss-shadow-2 | baseline | 37 | 0 | 77.8 | 0.738 | 74.1 | 86.1 | 53.2 | 85.0 | 105.4 | 80.5 |
| pfss-shadow-2 | default | 37 | 0 | 93.4 | 0.886 | 77.6 | 116.5 | 36.4 | 111.3 | 105.4 | 80.5 |
| pfss-shadow-3 | baseline | 37 | 0 | 77.8 | 0.738 | 74.1 | 86.1 | 53.2 | 85.0 | 105.4 | 80.5 |
| pfss-shadow-3 | default | 37 | 0 | 93.4 | 0.886 | 77.6 | 116.5 | 36.4 | 111.3 | 105.4 | 80.5 |
| submitted | baseline | 37 | 0 | 78.1 | 0.740 | 74.4 | 86.2 | 53.6 | 85.1 | 105.4 | 80.5 |
| submitted | bayes | 37 | 0 | 74.2 | 0.704 | 63.5 | 89.2 | 31.6 | 85.6 | 105.4 | 80.5 |
| submitted | default | 37 | 0 | 74.2 | 0.704 | 63.5 | 89.2 | 31.6 | 85.6 | 105.4 | 80.5 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 7.2 | 246.7 | 5.5 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 6.9 | 165.1 | 5.5 | 98.4% | — | — |
| bayes-option | default | 28 | 0 | 0 | 9.7 | 247.1 | 5.5 | 98.4% | — | — |
| benchlab | live | 28 | 0 | 0 | 41.0 | 101.0 | 3.2 | 100.0% | — | — |
| freeze | baseline | 28 | 0 | 0 | 4.8 | 9.3 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.0 | 10.2 | 5.5 | 100.0% | — | — |
| freeze | default | 28 | 0 | 0 | 8.7 | 11.6 | 5.5 | 100.0% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 7.8 | 21.3 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 8.1 | 9.3 | 5.5 | 100.0% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 6.4 | 30.5 | 5.5 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 7.0 | 20.8 | 5.5 | 100.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.8 | 11.4 | 5.5 | 100.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.2 | 8.1 | 5.5 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 8.3 | 10.0 | 5.5 | 100.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.7 | 25.4 | 5.5 | 100.0% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 7.3 | 22.7 | 5.5 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 7.5 | 23.5 | 5.5 | 100.0% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 9.4 | 15.6 | 5.5 | 100.0% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 6.6 | 9.4 | 5.5 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.8 | 18.3 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 6.9 | 9.6 | 5.5 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 43.2 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 4.5 | 8.5 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 47.0 | 47.7 | 5.5 | 100.0% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 7.7 | 22.5 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.7 | 11.6 | 5.5 | 100.0% | — | — |
| submitted | baseline | 28 | 0 | 0 | 6.7 | 23.3 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 7.0 | 22.4 | 5.5 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 7.6 | 10.9 | 5.5 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 58 | 1 | 0 | 7.6 | 246.7 | 5.5 | — | — | — |
| bayes-option | bayes | 58 | 1 | 0 | 7.0 | 165.1 | 5.5 | 99.2% | — | — |
| bayes-option | default | 58 | 1 | 0 | 9.7 | 247.1 | 5.5 | 99.2% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 49 | 0 | 0 | 42.0 | 101.0 | 2.9 | 100.0% | — | — |
| freeze | baseline | 57 | 1 | 0 | 6.7 | 25.9 | 5.5 | — | — | — |
| freeze | bayes | 57 | 1 | 0 | 7.0 | 10.6 | 5.5 | 100.0% | — | — |
| freeze | default | 57 | 1 | 0 | 9.5 | 11.6 | 5.5 | 100.0% | — | — |
| linear-v2 | baseline | 145 | 1 | 0 | 6.9 | 246.7 | 5.5 | — | — | — |
| linear-v2 | default | 145 | 1 | 0 | 7.1 | 247.2 | 5.5 | 98.9% | — | — |
| near-miss-a | baseline | 57 | 1 | 0 | 6.0 | 30.5 | 5.5 | — | — | — |
| near-miss-a | bayes | 57 | 1 | 0 | 7.0 | 20.8 | 5.5 | 100.0% | — | — |
| near-miss-a | default | 57 | 1 | 0 | 9.7 | 11.7 | 5.5 | 100.0% | — | — |
| near-miss-b | baseline | 57 | 1 | 0 | 6.8 | 246.7 | 5.5 | — | — | — |
| near-miss-b | bayes | 57 | 1 | 0 | 7.2 | 165.0 | 5.5 | 99.2% | — | — |
| near-miss-b | default | 57 | 1 | 0 | 9.7 | 247.4 | 5.5 | 99.4% | — | — |
| near-miss-c | baseline | 56 | 1 | 0 | 7.3 | 23.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 56 | 1 | 0 | 7.2 | 23.5 | 5.5 | 100.0% | — | — |
| near-miss-c | default | 56 | 1 | 0 | 9.5 | 15.6 | 5.5 | 100.0% | — | — |
| pfss-dhcs | baseline | 96 | 1 | 0 | 6.9 | 22.4 | 5.5 | — | — | — |
| pfss-dhcs | default | 96 | 1 | 0 | 9.9 | 137.2 | 5.5 | 100.0% | — | — |
| pfss-shadow | baseline | 98 | 1 | 0 | 7.0 | 23.2 | 5.5 | — | — | — |
| pfss-shadow | default | 98 | 1 | 0 | 42.8 | 95.1 | 5.5 | 100.0% | pfss ×97 | — |
| pfss-shadow-2 | baseline | 98 | 1 | 0 | 5.5 | 9.3 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 98 | 1 | 0 | 47.0 | 105.6 | 5.5 | 100.0% | pfss ×97 | — |
| pfss-shadow-3 | baseline | 98 | 1 | 0 | 5.9 | 22.5 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 98 | 1 | 0 | 9.8 | 81.6 | 5.5 | 100.0% | — | — |
| submitted | baseline | 49 | 0 | 0 | 7.1 | 246.7 | 5.5 | — | — | — |
| submitted | bayes | 49 | 0 | 0 | 7.1 | 164.9 | 5.5 | 99.4% | — | — |
| submitted | default | 49 | 0 | 0 | 7.6 | 165.7 | 5.5 | 99.4% | — | — |

## Schedule

Last cycle: 2026-12-01 18:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261126T060000Z | bayes-option | bayes | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261126T060000Z | bayes-option | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 28

