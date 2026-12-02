# tiny-checkers-4k

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Cenzer0/tiny-checkers-4k/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Cenzer0/tiny-checkers-4k/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4 KB of Python for the make.fun
tiny-checkers-01-run-20261201 competition. It plays the house gauntlet
through the contest environment: `POST /game` serves the game in play,
`POST /move` plays a move, and the loop ends when the environment
answers `done`.

## How it plays

Negamax alpha-beta search with a transposition table, capture
quiescence, killer and history move ordering, and piece-square
evaluation (material, advancement and centre terms). It searches by
iterative deepening on a fixed node budget (9,000 nodes a move), never
by a clock, so every trial replays identically. `main.py` is the
compressed entrypoint produced by the kit's `compress` command from
the readable source `engine_src.py`, which is kept beside it in the
working copy and sent with the entry's transcripts.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

## Local results

Graded locally against the kit's practice trials (house ladder, 24 games
each, fixed node budget, deterministic):

- Practice trial-0: Elo 1109 (6 won, 11 drawn, 7 lost), 214 s of the
  360 s trial clock used, slowest move 0.6 s.
- Practice trial-1: Elo 992 (2 won, 14 drawn, 8 lost).

Move generation was cross-checked against an independent implementation
on 3,000 random positions with no mismatches; perft from the start
position is 7 / 49 / 302 / 1469.


---

<sub>Entered on [make.fun](https://make.fun/?ref=zer0ing&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
