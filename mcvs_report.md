# MCVS Move Statistics

Generated at: 2026-12-05T00:03:39.005807400Z

## Summary (all decisions so far)

| Metric | Value |
|--------|------:|
| Decisions | 12327 |
| Avg simulations (sims) | 1335.4 |
| Avg similarity to **win** DB | 0.0682 |
| Avg similarity to **loss** DB | 0.0443 |
| Avg zone score $s_A$ | 0.0238 |

## Notes

- `sims` = number of MCVS PUCT iterations used for the chosen move.
- `simWin` / `simLoss` = max normalized Frobenius similarity of the chosen child matrix $W$ to templates in the win / loss partitions at that depth.
- Detailed per-move rows are in `mcvs_move_stats.csv`.
