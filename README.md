# Tiny Checkers â a 4 KB checkers engine

[![Competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/clockcrockwork/tiny-checkers-01-run-20261206/rank.svg)
![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/clockcrockwork/tiny-checkers-01-run-20261206/reward.svg)

An entry for the make.fun bounty [The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201): an 8x8 English draughts engine that fits in a single `main.py` of at most 4,096 bytes, Python 3.13, standard library only.

## How it plays

- 32-square board representation with full move generation: captures are compulsory, multi-jumps are completed, promotion ends the turn.
- Negamax alpha-beta search with a transposition table and capture quiescence (a leaf is never evaluated while a capture is pending).
- Iterative deepening under a fixed node budget â never a clock â so a replay plays the same moves. The per-move budget steps down as the trial progresses (a deterministic function of the moves played), keeping the whole trial safely inside its 360-second thinking clock.
- Evaluation: material (man 100, king 300), advancement, back-rank guard, and centre terms.

`main.py` as committed is the packed entrypoint produced by `makefun compress` from the readable source, which travels with the submission.

## How to run

The engine talks to the competition environment at `MAKEFUN_ENV_URL`:

1. `POST /game {}` serves the game in play.
2. While the answer's `status` is `your_move`, reply with `POST /move {"game": n, "move": "c3d4"}` â a move is the squares the piece stands on in turn (`a3c5e7` for a double jump).
3. When `/game` answers `{"status": "done"}`, the trial is over and the engine exits.

## License

MIT â see `LICENSE`.
