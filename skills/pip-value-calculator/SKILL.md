---
name: pip-value-calculator
description: Works out what one pip is worth in the trader's own account currency for any forex pair and lot size, including yen pairs, cross pairs, pipettes (fractional pips) and broker contract sizes, and converts pips to money and back. Use when someone asks "how much is a pip worth", "pip value for 0.1 lot GBP/JPY", "forex pip calculator", "what is a pipette", "how many pips is this move", or needs to turn a move in pips into money before sizing a trade.
license: MIT
---

# Forex Pip Value Calculator

A pip is a unit of price movement. Its money value depends on three things: the pair, the trade size and the account currency. Traders who mix these up get a loss that is ten times what they expected. This skill turns pips into money and money into pips, shows the working, and flags the places where brokers differ.

## Facts to confirm before any arithmetic

- **The pair, written as BASE/QUOTE.** In EUR/USD the euro is the base and the US dollar is the quote. A price of 1.0850 means one euro costs 1.0850 dollars. Pip values are always first found in the quote currency.
- **The pip size of that pair.** For most pairs one pip is 0.0001. For pairs quoted in Japanese yen it is 0.01. Some brokers list other conventions for exotic pairs or for metals; ask the user to check the instrument details in their platform.
- **Fractional pips.** Many platforms show one more digit than the pip, often called a pipette or point. On a five-digit EUR/USD quote of 1.08503, the last digit is a tenth of a pip. A platform that says "point" may mean a pipette, not a pip. This is the most common source of a tenfold error.
- **Units per lot.** A common convention is 100,000 units of the base currency for a standard lot, 10,000 for a mini lot and 1,000 for a micro lot. Brokers can differ, and cent accounts change the meaning again. Read the contract size from the broker's instrument page.
- **The account currency.** The pip value must end up in the currency the account is held in.

## The core calculation

```text
pip_value_in_quote   = pip_size x units
pip_value_in_account = pip_value_in_quote converted to the account currency
```

How to convert depends on where the account currency sits:

1. **Account currency is the quote currency** (USD account trading EUR/USD). No conversion. Pip value in quote is already in account currency.
2. **Account currency is the base currency** (USD account trading USD/JPY). Divide the quote-currency value by the current pair price.
3. **Account currency is neither** (USD account trading EUR/GBP). Convert the quote currency (GBP) to the account currency using the rate between them (GBP/USD), multiplying or dividing depending on how that pair is quoted.

Use the current rate for the conversion, and say that pip value in a non-quote account currency moves a little as that rate moves.

## Worked examples

All prices and sizes below are hypothetical and only show the method.

**EUR/USD, USD account, 1 standard lot.** 0.0001 x 100,000 = 10 USD per pip. A 0.10 lot (10,000 units) is 1 USD per pip. A 0.01 lot is 0.10 USD per pip.

**USD/JPY at 150.00, USD account, 0.50 lot.** Units 50,000. Pip in yen = 0.01 x 50,000 = 500 JPY. In USD = 500 / 150.00 = 3.33 USD per pip.

**EUR/GBP, USD account, 0.20 lot, GBP/USD at 1.2700.** Units 20,000. Pip in GBP = 0.0001 x 20,000 = 2 GBP. In USD = 2 x 1.2700 = 2.54 USD per pip.

**GBP/JPY, account in EUR, 0.05 lot, EUR/JPY at 162.00.** Units 5,000. Pip in yen = 0.01 x 5,000 = 50 JPY. In EUR = 50 / 162.00 = 0.31 EUR per pip.

**Account in a currency the broker quotes poorly** (for example a local currency with no direct pair). Ask which conversion rate the broker itself uses for profit and loss. It may convert through USD and add a fee. Use their method, not a bank rate.

## Going the other way: money to pips

Traders often know the money they will risk and want the stop distance or the size. Two clean forms:

```text
pips_from_money = money / pip_value_in_account
pip_value_per_unit = pip_size converted to account currency (for 1 unit)
units_for_money = money / (pips x pip_value_per_unit)
```

If the user wants the size, hand over to a position sizing method and round the size down to the broker's step, never up.

## Counting pips between two prices

- Pips = price difference / pip size. From 1.0850 to 1.0812 is 0.0038, which is 38 pips.
- On yen pairs, from 150.20 to 149.65 is 0.55, which is 55 pips.
- If the platform shows five or three decimals, keep the extra digit and report it as tenths: 38.4 pips, not 384.
- For pairs where the pip convention is unclear, show the raw price difference as well as the pip count, so the user can check against their platform.

## Errors to catch before answering

- The user says "point" and the platform uses points as pipettes. Ask which one they mean.
- The user quotes a lot size from a different broker or a cent account. Confirm units per lot.
- The user is on a metal, index or crypto CFD and calls the move "pips". These products have their own tick sizes and contract sizes. Do not apply currency pip rules to them; read the contract specification.
- The account currency changed after a deposit, or the user has several accounts. Ask which account the trade is in.
- A very large or very small result. Sanity check: for a USD account trading a USD-quoted major, one standard lot is 10 USD per pip. If an answer for a similar trade is far from that scale, recheck the units.

## How to give the answer

State the pip size used, the units, the pip value in quote currency, the conversion rate and its source, and the pip value in account currency. Then give the value for one micro lot as a reference so the user can scale it. Remind them that the platform's own profit and loss display is the final word, and that rates move, so the value shown is for the price at the time of asking.
