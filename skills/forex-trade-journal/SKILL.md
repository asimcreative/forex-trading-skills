---
name: forex-trade-journal
description: Sets up a forex trading journal with the fields that matter for currency trading (pair, session, spread, slippage, swap, pips, R multiple, rule followed), fills it from a platform export, and runs a weekly review that shows which pairs, sessions and habits make or lose money. Use when someone asks "how do I journal my forex trades", "forex trading journal template", "review my trades", "why am I losing money in forex", "which session is best for me", or shares a trade history export to analyse.
license: MIT
---

# Forex Trading Journal and Weekly Review

Memory is a poor record of trading. Wins are remembered as skill and losses as bad luck. A journal replaces that with data the trader can sort and count. This skill sets up the columns, fills them from a platform export where possible, and runs a weekly review that answers practical questions. It works on the user's data only and draws no conclusions the data does not support.

## Columns

Keep it to what the user will actually fill in. These are the forex-specific fields worth having:

```text
id, open_time, close_time, pair, direction, session, setup,
entry, stop, target, exit, lots, spread_at_entry_pips,
slippage_pips, commission, swap, result_pips, result_money,
risk_money, r_multiple, followed_plan (yes/no), news_nearby (yes/no),
emotion_before, note, screenshot_link
```

- **session**: the session window in which the trade opened, from the user's timetable, so results can be grouped by it later.
- **r_multiple**: result_money divided by risk_money. A loss at the full stop is -1R. This makes trades of different sizes comparable.
- **followed_plan**: one honest yes or no. It is the most useful column in the sheet.
- **news_nearby**: whether a high-impact event on either currency was within the user's news window.

Times must all be in one time zone, written in the header. Platform exports are often in broker server time; convert or note it.

## Filling it from an export

If the user shares a platform history export:

1. Read the column names and the time zone before parsing. Ask if unclear.
2. Map fields to the journal columns. Commission and swap are often separate lines or columns; keep them separate.
3. Stop and planned risk are usually not in the export. Ask the user to add them, at least for recent trades. Without risk, R cannot be calculated; say so rather than guessing.
4. Show the first few rows back to the user to confirm the mapping before processing the rest.

Treat the export as private financial data. Do not upload it anywhere or share it.

## Weekly review

Run these in order. Use at least the trades of the week, and the running total for patterns.

1. **Totals:** number of trades, wins, losses, net result in money and in R, and costs (spread, commission, swap) as their own line.
2. **Expectancy:** average R per trade. Positive over enough trades means the method, as traded, has paid; negative means it has not. A few weeks of trades is a small sample; say how many trades the figure rests on.
3. **Plan adherence:** results of trades where followed_plan was yes, compared with no. If the no trades lose most of the money, the main problem is discipline, not the method.
4. **By pair and by session:** net R and number of trades for each. Flag groups with fewer than about 20 trades as too small to judge, and say that even 20 to 30 trades can show a result that is mostly luck.
5. **News:** results of trades with news_nearby yes versus no.
6. **Exits:** how many trades hit the stop, the target, or were closed by hand early. Early closes of winners are a common, fixable leak.
7. **Largest loss:** was it within the risk rule? If any loss was well beyond -1R, find why: slippage, gap, moved stop, or no stop.

## Example summary

Hypothetical week:

```text
Trades 14 | Net +2.1R | Costs 0.9R
Followed plan: 11 trades, +4.0R | Broke plan: 3 trades, -1.9R
London/New York overlap: 9 trades, +3.2R | Late New York: 5 trades, -1.1R
Largest loss: -1.6R, stop slipped on a news release
One change to test next week: no trades in late New York hours
```

## Habits that make journals work

- Write the entry, stop and reason before placing the trade, not after.
- Add a screenshot at entry and at exit.
- Note the emotion in one word. Patterns appear over time, such as more losses after a loss.
- Change one thing at a time, and only after the weekly review.

## Boundaries

The review describes what happened. It does not predict future results, and it does not say what to trade next. Past results, especially on small samples, can be luck in either direction. The agent never edits the user's platform or places trades; it works on the copy of the data the user provides.
