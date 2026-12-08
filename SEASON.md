# Live scoreboard

Score: CRPS of the samples on log(x+1) (as the backtest), truth = hub release of 2026-12-06, onset weeks ending 14+ days before it. Ratio = pedro-zonemix mean CRPS / comparator's on shared cells, below 1 means we are better; geo = respicast's geometric mean over locations.

| comparator | ratio | geo | shared cells | locations | rounds |
|---|---|---|---|---|---|
| BDBVHub-baseline | 0.72 | 1.02 | 931 | 69 | 5 |
| ACCIDDA-Chromantis | 1.01 | 1.13 | 1841 | 68 | 5 |
| ACCIDDA-insightcast | 1.03 | 1.60 | 1852 | 69 | 5 |
| CEPH-Rtrend_BDBV | 1.30 | 1.28 | 54 | 3 | 5 |
| MOBS-GLEAM_BDBV | 0.89 | 0.98 | 100 | 4 | 5 |
| NAU-EpiPathsty | 1.09 | 1.45 | 848 | 60 | 3 |
| NTUCPH-LLM | 0.94 | 1.04 | 100 | 5 | 5 |
| OHTJHU-BM | 0.73 | 0.65 | 1852 | 69 | 5 |
| UQPSU-SEIHRD_CTMC | 0.57 | 0.56 | 260 | 16 | 4 |
| UQPSU-national_level | 0.77 | 0.64 | 98 | 15 | 2 |
| seabbs-foundation | 0.14 | 0.12 | 228 | 57 | 1 |
| seabbs-renewal | 0.98 | 1.22 | 1852 | 69 | 5 |
| seabbs-rwnowcast | 0.69 | 0.75 | 1852 | 69 | 5 |

Vs BDBVHub-baseline:

| by | ratio | cells |
|---|---|---|
| round 2026-11-07 | 0.74 | 310 |
| round 2026-11-14 | 0.76 | 252 |
| round 2026-11-21 | 0.80 | 186 |
| round 2026-11-28 | 0.74 | 126 |
| round 2026-12-05 | 0.23 | 57 |
| country | 1.29 | 15 |
| province | 1.09 | 103 |
| zone | 0.69 | 813 |

Skipped, not comparable with our samples:

- 2026-12-12-KIMIA-renewal.csv: 3000 sample ids, ours 100
