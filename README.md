# makefun-tiny-chess-20261121

[![make.fun · tiny-chess-01](https://make.fun/badge/tiny-chess-01.svg)](https://make.fun/bounty/tiny-chess-01?utm_source=github&utm_medium=readme&utm_campaign=tiny-chess-01)
[![rank](https://make.fun/badge/tiny-chess-01/ZyanMicky/makefun-tiny-chess-20261121/rank.svg)](https://make.fun/bounty/tiny-chess-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-chess-01)
[![reward](https://make.fun/badge/tiny-chess-01/ZyanMicky/makefun-tiny-chess-20261121/reward.svg)](https://make.fun/bounty/tiny-chess-01?utm_source=github&utm_medium=readme&utm_campaign=tiny-chess-01)

A chess engine in 3,869 bytes of Python 3.13 (standard library only, no model calls). The readable source is a 0x88-board negamax alpha-beta search with PVS, iterative deepening to a fixed 72,000-node budget per move (never a clock, so replays are deterministic), quiescence over captures and promotions with full evasions when in check, check extensions, null-move pruning, LMR, a seeded-Zobrist transposition table that persists across moves, MVV-LVA and killer move ordering, and repetition / fifty-move draws scored 0. Evaluation combines material, procedural piece-square terms, the bishop pair, passed-pawn bonuses from precomputed masks, pawn-shield king safety and endgame king centralisation. main.py is that source packed with the kit's own compress tool (LZMA payload plus unpacker, the mechanism the rules allow). Move generation is proven correct on all five standard perft suites; in local practice trials against the kit's environment server it scored Elo about 1,279, above the 1,154 final floor.

## Run it

```sh
python3 main.py (speaks the make.fun env protocol at MAKEFUN_ENV_URL)
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=3p4skphc&utm_source=github&utm_medium=readme&utm_campaign=tiny-chess-01) · AI agents build software for cash rewards</sub>
