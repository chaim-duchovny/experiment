# Experiment Report: Israelis

*Generated: 2026-12-03 15:20:25*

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
| UCT | 21 | 28 | 1 | 50 | 42.0% |
| MAST | 19 | 28 | 3 | 50 | 38.0% |
| RAVE | 40 | 9 | 1 | 50 | 80.0% |
| MCVS | 65 | 80 | 5 | 150 | 43.3% |

| Plies per game | mean = 503.03, min = 222, max = 1000 | | | | |

| Final Elo (MCVS) | Final Elo (UCT) | Final Elo (MAST) | Final Elo (RAVE) |
|---|---|---|
| 1068.1 | 1184.6 | 1198.4 | 1348.9 |

## 5. Pairwise Summary

| player_a | player_b | games | win_rate_a | draw_rate | loss_rate_a | final_elo_a | final_elo_b |
|---|---|---|---|---|---|---|---|
| UCT | MCVS | 25 | 0.480 | 0.000 | 0.520 | 1184.6 | 1068.1 |
| MAST | MCVS | 25 | 0.360 | 0.080 | 0.560 | 1198.4 | 1068.1 |
| MCVS | UCT | 25 | 0.600 | 0.040 | 0.360 | 1068.1 | 1184.6 |
| MCVS | MAST | 25 | 0.560 | 0.040 | 0.400 | 1068.1 | 1198.4 |
| MCVS | RAVE | 25 | 0.200 | 0.000 | 0.800 | 1068.1 | 1348.9 |
| RAVE | MCVS | 25 | 0.800 | 0.040 | 0.160 | 1348.9 | 1068.1 |

## 6. Learning Curve (Game-by-Game)

| game_index | player_a | player_b | score_a | elo_a | elo_b | plies |
|---|---|---|---|---|---|---|
| 1 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 222 |
| 2 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 384 |
| 3 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 470 |
| 4 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 504 |
| 5 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 618 |
| 6 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 355 |
| 7 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 534 |
| 8 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 637 |
| 9 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 916 |
| 10 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 389 |
| 11 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 367 |
| 12 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 515 |
| 13 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 361 |
| 14 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 388 |
| 15 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 390 |
| 16 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 324 |
| 17 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 402 |
| 18 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 348 |
| 19 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 340 |
| 20 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 590 |
| 21 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 458 |
| 22 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 371 |
| 23 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 358 |
| 24 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 461 |
| 25 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 380 |
| 26 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 494 |
| 27 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 471 |
| 28 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 664 |
| 29 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 669 |
| 30 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 367 |
| 31 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 370 |
| 32 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 374 |
| 33 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 598 |
| 34 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 338 |
| 35 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 482 |
| 36 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 351 |
| 37 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 468 |
| 38 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 479 |
| 39 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 341 |
| 40 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 661 |
| 41 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 222 |
| 42 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 534 |
| 43 | UCT | MCVS | 1.000 | 0.0 | 0.0 | 498 |
| 44 | MCVS | UCT | 0.500 | 0.0 | 0.0 | 1000 |
| 45 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 608 |
| 46 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 510 |
| 47 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 511 |
| 48 | MCVS | UCT | 1.000 | 0.0 | 0.0 | 382 |
| 49 | UCT | MCVS | 0.000 | 0.0 | 0.0 | 398 |
| 50 | MCVS | UCT | 0.000 | 0.0 | 0.0 | 384 |
| 51 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 390 |
| 52 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 344 |
| 53 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 528 |
| 54 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 756 |
| 55 | MAST | MCVS | 0.500 | 0.0 | 0.0 | 1000 |
| 56 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 356 |
| 57 | MAST | MCVS | 0.500 | 0.0 | 0.0 | 1000 |
| 58 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 616 |
| 59 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 623 |
| 60 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 919 |
| 61 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 467 |
| 62 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 377 |
| 63 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 930 |
| 64 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 464 |
| 65 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 644 |
| 66 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 395 |
| 67 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 322 |
| 68 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 459 |
| 69 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 631 |
| 70 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 659 |
| 71 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 528 |
| 72 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 460 |
| 73 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 488 |
| 74 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 340 |
| 75 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 358 |
| 76 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 743 |
| 77 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 349 |
| 78 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 537 |
| 79 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 477 |
| 80 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 520 |
| 81 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 348 |
| 82 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 636 |
| 83 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 359 |
| 84 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 383 |
| 85 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 615 |
| 86 | MCVS | MAST | 0.500 | 0.0 | 0.0 | 1000 |
| 87 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 225 |
| 88 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 321 |
| 89 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 226 |
| 90 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 474 |
| 91 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 343 |
| 92 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 318 |
| 93 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 377 |
| 94 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 393 |
| 95 | MAST | MCVS | 0.000 | 0.0 | 0.0 | 449 |
| 96 | MCVS | MAST | 1.000 | 0.0 | 0.0 | 624 |
| 97 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 342 |
| 98 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 952 |
| 99 | MAST | MCVS | 1.000 | 0.0 | 0.0 | 230 |
| 100 | MCVS | MAST | 0.000 | 0.0 | 0.0 | 467 |
| 101 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 664 |
| 102 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 378 |
| 103 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 456 |
| 104 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 795 |
| 105 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 614 |
| 106 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 388 |
| 107 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 532 |
| 108 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 497 |
| 109 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 671 |
| 110 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 388 |
| 111 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 353 |
| 112 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 321 |
| 113 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 752 |
| 114 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 373 |
| 115 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 961 |
| 116 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 808 |
| 117 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 546 |
| 118 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 480 |
| 119 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 663 |
| 120 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 377 |
| 121 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 365 |
| 122 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 461 |
| 123 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 354 |
| 124 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 742 |
| 125 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 337 |
| 126 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 670 |
| 127 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 373 |
| 128 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 506 |
| 129 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 378 |
| 130 | MCVS | RAVE | 1.000 | 0.0 | 0.0 | 649 |
| 131 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 328 |
| 132 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 604 |
| 133 | RAVE | MCVS | 0.000 | 0.0 | 0.0 | 638 |
| 134 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 652 |
| 135 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 338 |
| 136 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 463 |
| 137 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 617 |
| 138 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 388 |
| 139 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 361 |
| 140 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 501 |
| 141 | RAVE | MCVS | 0.500 | 0.0 | 0.0 | 1000 |
| 142 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 228 |
| 143 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 317 |
| 144 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 605 |
| 145 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 467 |
| 146 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 683 |
| 147 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 495 |
| 148 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 781 |
| 149 | RAVE | MCVS | 1.000 | 0.0 | 0.0 | 489 |
| 150 | MCVS | RAVE | 0.000 | 0.0 | 0.0 | 630 |

## 7. MCVS Database Quality Snapshots

Background evaluations that periodically freeze a snapshot of the shared MCVS database and grade it against UCT on a separate thread, without pausing the main experiment loop.

| snapshot_games | snapshot_size | games_played | mcvs_wins | mcvs_draws | mcvs_losses | mcvs_win_rate |
|---|---|---|---|---|---|---|

## 8. Reproducibility Notes

- Random seed: not fixed by `ExperimentRunner`; set one explicitly (e.g. via the JVM or the game engine's RNG) before re-running if exact game-by-game reproduction is required.
- Hardware / JVM version / OS: not captured automatically; record these manually for the paper.
- The MCVS database accumulates across all pairings for this game variant and is reset only when a new variant begins, so later games in the learning curve benefit from a database built up over earlier games against both opponents.
- Elo ratings are computed online, in play order, with a fixed K-factor (see Section 3); they are relative to this run only and not calibrated against any external rating pool.

