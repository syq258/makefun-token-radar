# Token Launch Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/syq258/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/syq258/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar for make.fun's `token-radar-01` bounty: it reads a sealed
DefiLlama snapshot of 758 protocols, ranks the 40 watchlist protocols (no token
on record, at least $50M TVL) plus 160 early pre-token protocols below the floor
by implied value, and hands in a static dashboard with a farm plan for each one.

## The model (radar-2, peer-calibrated)

A pre-token protocol has no market price, so it is priced against the tokens
already trading in its own category:

```
implied = round( tvl_usd x peerMultiple(category)
                 x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
                 x (0.6 + min(age_days, 1095) / 1095 x 0.4) )
```

- **peerMultiple** — the median market-cap / TVL of the live-token protocols in
  the same category, clamped to 0.02x–3.0x. A category with fewer than 3 peers
  blends its median half and half with the global median; a category with no
  peer uses the global median. The dashboard's model panel lists every
  category's multiple and peer count, so each number can be checked against the
  snapshot's own live protocols.
- **growth** — the protocol's own seven-day TVL change, clamped to −60%…+120%.
- **maturity** — how long it has run with no token on record (days since
  `listed_at`; 365 days when unlisted), up to 3 years.

No protocol name is special-cased. Every number comes from the snapshot or is
derived from it in `lib/model.ts`; gas bands in the farm plans are the only
estimates, and they are labelled as such.

"Records no token" means the snapshot carries no market cap, CoinGecko id or
symbol for the protocol — DefiLlama's record, not proof it has none.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

Node 22.18+ (standard library only, no network, deterministic output). The
program writes `board.json`, `data.js`, `dashboard/`, `screenshots/` and
`dossier.json` to the output directory.

## Layout

- `main.ts` — entrypoint: reads the snapshot, writes the board and the dossier.
- `lib/model.ts` — the peer-calibrated model, the farm plans, the board builder.
- `vendor/makefun-board.ts` — make.fun's dossier library, copied from the kit.
- `dashboard/` — the static page (index.html, app.css, app.js), no network.
- `screenshots/` — the board, a protocol detail view, and a filtered view.

## License

MIT — see `LICENSE`.
