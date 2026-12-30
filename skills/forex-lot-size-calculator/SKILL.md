---
name: forex-lot-size-calculator
description: Calculates forex lot size (position size) from a risk amount or percent and a stop loss in pips, with pip value, spread, commission, broker lot steps and account currency handled, and rounds down so the risk rule holds. Use when someone asks "what lot size should I use", "lot size for 1% risk with a 25 pip stop", "forex position size calculator", "how many micro lots for a 500 dollar account", "is 1 lot too big for my account", or wants to size a forex trade before placing it.
license: MIT
---

# Forex Lot Size and Position Size Calculator

In forex the stop is measured in pips and the size is measured in lots, so sizing is a conversion problem. Get the pip value right, decide the money at risk, and the lot size follows. This skill does that conversion for one trade, explains it, and refuses to round in the direction that breaks the trader's own rule. The agent calculates. The trader places the order.

## Ask for these first

1. Account currency and current balance or equity. Ask which one their plan uses.
2. Risk per trade as a percent or a fixed amount. If they have none, explain that many traders choose a small fixed fraction and let them set it; do not set it for them.
3. The pair and the direction.
4. Planned entry and stop, or the stop distance in pips.
5. The broker's units per lot, minimum lot and lot step (often 0.01, but confirm).
6. Commission per lot per side, if the account charges one, and the typical spread at the time they plan to trade.
7. Whether other trades are open on pairs that share a currency with this one.

## Method

```text
risk_money       = balance x risk_percent
pip_value_1_lot  = pip_size x units_per_lot, converted to account currency
cost_per_lot     = commission_round_trip + spread_pips x pip_value_1_lot
loss_per_lot     = stop_pips x pip_value_1_lot + cost_per_lot
lots             = risk_money / loss_per_lot
lots             = round DOWN to the lot step
actual_risk      = lots x loss_per_lot
```

Report `actual_risk` next to `risk_money`. If `lots` rounds to less than the minimum lot, the trade does not fit the rule. Say so plainly. Do not suggest a tighter stop to make it fit; the stop should come from the chart and the trade idea, not from the account size.

## A full example

Hypothetical numbers only.

Account 3,000 USD. Risk 1% = 30 USD. Short GBP/USD with a 40 pip stop. Units per lot 100,000, lot step 0.01. Commission 7 USD per lot round trip (say). Spread around 1.2 pips.

- Pip value for 1 lot: 0.0001 x 100,000 = 10 USD.
- Cost per lot: 7 + 1.2 x 10 = 19 USD.
- Loss per lot: 40 x 10 + 19 = 419 USD.
- Lots: 30 / 419 = 0.0716, rounded down to 0.07.
- Actual risk: 0.07 x 419 = 29.33 USD, inside the 30 limit.

Same account, same risk, but the pair is EUR/JPY with a 60 pip stop and USD/JPY at 150.00 (say):

- Pip value for 1 lot: 0.01 x 100,000 = 1,000 JPY. In USD: 1,000 / 150.00 = 6.67 USD.
- Loss per lot before costs: 60 x 6.67 = 400.20 USD. Say spread 2 pips (2 x 6.67 = 13.34 USD) and commission 7 USD: 400.20 + 13.34 + 7 = 420.54 USD.
- Lots: 30 / 420.54 = 0.0713, rounded down to 0.07. Actual risk: 0.07 x 420.54 = 29.44 USD.
- The yen pip value moves with USD/JPY. Recompute it at the rate on the day, not the rate from last week.

## Quick reference the user can keep

For a USD account on a USD-quoted pair such as EUR/USD or GBP/USD, before costs:

| Lots | Units | Per pip | 20 pip stop | 50 pip stop |
| --- | --- | --- | --- | --- |
| 0.01 | 1,000 | 0.10 | 2 | 5 |
| 0.10 | 10,000 | 1 | 20 | 50 |
| 1.00 | 100,000 | 10 | 200 | 500 |

This table only holds for that case. For any other pair or account currency, recompute the pip value.

## When the result looks wrong

- **Far too big.** Usually the stop distance went in ten times too small (a 25 pip stop entered as 2.5), or the risk was entered as 1 instead of 0.01. Recheck both.
- **Far too small.** The reverse slip: a 25 pip stop entered as 250 because the platform counts points (pipettes), or a yen pair worked out with a pip of 0.0001 instead of 0.01.
- **Zero.** The account is small for the stop. Options are a broker account with a smaller minimum lot (some offer 0.01 lots or less, check the instrument page), a different setup with a naturally closer stop, or skipping the trade. All are the user's choice.
- **Different from the broker's own calculator.** Ask what spread, commission and conversion rate their tool uses. Small gaps come from those. Large gaps mean a unit error somewhere.

## Total risk across open trades

A single trade can be sized correctly while the account is still overexposed. Long EUR/USD and long GBP/USD and short USD/CHF are three trades that all lose if the US dollar strengthens. Add up the money at risk on trades that share a currency in the same direction and compare it with the user's limit for total open risk. If they have no such limit, suggest they write one into their plan.

## Margin check before the answer

Ask the broker's margin requirement for the pair. Required margin is roughly the position value in account currency multiplied by the broker's margin rate. If the required margin is a large share of the free margin, a normal move against the trade could trigger a margin call before the stop. Flag that and suggest a smaller size.

## What to hand back

The lot size, the units, the pip value, the money lost at the stop with costs, the share of the account that represents, and any warning about correlated trades or margin. End with: "Enter the size in the order ticket yourself and read the platform's risk display before you send it." Never send or modify an order on the user's behalf.
