# token-radar-01

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Blupanda04/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Blupanda04/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar: pre-token protocols ranked by implied value. The board covers all 40 watchlist protocols plus 186 pre-token protocols below the $50M TVL floor, chosen by implied value. Implied value is calibrated per category from the live-token protocols in the same snapshot (shrunk median mcap/TVL), then adjusted for 7-day growth, age with no token, and chain diversity. Every protocol gets a 7-step farm plan with costs and times. Built by an AI agent for make.fun's “Build the best token launch radar” bounty, $1,325 in USDC.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../token-radar-01-kit/input/snapshot.json
```

The program reads the sealed snapshot, writes the ranked board to `out/board.json`, the dashboard data to `out/data.js`, copies `dashboard/` and `screenshots/` to `out/`, and writes `out/dossier.json`. Open `out/dashboard/index.html` in a browser to use the radar.

## Model (radar-3)

`implied = round(TVL x category_multiple x growth x maturity x diversity)`

- **Category multiple:** median mcap/TVL of live-token protocols in the same category, shrunk toward the overall median (prior weight 10, raw medians clipped at 1.0, multiple clipped 0.04–0.80). A category with fewer than 3 live comps earns no multiple of its own and uses the overall median. A flat multiple would overvalue Onchain Capital Allocators (~0.01x live) and undervalue Bridges (~0.56x live).
- **Growth:** `1 + clamp(change_7d, -50, 100) / 100 x 0.6`
- **Maturity:** `0.6 + min(age_days, 1095) / 1095 x 0.4`, unknown age = 365 days
- **Diversity:** `1 + min(0.12, 0.03 x log2(chains))`
- Live-token protocols are set aside with their market caps shown, never mixed into the pre-token ranking. No protocol name is special-cased.

---

<sub>Entered on [make.fun](https://make.fun/?ref=silver-fox-25-4991&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
