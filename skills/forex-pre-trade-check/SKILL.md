---
name: forex-pre-trade-check
description: Runs a yes or no forex pre-trade checklist on one trade just before the order is sent, covering plan match, pair and session, news window, spread now, stop and lot size, total exposure, swap, margin and the trader's own state, and gives go, wait or no-go against the trader's own rules. Use when someone says "check my trade before I enter", "is this setup within my plan", "pre-trade checklist forex", "does this EUR/USD trade follow my rules", or pastes an order they are about to place.
license: MIT
---

# Forex Pre-Trade Checklist

Most rule breaks happen in the half minute before an order is sent. A fixed check, done every time, catches them. This skill runs the user's planned trade against their own written rules and the current market conditions, and returns go, wait or no-go with the reason. The verdict is about rule fit, never about whether the trade will win. The user sends the order, if they choose to.

## What the user provides

- The trade: pair, direction, entry, stop, target, order type and size.
- Their written plan, or the key rules if there is no document yet. If there are no rules at all, say the check cannot be done properly and offer to help write them first.
- What is open now.
- The current spread and the time in their zone.

## The check

Work down the list. Stop at the first no-go and say which rule it breaks.

| # | Question | Source | Result |
| --- | --- | --- | --- |
| 1 | Is this pair on the plan's list? | Plan | |
| 2 | Is it inside the plan's trading hours, in the user's time zone? | Plan, clock | |
| 3 | Does the setup match the plan's written conditions, point by point? | User's chart description | |
| 4 | Is a high-impact event on either currency inside the news window? | Economic calendar | |
| 5 | Is the spread now close to its normal level for this hour? | Platform | |
| 6 | Is the stop at the invalidation level, with buffer and spread allowance? | Chart, plan | |
| 7 | Does the size put the loss at the stop, with costs, within the risk rule? | Calculation | |
| 8 | Is total open risk, counting trades that share a currency, within the limit? | Open trades | |
| 9 | If held overnight, is swap known and counted? Is the triple-swap day coming? | Instrument details | |
| 10 | Is free margin comfortable, with stop out well beyond the stop? | Account | |
| 11 | Are the daily and weekly loss limits still unbroken? | Journal | |
| 12 | Is the user calm, rested and not trying to recover a loss? | User's own answer | |

Items 7, 8 and 10 need arithmetic. Show it in one or two lines each, so the user can check.

## Reading the result

- **Go:** every item passes. Say "this trade fits your written rules", not "this is a good trade".
- **Wait:** an item that will clear by itself soon fails, such as news in 10 minutes or a spread that is wider than usual right now. Say what to wait for.
- **No-go:** a hard rule fails: wrong pair, outside hours, size over the risk limit, total risk over the limit, a loss limit already hit, or no stop. Say which, and do not help work around it.

If the user wants to change the plan to allow this trade, point out that plan changes belong in the weekly review, not in front of a live chart.

## Example

Hypothetical: the user wants to buy GBP/USD at 1.2700, stop 1.2675, 0.20 lot, 1,500 USD account, plan risk 1% (15 USD).

- Stop distance 25 pips. Pip value at 0.20 lot = 2 USD. Loss at stop = 50 USD before costs.
- 50 USD is more than three times the 15 USD limit. Item 7 fails.
- Verdict: no-go at this size. Before costs the size that fits is 15 / (25 x 10) = 0.06 lot, exactly 15 USD at the stop. With costs, say a 1.2 pip spread and 7 USD commission per lot round trip: loss per lot = 250 + 12 + 7 = 269 USD, and 15 / 269 = 0.056, rounded down to 0.05 lot (13.45 USD at the stop). The user decides whether to take the trade at that size or not at all.

## Things the agent must not do

- Turn a no-go into a go by suggesting a tighter stop, a bigger risk percent or a skipped rule.
- Predict direction or add its own reasons for the trade.
- Place, change or cancel any order.

## Keep a record

Ask the user to note the check result in their journal for each trade, including trades taken after a wait or no-go. Over time, the journal shows what following the check is worth.
