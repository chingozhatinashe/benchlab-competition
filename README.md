# Staging report 2027-01-01

Generated 2027-01-01 11:46 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2027-01-01 10:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 168 | 1 | 100.4 | 0.810 | 78.2 | 129.5 | 29.6 | 110.5 | 124.1 | 131.6 |
| bayes-option | bayes | 168 | 1 | 87.6 | 0.706 | 73.1 | 105.2 | 18.2 | 97.7 | 124.1 | 131.6 |
| bayes-option | default | 168 | 1 | 87.9 | 0.709 | 73.4 | 105.5 | 18.0 | 97.5 | 124.1 | 131.6 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 158 | 0 | 89.1 | 0.711 | 75.0 | 106.1 | 20.8 | 100.0 | 125.4 | 133.4 |
| freeze | baseline | 167 | 1 | 101.0 | 0.814 | 79.0 | 129.6 | 30.7 | 111.2 | 124.1 | 131.8 |
| freeze | bayes | 167 | 1 | 88.1 | 0.710 | 73.8 | 105.5 | 19.2 | 98.4 | 124.1 | 131.8 |
| freeze | default | 167 | 1 | 88.5 | 0.713 | 74.2 | 105.8 | 19.1 | 98.4 | 124.1 | 131.8 |
| linear-v2 | baseline | 255 | 1 | 107.8 | 0.804 | 81.6 | 142.7 | 28.5 | 128.7 | 134.0 | 135.6 |
| linear-v2 | default | 255 | 1 | 95.5 | 0.712 | 76.5 | 119.7 | 21.5 | 119.8 | 134.0 | 135.6 |
| near-miss-a | baseline | 167 | 1 | 101.6 | 0.819 | 79.3 | 130.6 | 30.4 | 112.1 | 124.1 | 131.8 |
| near-miss-a | bayes | 167 | 1 | 88.1 | 0.710 | 74.0 | 105.0 | 19.2 | 97.1 | 124.1 | 131.8 |
| near-miss-a | default | 167 | 1 | 89.4 | 0.720 | 76.1 | 105.3 | 21.1 | 99.4 | 124.1 | 131.8 |
| near-miss-b | baseline | 167 | 1 | 101.3 | 0.816 | 79.6 | 129.3 | 31.2 | 111.6 | 124.1 | 131.8 |
| near-miss-b | bayes | 167 | 1 | 89.2 | 0.719 | 74.8 | 106.7 | 19.4 | 99.8 | 124.1 | 131.8 |
| near-miss-b | default | 167 | 1 | 89.7 | 0.723 | 74.7 | 107.9 | 21.1 | 102.0 | 124.1 | 131.8 |
| near-miss-c | baseline | 166 | 1 | 101.5 | 0.817 | 79.1 | 130.5 | 30.0 | 111.6 | 124.2 | 131.9 |
| near-miss-c | bayes | 166 | 1 | 88.3 | 0.711 | 73.8 | 105.8 | 21.0 | 98.4 | 124.2 | 131.9 |
| near-miss-c | default | 166 | 1 | 88.7 | 0.714 | 74.1 | 106.3 | 20.7 | 99.0 | 124.2 | 131.9 |
| pfss-dhcs | baseline | 206 | 1 | 93.9 | 0.818 | 78.6 | 112.3 | 33.1 | 108.8 | 114.8 | 124.8 |
| pfss-dhcs | default | 206 | 1 | 82.5 | 0.718 | 73.2 | 93.0 | 23.9 | 96.1 | 114.8 | 124.8 |
| pfss-shadow | baseline | 208 | 1 | 97.1 | 0.841 | 79.4 | 119.1 | 30.7 | 107.1 | 115.4 | 126.0 |
| pfss-shadow | default | 208 | 1 | 86.6 | 0.750 | 76.7 | 98.0 | 26.7 | 104.0 | 115.4 | 126.0 |
| pfss-shadow-2 | baseline | 208 | 1 | 97.6 | 0.846 | 80.0 | 119.5 | 31.3 | 107.6 | 115.4 | 126.0 |
| pfss-shadow-2 | default | 208 | 1 | 87.2 | 0.756 | 77.2 | 98.7 | 27.3 | 104.7 | 115.4 | 126.0 |
| pfss-shadow-3 | baseline | 208 | 1 | 97.0 | 0.841 | 79.7 | 118.5 | 31.1 | 106.3 | 115.4 | 126.0 |
| pfss-shadow-3 | default | 208 | 1 | 87.3 | 0.757 | 77.2 | 99.0 | 26.9 | 105.6 | 115.4 | 126.0 |
| submitted | baseline | 159 | 0 | 101.6 | 0.812 | 80.2 | 129.1 | 30.6 | 110.5 | 125.2 | 133.2 |
| submitted | bayes | 159 | 0 | 90.2 | 0.721 | 75.3 | 108.2 | 20.6 | 103.3 | 125.2 | 133.2 |
| submitted | default | 159 | 0 | 90.2 | 0.721 | 75.4 | 108.2 | 20.6 | 103.3 | 125.2 | 133.2 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 158 | 0 | 101.4 | 0.809 | 79.4 | 129.8 | 29.2 | 111.3 | 125.4 | 133.4 |
| bayes-option | bayes | 158 | 0 | 88.4 | 0.705 | 74.1 | 105.7 | 17.4 | 98.3 | 125.4 | 133.4 |
| bayes-option | default | 158 | 0 | 88.7 | 0.708 | 74.4 | 106.0 | 17.2 | 98.2 | 125.4 | 133.4 |
| benchlab | live | 158 | 0 | 89.1 | 0.711 | 75.0 | 106.1 | 20.8 | 100.0 | 125.4 | 133.4 |
| freeze | baseline | 158 | 0 | 101.8 | 0.812 | 80.1 | 129.9 | 30.3 | 111.8 | 125.4 | 133.4 |
| freeze | bayes | 158 | 0 | 88.8 | 0.709 | 74.7 | 105.9 | 18.3 | 98.9 | 125.4 | 133.4 |
| freeze | default | 158 | 0 | 89.2 | 0.711 | 75.1 | 106.2 | 18.1 | 98.9 | 125.4 | 133.4 |
| linear-v2 | baseline | 158 | 0 | 101.4 | 0.809 | 79.6 | 129.7 | 29.7 | 110.7 | 125.4 | 133.4 |
| linear-v2 | default | 158 | 0 | 93.1 | 0.743 | 77.6 | 111.9 | 20.3 | 105.9 | 125.4 | 133.4 |
| near-miss-a | baseline | 158 | 0 | 102.4 | 0.817 | 80.4 | 130.8 | 30.0 | 112.7 | 125.4 | 133.4 |
| near-miss-a | bayes | 158 | 0 | 88.8 | 0.708 | 74.9 | 105.5 | 18.3 | 97.5 | 125.4 | 133.4 |
| near-miss-a | default | 158 | 0 | 90.0 | 0.718 | 76.9 | 105.7 | 20.0 | 99.8 | 125.4 | 133.4 |
| near-miss-b | baseline | 158 | 0 | 102.1 | 0.815 | 80.7 | 129.6 | 30.9 | 112.3 | 125.4 | 133.4 |
| near-miss-b | bayes | 158 | 0 | 89.9 | 0.717 | 75.7 | 107.2 | 18.5 | 100.3 | 125.4 | 133.4 |
| near-miss-b | default | 158 | 0 | 90.4 | 0.721 | 75.6 | 108.3 | 20.2 | 102.5 | 125.4 | 133.4 |
| near-miss-c | baseline | 158 | 0 | 102.2 | 0.815 | 80.1 | 130.7 | 29.6 | 112.1 | 125.4 | 133.4 |
| near-miss-c | bayes | 158 | 0 | 88.9 | 0.709 | 74.5 | 106.2 | 20.1 | 98.6 | 125.4 | 133.4 |
| near-miss-c | default | 158 | 0 | 89.2 | 0.712 | 74.8 | 106.7 | 19.7 | 99.2 | 125.4 | 133.4 |
| pfss-dhcs | baseline | 158 | 0 | 102.5 | 0.818 | 80.6 | 130.8 | 30.3 | 113.2 | 125.4 | 133.4 |
| pfss-dhcs | default | 158 | 0 | 89.3 | 0.712 | 75.6 | 105.8 | 18.3 | 98.3 | 125.4 | 133.4 |
| pfss-shadow | baseline | 158 | 0 | 102.1 | 0.815 | 80.0 | 130.8 | 29.5 | 113.5 | 125.4 | 133.4 |
| pfss-shadow | default | 158 | 0 | 93.0 | 0.742 | 77.8 | 111.5 | 20.2 | 106.1 | 125.4 | 133.4 |
| pfss-shadow-2 | baseline | 158 | 0 | 102.8 | 0.820 | 80.7 | 131.4 | 30.2 | 114.0 | 125.4 | 133.4 |
| pfss-shadow-2 | default | 158 | 0 | 93.9 | 0.749 | 78.6 | 112.5 | 21.1 | 107.0 | 125.4 | 133.4 |
| pfss-shadow-3 | baseline | 158 | 0 | 102.0 | 0.813 | 80.3 | 130.0 | 29.9 | 112.3 | 125.4 | 133.4 |
| pfss-shadow-3 | default | 158 | 0 | 93.9 | 0.749 | 78.5 | 112.8 | 20.5 | 108.1 | 125.4 | 133.4 |
| submitted | baseline | 158 | 0 | 101.7 | 0.811 | 80.4 | 129.2 | 30.5 | 110.5 | 125.4 | 133.4 |
| submitted | bayes | 158 | 0 | 90.3 | 0.720 | 75.4 | 108.2 | 20.4 | 103.2 | 125.4 | 133.4 |
| submitted | default | 158 | 0 | 90.3 | 0.720 | 75.4 | 108.3 | 20.4 | 103.2 | 125.4 | 133.4 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 4.8 | 9.2 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 8.5 | 240.5 | 5.4 | 100.0% | — | — |
| bayes-option | default | 28 | 0 | 0 | 9.9 | 136.5 | 5.4 | 98.6% | — | — |
| benchlab | live | 28 | 0 | 0 | 29.0 | 323.0 | 3.9 | 97.8% | sdo ×1 | — |
| freeze | baseline | 28 | 0 | 0 | 5.0 | 246.9 | 5.4 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.2 | 219.5 | 5.4 | 96.8% | — | — |
| freeze | default | 28 | 0 | 0 | 9.8 | 310.5 | 5.4 | 95.2% | sdo ×1 | — |
| linear-v2 | baseline | 28 | 0 | 0 | 4.5 | 15.3 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 6.9 | 313.2 | 5.4 | 97.1% | sdo ×1 | — |
| near-miss-a | baseline | 28 | 0 | 0 | 4.7 | 9.0 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 8.3 | 162.6 | 5.4 | 100.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.6 | 284.3 | 5.4 | 100.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 6.0 | 8.2 | 5.4 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 8.2 | 191.5 | 5.4 | 100.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.3 | 345.3 | 5.4 | 98.9% | sdo ×1 | — |
| near-miss-c | baseline | 28 | 0 | 0 | 4.1 | 8.3 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 8.4 | 191.6 | 5.4 | 99.3% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 9.9 | 209.5 | 5.4 | 99.1% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 4.2 | 8.8 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 9.0 | 245.1 | 5.4 | 99.6% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 4.3 | 8.5 | 5.4 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.7 | 325.7 | 5.4 | 97.1% | pfss ×28, sdo ×1 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 7.3 | 246.9 | 5.4 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 333.1 | 5.4 | 91.3% | pfss ×28, sdo ×1 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 6.0 | 9.0 | 5.4 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.8 | 91.2 | 5.4 | 98.2% | — | — |
| submitted | baseline | 28 | 0 | 0 | 7.2 | 15.3 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 8.1 | 187.0 | 5.4 | 99.7% | — | — |
| submitted | default | 28 | 0 | 0 | 8.4 | 315.8 | 5.4 | 98.9% | sdo ×1 | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 180 | 1 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| bayes-option | bayes | 180 | 1 | 0 | 7.7 | 240.5 | 5.5 | 98.2% | — | — |
| bayes-option | default | 180 | 1 | 0 | 10.0 | 247.5 | 5.5 | 98.0% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 170 | 0 | 0 | 42.0 | 323.0 | 3.0 | 99.3% | sdo ×1 | — |
| freeze | baseline | 179 | 1 | 0 | 6.5 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 179 | 1 | 0 | 7.4 | 219.5 | 5.5 | 97.7% | — | — |
| freeze | default | 179 | 1 | 0 | 9.8 | 310.5 | 5.5 | 97.5% | sdo ×1 | — |
| linear-v2 | baseline | 267 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| linear-v2 | default | 267 | 1 | 0 | 7.2 | 313.2 | 5.5 | 96.9% | sdo ×1 | — |
| near-miss-a | baseline | 179 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| near-miss-a | bayes | 179 | 1 | 0 | 7.5 | 165.3 | 5.5 | 98.5% | — | — |
| near-miss-a | default | 179 | 1 | 0 | 9.7 | 284.3 | 5.5 | 98.5% | — | — |
| near-miss-b | baseline | 179 | 1 | 0 | 6.8 | 247.1 | 5.5 | — | — | — |
| near-miss-b | bayes | 179 | 1 | 0 | 8.2 | 265.5 | 5.5 | 98.0% | — | — |
| near-miss-b | default | 179 | 1 | 0 | 9.8 | 345.3 | 5.5 | 98.4% | sdo ×1 | — |
| near-miss-c | baseline | 178 | 1 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| near-miss-c | bayes | 178 | 1 | 0 | 7.9 | 191.6 | 5.5 | 99.0% | — | — |
| near-miss-c | default | 178 | 1 | 0 | 9.9 | 247.6 | 5.5 | 99.0% | — | — |
| pfss-dhcs | baseline | 218 | 1 | 0 | 6.2 | 246.9 | 5.5 | — | — | — |
| pfss-dhcs | default | 218 | 1 | 0 | 9.8 | 247.7 | 5.5 | 99.3% | — | — |
| pfss-shadow | baseline | 220 | 1 | 0 | 6.6 | 247.0 | 5.5 | — | — | — |
| pfss-shadow | default | 220 | 1 | 0 | 42.8 | 325.7 | 5.5 | 98.5% | pfss ×219, sdo ×1 | — |
| pfss-shadow-2 | baseline | 220 | 1 | 0 | 6.1 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 220 | 1 | 0 | 46.9 | 333.1 | 5.5 | 97.4% | pfss ×219, sdo ×1 | — |
| pfss-shadow-3 | baseline | 220 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 220 | 1 | 0 | 9.8 | 247.7 | 5.5 | 96.8% | — | — |
| submitted | baseline | 171 | 0 | 0 | 6.8 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 171 | 0 | 0 | 7.4 | 187.0 | 5.5 | 99.0% | — | — |
| submitted | default | 171 | 0 | 0 | 7.9 | 315.8 | 5.5 | 98.9% | sdo ×1 | — |

## Schedule

Last cycle: 2027-01-01 06:00 UTC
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

source not ok: 63, vs staging: 28, SDO unreachable from runner: 6, missing regressors: 3

