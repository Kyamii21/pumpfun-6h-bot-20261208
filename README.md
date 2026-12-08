# pumpfun-6h-bot

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/Kyamii21/pumpfun-6h-bot-20261208/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/Kyamii21/pumpfun-6h-bot-20261208/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

Deterministic paper-trading bot for the make.fun bounty
**Pump.fun 6H Paper Bot Sprint: Free Entry, Top 3 Win**
(`pumpfun-replay` template, `pumpfun-forward-6h`, ranked by net PnL in SOL).

## Strategy

Two tiers, both long-only, no leverage, no shorts, 10 SOL paper capital:

- **CORE — slow starters.** A coin whose first 3–6 trades span ≥ 300 slots
  (sustained attention, not a one-slot burst — a burst is untradeable at the
  harness's 2-slot latency) is bought up to 0.05 SOL and pyramided with up
  to 3 adds, but only while it keeps rising ≥ 5%. Exit at +50% / −20%, or
  after 50 trades / 10,000 slots / 1,000 idle slots.
- **FILLER — breadth.** Every new coin's first 1–2 trades get a tiny
  0.01 SOL trade (exactly the guardrail minimum), exited fast
  (+15% / −10%, 8 trades) — but only when the coin's first trade was
  ≥ 3 SOL, a filter that roughly halves the filler's fee bleed. Its job is
  breadth: the 20-coin guardrail must also hold on a fresh 6-hour window,
  where the selective core alone would trade too few coins. The filler is
  capped at 2 of the 5 position slots so it can never crowd out the core.

Why this shape: measured on the dev window, the early price drift of a new
coin is real (median +15% over its first 5 trades) but it completes within
~3 slots — faster than the 2-slot fill latency — so chasing bursts loses
money after fees. The tradeable residue is coins that keep attracting flow
slowly. Jump-momentum, dip-buying, and late entries all lost money in
backtests; the slow-starter core with winner-pyramiding was the only family
near breakeven or better, and the filler exists only to secure the breadth
guardrail at minimum size.

## Determinism

The bot is a pure function of the harness messages: no clock, no
randomness, no environment, no network. The same input replays byte for
byte, so the grader's two executions agree.

## Layout

- `main.ts` — the bot (self-contained: it speaks the
  `agent-fun/replay/v2` wire protocol directly, newline-delimited JSON on
  stdin/stdout; no dependencies, runs as-is on Node 22).
- `.makefun/owner.json` — payout wallet.

## Local results (dev window, kit grade-local, process driver)

Final version (v4): **net PnL +0.124 SOL** (return +1.24%, 90% interval
−0.055…+0.351 SOL), **99 coins** (99 round trips ≥ 0.01 SOL), **218 fills**,
win rate 32%, **max drawdown 0.71%** — guardrails met with 5× margin on
breadth. Still positive at 2× fees (+0.044 SOL). L1 regrade reproduced
byte for byte (deterministic).

Stress test (20 block surrogates of the dev window): median −0.15 SOL,
p10 −0.25, p90 −0.03; 19 of 20 copies lost money. The dev score sits
above all 20 copies and 3 coins make 63% of the dev gains — this market's
positive scores ride on rare slow runners, and resampled windows mostly
lack them. The kit's own note applies: rebuilt copies measure dependence
on the window's own coins, not a forecast of another window. The entry is
kept because it is the best variant measured (see below) and its final-window
upside comes from catching the fresh window's own runners, which the core
is built to do; the honest expectation is a small loss unless a runner is
caught.

Baselines on the same dev window: equal-weight −0.019 SOL, hold-cash 0,
pilot momentum −9.61 SOL, pilot reversion −3.95 SOL, pilot sniper −0.49 SOL.
Earlier hybrid (v3, filler ≥ 2 SOL): +0.102 SOL dev, stress median −0.17,
20/20 copies lost. v4 dominates it on every measured number.

Dev is a single 24h sample; the final window is a fresh 6h sample, so dev
numbers are indicative, not a promise.

## License

MIT — see [LICENSE](LICENSE).
