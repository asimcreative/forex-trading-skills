---
name: swap-and-rollover-check
description: Explains and calculates the overnight swap or rollover fee on a forex position, including the triple swap day, positive and negative swap, swap-free account terms and how swap changes a multi-day trade. Use when someone asks "what is swap in forex", "why was I charged at midnight", "triple swap Wednesday", "how is forex swap calculated", "swap-free or Islamic account", "carry trade cost", or holds forex trades for days or weeks.
license: MIT
---

# Forex Swap and Rollover Calculator

A spot forex position held past the broker's daily rollover is rolled forward, and the broker credits or debits a financing amount called swap or rollover. It reflects the interest rate gap between the two currencies plus the broker's own markup. For a trade held one night it is small. For a position held for weeks it can decide whether the trade made or lost money. This skill finds the real figures and puts them into the trade's numbers.

## Where the numbers come from

Swap rates are set by each broker and change often, sometimes daily. Never quote a swap rate from memory or from another broker.

1. Ask the user to open the instrument's specification in their platform. It usually shows a long swap and a short swap, and the unit: points, pips, money per lot, or an annual percentage.
2. Ask which day the broker charges extra nights for. With spot forex settling two business days after the trade, holding over one particular weekday rolls through the weekend, so many brokers charge three nights on that day, often a Wednesday. Some differ, and holidays move it. The broker's page is the source.
3. Ask the rollover time, often around 17:00 New York time, in the broker's server time.

## How to calculate

The method depends on the unit the broker uses:

```text
If swap is given in points:
  swap_money = swap_points x point_size x units, converted to account currency
If swap is given in money per lot:
  swap_money = swap_per_lot x lots
If swap is given as an annual percent:
  swap_money = position_value x annual_rate / 365 x nights   (some brokers use 360; ask)
```

A negative number is a charge. A positive number is a credit. Both long and short can be negative at the same time, because the broker's markup applies on both sides.

## Worked example

Hypothetical figures from an imaginary instrument page: EUR/USD long swap -6.5 points per lot, short swap +1.2 points per lot, points are tenths of a pip, USD account, pip value 10 USD per lot, so 1 point = 1 USD per lot.

- Long 0.5 lot held one ordinary night: -6.5 x 1 x 0.5 = -3.25 USD.
- Held over the triple-charge day: -3.25 x 3 = -9.75 USD for that night.
- Held for four weeks (20 trading days, with four triple days counted as three nights each, so 28 charged nights): about -3.25 x 28 = -91 USD.

If the trade targeted 50 pips on 0.5 lot (250 USD), four weeks of swap would cost over a third of that target. That is the kind of result to show the user.

## Swap in the trade plan

- For any trade the user expects to hold more than a few days, add expected swap to the cost and to the risk. A trade with a stop of 200 USD and expected swap of 60 USD has a worst case near 260 USD if the stop is hit late.
- For a strategy that holds the higher-yielding currency to earn positive swap (often called a carry trade), warn that swap is small compared with price moves. A sudden move in the pair can wipe out months of credits in a day. Interest rates and broker swaps can change at any time.
- If the user runs a trade journal, record swap as its own column, not lumped into profit.

## Swap-free accounts

Some brokers offer accounts with no swap, often for clients who need to avoid interest for religious reasons. Ask the user to read the full terms. Common conditions include an administration fee after a set number of nights, wider spreads, a limit on how long positions may stay open, or exclusions for some pairs. The fee can cost as much as the swap it replaces. Whether a given account meets the user's religious requirements is a question for a scholar they trust, not for the agent.

## Mistakes to check for

- Reading points as pips. Ask what a point is on their platform.
- Assuming the triple day is the same at every broker.
- Comparing swap across brokers without converting to the same unit and the same position size.
- Ignoring swap on crosses and exotics, where the interest gap and the broker's markup can both be large.
- Thinking a trade closed before midnight local time avoids swap. It is the broker's rollover time that counts.

## What to tell the user

Give the swap per night for their size in both directions, the triple-charge day, the total for their expected holding period, and that total as a share of their target and their risk. Remind them that swap rates change, so recheck the specification before a long hold. The agent never opens, closes or rolls positions.
