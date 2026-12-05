# Bitcoin Price Tomorrow: One Number, One Reason

Entry for the [make.fun bounty](https://make.fun/bounty/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f): a program that writes one exact Bitcoin price in USD for the Binance BTC/USDT daily close at 00:00 UTC on 2026-12-07, plus one sentence of concrete reasoning, to `/output/entry.txt`.

![make.fun](https://make.fun/badge/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f.svg)
![Rank](https://make.fun/badge/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f/algifarri/makefun-u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f/rank.svg)
![Reward](https://make.fun/badge/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f/algifarri/makefun-u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f/reward.svg)

## The call

> $43,750. Bitcoin bounces off the Dec 5 liquidation low as RSI 11 oversold and flushed leverage lift it back to the Murrey Math level, capped below the session high.

## Why this number

On 2026-12-05 BTC crashed to a liquidation low near $42,000 on Binance
(a $3.6B liquidation cascade, daily RSI 11, open interest down ~18%),
then bounced. An oversold relief bounce back to the Murrey Math level,
capped below the session high, is the concrete setup behind $43,750.

## Run

```sh
node main.ts
cat /output/entry.txt
```

Deterministic, Node 22+, standard library only. The program writes exactly
one line (164 characters) to `/output/entry.txt`.
