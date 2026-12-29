# Forex Trading Skills: 17 agent skills for forex traders who want correct pip math, sized trades, a session timetable and written rules

**Forex Trading Skills is a free, open-source collection of 17 agent skills for learning and practising currency trading with clear rules and honest numbers. Each skill is a SKILL.md file that teaches an AI agent one forex job, such as pip value, lot sizing, session times, spread and swap costs, news risk or a written trading plan. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/forex-trading-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/forex-trading-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/forex-trading-skills/)**

> **Note:** These skills are for education and practice. They are not financial advice, they do not say what to buy or sell, and no method removes the risk of losing money. Trading on margin can lose money quickly. Forex rules differ by country, so check your regulator and a licensed adviser.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/forex-trading-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/forex-trading-skills --skill pip-value-calculator
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/forex-trading-skills
/plugin install forex-trading-skills@forex-trading-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 17 skills

| Skill | What it does |
| --- | --- |
| [currency-exposure-check](skills/currency-exposure-check/SKILL.md) | Breaks every open and planned forex trade into its two currency legs, nets the exposure per currency in the account currency, and shows when several trades are really one large bet, with a total-risk figure to compare against the trader's limit. |
| [currency-pair-reader](skills/currency-pair-reader/SKILL.md) | Explains a currency pair quote in plain words, covering base and quote, bid and ask, what buying or selling the pair means for each currency, majors, crosses and exotics, and why some pairs move together. |
| [demo-to-live-plan](skills/demo-to-live-plan/SKILL.md) | Designs a structured demo practice period for a forex method, sets written criteria for moving to a small live account, and plans the first live weeks with reduced size and a stop rule, covering the real differences between demo and live fills. |
| [forex-broker-due-diligence](skills/forex-broker-due-diligence/SKILL.md) | Walks a trader through checking a forex broker before depositing, covering a licence verified on the regulator's own register, the exact legal entity, client money rules, negative balance protection, costs, execution, withdrawals, local law and warning signs of clone firms. |
| [forex-lot-size-calculator](skills/forex-lot-size-calculator/SKILL.md) | Turns a risk amount and a stop distance in pips into a lot size for a currency pair, with the spread, commission, broker lot steps and account currency handled, and the answer rounded down so the risk rule holds. |
| [forex-pair-selection](skills/forex-pair-selection/SKILL.md) | Helps a trader choose a short list of currency pairs that fit their trading hours, account size, costs, method and tolerance for movement, using measured spreads and ranges from their own platform rather than reputation. |
| [forex-pre-trade-check](skills/forex-pre-trade-check/SKILL.md) | Runs a short yes or no check on one forex trade just before the order is sent, covering plan match, pair and session, news window, spread now, stop and size, total exposure, swap, margin and the trader's own state. |
| [forex-stop-placement](skills/forex-stop-placement/SKILL.md) | Places a forex stop where the trade idea is proven wrong, then adjusts it for the spread, the pair's normal range, round numbers, session swings and news, and checks the stop distance still fits the risk rule. |
| [forex-trade-journal](skills/forex-trade-journal/SKILL.md) | Sets up a forex trade journal with the fields that matter for currency trading (pair, session, spread, slippage, swap, pips, R multiple, rule followed) and runs a weekly review that finds which pairs, sessions and habits make or lose money. |
| [forex-trading-plan](skills/forex-trading-plan/SKILL.md) | Interviews a forex trader and writes a short, testable trading plan covering pairs, sessions, setups, entries, stops, targets, risk per trade, total exposure, news rules, swap, daily stop rules and a review routine, using a fill-in template. |
| [margin-requirement-check](skills/margin-requirement-check/SKILL.md) | Calculates required margin, free margin, margin level and the price at which a broker would issue a margin call or force-close a forex position, and shows how much of the account a normal move can take. |
| [news-event-risk-plan](skills/news-event-risk-plan/SKILL.md) | Reads the economic calendar for the currencies a trader holds, finds the scheduled events that can move them sharply, and writes clear rules for what to do before, during and after each one, including weekends and unscheduled shocks. |
| [pip-value-calculator](skills/pip-value-calculator/SKILL.md) | Works out what one pip is worth in the trader's own account currency for any currency pair and trade size, including yen pairs, cross pairs, fractional pips and lots of different sizes. |
| [signal-and-robot-offer-check](skills/signal-and-robot-offer-check/SKILL.md) | Reviews a paid or free forex signal group, trading robot, copy trading leader, course or account manager offer for evidence, hidden risk and scam patterns, and lists the questions to ask before paying or linking an account. |
| [spread-and-commission-check](skills/spread-and-commission-check/SKILL.md) | Measures the real cost of a forex trade in pips and money from the spread, commission, slippage and conversion fees, compares account types fairly, and shows how much of a small target the costs eat. |
| [swap-and-rollover-check](skills/swap-and-rollover-check/SKILL.md) | Explains and calculates the overnight swap or rollover charge on a forex position, including the day many brokers charge several nights at once, swap-free account terms and how swap changes a multi-day trade. |
| [trading-session-planner](skills/trading-session-planner/SKILL.md) | Maps the Sydney, Tokyo, London and New York forex sessions onto the trader's own time zone, handles daylight saving shifts, marks overlaps, the daily rollover and thin hours, and builds a weekly trading schedule that fits their life. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| I do not know how much one pip is worth on GBP/JPY in my account | [pip-value-calculator](skills/pip-value-calculator/SKILL.md) |
| What lot size should I use for 1% risk with a 30 pip stop? | [forex-lot-size-calculator](skills/forex-lot-size-calculator/SKILL.md) |
| What time does the London session open where I live? | [trading-session-planner](skills/trading-session-planner/SKILL.md) |
| Should I hold my trade through the jobs report on Friday? | [news-event-risk-plan](skills/news-event-risk-plan/SKILL.md) |
| I keep breaking my rules and want a written plan | [forex-trading-plan](skills/forex-trading-plan/SKILL.md) |
| Someone on social media offers to trade my account for a monthly return | [signal-and-robot-offer-check](skills/signal-and-robot-offer-check/SKILL.md) |

## Who it is for

For beginners who want to understand what a currency quote, a pip and a lot really mean before risking money, and for part-time traders who want their agent to check the arithmetic, map sessions to their own time zone, measure costs and hold them to their own written plan. Every skill uses the trader's own broker figures and rules, explains the risk plainly and leaves every order and deposit to the trader.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the pip-value-calculator skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is a pip in forex?

A pip is a standard unit of price movement for a currency pair. For most pairs it is 0.0001, and for pairs quoted in Japanese yen it is 0.01. Many platforms show one more digit, a tenth of a pip, so check which one your platform calls a point.

### How much is a standard lot in forex?

By common convention a standard lot is 100,000 units of the base currency, a mini lot 10,000 and a micro lot 1,000. Brokers can differ, so read the contract size on your broker's instrument page before sizing a trade.

### How do I calculate lot size from my risk?

Decide the money you accept losing at the stop, then divide it by the stop distance in pips times the pip value of one lot, including costs. Round the result down to your broker's lot step so the risk rule still holds.

### What is swap or rollover in forex?

Swap is the overnight financing a broker credits or charges when a position is held past its daily rollover. It reflects the interest rate gap between the two currencies plus the broker's markup, and rates change often, so read them in your platform's instrument details.

### Is margin the same as risk?

No. Margin is the deposit the broker holds while a position is open, and risk is what you lose if your stop is hit. A small margin can control a large position, so check the loss at your stop and the stop-out level, not only the margin.

### Is forex trading legal everywhere?

No. Rules on retail forex trading, offshore brokers and sending money abroad differ by country. Check your national financial regulator and central bank rules, and ask a licensed adviser if you are unsure.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/forex-trading-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
