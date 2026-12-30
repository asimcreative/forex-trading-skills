---
name: forex-stop-placement
description: Sets a forex stop loss where the trade idea is proven wrong, then adjusts it for the spread, ATR, round numbers, session swings and news, and checks the stop distance in pips still fits the risk rule. Use when someone asks "where should I put my stop loss", "how many pips stop loss for EUR/USD", "my stop keeps getting hit then price reverses", "stop loss on a sell trade", "ATR stop loss", "risk reward ratio", or wants to set a stop and target before entering.
license: MIT
---

# Where to Place a Forex Stop Loss

A stop has one job: get the trader out at the point where the reason for the trade no longer holds. A stop chosen by money ("I will lose 20 dollars") or by habit ("always 15 pips") ignores the chart. A stop that sits exactly at an obvious level often gets touched by normal noise or by the spread. This skill places the stop from the structure first, then makes the practical forex adjustments, then sizes the trade around it.

## Find out first

- The pair, timeframe and direction.
- The setup in the user's words: why this trade, and what would prove it wrong.
- The entry price or zone.
- Whether the user's chart shows bid prices only. Many platforms do.
- Typical spread at their trading hours, and whether news is due.

## Order of work

1. **Invalidation level.** Ask: "Where would price have to go for you to say the idea is wrong?" For a buy after a pullback, that is usually beyond the low of the pullback. For a sell at a range top, beyond the high of the range. The level comes from the chart the user trades on.
2. **Buffer for noise.** Add a margin beyond that level so ordinary wiggles do not trigger it. One common method uses the pair's average true range (ATR) on the trading timeframe: a fraction or multiple of it, chosen by the user and tested in their own records. Measure ATR from the user's data; do not quote typical pip ranges from memory, because volatility changes over time.
3. **Spread adjustment.** A sell trade's stop is a buy order and fills at the ask. If the chart shows the bid, the stop is touched when the bid is one spread below it. Add the spread, and some extra if spreads widen at that hour. Buy trades exit at the bid, which is what the chart shows, so this adjustment matters most for sells.
4. **Round numbers and obvious levels.** Prices like 1.1000 or 150.00, and the high or low of the previous day, draw orders. Placing a stop just beyond them, not on them, is a common practice.
5. **Distance check.** Measure entry to stop in pips. Then size the trade so the loss at that distance equals the risk budget (see the `forex-lot-size-calculator` skill). If the distance makes the size too small to trade, the honest answer is to skip the trade, not to squeeze the stop.

## Worked example

Hypothetical numbers.

Planned sell on EUR/USD at 1.0870 after a rejection of a level. The rejection high on the 1-hour chart is 1.0884 (bid chart). The user measures 1-hour ATR at about 12 pips and chooses a buffer of a quarter ATR, about 3 pips. Spread at their hour is about 1 pip; they add 1 more for safety.

- Invalidation: above 1.0884.
- Buffer: 1.0884 + 0.0003 = 1.0887.
- Spread allowance: 1.0887 + 0.0002 = 1.0889.
- No round number between 1.0884 and 1.0889 to worry about.
- Stop distance: 1.0889 - 1.0870 = 19 pips. Size the trade on 19 pips.

## Targets and the reward to risk ratio

- Mark the first level where price may stall: the next swing, the session high or low, or a round number. Measure it in pips from entry.
- Divide target pips by stop pips. If the ratio is low, ask whether the setup's win rate in the user's records justifies it. A low ratio is not wrong in itself; it needs a higher win rate to pay.
- Subtract costs before judging. A 10 pip target with 1.5 pips of cost is really 8.5.

## Moving a stop later

Write the rule in advance, for example "move to entry after price closes beyond the first target level", and follow it. Rules that are never allowed:

- Moving a stop further away to avoid a loss.
- Removing a stop "for a moment" around news.

Trailing stops cut losses on reversals but can also cut winners short. Let the user's journal decide which rule fits.

## Known traps

- **Stop too tight for the session.** A stop smaller than the usual swing in the hour the trade is held gets hit by noise. Compare stop distance with ATR on that timeframe.
- **Stops placed in pipettes.** "15 points" on a five-digit platform may be 1.5 pips.
- **Weekend and news gaps.** A stop does not guarantee its price. Price can open beyond it and the fill comes at the next available price. Guaranteed stops, where a broker offers them, usually cost extra; read the terms.
- **Mental stops.** A stop that exists only in the head is not a stop in a fast market.

## Output

Give the stop price, the reasoning in one line per step, the distance in pips, the target and ratio, and the size that fits the risk rule. Remind the user to enter the stop in the order ticket themselves and to check the stop shows on the platform after the order fills. The agent never places or moves orders.
