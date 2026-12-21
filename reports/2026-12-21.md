# Staging report 2026-12-21

Generated 2026-12-21 11:07 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-21 08:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 124 | 1 | 70.2 | 0.761 | 69.1 | 73.0 | 44.9 | 76.5 | 92.3 | 94.7 |
| bayes-option | bayes | 124 | 1 | 74.9 | 0.812 | 68.5 | 83.2 | 27.0 | 83.3 | 92.3 | 94.7 |
| bayes-option | default | 124 | 1 | 75.2 | 0.816 | 68.8 | 83.6 | 26.8 | 83.1 | 92.3 | 94.7 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 114 | 0 | 74.1 | 0.791 | 70.9 | 78.7 | 31.7 | 81.2 | 93.7 | 97.0 |
| freeze | baseline | 123 | 1 | 70.4 | 0.764 | 70.0 | 72.4 | 46.1 | 76.1 | 92.1 | 94.8 |
| freeze | bayes | 123 | 1 | 75.5 | 0.820 | 69.4 | 83.4 | 28.1 | 84.2 | 92.1 | 94.8 |
| freeze | default | 123 | 1 | 75.9 | 0.823 | 69.6 | 83.9 | 27.9 | 84.4 | 92.1 | 94.8 |
| linear-v2 | baseline | 211 | 1 | 101.6 | 0.819 | 76.9 | 134.9 | 37.6 | 125.4 | 124.2 | 124.9 |
| linear-v2 | default | 211 | 1 | 91.9 | 0.740 | 73.4 | 116.1 | 27.5 | 118.7 | 124.2 | 124.9 |
| near-miss-a | baseline | 123 | 1 | 71.1 | 0.772 | 70.5 | 73.3 | 46.2 | 76.0 | 92.1 | 94.8 |
| near-miss-a | bayes | 123 | 1 | 76.3 | 0.828 | 69.9 | 84.4 | 28.1 | 84.3 | 92.1 | 94.8 |
| near-miss-a | default | 123 | 1 | 77.9 | 0.845 | 72.7 | 84.7 | 30.7 | 87.7 | 92.1 | 94.8 |
| near-miss-b | baseline | 123 | 1 | 71.3 | 0.774 | 70.9 | 73.2 | 46.7 | 76.9 | 92.1 | 94.8 |
| near-miss-b | bayes | 123 | 1 | 76.5 | 0.831 | 70.5 | 84.3 | 28.6 | 85.2 | 92.1 | 94.8 |
| near-miss-b | default | 123 | 1 | 73.6 | 0.799 | 70.2 | 78.5 | 31.6 | 80.4 | 92.1 | 94.8 |
| near-miss-c | baseline | 122 | 1 | 71.0 | 0.770 | 70.2 | 73.3 | 45.8 | 75.0 | 92.1 | 95.0 |
| near-miss-c | bayes | 122 | 1 | 72.9 | 0.791 | 69.5 | 77.6 | 31.3 | 78.5 | 92.1 | 95.0 |
| near-miss-c | default | 122 | 1 | 73.3 | 0.796 | 69.7 | 78.4 | 31.0 | 78.6 | 92.1 | 95.0 |
| pfss-dhcs | baseline | 162 | 1 | 71.3 | 0.804 | 71.4 | 72.1 | 46.0 | 78.6 | 88.7 | 98.6 |
| pfss-dhcs | default | 162 | 1 | 73.5 | 0.828 | 69.5 | 78.1 | 32.0 | 86.5 | 88.7 | 98.6 |
| pfss-shadow | baseline | 164 | 1 | 80.8 | 0.875 | 72.7 | 91.5 | 42.9 | 82.6 | 92.4 | 103.9 |
| pfss-shadow | default | 164 | 1 | 78.8 | 0.852 | 73.2 | 85.3 | 35.5 | 96.0 | 92.4 | 103.9 |
| pfss-shadow-2 | baseline | 164 | 1 | 81.1 | 0.878 | 73.3 | 91.5 | 43.6 | 82.3 | 92.4 | 103.9 |
| pfss-shadow-2 | default | 164 | 1 | 79.0 | 0.855 | 73.6 | 85.3 | 36.2 | 95.6 | 92.4 | 103.9 |
| pfss-shadow-3 | baseline | 164 | 1 | 81.3 | 0.879 | 73.3 | 91.7 | 43.4 | 83.2 | 92.4 | 103.9 |
| pfss-shadow-3 | default | 164 | 1 | 79.1 | 0.856 | 73.6 | 85.5 | 36.0 | 96.2 | 92.4 | 103.9 |
| submitted | baseline | 115 | 0 | 72.4 | 0.775 | 72.0 | 74.5 | 47.2 | 77.7 | 93.5 | 96.6 |
| submitted | bayes | 115 | 0 | 74.1 | 0.793 | 70.9 | 78.8 | 31.8 | 81.1 | 93.5 | 96.6 |
| submitted | default | 115 | 0 | 74.2 | 0.793 | 71.0 | 78.8 | 31.8 | 81.1 | 93.5 | 96.6 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 114 | 0 | 71.6 | 0.764 | 70.4 | 74.3 | 45.6 | 77.4 | 93.7 | 97.0 |
| bayes-option | bayes | 114 | 0 | 76.1 | 0.812 | 69.6 | 84.4 | 26.7 | 84.1 | 93.7 | 97.0 |
| bayes-option | default | 114 | 0 | 76.4 | 0.816 | 69.9 | 84.9 | 26.5 | 83.9 | 93.7 | 97.0 |
| benchlab | live | 114 | 0 | 74.1 | 0.791 | 70.9 | 78.7 | 31.7 | 81.2 | 93.7 | 97.0 |
| freeze | baseline | 114 | 0 | 71.6 | 0.764 | 71.2 | 73.7 | 46.6 | 76.9 | 93.7 | 97.0 |
| freeze | bayes | 114 | 0 | 76.6 | 0.818 | 70.3 | 84.7 | 27.6 | 84.8 | 93.7 | 97.0 |
| freeze | default | 114 | 0 | 77.0 | 0.822 | 70.6 | 85.2 | 27.3 | 85.1 | 93.7 | 97.0 |
| linear-v2 | baseline | 114 | 0 | 71.3 | 0.761 | 70.7 | 73.6 | 46.2 | 75.8 | 93.7 | 97.0 |
| linear-v2 | default | 114 | 0 | 81.5 | 0.870 | 73.1 | 92.3 | 30.7 | 92.6 | 93.7 | 97.0 |
| near-miss-a | baseline | 114 | 0 | 72.3 | 0.772 | 71.7 | 74.7 | 46.7 | 76.8 | 93.7 | 97.0 |
| near-miss-a | bayes | 114 | 0 | 77.4 | 0.826 | 70.9 | 85.7 | 27.6 | 84.9 | 93.7 | 97.0 |
| near-miss-a | default | 114 | 0 | 79.0 | 0.843 | 73.7 | 86.0 | 29.9 | 88.4 | 93.7 | 97.0 |
| near-miss-b | baseline | 114 | 0 | 72.6 | 0.774 | 72.1 | 74.6 | 47.2 | 77.8 | 93.7 | 97.0 |
| near-miss-b | bayes | 114 | 0 | 77.7 | 0.829 | 71.5 | 85.6 | 28.1 | 85.9 | 93.7 | 97.0 |
| near-miss-b | default | 114 | 0 | 74.7 | 0.797 | 71.2 | 79.8 | 31.2 | 81.1 | 93.7 | 97.0 |
| near-miss-c | baseline | 114 | 0 | 72.1 | 0.769 | 71.2 | 74.6 | 46.1 | 75.6 | 93.7 | 97.0 |
| near-miss-c | bayes | 114 | 0 | 73.8 | 0.788 | 70.3 | 78.9 | 30.7 | 79.0 | 93.7 | 97.0 |
| near-miss-c | default | 114 | 0 | 74.3 | 0.793 | 70.5 | 79.7 | 30.4 | 79.1 | 93.7 | 97.0 |
| pfss-dhcs | baseline | 114 | 0 | 72.4 | 0.773 | 72.0 | 74.5 | 47.1 | 77.6 | 93.7 | 97.0 |
| pfss-dhcs | default | 114 | 0 | 77.9 | 0.831 | 71.6 | 86.0 | 27.7 | 86.0 | 93.7 | 97.0 |
| pfss-shadow | baseline | 114 | 0 | 71.9 | 0.767 | 71.0 | 74.4 | 46.1 | 78.3 | 93.7 | 97.0 |
| pfss-shadow | default | 114 | 0 | 82.1 | 0.876 | 73.7 | 92.9 | 30.5 | 94.7 | 93.7 | 97.0 |
| pfss-shadow-2 | baseline | 114 | 0 | 72.4 | 0.772 | 71.8 | 74.5 | 47.1 | 77.5 | 93.7 | 97.0 |
| pfss-shadow-2 | default | 114 | 0 | 82.5 | 0.880 | 74.3 | 93.0 | 31.5 | 94.0 | 93.7 | 97.0 |
| pfss-shadow-3 | baseline | 114 | 0 | 72.6 | 0.775 | 71.9 | 75.0 | 46.8 | 79.0 | 93.7 | 97.0 |
| pfss-shadow-3 | default | 114 | 0 | 82.6 | 0.882 | 74.3 | 93.4 | 31.1 | 94.9 | 93.7 | 97.0 |
| submitted | baseline | 114 | 0 | 72.6 | 0.774 | 72.2 | 74.6 | 47.3 | 77.8 | 93.7 | 97.0 |
| submitted | bayes | 114 | 0 | 74.2 | 0.792 | 70.9 | 78.8 | 31.6 | 80.9 | 93.7 | 97.0 |
| submitted | default | 114 | 0 | 74.2 | 0.792 | 71.0 | 78.8 | 31.6 | 80.9 | 93.7 | 97.0 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 4.4 | 246.9 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 12.6 | 165.2 | 5.4 | 95.2% | — | — |
| bayes-option | default | 28 | 0 | 0 | 19.4 | 247.5 | 5.4 | 95.2% | — | — |
| benchlab | live | 27 | 0 | 0 | 56.0 | 157.0 | 3.7 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 6.2 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 17.6 | 165.3 | 5.5 | 93.6% | — | — |
| freeze | default | 28 | 0 | 0 | 15.1 | 247.9 | 5.5 | 93.6% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 5.2 | 247.0 | 5.5 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 8.9 | 247.5 | 5.5 | 88.4% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 4.8 | 247.0 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 23.9 | 165.3 | 5.4 | 92.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 23.1 | 247.7 | 5.4 | 92.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.6 | 247.0 | 5.4 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 24.6 | 265.5 | 5.4 | 93.6% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 30.9 | 247.8 | 5.4 | 95.6% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 5.9 | 246.9 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 19.5 | 166.2 | 5.4 | 96.7% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 17.1 | 247.6 | 5.4 | 96.7% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 4.5 | 246.9 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 13.1 | 247.7 | 5.4 | 96.8% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 6.2 | 247.0 | 5.4 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.9 | 247.0 | 5.4 | 97.1% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 6.8 | 246.8 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 47.0 | 247.2 | 5.5 | 94.2% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 7.9 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 31.8 | 247.7 | 5.5 | 82.6% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.1 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 10.6 | 165.0 | 5.5 | 97.8% | — | — |
| submitted | default | 28 | 0 | 0 | 9.2 | 165.8 | 5.5 | 97.8% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 136 | 1 | 0 | 7.4 | 246.9 | 5.5 | — | — | — |
| bayes-option | bayes | 136 | 1 | 0 | 7.3 | 165.2 | 5.5 | 98.0% | — | — |
| bayes-option | default | 136 | 1 | 0 | 9.9 | 247.5 | 5.5 | 98.0% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 126 | 0 | 0 | 43.0 | 157.0 | 3.0 | 99.5% | — | — |
| freeze | baseline | 135 | 1 | 0 | 6.5 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 135 | 1 | 0 | 7.5 | 165.3 | 5.5 | 98.3% | — | — |
| freeze | default | 135 | 1 | 0 | 9.8 | 247.9 | 5.5 | 98.3% | — | — |
| linear-v2 | baseline | 223 | 1 | 0 | 6.9 | 247.0 | 5.5 | — | — | — |
| linear-v2 | default | 223 | 1 | 0 | 7.2 | 247.5 | 5.5 | 97.1% | — | — |
| near-miss-a | baseline | 135 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| near-miss-a | bayes | 135 | 1 | 0 | 7.2 | 165.3 | 5.5 | 98.0% | — | — |
| near-miss-a | default | 135 | 1 | 0 | 9.7 | 247.7 | 5.5 | 98.0% | — | — |
| near-miss-b | baseline | 135 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| near-miss-b | bayes | 135 | 1 | 0 | 8.3 | 265.5 | 5.5 | 98.0% | — | — |
| near-miss-b | default | 135 | 1 | 0 | 9.8 | 247.8 | 5.5 | 98.6% | — | — |
| near-miss-c | baseline | 134 | 1 | 0 | 7.3 | 246.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 134 | 1 | 0 | 7.5 | 166.2 | 5.5 | 98.8% | — | — |
| near-miss-c | default | 134 | 1 | 0 | 9.9 | 247.6 | 5.5 | 98.8% | — | — |
| pfss-dhcs | baseline | 174 | 1 | 0 | 7.0 | 246.9 | 5.5 | — | — | — |
| pfss-dhcs | default | 174 | 1 | 0 | 10.0 | 247.7 | 5.5 | 99.2% | — | — |
| pfss-shadow | baseline | 176 | 1 | 0 | 7.0 | 247.0 | 5.5 | — | — | — |
| pfss-shadow | default | 176 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.6% | pfss ×175 | — |
| pfss-shadow-2 | baseline | 176 | 1 | 0 | 6.5 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 176 | 1 | 0 | 47.0 | 247.5 | 5.5 | 98.1% | pfss ×175 | — |
| pfss-shadow-3 | baseline | 176 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 176 | 1 | 0 | 9.9 | 247.7 | 5.5 | 96.8% | — | — |
| submitted | baseline | 127 | 0 | 0 | 6.5 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 127 | 0 | 0 | 7.3 | 165.0 | 5.5 | 99.3% | — | — |
| submitted | default | 127 | 0 | 0 | 7.7 | 165.8 | 5.5 | 99.3% | — | — |

## Schedule

Last cycle: 2026-12-21 06:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261215T000000Z | benchlab | live | no log | no run log 3:00:00 after the run |
| 20261217T120000Z | benchlab | live | differs from staging | max |live - staging| 34.92 km/s |
| 20261220T060000Z | benchlab | live | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261220T060000Z | benchlab | live | differs from staging | max |live - staging| 41.76 km/s |

## Other events, last 7 days (counts; details in events/)

SDO unreachable from runner: 57, source not ok: 56, vs staging: 25

