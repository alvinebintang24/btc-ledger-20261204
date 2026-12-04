# btc-ledger-20261204

Entry for make.fun competition **BTC Ledger: Trade 14 Assets, Keep the Most BTC**
(`u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4`, $50 FREE).

A deterministic trading bot: one file, `main.ts` (Node 22, no imports, no network,
no randomness). It reads 15-minute candle lines for ETH/SOL/RAY quoted in BTC from
stdin and answers each line with `hold`, `buy 20%`, or `sell 100%`. See
[STRATEGY.md](STRATEGY.md) for the full design.

## Practice-window result (dev grading)

| | Score | Final BTC | Worst drawdown | Trades |
|---|---|---|---|---|
| This bot | **0.99922 BTC** | 1.00924 | 0.99% | 18 |
| Momentum baseline | 0.621 BTC | 0.788 | 21.2% | 440 |

Half-window stability: first half 0.992, second half 1.008. Two runs on the practice
feed give byte-identical decisions; stderr empty; ~0.25 s for 864 lines.

## Run locally

```sh
node main.ts < candles.ndjson
```

Anchor: `makefun anchor 88b2047442dd6cdd81a15e027e039c60de4935ff round 34533525`.
