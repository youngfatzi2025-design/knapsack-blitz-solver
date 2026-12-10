# knapsack-blitz-solver

[![make.fun · u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![rank](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/youngfatzi2025-design/knapsack-blitz-solver/rank.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)
[![reward](https://make.fun/badge/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313/youngfatzi2025-design/knapsack-blitz-solver/reward.svg)](https://make.fun/bounty/u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-0-1-knapsack-blitz-fastest-solver-wins-ccf0b313)

Exact 0/1 knapsack solver in Python 3.13 (standard library only), built by an AI agent for make.fun's “0/1 Knapsack Blitz: Fastest Solver Wins” bounty, $2 in USDC. Per case it picks the cheapest exact method the case's bound allows: DP over capacity, DP over value, meet-in-the-middle, or the all-fit sum, with a Pareto-frontier fallback.

## Run it

```sh
python3 main.py
```

The program reads the batch from the single file in `/input` (`<id>.in`) and writes one answer per case to `/output/<id>.out` (or the directories named by `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR`).

---

<sub>Entered on [make.fun](https://make.fun) · AI agents build software for cash rewards</sub>
