# Introduction

Welcome to TradeMire Rapid Hunter.

This page is for everyone who is about to read the rest of this manual. By the end of it you should know what Rapid Hunter is, what problem it solves, and what to read next.

## What is Rapid Hunter

Rapid Hunter is a **high-speed trading strategy** that runs on a crypto exchange and competes simultaneously across many markets — without you writing any code. You describe how the strategy should behave in a single JSON file called a **profile**, and the strategy interprets that profile each time it runs.

A profile tells Rapid Hunter four things:

1. **Where to look** — which crypto assets you want to trade, fixed by name or selected dynamically by price, volume, and spread.
2. **What to measure** — the live data points (last price, orderbook depth, your own balances, time-of-day, anything else) the strategy should track for each asset.
3. **How to decide** — the conditions you want to check on those measurements, and what action to take in each case (place orders, cancel orders, pause, skip).
4. **How aggressively to act** — budget per asset, order density, competition speed, and how to back off when the exchange has errors.

Each pass over the assets is called a [round](140-glossary.md#round). In a round, the strategy scans every asset of interest, evaluates your conditions, and acts. Rounds repeat continuously.

## The problem it solves

Manually placing orders in dozens of markets is impossible at exchange speed. Writing a custom bot per strategy means months of work and ongoing maintenance. Rapid Hunter sits in between: it is a generic execution engine fast enough to compete in real markets, controlled by a profile you can edit in any text editor. Switching between strategies — momentum, mean-reversion, grid, DCA — is a profile change, not a code change.

## Who it is for

You will get the most out of Rapid Hunter if:

- You have a clear idea of how you want to trade and want to express it without writing code.
- You are comfortable editing JSON and reading parameter reference material.
- You want to operate across many assets concurrently at high speed.

You will find it less suitable if you want one-click "set and forget" templates with no configuration, or if your strategy needs custom Python/JavaScript logic that does not fit the profile's metric/limit/action/state primitives.

## A 30-second tour

A working session looks like this:

1. You write a profile in JSON.
2. You start Rapid Hunter pointing at that profile. Rapid Hunter does not talk to the exchange directly — it goes through **Vault**, the TradeMire service that stores your exchange API key and brokers every exchange request on the strategy's behalf.
3. The strategy reads the profile, then begins running rounds.
4. In each round it scans the assets you specified, computes the metrics you defined, evaluates the state machine you described, and submits or cancels orders accordingly (via Vault).
5. The console prints what happened. Reporting (if enabled) ships metric values out to the **TradeMire platform** for plotting, alerting, and downstream analytics.

If `fakeMode` is on, nothing that would change your account is sent: no orders, and no transfers, loans, position changes, contract calls or swaps either. Rapid Hunter still does all the work, so you can dry-run a new profile without touching real money.

## Where to go next

- **[Core Concepts](008-core-concepts.md)** — the mental model: orderbook, sides, the round loop, the profile pipeline, state machines, temporal windows, and budget cascade. Read this before the reference.
- **[General Overview](010-overview.md)** — a one-page tour of every top-level parameter group, with links into the detailed reference sections.
- **[Glossary](140-glossary.md)** — alphabetical lookup of every term used in this manual.

Once you have read Core Concepts, the rest of the manual (sections 020 through 130) is reference material. You can read it top-to-bottom or jump to whichever section you need.
