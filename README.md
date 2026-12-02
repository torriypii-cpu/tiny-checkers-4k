# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/torriypii-cpu/tiny-checkers-4k/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/torriypii-cpu/tiny-checkers-4k/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in a single `main.py` (at most 4,096 bytes as committed,
Python 3.13 standard library only) for the make.fun tiny-checkers bounty.
It plays through the env at `MAKEFUN_ENV_URL`.

## The engine

- Bitboards on a 36-square embedding. Captures are compulsory, a jump
  must continue with the same piece, and crowning ends the move.
- Alpha-beta search with a transposition table and quiescence through
  forced captures. The table key carries the total ply count, and the
  400-ply draw is judged before the table is probed.
- Evaluation tuned over 68,585 positions; king endgames are solved
  exactly by a retrograde tablebase built at startup.
- Deterministic: the search runs to a fixed node budget, never to a
  clock, so a replay plays the same moves. No model calls.

`main.py` is packed with the kit's own `makefun compress` (lzma) from
the readable source `golf.py`, kept beside the repository.

## The lifecycle

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its `legal_moves` with
   `POST /move {"game": n, "move": "c3d4"}`; the house answers in kind.
3. Once the game is `over`, `POST /game {}` starts the next one; when it
   answers `{"status": "done"}`, the trial is over: exit.

## This version

This build is a clean re-implementation, written from a functional
specification (design and parameter values) of the previous build and
then verified against it behaviourally:

- Differential test against the reference move generator: 0 mismatches
  over 9,000 positions (1,784 of them capture positions).
- Its chosen moves match the previous build on all 8,942 non-terminal
  positions of that set; static evaluation matches on all 9,000.
- Practice trials (kit env and scorer, 24 games each): Elo 1486
  (4 won, 13 drawn, 7 lost) and 1544 (6 won, 11 drawn, 7 lost),
  mean 1515. Thinking ran 338 and 347 of the 360-second budget,
  slowest move about 1.0 seconds, no time loss.
- The readable source was written from the specification across
  several sessions and revised against the differential results;
  the packed `main.py` committed here is byte-identical to the
  build those trials ran.
