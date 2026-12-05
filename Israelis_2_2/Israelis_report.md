# Experiment Report: Israelis

*Generated: 2026-12-05 02:03:39*

## 1. Game Configuration

| Parameter | Value |
|---|---|
| Game engine | Ludii |
| Display name | Israelis |
| `.lud` game name | C:\Users\User.COMPUTER3\Desktop\Draft\submition\submit\JMLR\paper 2\experiment\mcvs\src\main\java\mcvs\Israelis.lud |
| Game options | (default) |

## 2. Agents / Search Algorithms Compared

| Agent | Role |
|---|---|
| UCT | Baseline |
| MAST | Baseline |
| RAVE | Baseline |
| MCVS | Proposed method (Monte Carlo Vector Search) |

## 3. Search Budget and Experimental Hyperparameters

| Parameter | Value |
|---|---|
| Thinking time per move (s) | 2.000 |
| Max iterations per move | unbounded / not used |
| Games per pairing (per colour) | 25 |
| Opponents faced by MCVS | UCT, MAST, RAVE |
| Total games played (this variant) | 50 |
| Elo K-factor | 24.0 |
| MCVS database key | Israelis (persistent, shared across all pairings for this variant, independent of other game variants) |
| Random seed | not fixed / not logged by this runner |

## 4. Aggregate Results

| Player | Wins | Losses | Draws | Games | Win rate |
|---|---|---|---|---|---|
| UCT | 0 | 0 | 0 | 0 | 0.0% |
| MAST | 0 | 0 | 0 | 0 | 0.0% |
| RAVE | 17 | 29 | 4 | 50 | 34.0% |
| MCVS | 29 | 17 | 4 | 50 | 58.0% |

| Plies per game | mean = 577.80, min = 325, max = 1000 | | | | |

| Final Elo (MCVS) | Final Elo (UCT) | Final Elo (MAST) | Final Elo (RAVE) |
|---|---|---|
| 1240.7 | 1200.0 | 1200.0 | 1159.3 |

## 5. Pairwise Summary

| player_a | player_b | games | win_rate_a | draw_rate | loss_rate_a | final_elo_a | final_elo_b |
|---|---|---|---|---|---|---|---|
| MCVS | RAVE | 25 | 0.640 | 0.040 | 0.320 | 1240.7 | 1159.3 |
| RAVE | MCVS | 25 | 0.360 | 0.120 | 0.520 | 1159.3 | 1240.7 |

## 6. Learning Curve (Game-by-Game)

| game_index | player_a | player_b | score_a | elo_a | elo_b | plies |
|---|---|---|---|---|---|---|
| 1 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 373 |
| 2 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 503 |
| 3 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 603 |
| 4 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 816 |
| 5 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 365 |
| 6 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 325 |
| 7 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 649 |
| 8 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 542 |
| 9 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 462 |
| 10 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 509 |
| 11 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 915 |
| 12 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 394 |
| 13 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 509 |
| 14 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 792 |
| 15 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 638 |
| 16 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 658 |
| 17 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 450 |
| 18 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 345 |
| 19 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 674 |
| 20 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 767 |
| 21 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 647 |
| 22 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 452 |
| 23 | RAVE | MCVS | 0.500 | 0.0 | 0.0 | 1000 |
| 24 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 518 |
| 25 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 628 |
| 26 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 345 |
| 27 | RAVE | MCVS | 0.500 | 0.0 | 0.0 | 1000 |
| 28 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 368 |
| 29 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 527 |
| 30 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 612 |
| 31 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 356 |
| 32 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 754 |
| 33 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 382 |
| 34 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 641 |
| 35 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 913 |
| 36 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 495 |
| 37 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 753 |
| 38 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 473 |
| 39 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 388 |
| 40 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 395 |
| 41 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 537 |
| 42 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 638 |
| 43 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 392 |
| 44 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 367 |
| 45 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 371 |
| 46 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 783 |
| 47 | RAVE | MCVS | 0.500 | 0.0 | 0.0 | 1000 |
| 48 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 506 |
| 49 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 360 |
| 50 | MCVS | RAVE | 0.500 | 0.0 | 0.0 | 1000 |

## 7. MCVS Database Quality Snapshots

Background evaluations that periodically freeze a snapshot of the shared MCVS database and grade it against UCT on a separate thread, without pausing the main experiment loop.

| snapshot_games | snapshot_size | games_played | mcvs_wins | mcvs_draws | mcvs_losses | mcvs_win_rate |
|---|---|---|---|---|---|---|

## 8. Reproducibility Notes

- Random seed: not fixed by `ExperimentRunner`; set one explicitly (e.g. via the JVM or the game engine's RNG) before re-running if exact game-by-game reproduction is required.
- Hardware / JVM version / OS: not captured automatically; record these manually for the paper.
- The MCVS database accumulates across all pairings for this game variant and is reset only when a new variant begins, so later games in the learning curve benefit from a database built up over earlier games against both opponents.
- Elo ratings are computed online, in play order, with a fixed K-factor (see Section 3); they are relative to this run only and not calibrated against any external rating pool.

