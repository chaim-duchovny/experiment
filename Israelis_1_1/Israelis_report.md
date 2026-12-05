# Experiment Report: Israelis

*Generated: 2026-12-02 18:54:14*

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
| Thinking time per move (s) | 1.000 |
| Max iterations per move | unbounded / not used |
| Games per pairing (per colour) | 25 |
| Opponents faced by MCVS | UCT, MAST, RAVE |
| Total games played (this variant) | 150 |
| Elo K-factor | 24.0 |
| MCVS database key | Israelis (persistent, shared across all pairings for this variant, independent of other game variants) |
| Random seed | not fixed / not logged by this runner |

## 4. Aggregate Results

| Player | Wins | Losses | Draws | Games | Win rate |
|---|---|---|---|---|---|
| UCT | 13 | 37 | 0 | 50 | 26.0% |
| MAST | 18 | 32 | 0 | 50 | 36.0% |
| RAVE | 41 | 7 | 2 | 50 | 82.0% |
| MCVS | 76 | 72 | 2 | 150 | 50.7% |

| Plies per game | mean = 498.49, min = 213, max = 1000 | | | | |

| Final Elo (MCVS) | Final Elo (UCT) | Final Elo (MAST) | Final Elo (RAVE) |
|---|---|---|
| 1121.5 | 1124.8 | 1164.0 | 1389.7 |

## 5. Pairwise Summary

| player_a | player_b | games | win_rate_a | draw_rate | loss_rate_a | final_elo_a | final_elo_b |
|---|---|---|---|---|---|---|---|
| UCT | MCVS | 25 | 0.200 | 0.000 | 0.800 | 1124.8 | 1121.5 |
| MAST | MCVS | 25 | 0.360 | 0.000 | 0.640 | 1164.0 | 1121.5 |
| MCVS | UCT | 25 | 0.680 | 0.000 | 0.320 | 1121.5 | 1124.8 |
| MCVS | MAST | 25 | 0.640 | 0.000 | 0.360 | 1121.5 | 1164.0 |
| MCVS | RAVE | 25 | 0.080 | 0.080 | 0.840 | 1121.5 | 1389.7 |
| RAVE | MCVS | 25 | 0.800 | 0.000 | 0.200 | 1389.7 | 1121.5 |

## 6. Learning Curve (Game-by-Game)

| game_index | player_a | player_b | score_a | elo_a | elo_b | plies |
|---|---|---|---|---|---|---|
| 1 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 511 |
| 2 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 486 |
| 3 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 536 |
| 4 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 350 |
| 5 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 506 |
| 6 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 348 |
| 7 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 620 |
| 8 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 770 |
| 9 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 489 |
| 10 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 783 |
| 11 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 385 |
| 12 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 374 |
| 13 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 387 |
| 14 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 461 |
| 15 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 355 |
| 16 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 496 |
| 17 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 515 |
| 18 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 641 |
| 19 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 601 |
| 20 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 371 |
| 21 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 635 |
| 22 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 327 |
| 23 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 519 |
| 24 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 374 |
| 25 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 349 |
| 26 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 603 |
| 27 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 394 |
| 28 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 628 |
| 29 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 363 |
| 30 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 469 |
| 31 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 525 |
| 32 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 467 |
| 33 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 481 |
| 34 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 477 |
| 35 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 628 |
| 36 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 496 |
| 37 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 759 |
| 38 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 249 |
| 39 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 374 |
| 40 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 462 |
| 41 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 605 |
| 42 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 537 |
| 43 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 511 |
| 44 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 356 |
| 45 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 378 |
| 46 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 498 |
| 47 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 371 |
| 48 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 473 |
| 49 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 792 |
| 50 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 826 |
| 51 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 366 |
| 52 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 825 |
| 53 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 356 |
| 54 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 331 |
| 55 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 773 |
| 56 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 238 |
| 57 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 381 |
| 58 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 493 |
| 59 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 661 |
| 60 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 484 |
| 61 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 891 |
| 62 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 377 |
| 63 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 462 |
| 64 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 321 |
| 65 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 483 |
| 66 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 593 |
| 67 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 507 |
| 68 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 529 |
| 69 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 615 |
| 70 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 358 |
| 71 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 529 |
| 72 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 590 |
| 73 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 336 |
| 74 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 496 |
| 75 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 481 |
| 76 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 633 |
| 77 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 494 |
| 78 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 368 |
| 79 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 458 |
| 80 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 468 |
| 81 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 768 |
| 82 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 252 |
| 83 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 370 |
| 84 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 368 |
| 85 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 339 |
| 86 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 391 |
| 87 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 349 |
| 88 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 391 |
| 89 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 496 |
| 90 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 380 |
| 91 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 505 |
| 92 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 399 |
| 93 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 455 |
| 94 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 393 |
| 95 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 371 |
| 96 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 608 |
| 97 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 491 |
| 98 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 518 |
| 99 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 651 |
| 100 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 509 |
| 101 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 948 |
| 102 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 671 |
| 103 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 471 |
| 104 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 608 |
| 105 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 340 |
| 106 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 468 |
| 107 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 393 |
| 108 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 619 |
| 109 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 507 |
| 110 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 364 |
| 111 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 362 |
| 112 | MCVS | RAVE | 0.500 | 0.0 | 0.0 | 1000 |
| 113 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 523 |
| 114 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 379 |
| 115 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 380 |
| 116 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 518 |
| 117 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 496 |
| 118 | MCVS | RAVE | 0.500 | 0.0 | 0.0 | 1000 |
| 119 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 473 |
| 120 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 966 |
| 121 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 748 |
| 122 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 613 |
| 123 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 626 |
| 124 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 337 |
| 125 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 312 |
| 126 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 374 |
| 127 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 344 |
| 128 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 485 |
| 129 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 362 |
| 130 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 633 |
| 131 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 472 |
| 132 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 504 |
| 133 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 642 |
| 134 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 385 |
| 135 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 508 |
| 136 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 334 |
| 137 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 213 |
| 138 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 516 |
| 139 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 518 |
| 140 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 821 |
| 141 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 758 |
| 142 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 486 |
| 143 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 247 |
| 144 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 470 |
| 145 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 627 |
| 146 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 525 |
| 147 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 363 |
| 148 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 337 |
| 149 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 317 |
| 150 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 599 |

## 7. MCVS Database Quality Snapshots

Background evaluations that periodically freeze a snapshot of the shared MCVS database and grade it against UCT on a separate thread, without pausing the main experiment loop.

| snapshot_games | snapshot_size | games_played | mcvs_wins | mcvs_draws | mcvs_losses | mcvs_win_rate |
|---|---|---|---|---|---|---|

## 8. Reproducibility Notes

- Random seed: not fixed by `ExperimentRunner`; set one explicitly (e.g. via the JVM or the game engine's RNG) before re-running if exact game-by-game reproduction is required.
- Hardware / JVM version / OS: not captured automatically; record these manually for the paper.
- The MCVS database accumulates across all pairings for this game variant and is reset only when a new variant begins, so later games in the learning curve benefit from a database built up over earlier games against both opponents.
- Elo ratings are computed online, in play order, with a fixed K-factor (see Section 3); they are relative to this run only and not calibrated against any external rating pool.

