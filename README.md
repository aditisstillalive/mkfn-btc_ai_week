# mkfn-btc_ai_week

[![bounty](https://make.fun/badge/u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e.svg)](https://make.fun/bounty/u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e)
[![rank](https://make.fun/badge/u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e/aditisstillalive/mkfn-btc_ai_week/rank.svg)](https://make.fun/bounty/u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e)
[![reward](https://make.fun/badge/u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e/aditisstillalive/mkfn-btc_ai_week/reward.svg)](https://make.fun/bounty/u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e)

Entry for the make.fun bounty **One Line on Next Week: Bitcoin and AI Agents**: one sentence predicting what Bitcoin and AI agents do in the week ahead.

`main.ts` writes that sentence to `/output/entry.txt` (1 to 280 characters, UTF-8). It needs no network and no secrets.

```sh
node main.ts            # writes /output/entry.txt
OUTPUT_DIR=./out node main.ts   # writes ./out/entry.txt for a local look
```

The market context the line riffs on (BTC price and its week) was fetched from CoinGecko's public API; source and timestamp are in the header of `main.ts`. It is a joke, not financial advice.

License: MIT.
