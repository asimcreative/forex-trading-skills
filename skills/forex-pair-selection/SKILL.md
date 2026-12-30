---
name: forex-pair-selection
description: Helps a trader choose a short list of forex pairs that fit their trading hours, account size, costs, method and tolerance for volatility, using spreads and ATR measured on their own platform rather than reputation. Use when someone asks "which forex pairs should I trade", "best currency pairs for beginners", "is GBP/JPY too volatile for me", "should I trade exotic pairs", "how many pairs should I watch", or has a long watchlist and no focus.
license: MIT
---

# Choosing Which Forex Pairs to Trade

Most new traders watch too many pairs and know none of them well. A short list, chosen for reasons the trader can state, makes every other part of the plan easier: the session timetable, the news calendar, the cost check and the journal. This skill compares candidate pairs on measured numbers and helps the user pick two to four. It does not say any pair will be profitable.

## What to learn about the user

- Trading hours in their own time zone.
- Account size and risk per trade, which set the widest stop the account can afford at the broker's minimum lot.
- Method: short trades held for minutes or hours, or swing trades held for days.
- How much movement they can stomach while a trade is open.
- Their broker and account type, since costs and available pairs differ.
- Any personal constraint, such as needing a swap-free account.

## Candidate list

Start with the pairs that contain the currencies most active during the user's hours. Add a few crosses if the user is interested. Leave exotics out for a beginner unless they have a specific reason; explain that spreads, swaps and gap risk are usually much larger.

## Measure each candidate

Ask the user to read these from their own platform, for the last few months, at their own hours. The agent can compute them from a price export if the user shares one.

| Measure | How to get it | Why it matters |
| --- | --- | --- |
| Typical spread at their hours | Live readings at several sessions, or the broker's stated average | Cost per trade |
| ATR on their trading timeframe | ATR indicator, or computed from the export | Normal movement and stop size |
| Spread as a share of ATR | spread / ATR | How much of a normal move costs eat |
| Average range during their window | High minus low of their hours, averaged | Whether the pair moves when they trade |
| Swap long and short | Instrument specification | Cost of holding |
| Widest stop affordable at the minimum lot | risk_money / (pip value at minimum lot) | Whether the account can trade its normal stops at all |
| Events per month | Economic calendar, both currencies | How often news rules will apply |

## Worked comparison

Hypothetical measurements for a user trading 1-hour charts in the London and New York overlap with a 2,000 USD account and 0.5% risk (10 USD), at a broker with 0.01 lot minimum:

| Pair | Spread (pips) | 1h ATR (pips) | Spread / ATR | Widest stop at 0.01 lot |
| --- | --- | --- | --- | --- |
| EUR/USD | 0.9 | 11 | 8% | 100 pips |
| GBP/USD | 1.3 | 15 | 9% | 100 pips |
| GBP/JPY | 2.8 | 24 | 12% | about 150 pips |
| An exotic pair | 40 | 60 | 67% | depends on its pip value |

Widest stop at 0.01 lot means the largest stop distance the 10 USD budget allows at that size, before costs: 10 USD / 0.10 USD per pip = 100 pips for USD-quoted pairs. For GBP/JPY, 0.01 lot is 10 JPY per pip, which at USD/JPY 150.00 (say) is about 0.067 USD, so 10 / 0.067 = about 150 pips. Take spread and commission off the budget before using these limits. On these made-up numbers, all three main pairs fit the account, GBP/JPY costs a larger share of each move, and on the exotic the spread alone eats two thirds of a normal hourly move.

## Choosing

Score each candidate against the user's needs and discuss, rather than ranking mechanically:

1. **Fits the hours.** The pair is active when they can watch it.
2. **Fits the account.** Their usual stop distance is no wider than the widest stop the account can afford at the minimum lot.
3. **Costs are a small share of normal movement.**
4. **Movement fits their nerves.** A pair that swings twice as far needs half the size for the same risk; some people still find it hard to watch.
5. **Variety, not duplicates.** Two pairs that mostly move together are close to one pair with double the risk. Prefer a list with different currencies, or set a rule about holding both.

Two to four pairs is a common working list for a beginner. More can come later, one at a time, after the journal shows the first ones are understood.

## Learning each pair

For each chosen pair, the user should write a one-page note: the two economies and central banks behind it, the main scheduled events for both currencies, its usual behaviour in their session, typical spread and ATR at their hours, swap, and anything odd they have noticed. Update it monthly. Measurements go stale as volatility changes.

## Boundaries

All numbers come from the user's platform or data. Do not state typical spreads or ranges from memory, because they vary by broker and change over time. The agent does not recommend a direction or a trade.
