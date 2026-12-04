# STRATEGY.md — BTC Ledger bot

## The idea in one paragraph

Trade the trend, not the noise. Each asset (ETH, SOL, RAY, quoted in BTC) gets its own
fast EMA(12) and slow EMA(32) on 15-minute closes. The bot buys 20% of total holdings
only when the fast EMA crosses above the slow EMA **and** the slow EMA is rising over
the last 8 candles — two independent confirmations that a real uptrend started. It
exits the whole position the moment the close falls back below the fast EMA, or when
the close drops 1.5% below the highest close since entry (trailing stop). One position
per asset, no pyramiding, no counter-trend trades.

## Why this shape

The score is `final BTC × (1 − worst drawdown)`, so a drawdown costs exactly as much
as a gain of the same size. That rules out the obvious designs:

- **Holding everything** keeps 1.0 BTC with no drawdown but ranks below every entry
  that traded — it cannot win.
- **The momentum baseline** (buy every up candle, sell every down candle) trades 440
  times on the practice window: the 0.3% fee plus fill-at-next-open eats it alive —
  score 0.621, final 0.788 BTC, 21.2% drawdown.
- **Big bets** (30–40% of holdings) raise the final BTC a little but raise the
  drawdown more; the score goes down. 20% per asset (max ~60% deployed) is the sweet
  spot on this window.
- **Tight stops** (0.3–0.5%) exit on normal noise and re-enter at a loss; a 1.5%
  trailing stop lets a trend breathe while still cutting a real reversal early.
- **No warmup** lets the first noisy EMA crosses trade; skipping the first 16 candles
  per asset removes the worst of them (score 0.992 → 0.999).

## The rules, exactly

Per asset, on each candle line (close `k`, all prices BigInt pBTC):

1. **Fill resolution.** An order decided on the previous line fills at this candle's
   open when this line is the very next step (`t == pending.t + 15 min`). A later line
   means the order was rejected (no candle) and nothing changed. A buy that fills
   adds `floor(floor(spend × 9970/10000) × 10^12 / open)` units; a sell adds
   `floor(value(qty, open) × 9970/10000)` pBTC.
2. **EMA update** (fixed-point, scaled by 10^6, exact integers, no floats anywhere):
   `ema += 2 × (close×10^6 − ema) / (n+1)` for n = 12 and n = 32.
3. **Warmup.** Lines 1–16 per asset: update EMAs, answer hold.
4. **If holding:** track `peak` = highest close since entry. Sell 100% when
   `close < peak × 985/1000` (trailing stop) or `close < fast EMA` (fast exit).
5. **If not holding:** buy 20% when the fast EMA crossed above the slow EMA on this
   line (previous line fast ≤ slow, this line fast > slow) **and** the slow EMA is
   above its value 8 candles ago. The bot mirrors its BTC balance and positions with
   the same integer rules as the replay, and never sends a buy the replay would
   reject for insufficient BTC.
6. **Otherwise hold.** No order is ever sent on the last step's lines in a way that
   could matter (a last-step order never fills; the bot may still send one, it is
   simply rejected — in practice the bot's exits fire on closes, and the final
   close-out sale is the engine's, not the bot's).

## Parameters (4, deliberately few — only 288 practice steps)

| Parameter | Value | Role |
|---|---|---|
| Fast EMA | 12 candles (3 h) | trend trigger |
| Slow EMA | 32 candles (8 h) | trend filter |
| Slope lookback | 8 candles | confirmation the slow trend is rising |
| Warmup | 16 candles | skip unsettled-EMA noise |
| Buy size | 20% of total holdings | fixed; max ~60% deployed |
| Trailing stop | 1.5% below peak close since entry | let trends breathe, cut reversals |
| Exit | close < fast EMA, sell 100% | fast exit |

## Practice-window results (dev grading, `grade-local --driver process`)

- **Score 0.99922 BTC** (999,220,562,639 pBTC), final **1.00924 BTC**, worst drawdown
  **0.99%**, **18 trades** (ETH 4, SOL 6, RAY 8), 0 rejected, 864/864 lines answered.
- Momentum baseline on the same window: score 0.621, final 0.788 BTC, drawdown 21.2%,
  440 trades.
- Half-window stability: first half score 0.992, second half 1.008. Neighbouring
  parameter sets (fast 10–14, slow 28–36, stop 1.0–2.0%, slope 6–10) score
  0.993–0.999, so the design sits on a plateau, not a fitted spike.

## Determinism and limits

- No randomness, no network, no imports, no floats — pure BigInt arithmetic, so two
  runs give byte-identical decisions (verified on the full practice feed).
- stderr empty; exits cleanly at EOF; runtime ~0.25 s for 864 lines (limit 300 s).
- One file, `main.ts`, Node 22 erasable TypeScript, run as `node /bot/main.ts`.
