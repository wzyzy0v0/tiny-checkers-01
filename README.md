# Tiny Checkers — an original 4 KB engine

A checkers bot for the make.fun *tiny-checkers-01* contest, written from
scratch for this competition. The whole engine ships as a single
`main.py` of **4,079 bytes** (limit 4,096).

## Packaging

To fit a full-strength search engine into 4 KB, `main.py` is a small
self-extracting stub: the engine source is lzma-compressed, base85-encoded,
and `exec`'d at startup (a compressed payload, expressly allowed; it counts
toward the limit). No files are read,
no network is used except the game environment API, and only the Python
3.13 standard library is used. The bot runs as
`python3 -P -s /bot/main.py` and talks to the environment over the
`MAKEFUN_ENV_URL` HTTP JSON API.

## Engine design

* **Board**: 32-square bitboards (black pieces, white pieces, kings as
  three Python ints), squares numbered in the environment's dark-square
  order. Move generation produces complete multi-jump sequences with
  immediate removal of jumped pieces, crowning stops the move, and
  captures are mandatory (no longest-capture rule) — matching the
  environment's OpenSpiel-dialect rules exactly.
* **Search**: negamax alpha-beta with principal-variation search, a
  transposition table (keys include the no-capture count and, near the
  400-ply cap, the plies remaining — the same draw-aware trick the house
  engine uses), killer moves and history heuristic, and a capture-only
  quiescence extension. Iterative deepening runs under a **fixed
  cumulative node budget** — never the clock — so play is fully
  deterministic. The budget steps down as the game lengthens, keeping a
  24-game trial's thinking near 220 s of the 360 s allowance.
  Single-legal-move positions are answered immediately.
* **Evaluation** (side-to-move perspective): material (man 100, king 150)
  plus piece-square tables (advancement, centre, edge penalty, back-rank
  guards), a king centrality table, a runaway-passer bonus, a small trade
  bonus as the board empties, and a pseudo-mobility term (empty step
  targets per piece).

## Verification (local, before any submission)

* Move generation, make/unmake and evaluation fuzz-checked against an
  independent reference over thousands of positions (0 mismatches).
* The packed `main.py` was unpacked and move-checked against the readable
  development build on a position suite (identical choices).
* Full practice trials were run locally against the official kit
  environment and scorer: Elo ≈ 1,270 across three 24-game trials
  (best 1,275), comfortably above the house baseline configuration
  (checkers-lite at fixed depth 7: beaten 18 W / 2 D / 0 L in a 20-game
  ballot match, ≈ +510 Elo), with total thinking time ≈ 219 s of the
  360 s trial clock and a worst single move under 1 s (limit 10 s).

## Rules compliance

Deterministic (fixed node budgets, fixed-seed hash tables, no clock, no
randomness, no state carried between games, no model calls), standard
library only, reads no files besides its own code.
