# Staging report 2026-12-30

Generated 2026-12-30 11:11 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-30 08:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 160 | 1 | 98.8 | 0.808 | 76.3 | 128.4 | 34.1 | 109.9 | 122.4 | 130.6 |
| bayes-option | bayes | 160 | 1 | 81.2 | 0.663 | 70.4 | 93.8 | 22.7 | 93.0 | 122.4 | 130.6 |
| bayes-option | default | 160 | 1 | 81.8 | 0.668 | 70.8 | 94.6 | 22.5 | 93.2 | 122.4 | 130.6 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 150 | 0 | 82.2 | 0.664 | 72.1 | 93.8 | 25.6 | 96.0 | 123.8 | 132.5 |
| freeze | baseline | 159 | 1 | 99.5 | 0.812 | 77.1 | 128.6 | 35.3 | 110.6 | 122.4 | 130.8 |
| freeze | bayes | 159 | 1 | 81.8 | 0.668 | 71.1 | 94.2 | 23.8 | 93.9 | 122.4 | 130.8 |
| freeze | default | 159 | 1 | 82.4 | 0.673 | 71.6 | 95.0 | 23.6 | 94.2 | 122.4 | 130.8 |
| linear-v2 | baseline | 247 | 1 | 107.1 | 0.804 | 80.5 | 142.8 | 31.4 | 128.7 | 133.3 | 134.7 |
| linear-v2 | default | 247 | 1 | 93.9 | 0.705 | 75.0 | 118.2 | 24.4 | 119.2 | 133.3 | 134.7 |
| near-miss-a | baseline | 159 | 1 | 100.1 | 0.818 | 77.5 | 129.7 | 35.0 | 111.7 | 122.4 | 130.8 |
| near-miss-a | bayes | 159 | 1 | 81.6 | 0.667 | 71.4 | 93.6 | 23.8 | 92.2 | 122.4 | 130.8 |
| near-miss-a | default | 159 | 1 | 83.2 | 0.679 | 73.6 | 94.2 | 25.8 | 95.7 | 122.4 | 130.8 |
| near-miss-b | baseline | 159 | 1 | 99.7 | 0.814 | 77.8 | 128.2 | 35.9 | 111.0 | 122.4 | 130.8 |
| near-miss-b | bayes | 159 | 1 | 83.0 | 0.678 | 72.1 | 95.8 | 24.0 | 95.6 | 122.4 | 130.8 |
| near-miss-b | default | 159 | 1 | 83.5 | 0.682 | 72.0 | 97.0 | 25.7 | 99.2 | 122.4 | 130.8 |
| near-miss-c | baseline | 158 | 1 | 100.0 | 0.816 | 77.3 | 129.7 | 34.6 | 111.1 | 122.5 | 130.9 |
| near-miss-c | bayes | 158 | 1 | 81.4 | 0.664 | 71.0 | 93.4 | 25.6 | 94.4 | 122.5 | 130.9 |
| near-miss-c | default | 158 | 1 | 82.2 | 0.671 | 71.4 | 94.8 | 25.3 | 95.4 | 122.5 | 130.9 |
| pfss-dhcs | baseline | 198 | 1 | 91.9 | 0.816 | 77.2 | 109.6 | 36.9 | 107.4 | 112.6 | 122.9 |
| pfss-dhcs | default | 198 | 1 | 78.1 | 0.694 | 71.1 | 85.9 | 27.7 | 92.1 | 112.6 | 122.9 |
| pfss-shadow | baseline | 200 | 1 | 95.5 | 0.843 | 78.1 | 117.3 | 34.3 | 105.6 | 113.3 | 124.3 |
| pfss-shadow | default | 200 | 1 | 83.5 | 0.737 | 74.9 | 93.4 | 30.4 | 101.3 | 113.3 | 124.3 |
| pfss-shadow-2 | baseline | 200 | 1 | 95.9 | 0.846 | 78.5 | 117.4 | 35.0 | 105.6 | 113.3 | 124.3 |
| pfss-shadow-2 | default | 200 | 1 | 83.8 | 0.740 | 75.3 | 93.5 | 31.2 | 101.2 | 113.3 | 124.3 |
| pfss-shadow-3 | baseline | 200 | 1 | 95.4 | 0.842 | 78.3 | 116.5 | 34.7 | 104.6 | 113.3 | 124.3 |
| pfss-shadow-3 | default | 200 | 1 | 84.3 | 0.744 | 75.4 | 94.5 | 30.7 | 103.0 | 113.3 | 124.3 |
| submitted | baseline | 151 | 0 | 100.0 | 0.809 | 78.4 | 127.9 | 35.4 | 109.6 | 123.5 | 132.2 |
| submitted | bayes | 151 | 0 | 83.4 | 0.675 | 72.5 | 96.2 | 25.5 | 100.0 | 123.5 | 132.2 |
| submitted | default | 151 | 0 | 83.4 | 0.676 | 72.5 | 96.2 | 25.5 | 100.0 | 123.5 | 132.2 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 150 | 0 | 99.8 | 0.806 | 77.6 | 128.9 | 34.0 | 110.7 | 123.8 | 132.5 |
| bayes-option | bayes | 150 | 0 | 81.9 | 0.661 | 71.3 | 94.2 | 22.2 | 93.5 | 123.8 | 132.5 |
| bayes-option | default | 150 | 0 | 82.5 | 0.667 | 71.7 | 95.1 | 22.0 | 93.6 | 123.8 | 132.5 |
| benchlab | live | 150 | 0 | 82.2 | 0.664 | 72.1 | 93.8 | 25.6 | 96.0 | 123.8 | 132.5 |
| freeze | baseline | 150 | 0 | 100.3 | 0.810 | 78.3 | 128.9 | 35.2 | 111.2 | 123.8 | 132.5 |
| freeze | bayes | 150 | 0 | 82.4 | 0.665 | 71.9 | 94.5 | 23.1 | 94.2 | 123.8 | 132.5 |
| freeze | default | 150 | 0 | 83.1 | 0.671 | 72.5 | 95.4 | 22.9 | 94.5 | 123.8 | 132.5 |
| linear-v2 | baseline | 150 | 0 | 99.9 | 0.807 | 77.8 | 128.8 | 34.5 | 110.1 | 123.8 | 132.5 |
| linear-v2 | default | 150 | 0 | 88.4 | 0.714 | 75.3 | 103.9 | 25.1 | 102.7 | 123.8 | 132.5 |
| near-miss-a | baseline | 150 | 0 | 101.0 | 0.816 | 78.6 | 130.1 | 34.9 | 112.3 | 123.8 | 132.5 |
| near-miss-a | bayes | 150 | 0 | 82.2 | 0.664 | 72.2 | 93.9 | 23.2 | 92.5 | 123.8 | 132.5 |
| near-miss-a | default | 150 | 0 | 83.8 | 0.677 | 74.4 | 94.5 | 24.9 | 96.0 | 123.8 | 132.5 |
| near-miss-b | baseline | 150 | 0 | 100.6 | 0.813 | 78.9 | 128.5 | 35.7 | 111.6 | 123.8 | 132.5 |
| near-miss-b | bayes | 150 | 0 | 83.7 | 0.676 | 73.0 | 96.2 | 23.4 | 95.9 | 123.8 | 132.5 |
| near-miss-b | default | 150 | 0 | 84.1 | 0.680 | 72.9 | 97.3 | 25.1 | 99.5 | 123.8 | 132.5 |
| near-miss-c | baseline | 150 | 0 | 100.8 | 0.814 | 78.3 | 130.0 | 34.4 | 111.6 | 123.8 | 132.5 |
| near-miss-c | bayes | 150 | 0 | 81.8 | 0.661 | 71.6 | 93.7 | 24.9 | 94.5 | 123.8 | 132.5 |
| near-miss-c | default | 150 | 0 | 82.7 | 0.668 | 72.0 | 95.1 | 24.5 | 95.6 | 123.8 | 132.5 |
| pfss-dhcs | baseline | 150 | 0 | 101.1 | 0.817 | 78.8 | 130.0 | 35.2 | 112.8 | 123.8 | 132.5 |
| pfss-dhcs | default | 150 | 0 | 83.1 | 0.671 | 73.0 | 94.8 | 23.1 | 93.6 | 123.8 | 132.5 |
| pfss-shadow | baseline | 150 | 0 | 100.7 | 0.813 | 78.1 | 130.1 | 34.3 | 113.1 | 123.8 | 132.5 |
| pfss-shadow | default | 150 | 0 | 88.3 | 0.713 | 75.5 | 103.4 | 25.0 | 102.8 | 123.8 | 132.5 |
| pfss-shadow-2 | baseline | 150 | 0 | 101.2 | 0.817 | 78.8 | 130.3 | 35.1 | 113.2 | 123.8 | 132.5 |
| pfss-shadow-2 | default | 150 | 0 | 88.7 | 0.717 | 76.1 | 103.6 | 26.0 | 102.7 | 123.8 | 132.5 |
| pfss-shadow-3 | baseline | 150 | 0 | 100.5 | 0.812 | 78.5 | 129.0 | 34.8 | 111.7 | 123.8 | 132.5 |
| pfss-shadow-3 | default | 150 | 0 | 89.4 | 0.722 | 76.2 | 105.1 | 25.3 | 105.3 | 123.8 | 132.5 |
| submitted | baseline | 150 | 0 | 100.1 | 0.809 | 78.5 | 128.0 | 35.4 | 109.7 | 123.8 | 132.5 |
| submitted | bayes | 150 | 0 | 83.5 | 0.674 | 72.5 | 96.3 | 25.3 | 99.8 | 123.8 | 132.5 |
| submitted | default | 150 | 0 | 83.5 | 0.674 | 72.5 | 96.3 | 25.3 | 99.8 | 123.8 | 132.5 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 6.1 | 13.6 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 8.6 | 38.6 | 5.4 | 100.0% | — | — |
| bayes-option | default | 28 | 0 | 0 | 10.1 | 15.7 | 5.4 | 100.0% | — | — |
| benchlab | live | 28 | 0 | 0 | 24.0 | 94.0 | 3.6 | 98.9% | — | — |
| freeze | baseline | 28 | 0 | 0 | 6.8 | 246.9 | 5.5 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.0 | 165.2 | 5.5 | 95.2% | — | — |
| freeze | default | 28 | 0 | 0 | 9.7 | 247.6 | 5.5 | 95.2% | — | — |
| linear-v2 | baseline | 28 | 0 | 0 | 4.5 | 16.3 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 5.8 | 28.7 | 5.4 | 100.0% | — | — |
| near-miss-a | baseline | 28 | 0 | 0 | 5.9 | 9.2 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 8.0 | 10.2 | 5.4 | 100.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 10.1 | 14.3 | 5.4 | 100.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 7.3 | 247.1 | 5.4 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 8.2 | 165.6 | 5.4 | 98.4% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.6 | 247.5 | 5.4 | 98.9% | — | — |
| near-miss-c | baseline | 28 | 0 | 0 | 4.3 | 8.3 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 8.7 | 11.8 | 5.4 | 100.0% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 10.1 | 18.9 | 5.4 | 100.0% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 4.2 | 8.5 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.0 | 23.3 | 5.4 | 100.0% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 4.5 | 8.7 | 5.4 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.8 | 62.3 | 5.4 | 100.0% | pfss ×28 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 4.7 | 246.9 | 5.4 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 247.1 | 5.4 | 94.2% | pfss ×28 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 6.9 | 13.5 | 5.4 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.7 | 23.4 | 5.4 | 100.0% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.2 | 8.6 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 8.0 | 21.5 | 5.4 | 100.0% | — | — |
| submitted | default | 28 | 0 | 0 | 8.1 | 13.0 | 5.4 | 100.0% | — | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 172 | 1 | 0 | 7.0 | 246.9 | 5.5 | — | — | — |
| bayes-option | bayes | 172 | 1 | 0 | 7.5 | 165.2 | 5.5 | 98.2% | — | — |
| bayes-option | default | 172 | 1 | 0 | 10.0 | 247.5 | 5.5 | 98.2% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 162 | 0 | 0 | 42.0 | 157.0 | 3.0 | 99.4% | — | — |
| freeze | baseline | 171 | 1 | 0 | 6.7 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 171 | 1 | 0 | 7.4 | 165.3 | 5.5 | 97.6% | — | — |
| freeze | default | 171 | 1 | 0 | 9.8 | 247.9 | 5.5 | 97.6% | — | — |
| linear-v2 | baseline | 259 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| linear-v2 | default | 259 | 1 | 0 | 7.2 | 247.5 | 5.5 | 97.2% | — | — |
| near-miss-a | baseline | 171 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| near-miss-a | bayes | 171 | 1 | 0 | 7.4 | 165.3 | 5.5 | 98.4% | — | — |
| near-miss-a | default | 171 | 1 | 0 | 9.8 | 247.7 | 5.5 | 98.4% | — | — |
| near-miss-b | baseline | 171 | 1 | 0 | 6.8 | 247.1 | 5.5 | — | — | — |
| near-miss-b | bayes | 171 | 1 | 0 | 8.3 | 265.5 | 5.5 | 97.9% | — | — |
| near-miss-b | default | 171 | 1 | 0 | 9.8 | 247.8 | 5.5 | 98.5% | — | — |
| near-miss-c | baseline | 170 | 1 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 170 | 1 | 0 | 7.9 | 166.2 | 5.5 | 99.1% | — | — |
| near-miss-c | default | 170 | 1 | 0 | 10.0 | 247.6 | 5.5 | 99.1% | — | — |
| pfss-dhcs | baseline | 210 | 1 | 0 | 6.2 | 246.9 | 5.5 | — | — | — |
| pfss-dhcs | default | 210 | 1 | 0 | 9.9 | 247.7 | 5.5 | 99.4% | — | — |
| pfss-shadow | baseline | 212 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| pfss-shadow | default | 212 | 1 | 0 | 42.8 | 247.4 | 5.5 | 98.8% | pfss ×211 | — |
| pfss-shadow-2 | baseline | 212 | 1 | 0 | 5.5 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 212 | 1 | 0 | 47.0 | 247.5 | 5.5 | 97.7% | pfss ×211 | — |
| pfss-shadow-3 | baseline | 212 | 1 | 0 | 6.7 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 212 | 1 | 0 | 9.9 | 247.7 | 5.5 | 96.9% | — | — |
| submitted | baseline | 163 | 0 | 0 | 6.8 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 163 | 0 | 0 | 7.4 | 165.2 | 5.5 | 99.1% | — | — |
| submitted | default | 163 | 0 | 0 | 7.9 | 165.8 | 5.5 | 99.1% | — | — |

## Schedule

Last cycle: 2026-12-30 06:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261227T060000Z | benchlab | live | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 56, vs staging: 28, SDO unreachable from runner: 10

