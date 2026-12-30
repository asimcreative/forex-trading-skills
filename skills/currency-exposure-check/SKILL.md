---
name: currency-exposure-check
description: Splits every open and planned forex trade into its two currency legs, nets the exposure per currency in the account currency, and shows when several trades are really one large bet on the US dollar or another currency, with the total risk at the stops compared against the trader's limit. Use when someone asks "am I overexposed to the dollar", "are my forex trades correlated", "can I trade EUR/USD and GBP/USD at the same time", "forex correlation", "net currency exposure", or has three or more forex trades open at once.
license: MIT
---

# Forex Currency Exposure and Correlation Check

A trader with five small positions can hold one large bet without knowing it. If each trade is sold dollars against something else, a single strong dollar day hits them all. This skill lists each leg, totals what the account owns and owes in each currency, and adds up the money at risk on trades that would lose together. It reports what is there. Whether to change anything is the user's call.

## What to collect

Ask the user to paste their open positions and any orders they plan to place, with for each:

- Pair, direction (buy or sell) and size in lots or units.
- Entry price, current price and stop.
- The account currency.

A screenshot or export from the platform is fine. Confirm units per lot with the broker if there is any doubt.

## Step 1: split into legs

For each trade, the base currency leg is the units, and the quote currency leg is units times price, with opposite signs.

```text
buy  BASE/QUOTE, U units at P  ->  BASE +U        QUOTE -U x P
sell BASE/QUOTE, U units at P  ->  BASE -U        QUOTE +U x P
```

Hypothetical positions:

| Trade | Units | Price | Legs |
| --- | --- | --- | --- |
| Buy EUR/USD | 20,000 | 1.0850 | EUR +20,000, USD -21,700 |
| Buy GBP/USD | 10,000 | 1.2700 | GBP +10,000, USD -12,700 |
| Sell USD/JPY | 15,000 | 150.00 | USD -15,000, JPY +2,250,000 |
| Buy EUR/JPY | 10,000 | 162.75 | EUR +10,000, JPY -1,627,500 |

## Step 2: net each currency and convert

Add the legs per currency, then convert each net amount into the account currency at current rates.

| Currency | Net | In USD (approx.) |
| --- | --- | --- |
| EUR | +30,000 | +32,550 |
| GBP | +10,000 | +12,700 |
| JPY | +622,500 | +4,150 |
| USD | -49,400 | -49,400 |

Read it in words: "You are short about 49,000 dollars, held mostly as euros. A broad dollar rally is the single risk that hurts most of this book." The positive legs and the negative leg roughly balance, which is a sanity check on the arithmetic.

## Step 3: add up risk that moves together

Exposure is size; risk is what is lost at the stops. Group trades that share a currency in the same direction, and sum the money lost if every stop in the group is hit.

- In the example, the first three trades are all short USD. If the stops would lose 30, 25 and 20 USD, the group risk is 75 USD, not "three trades of about 25".
- Compare the group risk with the user's limit for total open risk. If they have no limit, explain why one helps and let them set it.

Be honest about the limits of this method. Pairs that share a currency often move together, but not always, and the strength of the link changes over time. If the user wants a correlation figure, compute it from price data they provide, state the period and timeframe used, and say that past correlation can break, often at the worst moment.

## Step 4: look for the hidden doubles

Flag these patterns:

- Buying one pair and selling another that is almost its mirror (for example long EUR/USD and long USD/CHF). The trades partly cancel, so the user pays two spreads and two swaps for a small net position.
- Several crosses that all involve the same currency on the same side, such as long GBP/JPY, long GBP/CHF and long GBP/AUD: a large bet on the pound.
- A planned new trade that would add to the largest existing net exposure.
- A big net exposure to a currency with a high-impact event coming up this week.

## Step 5: report

Give the net exposure per currency in the account currency, the biggest single risk in one sentence, the group risk on trades that move together compared with the user's limit, and any doubled or cancelling positions. Offer options the user might consider, such as not adding the planned trade, reducing size on one of the linked trades, or leaving things as they are. Do not close or change positions. Do not frame any option as the right trade.

## Quick self-check for the user

Teach them to ask, before each new trade: "Which currency am I buying and which am I selling, and do I already hold that same bet somewhere else?"
