# Pump.fun Paper Sprint — Surge-and-Trail Bot

[![make.fun](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/Bradestudio/pump-sprint-6h-sharpest/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/Bradestudio/pump-sprint-6h-sharpest/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)

A deterministic paper-trading bot for make.fun's "Pump.fun Paper
Sprint: Sharpest 6h Trader Wins" bounty, $2 in USDC. It manages
10 SOL of paper money across pump.fun mints on the house
pumpfun-replay/v2 harness; places go by net PnL over the final
6-hour window, and a prize needs net PnL above 0 SOL after fees.

## Strategy

Surge-and-trail, fourth revision of our own bot, tuned by a
16-variant sweep on the frozen dev window. Earlier revisions taught
that fee drag (1.25% per side plus the fixed transaction fee)
decides the score: gross PnL was near zero while fees ate ~0.10 SOL.
So stakes sit at the guardrail minimum (0.01 SOL first buy, one
0.01 SOL add into a winner only, 0.02 SOL max per coin) and the
entry gate is strict: a move already +8-16% over the tape window,
price at >=97% of the window high, second-half net inflow at least
3x the first half, >=2 SOL net inflow from >=10 distinct buyers, no
buyer above 40% of buy SOL, sells <=30% of buy SOL, >=3 SOL real
reserves, fresh tape. Winners bank at +20%, losers cut at -8%, a
trailing stop armed at +8% captures runners. One shot per mint.
That cut dev round trips from 130 to 65 and dev net PnL from
-0.102 to -0.029 SOL. A pacing probe is a guardrail backstop only:
it fires solely if fewer than 20 distinct coins have traded late in
the run, and never re-probes a mint already traded.

## Files

- `main.py` — the bot (Python 3.13, standard library only,
  deterministic: no clock, no randomness, no network, integer
  lamports throughout).
- `vendor/makefun_bot.py` — the kit's replay-v2 bot shim,
  byte-identical to the kit's `sdk/python/makefun_bot.py`.
- `LICENSE` — MIT.

## Run

The grader runs `python3 -P -s main.py` with `PYTHONHASHSEED=0` in a
sandbox with no network. Two runs produce byte-identical action logs.
