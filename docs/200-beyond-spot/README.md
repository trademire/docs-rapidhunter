# Beyond Spot: Multi-Vault, Margin, Futures & On-Chain

> **You can stop at spot.** Everything in sections 1–17 of the [manual](../../README.md) is a complete, self-contained spot-trading reference. This part is **purely additive**: nothing here changes how a spot profile behaves. Read on only when you want to do *more* than buy and sell on a single exchange account.

The core manual treats Rapid Hunter as an engine that places and cancels **orders** on a single spot account. The strategy is actually more general: it converges a handful of **resource families** (orders, cross-account balances, borrowed amounts, futures positions, on-chain holdings, DEX liquidity, money kept in earn, and money lent and staked on chains) toward targets you declare. Spot trading is the simplest of these. This part documents the rest.

## The one new idea: targets and convergence

Spot competition already works this way, even if the core manual does not phrase it so: a competition action computes a *target* order grid and emits only the create/cancel requests needed to reach it. Beyond spot, the **same convergence model** applies to everything:

- You **declare a target** — "hold a 0.5 BTC long at 5× leverage", "keep 1 000 USDT in the spot wallet", "borrow at most 30 % of equity", "maintain 60 % ETH / 40 % USDC on-chain", "run a 20 %-of-portfolio LP position".
- Each round the strategy reads the **live** state, diffs it against the target, and emits **one minimal step** toward it (open/reduce a position, transfer, borrow/repay, send tokens, add/remove liquidity).
- When live already matches target within its **tolerance**, the diff is empty and **nothing happens** — no request, no fee.

So most new actions are **idempotent convergence steps**, not one-shot events. The only genuinely event-shaped verbs are the three on-chain `*Immediate` ones (external transfer, pre-signed broadcast, swap), where idempotency is your responsibility — the state machine's `check` is your guard. See [Contract Calls](060-contract-calls.md) and [DEX](070-dex-swaps-and-liquidity.md).

## Reading order

Read the **spine first** — it introduces vaults, account types, capabilities, scopes, and routing, which every later chapter depends on. After that, the domain chapters are independent; read whichever you need.

| # | Chapter | What it adds |
| --- | --- | --- |
| 1 | [Vaults & Account Types](010-vaults-and-account-types.md) | **The spine.** Multiple vaults, capability gating, account-type codes, scopes/scan-units, and the `route` convention. Read before any other chapter here. |
| 2 | [Funding & Transfers](020-funding-and-transfers.md) | The funding wallet, cross-account transfers (`actionsTransfer`), and **sub-account routing**. |
| 3 | [Margin Trading](030-margin-trading.md) | Cross & isolated margin, borrow/repay targets (`actionsBorrow`), and margin-health metrics. |
| 4 | [Futures & Perpetuals](040-futures-and-perpetuals.md) | Contracts, positions as a resource (`actionsPosition`), leverage/margin/mode, hedge mode, and funding rates. |
| 5 | [Blockchain Wallets & Transfers](050-blockchain-wallets.md) | Chain vaults, owned addresses, tracked tokens, holdings convergence, native/token transfers, approvals, and pre-signed broadcast. |
| 6 | [Contract Calls](060-contract-calls.md) | Reading any contract via `metricsContract`, and writing via target-shaped `contractCall` **and** the raw `contractCallRaw` escape hatch. |
| 7 | [DEX: Swaps & Liquidity](070-dex-swaps-and-liquidity.md) | Pools, swaps, and add/remove liquidity (`actionsDex`), with slippage and deadline controls. |
| 8 | [Prediction Markets](075-prediction-markets.md) | Polymarket, Kalshi and Limitless vaults, outcomes as spot pairs, outcomes outside a venue's list (`fixed.marketNames`), series of recurring markets (`fixed.series`), approvals, close time and result readings (`outcome`), resolution and fees. |
| 9 | [Earn, Staking & Lending](078-earn-staking-and-lending.md) | Money kept in a venue's earn offerings (`earned`, `actionsEarn`, the `earned` and `earnOffers` readings), and money lent and staked on chains (`lent`, `staked`, `actionsLending`, `actionsStaking`, automatic repay by health factor). |
| 10 | [Metrics & Limits Reference](080-metrics-and-limits-reference.md) | A single table of **every new metric group** and the new functional-limit helpers. |
| 11 | [Recipes (Advanced)](090-recipes/README.md) | Complete, runnable strategies that combine the above. |

## Prerequisites

You should be comfortable with the core manual — at minimum [Core Concepts](../008-core-concepts.md), [Getting Started](../012-getting-started.md), [Actions](../070-actions.md), and [States and Start](../080-states-and-start.md). The advanced chapters reuse the same metric → limit → order/action → state pipeline; they only add new sources, targets, and verbs.

Everything advanced is also **capability-gated and platform-provisioned**: a vault only exposes margin, futures, or chain operations if your TradeMire account has them enabled, and chain entities (addresses, tokens, contracts, pools) are registered once at the platform level — the profile *declares and validates* them, it does not create them. The spine chapter explains this in detail.

## Availability of newer fields

Some advanced **metrics** describe data that the engine accepts in the schema but does not yet populate on every venue. Where that is the case, the chapter flags it with an **Availability** callout, like this:

> **Availability.** `fundingRate.nextPredicted`, `position.realisedPnl`/`adlRank`, and the margin-health numbers exist in the schema but may read as unavailable on some venues today. Build production logic on the always-populated fields (`fundingRate.currentRate`, `position.size`/`leverage`, balances) and treat the rest as best-effort. The groups `openInterest` and `indexPrice` are reserved but **not yet emitted**.

Actions and targets themselves work end-to-end; the callouts are only about individual metric *values*. The consolidated [Metrics & Limits Reference](080-metrics-and-limits-reference.md) marks every field's status in one place.

## Example profiles

Every chapter has runnable companion profiles under [`../examples/`](../examples/), all in `fakeMode`, so they are safe to run: fake mode sends none of their orders, transfers, loans, position changes, chain calls or swaps. **Building blocks:**

| Chapter | Example profiles |
| --- | --- |
| [Vaults & Account Types](010-vaults-and-account-types.md) | [`example-multi-vault-spine.jsonc`](../examples/example-multi-vault-spine.jsonc) |
| [Funding & Transfers](020-funding-and-transfers.md) | [`example-cross-account-transfer.jsonc`](../examples/example-cross-account-transfer.jsonc), [`example-sub-account-transfer.jsonc`](../examples/example-sub-account-transfer.jsonc) |
| [Margin Trading](030-margin-trading.md) | [`example-margin-borrow.jsonc`](../examples/example-margin-borrow.jsonc) |
| [Futures & Perpetuals](040-futures-and-perpetuals.md) | [`example-futures-position.jsonc`](../examples/example-futures-position.jsonc) |
| [Blockchain Wallets](050-blockchain-wallets.md) | [`example-onchain-holdings.jsonc`](../examples/example-onchain-holdings.jsonc), [`example-bitcoin-send.jsonc`](../examples/example-bitcoin-send.jsonc) |
| [Contract Calls](060-contract-calls.md) | [`example-contract-call-alias.jsonc`](../examples/example-contract-call-alias.jsonc), [`example-raw-contract-call-prediction-market.jsonc`](../examples/example-raw-contract-call-prediction-market.jsonc), [`example-raw-contract-call-voting.jsonc`](../examples/example-raw-contract-call-voting.jsonc) |
| [DEX: Swaps & Liquidity](070-dex-swaps-and-liquidity.md) | [`example-dex-swap.jsonc`](../examples/example-dex-swap.jsonc) |

**Full strategies:** the seven [recipes](090-recipes/README.md) ship as `recipe-*.jsonc` profiles — including two on prediction-market vaults (Polymarket, Kalshi, Limitless). Copy any profile and run it in [fake mode](../140-glossary.md#fake-mode) first. Fake mode holds back every action that changes an account, not only orders: each one runs its checks, answers success and sends nothing, so the next round works toward the same target again. Paper spot orders fill once the market reaches their price, but positions, loans, transfers, chain calls and swaps are not simulated, so a paper run shows what the strategy decides there, not what it would earn. A paper run stops after 24 hours, or after `fakeModeHours`. Flip `fakeMode` to `false` only once the console reads the way you expect.
