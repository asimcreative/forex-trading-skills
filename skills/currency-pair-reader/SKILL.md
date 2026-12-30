---
name: currency-pair-reader
description: Explains a forex currency pair quote in plain words, covering base and quote currency, bid and ask price, the spread, what buying or selling a pair means, majors, minors (crosses) and exotics, inverse quotes and cross rates. Use when a beginner asks "what does EUR/USD 1.08 mean", "how to read forex quotes", "what happens when I buy GBP/JPY", "difference between bid and ask", "what are the major currency pairs", or is confused by a quote on a trading platform.
license: MIT
---

# How to Read a Forex Currency Pair Quote

Every forex trade is two trades at once: you buy one currency and sell another. Beginners who do not see that double exposure end up holding three positions that are really one big bet on the US dollar. This skill teaches the user to read a quote correctly and to say, in words, what a trade actually exposes them to.

## Start with what the user is looking at

Ask the user to paste or describe the quote exactly as their platform shows it: the pair name, the two prices, and the number of decimals. Platforms differ in how they label things, and some add suffixes to the symbol (such as a letter for an account type). Explain only what is on their screen, not a textbook version that may not match.

## Reading the pair name

- The pair is written BASE/QUOTE, sometimes without the slash (EURUSD).
- The price says how many units of the quote currency buy one unit of the base currency. EUR/USD at 1.0850 means 1 euro = 1.0850 US dollars.
- **Buying the pair** means buying the base and selling the quote. It gains if the base strengthens against the quote.
- **Selling the pair** means selling the base and buying the quote. It gains if the base weakens against the quote.
- Currencies use three-letter codes from the ISO 4217 standard (USD, EUR, JPY, GBP, CHF, AUD, CAD, NZD and many more).

A good check: ask the user to finish the sentence "If I buy USD/JPY, I make money when the ___ gets stronger against the ___." The answer is dollar, then yen.

## Bid, ask and spread

- **Bid** is the price at which the broker will buy from you. You sell at the bid.
- **Ask** (or offer) is the price at which the broker will sell to you. You buy at the ask.
- **Spread** is ask minus bid. A new trade starts with a loss of about the spread.
- On many platforms the chart line shows the bid only. A buy order fills at the ask, which sits above the chart line by the spread. This explains why a buy stop order, or the stop loss on a sell trade, can trigger when the bid line on the chart never reached that price: those orders fill at the ask, which was there. Spread widening at rollover or news makes this more likely.

Worked example (hypothetical): bid 1.08500, ask 1.08512. Spread = 0.00012 = 1.2 pips. Buy and close at once, and the loss is 1.2 pips plus any commission.

## Groups of pairs

These group names are market habit, not official categories, and brokers group them a little differently.

- **Majors:** pairs that include the US dollar and another widely traded currency, such as EUR/USD, USD/JPY, GBP/USD, USD/CHF, AUD/USD, USD/CAD, NZD/USD. Usually the tightest spreads.
- **Crosses or minors:** pairs of two widely traded currencies without the US dollar, such as EUR/GBP, EUR/JPY, GBP/JPY, AUD/NZD. Spreads are often a little wider.
- **Exotics:** a major currency against the currency of a smaller or emerging economy. Spreads and swaps are usually much wider, liquidity can vanish around local events, and some currencies have capital controls. Tell a beginner to learn on majors first and to read the broker's details before touching an exotic.

## Seeing the hidden exposure

Write each open or planned trade as two legs. Then total each currency.

| Trade | Leg 1 | Leg 2 |
| --- | --- | --- |
| Buy EUR/USD | +EUR | -USD |
| Buy GBP/USD | +GBP | -USD |
| Sell USD/CHF | -USD | +CHF |

All three are short US dollars. If the dollar strengthens broadly, all three can lose together. That is the reason pairs that share a currency often move together or opposite. Correlation between pairs changes over time, so do not quote fixed correlation numbers; if the user wants them, compute them from recent price data they provide and say the window used.

## Inverse quotes and cross rates

- Inverting a pair: if EUR/USD is 1.0850, then USD/EUR is 1 / 1.0850 = 0.9217. Platforms usually list only one direction.
- A cross rate comes from two dollar pairs: EUR/JPY is about EUR/USD x USD/JPY. With EUR/USD 1.0850 and USD/JPY 150.00 (hypothetical), EUR/JPY is about 162.75. Real quotes differ slightly because each pair has its own spread.

## Teaching checks

After explaining, ask the user to answer these in their own words. Correct gently where they slip.

1. What do you own and what do you owe if you sell AUD/USD?
2. Which price do you get when you close a buy trade?
3. Your three trades are long EUR/USD, long GBP/USD and long AUD/USD. What single event would hurt all of them?
4. Why might an exotic pair cost more to trade than a major?

## What this skill does not do

It does not say which pair to trade or which way. It explains what a quote and a trade mean so the user can make their own choices with clear eyes.
