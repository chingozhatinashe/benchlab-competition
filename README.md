# Staging report 2026-12-31

Generated 2026-12-31 11:30 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2026-12-31 10:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 164 | 1 | 99.1 | 0.809 | 76.8 | 128.1 | 32.1 | 111.0 | 122.4 | 131.1 |
| bayes-option | bayes | 164 | 1 | 84.1 | 0.687 | 71.4 | 99.1 | 20.5 | 98.1 | 122.4 | 131.1 |
| bayes-option | default | 164 | 1 | 84.5 | 0.691 | 71.8 | 99.7 | 20.3 | 98.0 | 122.4 | 131.1 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 154 | 0 | 85.4 | 0.690 | 73.3 | 99.7 | 23.1 | 101.5 | 123.7 | 133.0 |
| freeze | baseline | 163 | 1 | 99.6 | 0.814 | 77.6 | 128.3 | 33.2 | 111.7 | 122.4 | 131.2 |
| freeze | bayes | 163 | 1 | 84.6 | 0.691 | 72.1 | 99.3 | 21.5 | 98.8 | 122.4 | 131.2 |
| freeze | default | 163 | 1 | 85.1 | 0.695 | 72.6 | 100.0 | 21.4 | 98.9 | 122.4 | 131.2 |
| linear-v2 | baseline | 251 | 1 | 107.0 | 0.804 | 80.8 | 142.0 | 30.1 | 128.8 | 133.1 | 134.9 |
| linear-v2 | default | 251 | 1 | 94.3 | 0.708 | 75.5 | 118.2 | 23.0 | 119.9 | 133.1 | 134.9 |
| near-miss-a | baseline | 163 | 1 | 100.2 | 0.819 | 78.0 | 129.3 | 32.9 | 112.6 | 122.4 | 131.2 |
| near-miss-a | bayes | 163 | 1 | 84.6 | 0.691 | 72.4 | 98.9 | 21.6 | 97.4 | 122.4 | 131.2 |
| near-miss-a | default | 163 | 1 | 85.9 | 0.702 | 74.5 | 99.2 | 23.4 | 100.3 | 122.4 | 131.2 |
| near-miss-b | baseline | 163 | 1 | 99.9 | 0.816 | 78.3 | 127.9 | 33.8 | 112.1 | 122.4 | 131.2 |
| near-miss-b | bayes | 163 | 1 | 85.7 | 0.700 | 73.1 | 100.7 | 21.8 | 100.2 | 122.4 | 131.2 |
| near-miss-b | default | 163 | 1 | 86.3 | 0.705 | 73.1 | 101.9 | 23.3 | 103.4 | 122.4 | 131.2 |
| near-miss-c | baseline | 162 | 1 | 100.1 | 0.818 | 77.8 | 129.2 | 32.5 | 112.0 | 122.5 | 131.4 |
| near-miss-c | bayes | 162 | 1 | 84.6 | 0.690 | 72.1 | 99.2 | 23.2 | 99.6 | 122.5 | 131.4 |
| near-miss-c | default | 162 | 1 | 85.2 | 0.696 | 72.5 | 100.2 | 22.9 | 100.3 | 122.5 | 131.4 |
| pfss-dhcs | baseline | 202 | 1 | 92.6 | 0.819 | 77.6 | 110.6 | 35.2 | 108.9 | 113.0 | 123.9 |
| pfss-dhcs | default | 202 | 1 | 80.1 | 0.709 | 71.9 | 89.4 | 25.8 | 96.3 | 113.0 | 123.9 |
| pfss-shadow | baseline | 204 | 1 | 96.1 | 0.844 | 78.4 | 118.0 | 32.7 | 107.3 | 113.8 | 125.2 |
| pfss-shadow | default | 204 | 1 | 84.8 | 0.745 | 75.5 | 95.5 | 28.6 | 104.2 | 113.8 | 125.2 |
| pfss-shadow-2 | baseline | 204 | 1 | 96.4 | 0.847 | 78.9 | 118.1 | 33.3 | 107.3 | 113.8 | 125.2 |
| pfss-shadow-2 | default | 204 | 1 | 85.1 | 0.748 | 75.9 | 95.6 | 29.4 | 104.1 | 113.8 | 125.2 |
| pfss-shadow-3 | baseline | 204 | 1 | 95.9 | 0.843 | 78.7 | 117.4 | 33.1 | 106.4 | 113.8 | 125.2 |
| pfss-shadow-3 | default | 204 | 1 | 85.6 | 0.752 | 76.0 | 96.5 | 28.9 | 105.8 | 113.8 | 125.2 |
| submitted | baseline | 155 | 0 | 100.3 | 0.812 | 78.9 | 127.8 | 33.2 | 111.0 | 123.5 | 132.7 |
| submitted | bayes | 155 | 0 | 86.5 | 0.700 | 73.6 | 101.7 | 23.0 | 104.9 | 123.5 | 132.7 |
| submitted | default | 155 | 0 | 86.5 | 0.700 | 73.7 | 101.7 | 23.0 | 104.9 | 123.5 | 132.7 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 154 | 0 | 100.0 | 0.808 | 78.1 | 128.6 | 31.8 | 111.8 | 123.7 | 133.0 |
| bayes-option | bayes | 154 | 0 | 84.8 | 0.685 | 72.4 | 99.5 | 19.9 | 98.8 | 123.7 | 133.0 |
| bayes-option | default | 154 | 0 | 85.3 | 0.689 | 72.8 | 100.2 | 19.6 | 98.7 | 123.7 | 133.0 |
| benchlab | live | 154 | 0 | 85.4 | 0.690 | 73.3 | 99.7 | 23.1 | 101.5 | 123.7 | 133.0 |
| freeze | baseline | 154 | 0 | 100.5 | 0.812 | 78.8 | 128.6 | 33.0 | 112.4 | 123.7 | 133.0 |
| freeze | bayes | 154 | 0 | 85.3 | 0.689 | 73.0 | 99.8 | 20.8 | 99.4 | 123.7 | 133.0 |
| freeze | default | 154 | 0 | 85.8 | 0.693 | 73.4 | 100.4 | 20.6 | 99.5 | 123.7 | 133.0 |
| linear-v2 | baseline | 154 | 0 | 100.1 | 0.809 | 78.3 | 128.4 | 32.3 | 111.3 | 123.7 | 133.0 |
| linear-v2 | default | 154 | 0 | 90.3 | 0.730 | 76.1 | 107.3 | 22.8 | 106.5 | 123.7 | 133.0 |
| near-miss-a | baseline | 154 | 0 | 101.1 | 0.817 | 79.1 | 129.7 | 32.7 | 113.4 | 123.7 | 133.0 |
| near-miss-a | bayes | 154 | 0 | 85.2 | 0.689 | 73.2 | 99.4 | 20.8 | 98.0 | 123.7 | 133.0 |
| near-miss-a | default | 154 | 0 | 86.5 | 0.699 | 75.3 | 99.6 | 22.4 | 100.9 | 123.7 | 133.0 |
| near-miss-b | baseline | 154 | 0 | 100.8 | 0.814 | 79.4 | 128.3 | 33.5 | 112.8 | 123.7 | 133.0 |
| near-miss-b | bayes | 154 | 0 | 86.4 | 0.698 | 74.0 | 101.1 | 21.0 | 100.8 | 123.7 | 133.0 |
| near-miss-b | default | 154 | 0 | 87.0 | 0.703 | 74.0 | 102.3 | 22.6 | 104.0 | 123.7 | 133.0 |
| near-miss-c | baseline | 154 | 0 | 100.9 | 0.816 | 78.8 | 129.6 | 32.2 | 112.7 | 123.7 | 133.0 |
| near-miss-c | bayes | 154 | 0 | 85.1 | 0.688 | 72.8 | 99.6 | 22.4 | 100.1 | 123.7 | 133.0 |
| near-miss-c | default | 154 | 0 | 85.8 | 0.693 | 73.2 | 100.6 | 22.0 | 100.7 | 123.7 | 133.0 |
| pfss-dhcs | baseline | 154 | 0 | 101.2 | 0.818 | 79.3 | 129.6 | 32.9 | 113.8 | 123.7 | 133.0 |
| pfss-dhcs | default | 154 | 0 | 85.9 | 0.694 | 73.9 | 100.0 | 20.7 | 98.7 | 123.7 | 133.0 |
| pfss-shadow | baseline | 154 | 0 | 100.8 | 0.815 | 78.6 | 129.6 | 32.1 | 114.1 | 123.7 | 133.0 |
| pfss-shadow | default | 154 | 0 | 90.2 | 0.729 | 76.3 | 106.8 | 22.7 | 106.6 | 123.7 | 133.0 |
| pfss-shadow-2 | baseline | 154 | 0 | 101.3 | 0.819 | 79.2 | 129.8 | 32.9 | 114.1 | 123.7 | 133.0 |
| pfss-shadow-2 | default | 154 | 0 | 90.6 | 0.732 | 76.9 | 107.0 | 23.6 | 106.5 | 123.7 | 133.0 |
| pfss-shadow-3 | baseline | 154 | 0 | 100.7 | 0.813 | 78.9 | 128.8 | 32.6 | 112.9 | 123.7 | 133.0 |
| pfss-shadow-3 | default | 154 | 0 | 91.2 | 0.737 | 76.9 | 108.2 | 23.0 | 108.7 | 123.7 | 133.0 |
| submitted | baseline | 154 | 0 | 100.4 | 0.811 | 79.0 | 127.9 | 33.2 | 111.0 | 123.7 | 133.0 |
| submitted | bayes | 154 | 0 | 86.5 | 0.699 | 73.7 | 101.7 | 22.8 | 104.7 | 123.7 | 133.0 |
| submitted | default | 154 | 0 | 86.5 | 0.699 | 73.7 | 101.7 | 22.8 | 104.7 | 123.7 | 133.0 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 4.9 | 13.6 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 8.5 | 240.5 | 5.4 | 100.0% | — | — |
| bayes-option | default | 28 | 0 | 0 | 9.9 | 136.5 | 5.4 | 98.6% | — | — |
| benchlab | live | 28 | 0 | 0 | 29.0 | 323.0 | 3.6 | 97.8% | sdo ×1 | — |
| freeze | baseline | 28 | 0 | 0 | 6.7 | 246.9 | 5.4 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.8 | 219.5 | 5.4 | 95.2% | — | — |
| freeze | default | 28 | 0 | 0 | 9.9 | 310.5 | 5.4 | 93.6% | sdo ×1 | — |
| linear-v2 | baseline | 28 | 0 | 0 | 4.3 | 16.3 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 5.8 | 313.2 | 5.4 | 97.1% | sdo ×1 | — |
| near-miss-a | baseline | 28 | 0 | 0 | 4.8 | 8.3 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 8.2 | 162.6 | 5.4 | 100.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 10.0 | 284.3 | 5.4 | 100.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.3 | 8.2 | 5.4 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 8.6 | 191.5 | 5.4 | 100.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.7 | 345.3 | 5.4 | 98.9% | sdo ×1 | — |
| near-miss-c | baseline | 28 | 0 | 0 | 4.2 | 8.3 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 8.6 | 191.6 | 5.4 | 99.3% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 10.1 | 209.5 | 5.4 | 99.1% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 4.3 | 8.8 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.2 | 245.1 | 5.4 | 99.6% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 4.5 | 8.6 | 5.4 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.7 | 325.7 | 5.4 | 97.1% | pfss ×28, sdo ×1 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 5.3 | 246.9 | 5.4 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 333.1 | 5.4 | 91.3% | pfss ×28, sdo ×1 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 6.9 | 13.5 | 5.4 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.8 | 91.2 | 5.4 | 98.2% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.2 | 8.6 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 8.0 | 187.0 | 5.4 | 99.7% | — | — |
| submitted | default | 28 | 0 | 0 | 8.1 | 315.8 | 5.4 | 98.9% | sdo ×1 | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 176 | 1 | 0 | 7.0 | 246.9 | 5.5 | — | — | — |
| bayes-option | bayes | 176 | 1 | 0 | 7.7 | 240.5 | 5.5 | 98.2% | — | — |
| bayes-option | default | 176 | 1 | 0 | 10.0 | 247.5 | 5.5 | 98.0% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 166 | 0 | 0 | 42.0 | 323.0 | 3.0 | 99.3% | sdo ×1 | — |
| freeze | baseline | 175 | 1 | 0 | 6.5 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 175 | 1 | 0 | 7.5 | 219.5 | 5.5 | 97.7% | — | — |
| freeze | default | 175 | 1 | 0 | 9.8 | 310.5 | 5.5 | 97.4% | sdo ×1 | — |
| linear-v2 | baseline | 263 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| linear-v2 | default | 263 | 1 | 0 | 7.2 | 313.2 | 5.5 | 96.9% | sdo ×1 | — |
| near-miss-a | baseline | 175 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| near-miss-a | bayes | 175 | 1 | 0 | 7.5 | 165.3 | 5.5 | 98.5% | — | — |
| near-miss-a | default | 175 | 1 | 0 | 9.8 | 284.3 | 5.5 | 98.5% | — | — |
| near-miss-b | baseline | 175 | 1 | 0 | 6.8 | 247.1 | 5.5 | — | — | — |
| near-miss-b | bayes | 175 | 1 | 0 | 8.3 | 265.5 | 5.5 | 97.9% | — | — |
| near-miss-b | default | 175 | 1 | 0 | 9.8 | 345.3 | 5.5 | 98.4% | sdo ×1 | — |
| near-miss-c | baseline | 174 | 1 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 174 | 1 | 0 | 7.9 | 191.6 | 5.5 | 99.0% | — | — |
| near-miss-c | default | 174 | 1 | 0 | 9.9 | 247.6 | 5.5 | 99.0% | — | — |
| pfss-dhcs | baseline | 214 | 1 | 0 | 6.2 | 246.9 | 5.5 | — | — | — |
| pfss-dhcs | default | 214 | 1 | 0 | 9.8 | 247.7 | 5.5 | 99.3% | — | — |
| pfss-shadow | baseline | 216 | 1 | 0 | 6.7 | 247.0 | 5.5 | — | — | — |
| pfss-shadow | default | 216 | 1 | 0 | 42.8 | 325.7 | 5.5 | 98.5% | pfss ×215, sdo ×1 | — |
| pfss-shadow-2 | baseline | 216 | 1 | 0 | 6.1 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 216 | 1 | 0 | 46.9 | 333.1 | 5.5 | 97.4% | pfss ×215, sdo ×1 | — |
| pfss-shadow-3 | baseline | 216 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 216 | 1 | 0 | 9.9 | 247.7 | 5.5 | 96.7% | — | — |
| submitted | baseline | 167 | 0 | 0 | 6.7 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 167 | 0 | 0 | 7.4 | 187.0 | 5.5 | 99.0% | — | — |
| submitted | default | 167 | 0 | 0 | 7.9 | 315.8 | 5.5 | 98.9% | sdo ×1 | — |

## Schedule

Last cycle: 2026-12-31 06:00 UTC
Missed cycles: 2 (10-26 12Z, 10-27 06Z)

## Alerts, last 7 days

| t0 | candidate | variant | kind | detail |
|---|---|---|---|---|
| 20261227T060000Z | benchlab | live | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261230T120000Z | bayes-option | default | few regressors | 18/29 observed; missing ['ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261230T120000Z | freeze | default | few regressors | 16/29 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261230T120000Z | linear-v2 | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261230T120000Z | near-miss-b | default | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261230T120000Z | near-miss-c | default | few regressors | 31/42 observed; missing ['ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261230T120000Z | pfss-shadow-2 | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261230T120000Z | pfss-shadow-3 | default | few regressors | 8/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h'] |
| 20261230T120000Z | pfss-shadow | default | few regressors | 3/16 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261230T120000Z | submitted | default | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |
| 20261230T120000Z | benchlab | live | few regressors | 29/42 observed; missing ['ch_cm_at_0h', 'ch_cm_at_6h', 'ch_cm_at_12h', 'ch_cm_at_18h', 'ch_cm_at_24h', 'ch_cm_at_30h', 'ch_cm_at_36h', 'ch_cm_at_42h', 'ch_cm_at_48h', 'ch_cm_at_54h', 'ch_cm_at_60h', 'ch_cm_at_66h', 'ch_cm_at_72h'] |

## Other events, last 7 days (counts; details in events/)

source not ok: 63, vs staging: 28, SDO unreachable from runner: 8, missing regressors: 3

