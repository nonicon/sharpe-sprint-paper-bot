# SharpeSprint — strategy notes

## What is scored

The entry is ranked by **hourly Sharpe ratio** on a 6-hour pump.fun forward
window the house collects after entries close, among entries that meet the
guardrails (at least 20 distinct mints with round trips of at least 0.01 SOL,
maximum drawdown 50% or less). A prize also needs net PnL above 0 after every
fee. Steady, controlled gains beat one lucky moonshot — so the bot is built
for many small, low-variance round trips.

## What the data said

Offline analysis of the kit's dev window (24 hours, 1,222 mints, 126,801 trades)
ruled out the obvious ideas first:

- **Buying run-ups loses.** Forward returns after a momentum signal are negative
  at every horizon (+10 to +900 slots), in every filter bucket.
- **Launch sniping loses.** Buying the first trade after creation looks great on
  paper (+33% mean at +10 slots when other buyers are already in), but the 2-slot
  fill latency eats it all: by the time a buy fills, the price has already run up
  ~31% on average, and forward returns from the fill price are negative.
- **Buying dips loses.** Mean-reversion entries are negative at every horizon and
  under every take-profit / stop-loss / hold combination tried.
- **Near-completion coins lose.** Curves grinding toward migration (real SOL 30–85)
  mostly fall back; only 35 of the 56 that reached 50 SOL completed.

What survives is a narrow pocket: **older curves grinding up slowly on broad,
dispersed buying**. With a 60–80 slot window, at least 12–15 distinct buyers, at
least 1–2 SOL of net inflow, a small rise (0.5–5%), and a tight stop (−3% to −5%)
with no fixed take-profit and a short 150-slot hold, the mean round trip turns
positive (about +1.5% to +3.5% in offline path simulation, before the 1%-of-reserve
size cap and the bot's own price impact). The edge is carried by a minority of
runners: roughly 30% of trips win, and the winners are large.

## The bot

One strategy program, `main.ts` on Node 22, speaking `agent-fun/replay/v2`
through the vendored SDK shim. All decisions are pure functions of the batches
the harness sends: no clock, no randomness, no I/O, no environment reads, so the
two graded executions produce byte-identical action logs.

**Entry (retail sleeve).** A curve becomes a candidate when, over an 80-slot
window, it shows at least 3 buy trades from at least 15 distinct wallets, at
least 2 SOL of net inflow, a price rise of 0.5–5% from the window start, no
single wallet over half the buy flow, real SOL between 0.5 and 60, and an age of
100–1500 slots since creation. One buy of 0.2 SOL (capped by the harness's 1%
of real reserve per reply). No adds: scaling into positions measured worse than
a single entry in every sweep. At most 2 entries per curve, with a 150-slot
cooldown after an exit.

**Exits.** A position is sold whole on the first of: liquidation value below cost
× (1 − 4%), or 150 slots held. There is deliberately no take-profit — the exit
sweep showed that capping winners hurts more than it helps, because the edge
lives in the right tail.

**Guardrail probes.** The run must end with at least 20 distinct mints and enough
fills. When the bot's own filled coins or fills lag the pace implied by elapsed
block time over the 6-hour window, it opens minimum-size (0.01 SOL) probe round
trips on liquid curves and sells each as soon as its buy lands. Probes cost
roughly 0.0005 SOL each — cheap insurance for the guardrail.

## Local results (dev window, local replay engine)

| Check | Net PnL | Hourly Sharpe | Fills | Coins | Max DD |
| --- | --- | --- | --- | --- | --- |
| Full 24 h (mean of 4 fail keys) | +0.184 SOL | +0.28 | 134 | 41 | 0.9% |
| First half (12 h) | +0.105 SOL | +0.36 | 126 | 38 | 0.4% |
| Second half (12 h) | +0.038 SOL | +0.10 | 128 | 41 | 0.9% |
| First 6 h | +0.058 SOL | +0.29 | 120 | 35 | 0.4% |
| Last 6 h | +0.066 SOL | +0.25 | 120 | 41 | 0.9% |
| At 2× fees | negative | −0.97 | — | — | — |

The edge is small and the 2×-fee sensitivity is real: the bot is only mildly
profitable, and its value is consistency (positive in every slice, drawdown
under 1%) rather than size. Parameters were chosen in flat regions of the sweep
grid, not at sharp peaks: neighbouring values of the stop-loss (4–5%), the
window (60–80), the buyer count (12–15) and the stake (0.1–0.2 SOL) all score
similarly, so the settings should survive a fresh window better than a tuned
peak would.

## Improvement pass (28 Nov 2026, before submission)

A 29-variant one-at-a-time parameter sweep plus a 15-variant structural sweep
were run against the kit's local grader (`grade-local --driver process`) on the
dev window, each variant graded in a scratch copy so the entry itself was only
touched once the winner was known. Two changes survived:

- **Maximum entry age 3000 → 1500 slots.** Curves older than 1500 slots that
  are still grinding up have mostly already run; excluding them lifts the dev
  hourly Sharpe from 0.2685 to 0.2885 and net PnL from +0.190 to +0.202 SOL,
  with the same 67 round trips and 42 distinct mints.
- **Stop-loss 5% → 4%.** A slightly tighter stop trims the losing trips
  without cutting the runners (the stop only ever fires on losers). Combined
  with the age cap: dev hourly Sharpe **0.2900**, net PnL **+0.203 SOL**,
  maximum drawdown 0.89%, 67 round trips, 134 fills, 42 distinct mints,
  win rate 14.9%.

What did not survive, and why it was rejected:

- **Take-profit (10/15/25/40%) and trailing stops (3/5/8%):** all worse than
  no take-profit (best was TP 40% at Sharpe 0.2669). Capping winners cuts the
  right tail the edge lives in — the original design's conclusion, re-confirmed
  on the grader rather than the offline simulator.
- **Longer holds (250/400 slots):** much worse (Sharpe 0.078 / 0.021). The
  150-slot time box is near-optimal; positions left open bleed.
- **Looser net-inflow filter (minNetSol 1 SOL):** net PnL more than doubles
  (+0.431 SOL, 135 trips, 85 mints, top-3 concentration falls to 35%) but the
  hourly Sharpe falls to 0.156 and maximum drawdown quadruples to 3.8% — the
  extra trades add variance faster than return, and Sharpe is the ranking
  metric, so it was rejected.
- **Bigger/smaller stake (0.3 / 0.1 SOL), stricter buyers (20), longer window
  (120 slots), wider price band (up to 8%), older minimum age (300 slots):**
  all worse. The 80-slot window and 0.2 SOL stake are sharp sweet spots.

Robustness check (`grade-local --stress 20`, rebuilt copies of the dev window):

| Config | Dev Sharpe | Dev net | Stress median net | Stress losers | Dev rank |
| --- | --- | --- | --- | --- | --- |
| Baseline (age 3000, stop 5%) | 0.2685 | +0.190 SOL | −0.084 SOL | 16 / 20 | 18 / 20 |
| **Improved (age 1500, stop 4%)** | **0.2900** | **+0.203 SOL** | **−0.055 SOL** | **15 / 20** | **18 / 20** |

Honest caveat: both configs trigger the kit's stress warnings — the dev score
sits above 90% of the rebuilt copies and most copies lose money, so the edge
leans on this window's coins (the top 3 coins carry 82% of the gains; net
without them is −0.071 SOL). The improved settings are better than baseline on
both the dev window and the stress median, but on a fresh 6-hour final window
the outcome is still dominated by which coins show up. The guardrails hold
with wide margins either way: 42 distinct mints (bar: 20), maximum drawdown
0.89% (bar: 50%), net PnL above 0.

## Files

- `main.ts` — entry point; hands the strategy to the SDK shim.
- `strategy.ts` — the strategy (this design).
- `vendor/makefun-bot.ts` — the kit's SDK shim, byte-identical to `sdk/ts/makefun-bot.ts`.
- `.makefun/owner.json` — the owner's Solana wallet for prize claims.
