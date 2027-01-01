# Forex Trading Skills: 17 agent skills for forex trading: pip value, lot size and margin calculators, session times, spreads, swap, news risk and a written trading plan

**Forex Trading Skills is a free, open-source collection of 17 agent skills for forex trading, from pip value and lot size calculation to margin, swap, spreads, trading session times, news risk, broker checks, a written trading plan and a trade journal. Each skill is a SKILL.md file that teaches an AI agent one forex job, shows the arithmetic, uses your own broker's figures and leaves every order to you. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/forex-trading-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/forex-trading-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/forex-trading-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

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
| [currency-exposure-check](skills/currency-exposure-check/SKILL.md) | Splits every open and planned forex trade into its two currency legs, nets the exposure per currency in the account currency, and shows when several trades are really one large bet on the US dollar or another currency, with the total risk at the stops compared against the trader's limit. |
| [currency-pair-reader](skills/currency-pair-reader/SKILL.md) | Explains a forex currency pair quote in plain words, covering base and quote currency, bid and ask price, the spread, what buying or selling a pair means, majors, minors (crosses) and exotics, inverse quotes and cross rates. |
| [demo-to-live-plan](skills/demo-to-live-plan/SKILL.md) | Plans a forex demo account practice period with written criteria for moving to a small live account, then the first live weeks at reduced size with a stop rule, and explains why demo and live fills differ. |
| [forex-broker-due-diligence](skills/forex-broker-due-diligence/SKILL.md) | Checks whether a forex broker is regulated and safe before a deposit, covering the licence on the regulator's own register, the exact legal entity, client money segregation, negative balance protection, costs, withdrawals, local law and clone firm warning signs. |
| [forex-lot-size-calculator](skills/forex-lot-size-calculator/SKILL.md) | Calculates forex lot size (position size) from a risk amount or percent and a stop loss in pips, with pip value, spread, commission, broker lot steps and account currency handled, and rounds down so the risk rule holds. |
| [forex-pair-selection](skills/forex-pair-selection/SKILL.md) | Helps a trader choose a short list of forex pairs that fit their trading hours, account size, costs, method and tolerance for volatility, using spreads and ATR measured on their own platform rather than reputation. |
| [forex-pre-trade-check](skills/forex-pre-trade-check/SKILL.md) | Runs a yes or no forex pre-trade checklist on one trade just before the order is sent, covering plan match, pair and session, news window, spread now, stop and lot size, total exposure, swap, margin and the trader's own state, and gives go, wait or no-go against the trader's own rules. |
| [forex-stop-placement](skills/forex-stop-placement/SKILL.md) | Sets a forex stop loss where the trade idea is proven wrong, then adjusts it for the spread, ATR, round numbers, session swings and news, and checks the stop distance in pips still fits the risk rule. |
| [forex-trade-journal](skills/forex-trade-journal/SKILL.md) | Sets up a forex trading journal with the fields that matter for currency trading (pair, session, spread, slippage, swap, pips, R multiple, rule followed), fills it from a platform export, and runs a weekly review that shows which pairs, sessions and habits make or lose money. |
| [forex-trading-plan](skills/forex-trading-plan/SKILL.md) | Interviews a forex trader and writes a short, testable forex trading plan covering pairs, sessions, setups, entries, stops, targets, risk per trade, total exposure, news rules, swap, daily loss limits and a review routine, using a fill-in template. |
| [margin-requirement-check](skills/margin-requirement-check/SKILL.md) | Calculates forex margin requirement, free margin, margin level and the loss at which a broker would issue a margin call or stop out a position, and shows how much of the account a normal move can take. |
| [news-event-risk-plan](skills/news-event-risk-plan/SKILL.md) | Reads the economic calendar for the currencies a trader holds, finds the scheduled events that can move them sharply, such as rate decisions, inflation data and the US jobs report (NFP), and writes rules for before, during and after each one, including weekend gaps and unscheduled shocks. |
| [pip-value-calculator](skills/pip-value-calculator/SKILL.md) | Works out what one pip is worth in the trader's own account currency for any forex pair and lot size, including yen pairs, cross pairs, pipettes (fractional pips) and broker contract sizes, and converts pips to money and back. |
| [signal-and-robot-offer-check](skills/signal-and-robot-offer-check/SKILL.md) | Reviews a paid or free forex signal group, trading robot (EA), copy trading leader, course or account manager offer for proof, hidden risk such as martingale or grid methods, and scam patterns, and lists the questions to ask before paying or linking an account. |
| [spread-and-commission-check](skills/spread-and-commission-check/SKILL.md) | Measures the real cost of a forex trade in pips and money from spread, commission, slippage and conversion fees, compares raw spread and standard accounts fairly, and shows how much of a small target the costs eat. |
| [swap-and-rollover-check](skills/swap-and-rollover-check/SKILL.md) | Explains and calculates the overnight swap or rollover fee on a forex position, including the triple swap day, positive and negative swap, swap-free account terms and how swap changes a multi-day trade. |
| [trading-session-planner](skills/trading-session-planner/SKILL.md) | Maps the Sydney, Tokyo, London and New York forex trading sessions onto the trader's own time zone, handles daylight saving shifts, marks overlaps, the daily rollover and thin hours, and builds a weekly trading timetable that fits their life. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| How much is one pip worth on GBP/JPY in my account? | [pip-value-calculator](skills/pip-value-calculator/SKILL.md) |
| What lot size should I use for 1% risk with a 30 pip stop? | [forex-lot-size-calculator](skills/forex-lot-size-calculator/SKILL.md) |
| What time does the London session open where I live? | [trading-session-planner](skills/trading-session-planner/SKILL.md) |
| Is this forex broker regulated, or could it be a scam? | [forex-broker-due-diligence](skills/forex-broker-due-diligence/SKILL.md) |
| I keep breaking my rules and want a written trading plan | [forex-trading-plan](skills/forex-trading-plan/SKILL.md) |
| Someone on social media offers to trade my account for a fixed monthly return | [signal-and-robot-offer-check](skills/signal-and-robot-offer-check/SKILL.md) |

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

A pip is the standard unit of price movement for a currency pair: 0.0001 for most pairs and 0.01 for pairs quoted in Japanese yen. Many platforms show one more digit, a tenth of a pip often called a pipette or point, so check which one your platform means before you count pips.

### How do I calculate lot size in forex?

Divide the money you accept losing at the stop by the stop distance in pips times the pip value of one lot, with spread and commission added, then round down to your broker's lot step. For example, risking 30 USD with a 40 pip stop on EUR/USD in a USD account (10 USD per pip for a 100,000 unit lot) gives 30 / 400 = 0.075, so 0.07 lot before costs.

### What time does the forex market open?

Spot forex trades around the clock on weekdays, from Monday morning in Sydney (Sunday evening in Europe and the Americas) to the Friday close in New York. Sessions have no official bell and daylight saving moves them, so convert from each city's local time for the actual date and check your broker's own trading hours.

### What is swap or rollover in forex?

Swap is the overnight financing a broker credits or charges when a position is held past its daily rollover. It reflects the interest rate gap between the two currencies plus the broker's markup, many brokers charge three nights on one weekday, and rates change often, so read them in your platform's instrument details.

### What is margin in forex and what does 1:500 mean?

Margin is the deposit a broker holds while a position is open, and 1:500 means that deposit is 1/500 (0.2%) of the position value. Margin is not your risk: a small deposit can control a large position, so check the loss at your stop and the stop-out level, and check the limits your regulator sets for retail clients.

### How do I check if a forex broker is regulated?

Find the legal entity name in your account agreement, then search for that entity and its licence number on the regulator's own website, reached without links from the broker. Check that the web addresses and phone numbers on the register match the ones you use, and read the regulator's warning list for clone firms. Rules on retail forex differ by country, so start with your own national regulator.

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
