# my-entry

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/geybran/my-entry/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/geybran/my-entry/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Launch Radar (radar-3): a program that reads a sealed DefiLlama snapshot of 758 protocols, finds the ones that record no token, and ranks them by an implied launch value — calibrated on the market itself, with a farm plan for each one.

## The model

Implied value follows only from the snapshot's own figures:

```
implied = round(tvl_usd x category_multiple
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.60 + min(age_days, 1095) / 1095 x 0.40)
  x chain_multiplier)
```

- **category_multiple**: the median market-cap / TVL of the live-token protocols in the protocol's category (global median when a category has fewer than 3 live comps), clamped to 0.08–1.20.
- **chain_multiplier**: +2% per extra chain, capped at +8%.
- **Age**: days since DefiLlama first listed the protocol — how long it has run with no token; unknown age uses 365 days.

The watchlist (40 protocols with at least $50M TVL and no token on record) is the floor, never the ceiling: the board also ranks the strongest pre-token protocols below the floor. Live-token protocols are set aside with their market caps shown. A protocol "records no token" — the snapshot is a record, not proof that no token exists.

## The dashboard

`dashboard/` is a static page (no network, no framework): a sortable, filterable board, a detail view for every protocol with its model breakdown and farm plan, and a live-token view.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

`main.ts` (Node 22, standard library only) reads `/input/snapshot.json`, writes `board.json`, `data.js`, `dashboard/`, `screenshots/` and `dossier.json` to the output directory.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
