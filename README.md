# Token Launch Radar

[![token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/c/token-radar-01/)
[![rank](https://make.fun/badge/token-radar-01/hazel-lark-61-2012/token-launch-radar/rank.svg)](https://make.fun/c/token-radar-01/)
[![reward](https://make.fun/badge/token-radar-01/hazel-lark-61-2012/token-launch-radar/reward.svg)](https://make.fun/c/token-radar-01/)

A web dashboard that ranks the protocols that record no token yet by what their
launch would be worth — and shows how to farm each one. Built for the
[make.fun](https://make.fun/c/token-radar-01/) `token-radar-01` competition.

## What it answers

Which pre-token protocol is worth farming next? The board covers the snapshot's
whole 40-protocol watchlist (every protocol with at least $50M of TVL that
records no token) plus every other rankable pre-token protocol below that floor
— 226 rows in all — each with an implied value and a seven-step farm plan.

## The model (radar-2)

Every row is scored by one function of the snapshot's own figures, never from a
hand-kept list of names:

```
implied = round( tvl_usd x 0.30
               x (1 + clamp(change_7d, -50, 150) / 100 x 0.6)
               x (0.55 + 0.45 x (1 - exp(-age_days / 540)))
               x (1 + 0.03 x min(chains, 6)) )
```

- **Base** — a launch priced as a fraction of the value already locked in.
- **Growth** — the seven-day TVL change, clamped so one wild week cannot decide
  a rank.
- **Maturity** — how long the protocol has run with no token. It saturates: two
  years is nearly as mature as four. An unlisted age uses 180 days.
- **Breadth** — how many chains the protocol is live on, up to six.

Protocols whose token already trades are kept apart in the *Already trading*
view, shown with their market cap — the market's own value, not a model's.

Implied value is this entry's own claim from the snapshot figures. It is not a
price, not a prediction that a token will be issued, and not financial advice.

## Run it

Node 22, standard library only, no install:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

That writes `out/board.json` (the ranked board), `out/data.js` (the dashboard's
data), `out/dashboard/` (the static page), `out/screenshots/` and
`out/dossier.json`. Run it twice and the bytes are identical.

## Layout

- `main.ts` — the entry program: reads the snapshot, writes the board, the data,
  the dashboard, the screenshots and the dossier.
- `lib/radar.ts` — the radar-2 model, the board builder, the farm plans and the
  snapshot parser.
- `vendor/makefun-board.ts` — make.fun's dossier library, copied byte for byte.
- `dashboard/` — the static page: `index.html`, `radar.css`, `radar.js`. No
  network, no framework. Sortable board, text and category filters, a detail
  drawer for every protocol with its implied-value breakdown and farm plan.
- `screenshots/` — three renders of the dashboard: the board, a protocol detail
  view and a filtered view.

## Data

The snapshot is a frozen DefiLlama protocol index (758 protocols at or above
$5M of TVL, fetched 2026-11-14). The program reads it; it never fetches
anything at runtime.
