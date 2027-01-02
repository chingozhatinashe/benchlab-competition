# Staging report 2027-01-02

Generated 2027-01-02 10:46 UTC. Every `upload_candidate/*` tag runs every 6 h as Benchlab runs it (`.github/workflows/staging.yml`); scores use the official metric (`training.competition_score`; S in km/s, lower is better). This report only shows scores and health: what ships is chosen by hand and uploaded by the "Upload to Benchlab" workflow on main.

Official truth up to 2027-01-02 09:00 UTC

## Scores (runs whose 72 h have passed)

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 172 | 1 | 98.8 | 0.816 | 78.1 | 125.5 | 28.3 | 109.4 | 121.1 | 131.0 |
| bayes-option | bayes | 172 | 1 | 85.6 | 0.707 | 72.8 | 100.9 | 17.6 | 95.4 | 121.1 | 131.0 |
| bayes-option | default | 172 | 1 | 85.9 | 0.709 | 73.1 | 101.1 | 17.4 | 95.3 | 121.1 | 131.0 |
| benchlab | dryrun | 1 | 0 | 0.0 | — | 69.9 | 0.0 | 69.7 | 0.0 | 0.0 | 0.0 |
| benchlab | live | 162 | 0 | 86.8 | 0.710 | 74.5 | 101.3 | 20.4 | 97.3 | 122.4 | 132.7 |
| freeze | baseline | 171 | 1 | 99.4 | 0.820 | 78.8 | 125.6 | 29.4 | 110.1 | 121.1 | 131.1 |
| freeze | bayes | 171 | 1 | 86.1 | 0.711 | 73.5 | 101.2 | 18.6 | 96.1 | 121.1 | 131.1 |
| freeze | default | 171 | 1 | 86.4 | 0.714 | 73.8 | 101.4 | 18.5 | 96.1 | 121.1 | 131.1 |
| linear-v2 | baseline | 259 | 1 | 107.3 | 0.807 | 81.5 | 141.6 | 27.7 | 128.3 | 133.0 | 135.7 |
| linear-v2 | default | 259 | 1 | 94.8 | 0.713 | 76.3 | 118.3 | 21.0 | 119.2 | 133.0 | 135.7 |
| near-miss-a | baseline | 171 | 1 | 99.9 | 0.825 | 79.2 | 126.6 | 29.1 | 111.0 | 121.1 | 131.1 |
| near-miss-a | bayes | 171 | 1 | 86.0 | 0.710 | 73.7 | 100.7 | 18.6 | 94.8 | 121.1 | 131.1 |
| near-miss-a | default | 171 | 1 | 87.1 | 0.719 | 75.7 | 100.7 | 20.7 | 96.9 | 121.1 | 131.1 |
| near-miss-b | baseline | 171 | 1 | 99.7 | 0.823 | 79.4 | 125.4 | 29.9 | 110.6 | 121.1 | 131.1 |
| near-miss-b | bayes | 171 | 1 | 87.1 | 0.719 | 74.4 | 102.3 | 18.8 | 97.5 | 121.1 | 131.1 |
| near-miss-b | default | 171 | 1 | 87.5 | 0.722 | 74.3 | 103.2 | 20.7 | 99.5 | 121.1 | 131.1 |
| near-miss-c | baseline | 170 | 1 | 99.9 | 0.824 | 79.0 | 126.6 | 28.7 | 110.5 | 121.2 | 131.3 |
| near-miss-c | bayes | 170 | 1 | 86.1 | 0.710 | 73.4 | 101.1 | 20.6 | 95.9 | 121.2 | 131.3 |
| near-miss-c | default | 170 | 1 | 86.4 | 0.713 | 73.7 | 101.6 | 20.3 | 96.5 | 121.2 | 131.3 |
| pfss-dhcs | baseline | 210 | 1 | 93.2 | 0.825 | 78.5 | 110.6 | 32.0 | 108.0 | 112.9 | 124.6 |
| pfss-dhcs | default | 210 | 1 | 81.3 | 0.720 | 72.9 | 90.6 | 23.4 | 94.5 | 112.9 | 124.6 |
| pfss-shadow | baseline | 212 | 1 | 96.5 | 0.848 | 79.4 | 117.6 | 29.6 | 106.5 | 113.8 | 125.9 |
| pfss-shadow | default | 212 | 1 | 85.6 | 0.752 | 76.4 | 96.0 | 26.0 | 102.8 | 113.8 | 125.9 |
| pfss-shadow-2 | baseline | 212 | 1 | 97.0 | 0.852 | 79.9 | 118.0 | 30.2 | 107.0 | 113.8 | 125.9 |
| pfss-shadow-2 | default | 212 | 1 | 86.2 | 0.758 | 77.0 | 96.7 | 26.7 | 103.5 | 113.8 | 125.9 |
| pfss-shadow-3 | baseline | 212 | 1 | 96.4 | 0.847 | 79.6 | 117.0 | 30.0 | 105.7 | 113.8 | 125.9 |
| pfss-shadow-3 | default | 212 | 1 | 86.3 | 0.758 | 76.9 | 97.0 | 26.3 | 104.4 | 113.8 | 125.9 |
| submitted | baseline | 163 | 0 | 99.9 | 0.818 | 80.1 | 125.2 | 29.2 | 109.4 | 122.2 | 132.5 |
| submitted | bayes | 163 | 0 | 87.9 | 0.720 | 74.9 | 103.4 | 20.2 | 100.7 | 122.2 | 132.5 |
| submitted | default | 163 | 0 | 87.9 | 0.720 | 74.9 | 103.4 | 20.2 | 100.7 | 122.2 | 132.5 |

## Scores on the t0s every current candidate ran

| candidate | variant | runs | failed (→ persistence) | S_final | / persistence | RMSE | TRMSE | bias | S_49:72 | persistence S | recurrence S |
|---|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 162 | 0 | 99.7 | 0.815 | 79.3 | 125.8 | 27.8 | 110.2 | 122.4 | 132.7 |
| bayes-option | bayes | 162 | 0 | 86.3 | 0.705 | 73.7 | 101.2 | 16.8 | 95.9 | 122.4 | 132.7 |
| bayes-option | default | 162 | 0 | 86.6 | 0.708 | 74.1 | 101.5 | 16.6 | 95.8 | 122.4 | 132.7 |
| benchlab | live | 162 | 0 | 86.8 | 0.710 | 74.5 | 101.3 | 20.4 | 97.3 | 122.4 | 132.7 |
| freeze | baseline | 162 | 0 | 100.2 | 0.819 | 80.0 | 125.9 | 28.9 | 110.7 | 122.4 | 132.7 |
| freeze | bayes | 162 | 0 | 86.7 | 0.709 | 74.3 | 101.4 | 17.7 | 96.5 | 122.4 | 132.7 |
| freeze | default | 162 | 0 | 87.1 | 0.711 | 74.7 | 101.7 | 17.5 | 96.6 | 122.4 | 132.7 |
| linear-v2 | baseline | 162 | 0 | 99.8 | 0.816 | 79.5 | 125.7 | 28.3 | 109.6 | 122.4 | 132.7 |
| linear-v2 | default | 162 | 0 | 91.0 | 0.744 | 77.3 | 107.5 | 19.6 | 104.0 | 122.4 | 132.7 |
| near-miss-a | baseline | 162 | 0 | 100.7 | 0.823 | 80.3 | 126.8 | 28.6 | 111.6 | 122.4 | 132.7 |
| near-miss-a | bayes | 162 | 0 | 86.7 | 0.708 | 74.5 | 101.0 | 17.7 | 95.2 | 122.4 | 132.7 |
| near-miss-a | default | 162 | 0 | 87.7 | 0.717 | 76.5 | 101.0 | 19.6 | 97.3 | 122.4 | 132.7 |
| near-miss-b | baseline | 162 | 0 | 100.5 | 0.821 | 80.6 | 125.6 | 29.5 | 111.1 | 122.4 | 132.7 |
| near-miss-b | bayes | 162 | 0 | 87.8 | 0.717 | 75.3 | 102.6 | 17.9 | 97.9 | 122.4 | 132.7 |
| near-miss-b | default | 162 | 0 | 88.1 | 0.720 | 75.2 | 103.4 | 19.9 | 99.8 | 122.4 | 132.7 |
| near-miss-c | baseline | 162 | 0 | 100.5 | 0.822 | 80.0 | 126.7 | 28.2 | 110.9 | 122.4 | 132.7 |
| near-miss-c | bayes | 162 | 0 | 86.6 | 0.708 | 74.1 | 101.3 | 19.6 | 96.0 | 122.4 | 132.7 |
| near-miss-c | default | 162 | 0 | 86.9 | 0.711 | 74.4 | 101.8 | 19.3 | 96.6 | 122.4 | 132.7 |
| pfss-dhcs | baseline | 162 | 0 | 100.9 | 0.824 | 80.5 | 126.8 | 28.9 | 112.1 | 122.4 | 132.7 |
| pfss-dhcs | default | 162 | 0 | 87.1 | 0.712 | 75.2 | 101.3 | 17.7 | 95.9 | 122.4 | 132.7 |
| pfss-shadow | baseline | 162 | 0 | 100.4 | 0.821 | 79.8 | 126.8 | 28.1 | 112.3 | 122.4 | 132.7 |
| pfss-shadow | default | 162 | 0 | 91.0 | 0.743 | 77.5 | 107.1 | 19.5 | 104.2 | 122.4 | 132.7 |
| pfss-shadow-2 | baseline | 162 | 0 | 101.1 | 0.826 | 80.5 | 127.3 | 28.8 | 112.8 | 122.4 | 132.7 |
| pfss-shadow-2 | default | 162 | 0 | 91.8 | 0.750 | 78.2 | 108.0 | 20.3 | 105.0 | 122.4 | 132.7 |
| pfss-shadow-3 | baseline | 162 | 0 | 100.3 | 0.820 | 80.1 | 126.0 | 28.5 | 111.2 | 122.4 | 132.7 |
| pfss-shadow-3 | default | 162 | 0 | 91.9 | 0.751 | 78.1 | 108.3 | 19.7 | 106.1 | 122.4 | 132.7 |
| submitted | baseline | 162 | 0 | 100.0 | 0.818 | 80.2 | 125.2 | 29.1 | 109.5 | 122.4 | 132.7 |
| submitted | bayes | 162 | 0 | 87.9 | 0.719 | 74.9 | 103.4 | 20.0 | 100.5 | 122.4 | 132.7 |
| submitted | default | 162 | 0 | 88.0 | 0.719 | 75.0 | 103.4 | 20.0 | 100.5 | 122.4 | 132.7 |

## Health, last 7 days

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 28 | 0 | 0 | 4.5 | 9.2 | 5.4 | — | — | — |
| bayes-option | bayes | 28 | 0 | 0 | 8.8 | 240.5 | 5.4 | 100.0% | — | — |
| bayes-option | default | 28 | 0 | 0 | 10.1 | 136.5 | 5.4 | 98.6% | — | — |
| benchlab | live | 28 | 0 | 0 | 29.0 | 323.0 | 3.7 | 97.8% | sdo ×1 | — |
| freeze | baseline | 28 | 0 | 0 | 5.0 | 246.9 | 5.4 | — | — | — |
| freeze | bayes | 28 | 0 | 0 | 7.3 | 219.5 | 5.4 | 98.4% | — | — |
| freeze | default | 28 | 0 | 0 | 9.6 | 310.5 | 5.4 | 96.8% | sdo ×1 | — |
| linear-v2 | baseline | 28 | 0 | 0 | 4.5 | 15.3 | 5.4 | — | — | — |
| linear-v2 | default | 28 | 0 | 0 | 6.6 | 313.2 | 5.4 | 97.1% | sdo ×1 | — |
| near-miss-a | baseline | 28 | 0 | 0 | 4.7 | 23.4 | 5.4 | — | — | — |
| near-miss-a | bayes | 28 | 0 | 0 | 8.0 | 162.6 | 5.4 | 100.0% | — | — |
| near-miss-a | default | 28 | 0 | 0 | 9.4 | 284.3 | 5.4 | 100.0% | — | — |
| near-miss-b | baseline | 28 | 0 | 0 | 5.1 | 23.3 | 5.4 | — | — | — |
| near-miss-b | bayes | 28 | 0 | 0 | 8.1 | 191.5 | 5.4 | 100.0% | — | — |
| near-miss-b | default | 28 | 0 | 0 | 9.3 | 345.3 | 5.4 | 98.9% | sdo ×1 | — |
| near-miss-c | baseline | 28 | 0 | 0 | 4.7 | 247.1 | 5.4 | — | — | — |
| near-miss-c | bayes | 28 | 0 | 0 | 8.4 | 191.6 | 5.4 | 98.2% | — | — |
| near-miss-c | default | 28 | 0 | 0 | 10.1 | 247.3 | 5.4 | 98.0% | — | — |
| pfss-dhcs | baseline | 28 | 0 | 0 | 4.2 | 22.7 | 5.4 | — | — | — |
| pfss-dhcs | default | 28 | 0 | 0 | 8.6 | 245.1 | 5.4 | 99.6% | — | — |
| pfss-shadow | baseline | 28 | 0 | 0 | 4.5 | 8.5 | 5.4 | — | — | — |
| pfss-shadow | default | 28 | 0 | 0 | 42.7 | 325.7 | 5.4 | 97.1% | pfss ×28, sdo ×1 | — |
| pfss-shadow-2 | baseline | 28 | 0 | 0 | 6.4 | 246.9 | 5.4 | — | — | — |
| pfss-shadow-2 | default | 28 | 0 | 0 | 46.9 | 333.1 | 5.4 | 91.3% | pfss ×28, sdo ×1 | — |
| pfss-shadow-3 | baseline | 28 | 0 | 0 | 6.9 | 22.9 | 5.4 | — | — | — |
| pfss-shadow-3 | default | 28 | 0 | 0 | 9.8 | 91.2 | 5.4 | 98.2% | — | — |
| submitted | baseline | 28 | 0 | 0 | 6.9 | 15.3 | 5.4 | — | — | — |
| submitted | bayes | 28 | 0 | 0 | 8.1 | 187.0 | 5.4 | 99.7% | — | — |
| submitted | default | 28 | 0 | 0 | 8.2 | 315.8 | 5.4 | 98.9% | sdo ×1 | — |

## Health, all time

| candidate | variant | runs | failed | fell back | runtime p50 (s) | runtime max (s) | start delay p50 (min) | regressors observed | sources not ok | undeclared hosts |
|---|---|---|---|---|---|---|---|---|---|---|
| bayes-option | baseline | 184 | 1 | 0 | 6.9 | 246.9 | 5.5 | — | — | — |
| bayes-option | bayes | 184 | 1 | 0 | 7.7 | 240.5 | 5.5 | 98.3% | — | — |
| bayes-option | default | 184 | 1 | 0 | 10.0 | 247.5 | 5.5 | 98.1% | — | — |
| benchlab | dryrun | 1 | 0 | 0 | 43.0 | 43.0 | 5.6 | 100.0% | — | — |
| benchlab | live | 174 | 0 | 0 | 41.5 | 323.0 | 3.0 | 99.3% | sdo ×1 | — |
| freeze | baseline | 183 | 1 | 0 | 6.5 | 247.1 | 5.5 | — | — | — |
| freeze | bayes | 183 | 1 | 0 | 7.4 | 219.5 | 5.5 | 97.8% | — | — |
| freeze | default | 183 | 1 | 0 | 9.8 | 310.5 | 5.5 | 97.5% | sdo ×1 | — |
| linear-v2 | baseline | 271 | 1 | 0 | 6.8 | 247.0 | 5.5 | — | — | — |
| linear-v2 | default | 271 | 1 | 0 | 7.2 | 313.2 | 5.5 | 97.0% | sdo ×1 | — |
| near-miss-a | baseline | 183 | 1 | 0 | 6.2 | 247.0 | 5.5 | — | — | — |
| near-miss-a | bayes | 183 | 1 | 0 | 7.5 | 165.3 | 5.5 | 98.5% | — | — |
| near-miss-a | default | 183 | 1 | 0 | 9.7 | 284.3 | 5.5 | 98.5% | — | — |
| near-miss-b | baseline | 183 | 1 | 0 | 6.8 | 247.1 | 5.5 | — | — | — |
| near-miss-b | bayes | 183 | 1 | 0 | 8.2 | 265.5 | 5.5 | 98.0% | — | — |
| near-miss-b | default | 183 | 1 | 0 | 9.8 | 345.3 | 5.5 | 98.5% | sdo ×1 | — |
| near-miss-c | baseline | 182 | 1 | 0 | 6.9 | 247.1 | 5.5 | — | — | — |
| near-miss-c | bayes | 182 | 1 | 0 | 7.9 | 191.6 | 5.5 | 98.9% | — | — |
| near-miss-c | default | 182 | 1 | 0 | 9.9 | 247.6 | 5.5 | 98.8% | — | — |
| pfss-dhcs | baseline | 222 | 1 | 0 | 6.1 | 246.9 | 5.5 | — | — | — |
| pfss-dhcs | default | 222 | 1 | 0 | 9.8 | 247.7 | 5.5 | 99.3% | — | — |
| pfss-shadow | baseline | 224 | 1 | 0 | 6.5 | 247.0 | 5.5 | — | — | — |
| pfss-shadow | default | 224 | 1 | 0 | 42.8 | 325.7 | 5.5 | 98.5% | pfss ×223, sdo ×1 | — |
| pfss-shadow-2 | baseline | 224 | 1 | 0 | 6.1 | 246.9 | 5.5 | — | — | — |
| pfss-shadow-2 | default | 224 | 1 | 0 | 46.9 | 333.1 | 5.5 | 97.4% | pfss ×223, sdo ×1 | — |
| pfss-shadow-3 | baseline | 224 | 1 | 0 | 6.7 | 247.0 | 5.5 | — | — | — |
| pfss-shadow-3 | default | 224 | 1 | 0 | 9.8 | 247.7 | 5.5 | 96.9% | — | — |
| submitted | baseline | 175 | 0 | 0 | 6.7 | 246.9 | 5.5 | — | — | — |
| submitted | bayes | 175 | 0 | 0 | 7.4 | 187.0 | 5.5 | 99.1% | — | — |
| submitted | default | 175 | 0 | 0 | 7.9 | 315.8 | 5.5 | 98.9% | sdo ×1 | — |

## Schedule

Last cycle: 2027-01-02 06:00 UTC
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

