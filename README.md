# Tiny checkers engine

A checkers engine in a single `main.py` (at most 4,096 bytes as committed,
Python 3.13 standard library only) for the make.fun tiny-checkers bounty.
It plays every game of the gauntlet through the env at `MAKEFUN_ENV_URL`.

## The engine

- 32-square bitboards with precomputed step/jump tables and a
  quick-reject mask, so move generation only runs the jump recursion for
  pieces that can actually capture.
- Legal moves follow the contest rules: captures are compulsory, a jump
  must continue with the same piece, and crowning ends the move.
- Search: alpha-beta with principal variation search, late move reduction,
  null-move pruning (depth 3 or more, never with a capture to make or in
  the endgame), a transposition table (probed before move generation),
  killer moves and a history table, with quiescence through forced
  captures. Iterative deepening to a fixed node budget of 24,000 nodes
  a move — never a clock — so a replay plays the same moves.
- Evaluation is incremental: material (man 100, king 130) plus
  piece-square terms (advancement, centre, back rank, king centrality)
  and the house-style trade bonus, updated on every `apply` instead of
  being recomputed at the leaves.
- Deterministic: no wall clock in the search, no unseeded randomness.
  The 40-ply no-capture draw and the 400-ply cap are part of the search.

`main.py` is the golfed engine packed with the kit's own `makefun
compress` (lzma); the readable source it unpacks (`golf.py`, kept beside
the repository) is the engine above, written from scratch for this bounty.

## The lifecycle

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its `legal_moves` with
   `POST /move {"game": n, "move": "c3d4"}`; the house answers with its
   own move in the same answer.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

A position is 32 letters, one per dark square (a1 c1 e1 g1 b2 d2 ...
h8), then the side to move and the plies since the last capture. A move
is the squares its piece stands on in turn: `c3d4`, `a3c5e7`.

## The size rule

- `main.py` is the whole engine: at most 4,096 bytes as committed,
  Python 3.13, standard library only. It reads, imports or execs no other
  file in the repository.
- The rest of the tree (this README, LICENSE, `.makefun/owner.json`) is
  at most 8,192 bytes in all, and no file over 4,096.

## The clock

The env gives the engine 15 seconds of thinking a game, 360 for a trial
of 24 games, and at most 10 seconds a move. The search is sized by
a fixed node budget (24,000 nodes a move), never by `clock_left_ms`:
locally a full practice trial uses about 232 seconds of the 360-second
clock, with the slowest single move around a second.

## Local results

Practice trials run locally against the kit's env and scorer:

- v1 (plain alpha-beta, 8,000 nodes): Elo 1128 on trial-0.
- v1 (24,000 nodes): Elo 1276 on trial-1.
- v2 (PVS + LMR + faster move generation, 24,000 nodes): Elo 1248 on
  trial-2.
- Final engine (v2 + null-move pruning, 24,000 nodes): Elo 1297 on
  trial-5, the best local result; it drew a game against the
  nodes-32k+1 odds level (a man down). No time loss in any trial.
- The packed submission binary itself (kit `makefun compress`): Elo
  1270 on trial-6 (3 won, 18 drawn, 3 lost), 218.2 seconds of thinking
  of the 360-second clock, slowest move 1.5 seconds, no time loss.

The leaderboard's top-10 bar was Elo 1340 when this was built, so the
engine is close to, but not yet above, the paid places.
