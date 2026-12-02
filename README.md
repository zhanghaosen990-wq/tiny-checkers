[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/zhanghaosen990-wq/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/zhanghaosen990-wq/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers

A tiny English draughts (checkers) engine for
[make.fun's tiny-checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` is the whole engine (packed with `makefun compress` from the
readable `engine.py`, which is kept beside it uncommitted): alpha-beta
search with a transposition table, killer moves, history heuristic and
capture quiescence, fixed 12,000-node budget, depth cap 12. No clock
sizing, so trials replay move-for-move.

Practice trials (local, fixed house seed): Elo 1283 / 1242.
