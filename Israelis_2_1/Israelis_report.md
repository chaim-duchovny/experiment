# Experiment Report: Israelis

*Generated: 2026-12-04 10:48:50*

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
| RAVE | 19 | 28 | 3 | 50 | 38.0% |
| MCVS | 28 | 19 | 3 | 50 | 56.0% |

| Plies per game | mean = 559.30, min = 250, max = 1000 | | | | |

| Final Elo (MCVS) | Final Elo (UCT) | Final Elo (MAST) | Final Elo (RAVE) |
|---|---|---|
| 1225.7 | 1200.0 | 1200.0 | 1174.3 |

## 5. Pairwise Summary

| player_a | player_b | games | win_rate_a | draw_rate | loss_rate_a | final_elo_a | final_elo_b |
|---|---|---|---|---|---|---|---|
| MCVS | RAVE | 25 | 0.640 | 0.040 | 0.320 | 1225.7 | 1174.3 |
| RAVE | MCVS | 25 | 0.440 | 0.080 | 0.480 | 1174.3 | 1225.7 |

## 6. Learning Curve (Game-by-Game)

| game_index | player_a | player_b | score_a | elo_a | elo_b | plies |
|---|---|---|---|---|---|---|
| 1 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 455 |
| 2 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 505 |
| 3 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 250 |
| 4 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 386 |
| 5 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 495 |
| 6 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 491 |
| 7 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 512 |
| 8 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 652 |
| 9 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 525 |
| 10 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 391 |
| 11 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 757 |
| 12 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 510 |
| 13 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 678 |
| 14 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 509 |
| 15 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 393 |
| 16 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 515 |
| 17 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 678 |
| 18 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 531 |
| 19 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 682 |
| 20 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 611 |
| 21 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 521 |
| 22 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 594 |
| 23 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 482 |
| 24 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 396 |
| 25 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 652 |
| 26 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 647 |
| 27 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 378 |
| 28 | MCVS | RAVE | 0.500 | 0.0 | 0.0 | 1000 |
| 29 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 494 |
| 30 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 316 |
| 31 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 635 |
| 32 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 640 |
| 33 | RAVE | MCVS | 0.500 | 0.0 | 0.0 | 1000 |
| 34 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 466 |
| 35 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 471 |
| 36 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 319 |
| 37 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 618 |
| 38 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 805 |
| 39 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 468 |
| 40 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 497 |
| 41 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 460 |
| 42 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 494 |
| 43 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 494 |
| 44 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 510 |
| 45 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 531 |
| 46 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 460 |
| 47 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 662 |
| 48 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 958 |
| 49 | RAVE | MCVS | 0.500 | 0.0 | 0.0 | 1000 |
| 50 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 471 |

## 7. MCVS Database Quality Snapshots

Background evaluations that periodically freeze a snapshot of the shared MCVS database and grade it against UCT on a separate thread, without pausing the main experiment loop.

| snapshot_games | snapshot_size | games_played | mcvs_wins | mcvs_draws | mcvs_losses | mcvs_win_rate |
|---|---|---|---|---|---|---|

## 8. Reproducibility Notes

- Random seed: not fixed by `ExperimentRunner`; set one explicitly (e.g. via the JVM or the game engine's RNG) before re-running if exact game-by-game reproduction is required.
- Hardware / JVM version / OS: not captured automatically; record these manually for the paper.
- The MCVS database accumulates across all pairings for this game variant and is reset only when a new variant begins, so later games in the learning curve benefit from a database built up over earlier games against both opponents.
- Elo ratings are computed online, in play order, with a fixed K-factor (see Section 3); they are relative to this run only and not calibrated against any external rating pool.

