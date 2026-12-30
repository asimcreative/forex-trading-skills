---
name: news-event-risk-plan
description: Reads the economic calendar for the currencies a trader holds, finds the scheduled events that can move them sharply, such as rate decisions, inflation data and the US jobs report (NFP), and writes rules for before, during and after each one, including weekend gaps and unscheduled shocks. Use when someone asks "should I hold my trade through NFP", "what news affects GBP", "how to trade forex around interest rate decisions", "why did my stop slip on news", "forex economic calendar", or wants a news rule for their plan.
license: MIT
---

# Trading Forex Around News and the Economic Calendar

Scheduled economic releases and central bank decisions can move a currency more in one minute than in the rest of the day. Spreads widen, liquidity thins, and stop orders can fill far from their price. The goal of this skill is not to predict the news. It is to know when it is coming and to decide in advance what the trader will do, so the decision is not made in the moment.

## Questions for the user

- Which pairs are open now, and which do they plan to trade this week?
- Which calendar do they use? Any reputable economic calendar works; ask them to set it to their own time zone and to filter by the currencies they trade.
- Do they trade the news on purpose, avoid it, or have no rule yet?
- How long do they usually hold trades: minutes, hours or days?

## Which events tend to matter

Calendars rate events by expected impact, and ratings differ by provider. As a broad guide, the events that most often move a currency sharply are:

- Central bank interest rate decisions, their statements and press conferences, and minutes of their meetings.
- Inflation data (consumer prices).
- Employment data. In the United States the monthly jobs report is usually released on the first Friday of the month, but the calendar is the source for each date.
- Gross domestic product, retail sales and business surveys for the larger economies.
- Speeches by central bank heads.
- Elections, budgets and referendums, which may be scheduled but whose outcome timing is not.

A release moves price mostly by how far it differs from what the market expected, not by whether the number is "good". Calendars show a forecast or consensus; the surprise is the gap. Tell the user this even though the agent cannot tell which way a surprise will go.

## Unscheduled risk

Some shocks have no time slot: a surprise central bank move, a political crisis, a natural disaster, an intervention by a government in its own currency. Weekends add gap risk, because the market is closed while news keeps coming. A plan cannot list these events, but it can limit their damage by keeping position size within the risk rule and total exposure modest.

## Rule options to choose from

Offer these and let the user choose. Each has a cost.

| Rule | What it protects | What it costs |
| --- | --- | --- |
| No new trades from X minutes before to Y minutes after a high-impact event on a currency in the pair | Entry at a bad spread or into a spike | Misses some moves |
| Close or reduce open trades in the affected pair before the event | Gap and slippage on the open trade | Closes trades that may have worked, adds costs |
| Hold through, with the stop sized for a wider move and size cut so the money at risk stays the same | Keeps the trade idea | Smaller position, slippage can still exceed the stop |
| Move the stop to entry before the event | Limits loss on paper | Slippage can still cause a loss; may be stopped out by noise |
| Trade the release on purpose with pending orders | Captures the move | Highest slippage and spread risk; pending orders can both trigger |

For beginners, a no-new-trades window and a rule to reduce size before high-impact events in their pairs is the easiest to keep. The exact minutes are the user's choice and should be tested in their own records.

## Weekly routine

1. On the last trading day of the week or before the week starts, open the calendar for the next week, filtered to the user's currencies, in their time zone.
2. List each high-impact event with day, time and the pairs it affects.
3. Mark them on the session timetable if the user has one.
4. Write next to each event what the plan rule says to do.
5. Each morning, check for added or moved events and for central bank speakers.
6. On a release day, check the broker's notices for margin changes.

Template:

```text
Week of: ____   Time zone: ____
Day | Time | Currency | Event | Pairs affected | My rule | Done?
```

## After the event

- Do not chase the first spike. Spreads are often still wide and the first move can reverse.
- If a trade was stopped with slippage, record the requested and filled price in the journal. Over time this shows whether the news rule is worth its cost.
- Review once a month: did trades opened near news do better or worse than the rest? Let the user's own data shape the rule.

## Boundaries

The agent can read a calendar the user shares, list events and draft rules. It does not forecast the result of a release, does not say whether to buy or sell into it, and does not place, close or move orders. Calendars can contain errors and times change, so the user should check the calendar again on the day.
