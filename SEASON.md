# Live scoreboard

Score: CRPS of the samples on log(x+1) (as the backtest), truth = hub release of 2026-12-13, onset weeks ending 14+ days before it. Ratio = pedro-zonemix mean CRPS / comparator's on shared cells, below 1 means we are better; geo = respicast's geometric mean over locations.

| comparator | ratio | geo | shared cells | locations | rounds |
|---|---|---|---|---|---|
| BDBVHub-baseline | 0.77 | 0.87 | 1297 | 71 | 6 |
| ACCIDDA-Chromantis | 1.01 | 1.23 | 2382 | 70 | 6 |
| ACCIDDA-insightcast | 1.02 | 1.48 | 2395 | 71 | 6 |
| CEPH-Rtrend_BDBV | 1.19 | 0.89 | 77 | 4 | 6 |
| KIMIA-KFDA | 0.75 | 0.77 | 24 | 6 | 1 |
| MOBS-GLEAM_BDBV | 1.06 | 1.16 | 132 | 4 | 6 |
| NAU-EpiPathsty | 1.04 | 1.28 | 1241 | 62 | 4 |
| NTUCPH-LLM | 0.96 | 1.08 | 135 | 5 | 6 |
| OHTJHU-BM | 0.80 | 0.66 | 2395 | 71 | 6 |
| UQPSU-SEIHRD_CTMC | 0.63 | 0.64 | 370 | 16 | 5 |
| UQPSU-national_level | 0.82 | 0.76 | 114 | 15 | 2 |
| seabbs-foundation | 0.34 | 0.26 | 517 | 59 | 2 |
| seabbs-renewal | 0.98 | 1.09 | 2395 | 71 | 6 |
| seabbs-rwnowcast | 0.75 | 0.74 | 2395 | 71 | 6 |

Vs BDBVHub-baseline:

| by | ratio | cells |
|---|---|---|
| round 2026-11-07 | 0.78 | 372 |
| round 2026-11-14 | 0.81 | 315 |
| round 2026-11-21 | 0.88 | 248 |
| round 2026-11-28 | 0.84 | 189 |
| round 2026-12-05 | 0.48 | 114 |
| round 2026-12-12 | 0.39 | 59 |
| country | 1.31 | 21 |
| province | 1.12 | 141 |
| zone | 0.74 | 1135 |

Skipped, not comparable with our samples:

- 2026-12-12-KIMIA-renewal.csv: 3000 sample ids, ours 100
- 2026-12-19-KIMIA-renewal.csv: 2600 sample ids, ours 100
