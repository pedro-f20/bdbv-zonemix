# Live scoreboard

Score: CRPS of the samples on log(x+1) (as the backtest), truth = hub release of 2026-11-29, onset weeks ending 14+ days before it. Ratio = pedro-zonemix mean CRPS / comparator's on shared cells, below 1 means we are better; geo = respicast's geometric mean over locations.

| comparator | ratio | geo | shared cells | locations | rounds |
|---|---|---|---|---|---|
| BDBVHub-baseline | 0.68 | 1.04 | 624 | 68 | 4 |
| ACCIDDA-Chromantis | 1.04 | 1.19 | 1365 | 67 | 4 |
| ACCIDDA-insightcast | 1.04 | 1.36 | 1374 | 68 | 4 |
| CEPH-Rtrend_BDBV | 1.51 | 1.50 | 36 | 3 | 4 |
| MOBS-GLEAM_BDBV | 0.84 | 0.93 | 72 | 4 | 4 |
| NAU-EpiPathsty | 1.13 | 1.55 | 517 | 59 | 2 |
| NTUCPH-LLM | 0.94 | 1.01 | 70 | 5 | 4 |
| OHTJHU-BM | 0.69 | 0.63 | 1374 | 68 | 4 |
| UQPSU-SEIHRD_CTMC | 0.52 | 0.47 | 165 | 15 | 3 |
| UQPSU-national_level | 0.66 | 0.51 | 82 | 15 | 2 |
| seabbs-renewal | 0.99 | 1.19 | 1374 | 68 | 4 |
| seabbs-rwnowcast | 0.70 | 0.80 | 1374 | 68 | 4 |

Vs BDBVHub-baseline:

| by | ratio | cells |
|---|---|---|
| round 2026-11-07 | 0.71 | 248 |
| round 2026-11-14 | 0.68 | 189 |
| round 2026-11-21 | 0.67 | 124 |
| round 2026-11-28 | 0.56 | 63 |
| country | 1.57 | 10 |
| province | 1.11 | 70 |
| zone | 0.65 | 544 |
