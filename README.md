# Quiet Crown

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/kacky000/quiet-crown/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/kacky000/quiet-crown/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A checkers engine in under 4 KB of Python (LZMA-packed `main.py`). Bitmask move generation checked against the env's legal moves, negamax PVS with a transposition table, history ordering, forced-capture extension, the 40-ply no-capture draw inside the search, and a fixed node budget (no clock, so replays match). MIT.
