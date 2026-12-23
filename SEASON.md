# Live scoreboard

Score: CRPS of the samples on log(x+1) (as the backtest), truth = hub release of 2026-12-20, onset weeks ending 14+ days before it. Ratio = pedro-zonemix mean CRPS / comparator's on shared cells, below 1 means we are better; geo = respicast's geometric mean over locations.

| comparator | ratio | geo | shared cells | locations | rounds |
|---|---|---|---|---|---|
| BDBVHub-baseline | 0.80 | 0.88 | 1660 | 72 | 7 |
| ACCIDDA-Chromantis | 1.02 | 1.15 | 2920 | 71 | 7 |
| ACCIDDA-insightcast | 1.02 | 1.36 | 2935 | 72 | 7 |
| CEPH-Rtrend_BDBV | 1.06 | 0.86 | 99 | 4 | 7 |
| KIMIA-KFDA | 0.56 | 0.74 | 54 | 6 | 2 |
| MOBS-GLEAM_BDBV | 1.12 | 1.32 | 164 | 4 | 7 |
| NAU-EpiPathsty | 1.03 | 1.23 | 1702 | 66 | 5 |
| NTUCPH-LLM | 1.01 | 1.16 | 170 | 5 | 7 |
| OHTJHU-BM | 0.84 | 0.68 | 2935 | 72 | 7 |
| UQPSU-SEIHRD_CTMC | 0.71 | 0.73 | 495 | 16 | 6 |
| UQPSU-national_level | 0.88 | 0.86 | 129 | 15 | 2 |
| seabbs-foundation | 0.46 | 0.38 | 864 | 61 | 3 |
| seabbs-renewal | 0.98 | 1.08 | 2935 | 72 | 7 |
| seabbs-rwnowcast | 0.78 | 0.74 | 2935 | 72 | 7 |

Vs BDBVHub-baseline:

| by | ratio | cells |
|---|---|---|
| round 2026-11-07 | 0.79 | 372 |
| round 2026-11-14 | 0.85 | 378 |
| round 2026-11-21 | 0.92 | 310 |
| round 2026-11-28 | 0.91 | 252 |
| round 2026-12-05 | 0.65 | 171 |
| round 2026-12-12 | 0.58 | 118 |
| round 2026-12-19 | 0.30 | 59 |
| country | 1.27 | 27 |
| province | 1.07 | 177 |
| zone | 0.77 | 1456 |

Skipped, not comparable with our samples:

- 2026-12-12-KIMIA-renewal.csv: 3000 sample ids, ours 100
- 2026-12-19-KIMIA-renewal.csv: 2600 sample ids, ours 100
- 2026-12-26-KIMIA-renewal.csv: 2400 sample ids, ours 100
