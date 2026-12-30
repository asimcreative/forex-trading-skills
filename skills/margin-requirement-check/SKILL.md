---
name: margin-requirement-check
description: Calculates forex margin requirement, free margin, margin level and the loss at which a broker would issue a margin call or stop out a position, and shows how much of the account a normal move can take. Use when someone asks "how much margin do I need for 1 lot", "forex margin calculator", "what is margin level", "why was my trade closed automatically", "what is stop out level", "what does 1:500 mean", or is about to open a large position on a small account.
license: MIT
---

# Forex Margin, Margin Level and Stop Out Calculator

Margin is the deposit a broker holds while a position is open. It is not the cost of the trade and it is not the risk. Beginners see that a large position needs only a small deposit and conclude it is safe. The opposite is usually true: the smaller the deposit, the larger the position the account can open, and the faster a normal move can empty it. This skill computes the margin numbers and, more importantly, translates them into "how far can price move before your account is in trouble".

## Gather from the broker, not from memory

- The margin rate or ratio for the pair on the user's account. A ratio of 1:100 means a margin rate of 1%. Rates can differ by pair, by account size and by country, and can be raised before major events or weekends.
- The margin call level and the stop-out level, usually given as a margin level percentage. Each broker sets these.
- Whether the broker closes the largest losing trade first or all trades, at stop out.
- Whether the account has negative balance protection. Rules on this differ by country and by broker.

Limits on how much exposure retail clients may take differ by country and product. Tell the user to check their regulator and their broker. Do not state limits from memory.

## The numbers

```text
position_value   = units x price, converted to account currency
required_margin  = position_value x margin_rate
equity           = balance + floating profit or loss
free_margin      = equity - used_margin
margin_level_%   = equity / used_margin x 100
exposure_multiple = total position value / equity
```

## Worked example

Hypothetical account: balance 1,000 USD. Margin rate 1% on EUR/USD. Margin call at 100% margin level, stop out at 50%. The user wants 1 standard lot at 1.0850.

- Position value: 100,000 x 1.0850 = 108,500 USD.
- Required margin: 108,500 x 1% = 1,085 USD. The trade cannot even be opened with 1,000 USD. Good: the platform protects the user here.

The user tries 0.5 lot instead.

- Position value 54,250 USD, required margin 542.50 USD.
- Pip value 5 USD per pip. Exposure multiple about 54 times equity.
- Margin level hits 100% when equity falls to 542.50, a loss of 457.50, which is about 91 pips.
- Stop out at 50% means equity of 271.25, a loss of 728.75, about 146 pips. (In practice the used margin may change slightly as price moves; treat these as close estimates.)

Compare 91 pips with the pair's own measured range: ask the user for the average daily range (or daily ATR) from their platform, and multiply by the number of days they expect to hold. If a few normal days add up to 91 pips, the account can reach margin call in an ordinary week without any news. Show this to the user in plain words.

## Translate into risk language

Margin numbers only become useful when tied to the stop:

1. Compute the loss at the user's planned stop for the planned size.
2. Compute the price at which stop out would happen.
3. The stop must sit well before the stop-out price. If stop out comes first, the broker will close the trade before the user's plan does, at a worse price.
4. Compute the exposure multiple. Say what a 1% move in the pair would do to the account: exposure multiple x 1% of equity.

If the user sized the trade from a risk rule (see the `forex-lot-size-calculator` skill), margin is usually manageable, but a very tight stop gives a large size, so still compute it. Hypothetical: 1,000 USD account, 10 USD risk, 5 pip stop on EUR/USD gives 0.20 lot, a position of 21,700 USD at 1.0850. At a 3.33% margin rate (1:30) that needs about 723 USD, most of the account. If they sized it from "what the platform lets me open", margin is nearly always the problem.

## Weekends, news and gaps

- Brokers may raise margin rates before weekends, holidays and big scheduled events. A position that was fine on Thursday can be in margin call on Friday with no price move at all. Ask the user to read the broker's notices.
- Price can gap over the weekend. A stop does not guarantee its price, and stop out does not either. Ask whether the account has negative balance protection; if not, a gap can create a debt.

## Margin call is a warning, not a plan

When a margin call happens the user can add funds, close or reduce positions, or wait. Explain each choice and its risk. Adding money to save a losing position is the choice most likely to turn a bad trade into a large loss. The agent must not deposit, close or change anything; it explains, and the user decides.

## Output

For the planned trade: position value, required margin, free margin after opening, the loss and price for margin call and for stop out, the exposure multiple, and a one-line verdict in plain words, such as "a 40 pip move against you takes 20% of the account". Recommend that the user write a maximum exposure multiple into their trading plan.
