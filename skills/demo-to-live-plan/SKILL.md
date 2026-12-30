---
name: demo-to-live-plan
description: Plans a forex demo account practice period with written criteria for moving to a small live account, then the first live weeks at reduced size with a stop rule, and explains why demo and live fills differ. Use when someone asks "how long should I demo trade forex", "when am I ready for a live account", "profitable on demo but losing live", "how much money do I need to start forex", "switch from demo to a real account", or wants a step-by-step path from practice to real money.
license: MIT
---

# Forex Demo to Live Account Plan

A demo account is a place to learn the platform and to test whether the trader can follow their own rules. It is not proof that a method makes money, because demo fills, spreads and emotions differ from live ones. This skill turns "practise for a while" into a plan with stages, numbers the user chooses, and exit gates that are checked against the journal rather than against a feeling of readiness.

## Before the plan

Ask:

- Does the user have a written trading plan? If not, write one first (see the `forex-trading-plan` skill). Practising without rules only practises clicking.
- What account size do they intend to go live with, and is that money they can afford to lose in full? If not, the plan stops at the demo stage until it is.
- How many hours a week can they practise, and in which sessions?
- Will the demo be at the same broker and account type they intend to use live? It should be, so costs and platform match.

## Stage 1: platform skills

Goal: no order-entry mistakes. Practise until each of these can be done calmly and checked:

- Place market, limit and stop orders with a stop and target attached.
- Read the size in lots and units, and the risk shown before sending.
- Modify and close a trade, partly and fully.
- Find the swap, margin and contract details for a pair.
- Find the trade history and export it.

## Stage 2: rule practice on demo

- Set the demo balance to the amount they will trade live, not a large default figure. Size every trade with the live risk rule.
- Trade only the plan's pairs, sessions and setups.
- Journal every trade, including the followed_plan field.
- Decide the length of this stage by a number of trades, not by days. The user chooses it; a small sample can mislead in either direction, so a larger number gives more to learn from.

Exit gate, all written in advance by the user, for example:

```text
At least ___ trades recorded
Plan followed on at least ___ % of trades
No single loss larger than ___ R
Average R per trade after costs: ___ (or: I know what it is and why)
```

Passing the gate means "ready to test live at small size", not "ready to make money".

## Why live feels different

Tell the user what to expect so it does not come as a shock:

- Demo fills may be cleaner than live fills. Live orders can slip, especially on news and in thin hours.
- Spreads on demo may not match live at every moment.
- Real money changes behaviour. Traders who followed rules on demo often close winners early and hold losers longer when the money is real.
- Withdrawals, deposits and taxes are real. Rules on tax for trading profits differ by country; tell them to check with a qualified local adviser.

## Stage 3: small live

- Start with the smallest size the broker allows, or a reduced risk per trade, for a set number of trades. The user writes the numbers.
- Keep the same journal and compare live results with demo results trade for trade: spread, slippage, plan adherence.
- Write a stop rule for this stage, such as a maximum total loss after which they return to demo and review. Agree it now, while calm.
- Increase size only after a review, in small steps, never during a losing run and never to "win it back".

## Signs to go back a stage

- Plan adherence drops well below the demo level.
- Losses beyond -1R appear because stops were moved or missing.
- The user trades outside their hours or pairs.
- They feel the need to recover losses quickly.

Going back is part of the plan, not a failure. Say so.

## The agent's role

The agent writes the stages and gates with the user, reviews journal data at each gate, and reports the numbers plainly. It does not open accounts, deposit money or place trades, and it does not declare the user "ready". The gates decide, and the user signs off on each step.
