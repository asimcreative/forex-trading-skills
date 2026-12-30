---
name: trading-session-planner
description: Maps the Sydney, Tokyo, London and New York forex trading sessions onto the trader's own time zone, handles daylight saving shifts, marks overlaps, the daily rollover and thin hours, and builds a weekly trading timetable that fits their life. Use when someone asks "what time does the London session open in my time zone", "forex market hours", "best time to trade EUR/USD", "when is the forex market open", "London New York overlap", or wants a trading schedule.
license: MIT
---

# Forex Trading Sessions in Your Time Zone

The spot currency market trades around the clock on weekdays, but it is not equally active all day. Activity follows the business hours of the big financial centres. A trader who knows when their pairs are busy and when they are thin can pick hours that suit their method, and avoid sitting up at night for a market that will not move. This skill builds that timetable in the user's own clock.

## What to ask

- The user's city or time zone. Do not guess from language or name.
- The pairs they trade or want to trade.
- Their style: short-term trades watched on screen, trades held for days, or both.
- The hours they are actually free on weekdays, after work, family and sleep.
- Their broker's server time zone, since the platform's candles and daily close follow it.

## Session hours, honestly stated

There is no official opening bell in spot forex. Sessions are rough working hours of each centre, and sources draw the lines differently. Use these as approximate local times and say so:

| Session | Rough local hours | Currencies most active |
| --- | --- | --- |
| Sydney | early morning to mid afternoon, Sydney time | AUD, NZD |
| Tokyo | about 9:00 to 18:00, Tokyo time | JPY, AUD, NZD |
| London | about 8:00 to 17:00, London time | EUR, GBP, CHF, and most pairs |
| New York | about 8:00 to 17:00, New York time | USD, CAD, and most pairs |

The week usually starts with the Sydney session on Monday morning in Sydney, which is Sunday evening in Europe and the Americas, and ends with the close of New York trading on Friday. Ask the user to confirm the exact open and close for their broker, which may also pause briefly at the daily rollover.

## Daylight saving: the trap that moves sessions by an hour

- The United States, the United Kingdom and the European Union all use daylight saving time but switch on different dates. For a few weeks each spring and autumn, the gap between London and New York is one hour different from usual.
- Australia is in the southern hemisphere, so its clocks move the opposite way, and not every Australian state uses daylight saving.
- Japan does not currently use daylight saving.
- The user's own country may or may not change clocks.

Never hardcode a fixed offset. Convert each session from its local city time to the user's zone for the actual date, using a time zone database (for example a language's standard time zone library) or a reliable world clock. Rebuild the timetable after each clock change and tell the user to set a reminder for those dates.

## Build the timetable

1. Convert each session's rough local hours to the user's time zone for the current week.
2. Mark the London and New York overlap. It is often the most active window for USD and EUR pairs.
3. Mark the Tokyo and London handover for JPY crosses.
4. Mark the daily rollover, which many brokers set around 17:00 New York time. Spreads often widen for some minutes around it, and swap is charged at that point. Confirm the broker's time.
5. Mark thin periods: the gap after New York closes and before Tokyo is busy, the Friday afternoon wind-down, and local holidays in the main centres.
6. Lay the user's free hours over the result. The tradeable hours are where their free time meets activity in their pairs.

Present it as a simple weekly table in the user's time, with one row per day and columns for each window. Mark the scheduled high-impact news times on top of it, using an economic calendar the user trusts.

## Example

Hypothetical user in a time zone 5 hours ahead of UTC, in a winter week when London is on UTC and New York is 5 hours behind UTC, trading EUR/USD after a day job ending at 17:00 local time:

- London about 8:00 to 17:00 London time = 13:00 to 22:00 local.
- New York about 8:00 to 17:00 New York time = 18:00 to 03:00 local.
- Overlap = 18:00 to 22:00 local. That window fits the user's evening.
- After the clocks change in spring, every one of these numbers can move. Recompute.

## Matching style to hours

- A trader who needs movement to reach a target in hours should focus on the active windows for their pairs.
- A trader who holds for days cares less about the hour of entry, but should avoid opening trades in thin hours when the spread is wide, and should know when swap is charged.
- Range-style methods sometimes work differently in quiet hours. Ask the user to test their method by session in their own records, rather than trusting a general rule.
- Sleep and health matter. A plan that requires trading at 03:00 most nights will be broken. Say this to the user plainly.

## Checks before handing over

- Every time is in the user's zone and labelled with the date range it is valid for.
- The broker's server time is noted, so the user can match it to their platform's candles.
- Holidays in the main centres for the coming weeks are listed or the user is told where to look.
- The timetable says "approximate" for session edges and points to the broker for exact trading hours.
