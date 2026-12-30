---
name: spread-and-commission-check
description: Measures the real cost of a forex trade in pips and money from spread, commission, slippage and conversion fees, compares raw spread and standard accounts fairly, and shows how much of a small target the costs eat. Use when someone asks "how much does this forex trade cost", "raw spread or standard account", "is my broker's spread high", "why did my trade open in a loss", "commission per lot", "spread widening", or wants to compare two brokers' trading costs.
license: MIT
---

# Forex Spread and Commission Cost Calculator

Costs are the one part of a trade whose sign is known in advance: always negative. For a trader aiming for 5 or 10 pips, a 2 pip round trip cost is a large share of every win. This skill works out the full cost of the user's actual trades, compares account types on equal terms, and shows the effect on their results. It uses only numbers from the user's broker and their own fills, never published rates from memory.

## Collect the real numbers

- Account type and the broker's fee page for it. Ask the user to copy the commission line and any notes about minimum spreads.
- The spread on their pairs at the hours they trade. A "from 0.0 pips" headline describes the best moment, not the average. If the platform shows live spreads, ask for a few readings at their usual times, and one around news and rollover.
- Commission: per lot per side or per round trip, and in which currency. Brokers word this differently. Confirm which.
- Their recent fills, if they have a trade history: requested price versus filled price tells slippage.
- Deposit and withdrawal fees and the currency conversion rate the broker uses if the account is in a different currency from their bank.

## Cost per trade

```text
spread_cost     = spread_pips x pip_value x lots
commission_cost = commission_per_lot_round_trip x lots
slippage_cost   = average_slippage_pips x pip_value x lots
total_cost      = spread_cost + commission_cost + slippage_cost
cost_in_pips    = total_cost / (pip_value x lots)
```

Swap for trades held past the rollover is a separate cost. Work it out with the `swap-and-rollover-check` skill and add it for trades held overnight.

## Comparing two account types

Put both on a cost-in-pips basis for the same pair and hours. Hypothetical example for EUR/USD, USD account, pip value 10 USD per lot:

| | Standard account | Commission account |
| --- | --- | --- |
| Typical spread at user's hours | 1.4 pips | 0.3 pips |
| Commission round trip per lot | none | 7 USD = 0.7 pips |
| Cost in pips | 1.4 | 1.0 |

On these made-up numbers the commission account is cheaper by 0.4 pips per trade. With other real numbers the answer can flip. Do the sum with the user's figures; do not give a general verdict.

## Cost as a share of the plan

The question that matters is how costs compare with the size of the user's typical move.

```text
cost_share = cost_in_pips / average_target_pips
```

- With a 1 pip cost and a 30 pip average target, costs take about 3% of each winning move.
- With a 1 pip cost and a 5 pip target, they take 20%. A method that looks profitable before costs can lose after them.

If the user has a trade history, recompute their results after costs, trade by trade. Show net expectancy per trade before and after. This is often the most useful number the user has never seen.

## Why a trade opens in a loss

Explain this the first time a beginner asks:

1. A buy fills at the ask and is valued at the bid. The gap is the spread.
2. Commission, on accounts that charge it, is often taken at the open or shown at once.
3. On a fast market, the fill can be worse than the price on screen.

None of this is a broker cheating in itself. Repeated fills far worse than the screen, or spreads much wider than the broker's own stated typical spread, are worth raising with the broker in writing.

## When spreads widen

Ask the user to watch their pairs at these times before trading through them:

- The daily rollover period at the broker.
- Minutes before and after scheduled high-impact news.
- Thin hours between sessions and around holidays.
- Sudden market shocks.

A stop placed close to price can be triggered by spread widening alone, because the order fills at a bid or ask that briefly moved away. This is a cost of being in the market at that moment.

## Report

Give, for each pair the user trades: typical spread at their hours, commission in pips, average slippage if known, total cost in pips and money per lot, and cost as a share of their average target. Add one line on what would cut cost most for their style (fewer trades, wider targets, a different account type, or trading at more liquid hours). Any account change or deposit is the user's decision; the agent does not open or change accounts.
