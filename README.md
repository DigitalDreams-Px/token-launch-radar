[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/DigitalDreams-Px/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard)
[![reward](https://make.fun/badge/token-radar-01/DigitalDreams-Px/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

# Token Radar — pre-token protocols ranked by implied value

Which protocol launches the next big token? **Token Radar** reads a sealed snapshot of
every protocol DefiLlama tracks (758 protocols, 14 November 2026), finds the ones that
record no token and are not a wrapped or staked product of one that trades, and ranks
them by what their launch would be worth — then hands you a dashboard with the board,
a detail view for every protocol and the steps to farm it.

An entry for the [make.fun "Build the best token launch radar" bounty](https://make.fun/bounty/token-radar-01).

## The board

- **40 watchlist protocols** — every protocol with at least $50M of TVL and no token on
  record, the snapshot's own watchlist, all covered.
- **138 early rows** — pre-token protocols below the $50M floor, by TVL, the early ones
  the radar exists to find. Bridges, liquid-staking receipts and other wrapped or staked
  products are left out by the same rule the watchlist uses: they will never launch a
  token of their own.
- **178 rows in all**, ranked by implied value, each with a seven-step farm plan.
- **24 live-token protocols set aside** with their market caps shown, so the board never
  mixes a token that already trades with one still to come.

## How implied value is computed

One function of the snapshot's own figures scores every protocol. No name is
special-cased and no row is hand-picked:

```
implied = round( tvl_usd x categoryMultiple(category)
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (1 + min(chains, 5) x 0.02) )
```

- **TVL** is the size of the launch: the bigger the protocol, the bigger the token.
- **Category multiple** (0.2–2.0): categories whose tokens have traded at higher
  multiples of TVL get a higher base. A chain is a claim on a whole ecosystem, so it
  sits far above the rest; a bridge only moves value through, so it sits at the bottom.
- **Seven-day growth** is momentum: a protocol growing fast is worth more than one
  shrinking, clamped so one hot week cannot carry a row.
- **Age with no token** is maturity: the longer a protocol has run with no token, the
  more established — and overdue — its launch.
- **Reach** counts the chains it runs on: more chains, more users to launch to.

This is a model, not a promise. It does not predict whether or when a token is issued.

## The farm plan

Every row carries seven steps with what they cost and how long they take: a fresh
wallet, the category's own action (supply, provide liquidity, bridge, stake, hedge),
one qualifying action a week, a hold of 30–60 days, the same position on a second
chain where the protocol runs on one, claiming only from the protocol's own page, and
a farm log. Capital scales with the protocol's TVL ($50–$250); gas follows its chains
(Ethereum mainnet costs real money, L2s do not).

## Run it

Node 22 or later, standard library only, no install step, no network at run time:

```
MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

That writes `board.json`, `data.js`, `dashboard/` and `screenshots/` to `out/`, plus
`dossier.json` built with `vendor/makefun-board.ts`. The dashboard is a static page:
open `out/dashboard/index.html` in a browser and it renders from `data.js` alone.

## Layout

- `main.ts` — the entry program: reads the snapshot, writes the board, the data and
  the dossier.
- `lib/model.ts` — the model: the value function, the farm plans, the board builder.
- `dashboard/` — the static page: `index.html`, `app.css`, `app.js`.
- `screenshots/` — the board, a protocol's detail view and a filtered view.
- `vendor/makefun-board.ts` — make.fun's dossier library, copied from the kit unchanged.
- `board.json` is written to `/output` by `main.ts`; the dashboard reads the same rows
  from `data.js`.
