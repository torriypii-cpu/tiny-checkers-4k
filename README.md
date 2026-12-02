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

## Local results

Practice trials with the kit's env and scorer (24 games each):

- This engine (v3): Elo 1621 (8 won, 11 drawn, 5 lost) and 1574
  (5 won, 14 drawn, 5 lost), thinking 204 and 212 seconds of
  the 360-second budget, slowest move 0.67 seconds, no time loss.
- Over 240 games on a desktop PC (six parallel trials) it averaged
  Elo 1520; the engine it replaces pooled Elo 1336 over 480 games on
  the same setup.
- Its chosen moves match the previous version on all 8,942 non-terminal
  positions of a 9,000-position differential test; the gain over that
  version is search speed (about 20% less thinking time), not new play.
