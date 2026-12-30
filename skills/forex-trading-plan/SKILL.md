---
name: forex-trading-plan
description: Interviews a forex trader and writes a short, testable forex trading plan covering pairs, sessions, setups, entries, stops, targets, risk per trade, total exposure, news rules, swap, daily loss limits and a review routine, using a fill-in template. Use when someone says "help me write a forex trading plan", "forex trading plan template", "I keep breaking my rules", "what should be in a trading plan", "trading plan for EUR/USD in the London session", or wants written rules before trading real money.
license: MIT
---

# Forex Trading Plan Template and Rules

A trading plan is a set of written rules the trader agrees to follow before the market opens, when they are calm. It should be short enough to read before every session and specific enough that someone else could say whether a trade broke it. This skill interviews the user and fills in [the plan template](plan-template.md). The agent writes rules from the user's answers. It does not supply a strategy or say it will make money.

## Interview in this order

Ask a few questions at a time. Write down the answers in the user's own words where possible.

1. **Why and how much.** What is the account size, and is this money they can lose without harm to rent, food, debts or family? If the answer is no, say clearly that trading with that money is not advisable and stop there until they have a safe amount.
2. **Time.** Which hours are they free, in their time zone? (Use the `trading-session-planner` skill if they do not know which sessions those are.)
3. **Pairs.** Which two to four pairs fit those hours and their costs? Fewer pairs, studied well, beat a long watchlist.
4. **Setup.** What exactly must be on the chart before they consider a trade? Ask for a rule that can be checked: timeframe, the pattern or condition, and what makes it invalid.
5. **Entry.** Market order, limit or stop order, and at what point.
6. **Stop.** Where the idea is proven wrong, in price terms. Not a fixed money amount.
7. **Exit.** Target, trailing method or time exit. What they do at the target.
8. **Risk.** Money or percent per trade, maximum total open risk, maximum trades per day.
9. **News.** Which events in their currencies they stay out of, and for how long.
10. **Overnight.** Whether they hold through rollover and weekends, and how swap is counted.
11. **Stop rules for the trader.** A daily and weekly loss at which they stop trading until the next period. A rule for what to do after a run of losses.
12. **Records and review.** Where they journal, and when they review.

## Make each rule testable

Rewrite vague answers until a stranger could check them.

| Vague | Testable |
| --- | --- |
| "Trade with the trend" | "Only buy when the 4-hour close is above the 50-period average and the average is rising" |
| "Small risk" | "Risk 0.5% of equity per trade, rounded down" |
| "Avoid big news" | "No new trades in a pair from 30 minutes before to 30 minutes after a high-impact event on either currency" |
| "Stop when tilted" | "After 3 losses in a row or a 2% day loss, close the platform until tomorrow" |

The numbers in the right column are examples, not recommendations. The user chooses their own.

## Checks before the plan is final

- Can every rule be answered yes or no for a given trade?
- Does the risk rule produce a size that is actually tradeable for their typical stop and account? Run one example through the lot size method.
- Does total open risk include correlated pairs? Long EUR/USD and long GBP/USD count as related.
- Do the trading hours fit sleep, work and family?
- Are there rules for doing nothing? Most good plans spend more words on when not to trade than on when to trade.
- Has the setup been tested on past charts or on a demo account? If not, add a step: test it before live money, and write the minimum number of recorded trades they want first.

## Realism the user should hear

- A plan does not guarantee results. It makes results measurable, so the user can learn what works for them.
- Trading currencies on margin can lose money quickly, and many retail accounts lose. Regulators in several countries require brokers to publish the share of retail accounts that lose; tell the user to read that figure on their broker's site if it is shown.
- Rules about taxes on trading profits and about using offshore brokers differ by country. Tell the user to check with a qualified local adviser.

## Keep the plan alive

- Read it before each session.
- Change it only on the weekend review, never during a trading day.
- Keep a version line at the top with the date of each change and the reason.
- After every 20 to 30 trades, compare results with the plan and ask: which rule was broken most, and what did it cost?

## Output

Fill in the template, keep it to one or two pages, and give it back as plain text the user can print or pin. Mark any rule the user was unsure about as "to test" rather than inventing an answer.
