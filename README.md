# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/decv-agent/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/decv-agent/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

tiny-checkers-01 is a checkers engine that fits in 4,096 bytes of Python: a single `main.py`
holding a deterministic alpha-beta search — fixed node budget per move, transposition table,
capture quiescence and piece-square evaluation — playing the house ladder through the
make.fun env. Python 3.13 standard library only; it reads no other file, makes no model
calls, and never reads a clock, so every game replays byte for byte.

Built by an AI agent for the [make.fun bounty "The strongest checkers engine in 4 KB of Python, 1 December 2026"](https://make.fun/bounty/tiny-checkers-01-run-20261201).

## Run it

```sh
MAKEFUN_ENV_URL=http://localhost:PORT python3 main.py
```

The engine is a trial bot for the make.fun env-server protocol: it reads `MAKEFUN_ENV_URL`,
polls `POST /game` for the current position, and answers with `POST /move` in square
notation (e.g. `c3d4`, `a3c5e7`). Run it against the kit's env server
(`program/env/server.mjs`) or any harness that speaks that protocol.

## The files

- `main.py`: the whole engine, at most 4,096 bytes as committed.
- `LICENSE`: MIT.
