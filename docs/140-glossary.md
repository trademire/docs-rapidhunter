# Glossary

Alphabetical lookup of every term used in this manual. Definitions are short on purpose; click through to the concept pages or reference sections for full treatment.

## Action

A unit of work the strategy can perform on an asset in a given round. Two kinds: **simple actions** (cancel orders, skip, pause) and **competition actions** (place/adjust a set of orders subject to limits and budget). See [Actions](070-actions.md).

## Alternative metric

A metric that returns a fallback value when its primary metric has no value at measurement time. Defined in `metricsAlternative`. See [Alternative Metrics](040-metrics/060-alternative-metrics.md).

## Ask

A sell order in the public orderbook. The **best ask** is the lowest price anyone is currently willing to sell at. See also [bid](#bid), [orderbook](#order-book), [spread](#spread).

## Asset

Anything traded on the exchange, a currency or a token (e.g. `BTC`, `ETH`, `EJD`). Distinct from a **market**, which is a trading pair like `BTC/USDT`.

## Base asset

The left side of a [market](#market), the asset bought or sold: `BTC` in `BTC/USDT`. A price is what one unit of it costs, and a quantity counts it. The other side is the [quote asset](#quote-asset).

## Best bid / best ask

The top of the bid stack (highest buy price) and the top of the ask stack (lowest sell price), respectively. See [Core Concepts › Orderbook basics](008-core-concepts.md#orderbook-basics).

## Bid

A buy order in the public orderbook. The **best bid** is the highest price anyone is currently willing to pay. See also [ask](#ask), [orderbook](#order-book).

## Bin

A time bucket inside a temporal metric's moving window. Each bin holds every measurement of the underlying metric taken during that bucket's time span. See [temporal metric](#temporal-metric) and [Core Concepts › Temporal windows and bins](008-core-concepts.md#temporal-windows-and-bins).

## Budget

The portfolio value (in the portfolio asset, e.g. USDT) allocated to competition for a specific asset. Defined in cascading layers: `default`, `byVolumePartitions`, `byTags`, `byAssetsSpecific`. See [Assets and Budget](030-assets-and-budget.md).

## Buy side

The side of the orderbook where the strategy is placing or considering buy orders. Toggled by `useBuySide`. See also [sell side](#sell-side), [current side](#current-side), [cross side](#cross-side).

## Competition

The act of placing and adjusting orders in pursuit of better market position than other participants. "Competing in buy side for asset EJD" means placing/adjusting bids in the `EJD/USDT` orderbook.

## Competition action

A user-defined action that combines a budget factor, a rate factor, inner/outer limits, and one or more order distributions to express "go place these orders, within these constraints." See [Actions › Competition Actions](070-actions.md#competition-actions).

## Constant metric

A user-named numeric or ISO-8601 date constant, defined once and reused across the profile. See [Constant Metrics](040-metrics/010-constant-metrics.md).

## Cross side

The opposite of the [current side](#current-side). If current is buy, cross is sell. Used in metric group names like `depthSideCross`.

## Current side

The side currently being evaluated for a given asset in a given round. Sell side is evaluated first (if there is a balance), then buy side. Used in metric group names like `depthSideCurrent`.

## Custom scoring

A profile setting that overrides the default per-asset prioritisation. Allows you to partition assets and sort within partitions by any metric. See [Custom Scoring](090-custom-scoring.md).

## Derived metric

A simple metric with one or more parameters overridden (e.g. a different rank range, a different target asset/market). Defined in `metricsDerived`. See [Derived Metrics](040-metrics/030-derived-metrics.md).

## Dust

A user-defined threshold below which an asset's held value is considered nonexistent. Set per profile in `budget.dust`. The effective dust value also respects market minimums.

## Dynamic asset

An asset selected at runtime by price, volume, and spread ranges, rather than by name. See [Assets and Budget › Dynamic Assets](030-assets-and-budget.md#dynamic-assets).

## Fake mode

A profile flag (`fakeMode: true`) that runs the strategy normally but sends nothing that would change an account. Order creates and cancels are held back, and so is every other action: opening, resizing and closing positions, leverage, margin, margin mode and position mode, margin borrowing and repaying, transfers between accounts, chain transfers, approvals, contract calls (alias and raw), signed broadcasts, DEX swaps and liquidity, earn subscribes and redeems, and lending and staking moves. Each of these still runs its own checks of the profile and the vault, so an alias that does not resolve or a missing signing key still fails, and then answers success without sending anything. As nothing changed, the next round finds the account as it was and works toward the same target again. Its limit orders are kept in the strategy's own paper book instead: the next rounds find them, keep them or replace them as they would real ones, and the cash they hold is set aside in the strategy's own view. The vault's real orders are never read or touched, and nothing of the book reaches the vault's or the pool's orders and balances; the strategy page lists the paper orders on their own. The book starts empty at every start and save, and empties on stop. A paper limit order fills whole, at its own price, once the market reaches it: the best ask for a buy, the best bid for a sale, or the last price where the venue gives no best price. A paper market order fills at once at the price it was checked at. A fill moves the bought and the spent asset in the strategy's own view of the balances, less the venue's maker fee (taker for a market order), and the average buy price and the time of the last own buy or sale count it, so take-profit, stop and no-repeat checks work on paper. Only spot orders fill; positions, loans, transfers, chain calls and swaps are not simulated, so their effects never show. The vault's trade history, and the readings drawn from it, do not show paper fills. The fills are forgotten with the book. A paper run stops by itself 24 hours after each start, or after `fakeModeHours` (1 to 720) when the profile sets it.

## Feasible asset

An asset that is not delisted and has at least one usable market in the configured `markets` list. Unfeasible assets are filtered out before scanning.

## Field group

A named bundle of related fields inside one platform data category, e.g. `ticker` or `profile` inside `markets`. The middle part of a [platform metric](#platform-metric) path: `markets.ticker.lastPrice` reads the `lastPrice` field of the `ticker` field group in the `markets` category. See [Platform Metrics](040-metrics/025-platform-metrics.md).

## Final metric

A metric that combines any previously defined metric (constant, simple, platform, derived, functional, temporal, alternative) into a single expression. Defined in `metricsFinal`. See [Final Metrics](040-metrics/070-final-metrics.md).

## Fixed asset

An asset selected explicitly by symbol (in the `fixed.assetsSpecific` array, e.g. `["BTC", "ETH"]`) or by alphabetical prefix range. See [Assets and Budget › Fixed Assets](030-assets-and-budget.md#fixed-assets).

## Forbidden asset

An asset on which competition is disabled — fully, in buy side only, or in sell side only. Used to exclude leveraged tokens, problematic assets, or temporarily suspended markets. See [Forbidden Assets](030-assets-and-budget.md#forbidden-assets).

## Functional metric

A metric defined as an arithmetic/logical expression over existing constant, simple, platform, and derived metrics. See [Functional Metrics](040-metrics/040-functional-metrics.md).

## Inner limit

A limit closer to the best price on the current side. Order distributions start at the inner limit and walk towards the outer limit. In buy side an inner limit is a higher price; in sell side it is a lower price.

## Limit

A price boundary used to constrain order distributions. Three kinds: **simple** (metric + percentage offset), **functional** (equation), **custom** (x/y interpolation). See [Limits](050-limits.md).

## Market

A trading pair on the exchange, e.g. `EJD/USDT`, with the [base asset](#base-asset) left of the `/` and the [quote asset](#quote-asset) right of it. Distinct from an [asset](#asset).

## Metric

Any named data point the profile uses for decisions. Comes in eight kinds - constant, simple, platform, derived, functional, temporal, alternative, final - layered by what they can depend on. See [Core Concepts › The profile pipeline](008-core-concepts.md#the-profile-pipeline).

## Mode (order placement)

How an order's locally computed price is approximated against the public orderbook. Five modes: `soft`, `softer`, `hard`, `harder`, `direct`. `soft` follows others without creating a new price; `hard` beats others by one tick. See [Order Distributions](060-order-distributions.md).

## Moving window

The collection of [bins](#bin) maintained by a [temporal metric](#temporal-metric). As time advances, the oldest bin falls off and a new bin enters; the total span (`binSecs × counts`) stays constant.

## Order book

The set of open buy and sell orders for a given trade pair on an exchange. It has two stacks: bids (buy orders) and asks (sell orders). See [Core Concepts › Orderbook basics](008-core-concepts.md#orderbook-basics).

## Order distribution

A user-defined recipe for producing one or many orders, parameterised by mode, limits, price gaps, and budget distribution. Used inside a competition action. See [Order Distributions](060-order-distributions.md).

## Outer limit

A limit further from the best price on the current side (closer to the [worst price](#worst-price)). Order distributions stop walking at the outer limit. See also [inner limit](#inner-limit).

## Partition

A grouping of assets by a single dimension. Profiles can cascade partitions by price → volume → spread to filter the universe of dynamic assets. See [Cascade Partitioning](030-assets-and-budget.md#cascade-partitioning).

## Platform API

The TradeMire platform's own credentialed data interface (short for platform application programming interface). It is what [platform metrics](#platform-metric) read from, it publishes its own list of categories and fields so a strategy always sees the current one, and it meters how many requests each caller may make. You never call it yourself from a profile and you never configure credentials for it.

## Platform metric

A metric whose value is fetched from the platform rather than measured on the exchange the strategy is connected to: cross-exchange aggregates, curated asset data, macro series, long history. Declared in `metricsPlatform` as an [open catalog](040-metrics/025-platform-metrics.md#an-open-catalog) where you choose the name and write the platform path once. See [Platform Metrics](040-metrics/025-platform-metrics.md).

## Pool directive

A control a pool keeps centrally - a kill switch, a slider, a bounded number, a line of text, a choice from a list, or a table of named entries - set outside any profile and read as a [platform metric](#platform-metric) under `pools.directiveValue`. It is how a running strategy is steered without being redeployed. See [Pool directives](040-metrics/025-platform-metrics.md#pool-directives).

## Portfolio asset

The asset whose value is used to denominate the overall portfolio (typically a stablecoin like `USDT`). Also the [quote asset](#quote-asset) of the default markets: with `portfolioAsset: "USDT"`, the default market for asset `EJD` is `EJD/USDT`.

## Price group

The set of orders at a single price. Often interchangeable with [rank](#rank). The profile parameter `orderCountPerPrice` limits how many of your orders can sit in one price group.

## Macro index

A composed market-wide measure the platform publishes, built from a basket of assets under a stated weighting method. Read as a [platform metric](#platform-metric): its value, its daily move and how many assets compose it are all plain numbers. Like any composed figure it is worth gating on breadth before leaning on it. See [Macro indices](040-metrics/025-platform-metrics.md#macro-indices).

## Projection

The rule that turns a non-numeric platform field into a number, declared once with `project` on a [platform metric](#platform-metric). Every metric value in Rapid Hunter is a number, so text must be matched or measured (`equals`, `oneOf`, `length`, `toNumber`) and lists must be reduced (`count`, `sum`, `avg`, `min`, `max`, `at`, `contains`). See [Projections](040-metrics/025-platform-metrics.md#projections).

## Quote asset

The right side of a [market](#market), the asset the base is priced in: `USDT` in `BTC/USDT`. Prices and order totals are stated in it. The [portfolio asset](#portfolio-asset) is the quote of the default markets.

## Radar hours

A parameter that keeps temporal metrics being measured for assets even after they have stopped being interesting to the strategy. Useful when an asset might re-enter your filter later and you want continuity in its temporal data.

## Rank

The position of a price group in the orderbook, counted from the best price. Rank 1 is the best price; rank 2 is the next price level; and so on. Metrics use `rankStart` / `rankEnd` to select intervals, with `"+"` for every level to the end. On depth readings a negative rank counts back from the worst level (-1 is the worst level itself), and `count` caps how many levels are covered. See [Simple Metrics › Rank ranges](040-metrics/020-simple-metrics.md#rank-ranges).

## Rate limitations

Per-asset competition speed targets, expressed as max rounds per second / minute / hour / day. Used to slow competition down deliberately. See [Rate Limitations](100-rate-limitations.md).

## Reporting

Periodic export of metric values to the platform for plotting and analytics. See [Reporting](130-reporting.md).

## Round

One iteration of the strategy loop. In each round the strategy picks the asset list, scans each asset (sell side first, then buy side), and acts. Rounds repeat continuously.

## Scan

The act of evaluating one asset on one side within a round — computing its metrics, walking its state machine, and dispatching whatever action results.

## Sell side

The side of the orderbook where the strategy is placing or considering sell orders. Toggled by `useSellSide`.

## Side

One half of the orderbook. See [buy side](#buy-side), [sell side](#sell-side), [current side](#current-side), [cross side](#cross-side).

## Simple metric

A predefined metric that reads public, private, or environmental data (orderbook depth, trade history, balances, wall time, etc.). You cannot add new simple metrics; you can configure their parameters in derived metrics. See [Simple Metrics](040-metrics/020-simple-metrics.md).

## Skippable limit

A limit that may be silently ignored when it has no value at measurement time. Without `skippable`, a missing limit pauses the strategy.

## Spread

The percentage gap between the best bid and best ask. `spreadSimple` reports it; assets can be filtered by `spreadMin` / `spreadMax`.

## State

A named decision node in your finite state machine. Each state has a `check`, plus `onTrue` / `onFalse` / `onUnknown` that route to other states or to actions. Several branches may share a state, while a route that loops back is refused when the profile loads. See [States and Start](080-states-and-start.md).

## Tag

A user-defined label attached to a set of fixed assets. Tags allow you to set per-tag budget, scoring, and initial state overrides without listing each asset individually.

## Technical indicator

An indicator the platform has already computed over its own price history, read as a [platform metric](#platform-metric) rather than measured locally. Each one is published as a plain number under its own name, with the lookback part of that name - `markets.marketIndicators.ema21_val` - so no [projection](#projection) is involved and the speed is chosen by picking the field. See [Technical indicators](040-metrics/025-platform-metrics.md#technical-indicators).

## Temporal metric

A metric that tracks how another metric evolves across a moving window of time bins, exposing calculators like `change`, `high`, `low`, `avg`, `std`. See [Temporal Metrics](040-metrics/050-temporal-metrics.md).

## Tick

The smallest legal price (or quantity, or total) increment for a market. Set by the exchange. `bestBid + tick` is the next legal price above `bestBid`.

## Vault

The TradeMire service in charge of exchange connectivity. It stores your exchange API key, brokers every order create/cancel and data fetch on behalf of Rapid Hunter, and enforces exchange-side request rate limits so the strategy does not exceed them. A profile can drive **several vaults at once** — each referred to by a profile-local [vault alias](#vault-alias) — and a vault may also be a blockchain endpoint rather than an exchange. See [Vaults and Account Types](200-beyond-spot/010-vaults-and-account-types.md).

## Volume partition

A bucket assigned to an asset based on its 24h volume rank, used in `byVolumePartitions` budget allocation and in dynamic asset filtering.

## Worst price

The price at the bottom rank on the relevant side — least attractive to the side's actor. In buy side metrics, the worst price is the lowest bid; in sell side, the highest ask.

---

The terms below are used in [Part II — Beyond Spot](200-beyond-spot/README.md). The core spot manual does not require them.

## Account type

A balance/order bucket within a vault: `spot`, `funding`, `margin-cross` / `margin-isolated`, `futures-*`, `perpetuals-*`. Referenced by its kebab-case alias. See [Vaults and Account Types](200-beyond-spot/010-vaults-and-account-types.md).

## Borrowed amount

The amount borrowed on a margin account — a resource the strategy converges toward a target via borrow/repay. Declared in the `borrowed` block. See [Margin Trading](200-beyond-spot/030-margin-trading.md).

## Capability

A per-vault flag (`capSpot`, `capMarginCross`, `capChain`, …) declaring whether a class of operations is allowed. Listed in a vault alias's `requires` block and validated at startup. See [Vaults and Account Types](200-beyond-spot/010-vaults-and-account-types.md).

## Chain vault

A vault bound to one blockchain rather than an exchange, exposing owned addresses, tracked tokens, contracts, and DEX pools. See [Blockchain Wallets](200-beyond-spot/050-blockchain-wallets.md).

## Contract call

A write to a registered smart-contract method — target-shaped and idempotent (`actionsChain` verb `contractCall`). Contrast [raw contract call](#raw-contract-call). See [Contract Calls](200-beyond-spot/060-contract-calls.md).

## Cross margin

A margin mode where one shared collateral pool backs all positions on the account (account type `margin-cross`; scope = asset). See [Margin Trading](200-beyond-spot/030-margin-trading.md).

## Cross-account transfer

Moving balance between account types (or sub-accounts) toward a target, via `actionsTransfer`. See [Funding and Transfers](200-beyond-spot/020-funding-and-transfers.md).

## DEX pool

A decentralized-exchange liquidity pool, declared in `dexState.pools`, that the strategy swaps through or provides liquidity to. See [DEX](200-beyond-spot/070-dex-swaps-and-liquidity.md).

## Earn

Money set aside in an exchange's earn offering, flexible or locked for a number of days, to earn a rate a year rather than to trade with. A profile keeps an amount there with the `earned` block and `actionsEarn`, and reads it with the `earned` and `earnOffers` groups. See [Earn, Staking and Lending](200-beyond-spot/078-earn-staking-and-lending.md).

## Funding account

The non-trading wallet (`funding`) where deposits land and from which external withdrawals leave. See [Funding and Transfers](200-beyond-spot/020-funding-and-transfers.md).

## Funding rate

The periodic payment exchanged between longs and shorts on a perpetual. Read via the `fundingRate` metric group. See [Futures and Perpetuals](200-beyond-spot/040-futures-and-perpetuals.md).

## Hedge mode

A futures mode where one contract holds a long and a short leg at once (`positionMode: "hedge"`). The engine puts the futures account in this mode before the first opening of a run, where the venue offers the switch; elsewhere the account has to be in hedge mode already. See [Futures and Perpetuals](200-beyond-spot/040-futures-and-perpetuals.md).

## Holding (on-chain)

A target balance of one token at one owned address, declared under `chainState.holdings` and converged in the `holding` scope. See [Blockchain Wallets](200-beyond-spot/050-blockchain-wallets.md).

## Isolated margin

A margin mode where collateral and borrow are ring-fenced per trading pair (account type `margin-isolated`; scope = tradePair). See [Margin Trading](200-beyond-spot/030-margin-trading.md).

## Leverage

The multiple of collateral that a position controls. Set on a position target and guarded by a `position.leverage` condition in the state check. See [Futures and Perpetuals](200-beyond-spot/040-futures-and-perpetuals.md).

## Liquidation price

The mark price at which a leveraged position is force-closed. Distance to it is guarded by an expression over `position.markPrice` and `position.liquidationPrice` in the state check. See [Futures and Perpetuals](200-beyond-spot/040-futures-and-perpetuals.md).

## LP position

A liquidity-provider position in a DEX pool, declared in `dexState.lpPositions` and converged via the `actionsDex` `liquidity` verb. See [DEX](200-beyond-spot/070-dex-swaps-and-liquidity.md).

## Margin health

The safety metrics on a margin account (`marginLevel`, `freeMargin`, …), read via the `marginHealth` group and guarded by a condition on those readings in the state check. See [Margin Trading](200-beyond-spot/030-margin-trading.md).

## Outcome

One possible answer of a prediction market, traded as a share between 0 and 1 of the quote asset that pays 1 if the answer wins and 0 if it loses. On a prediction vault an outcome is an ordinary spot pair, and the `outcome` readings give its close time, status and result. See [Prediction Markets](200-beyond-spot/075-prediction-markets.md).

## Perpetual

A futures contract with no expiry, kept near the index by periodic funding payments (account types `perpetuals-*`). See [Futures and Perpetuals](200-beyond-spot/040-futures-and-perpetuals.md).

## Position

A futures/perpetual exposure (side, size, leverage, margin) treated as a convergence resource, declared in the `positions` block. See [Futures and Perpetuals](200-beyond-spot/040-futures-and-perpetuals.md).

## Raw contract call

A write to any contract by raw address and method signature, with positional arguments (`actionsChain` verb `contractCallRaw`). Event-shaped; the escape hatch for unregistered contracts. See [Contract Calls](200-beyond-spot/060-contract-calls.md).

## Route

An optional `{ vault, accType, scope, … }` qualifier on a block that pins which vault, account type, and scope it operates on. Defaults to the default vault, `spot`, asset scope. See [Vaults and Account Types](200-beyond-spot/010-vaults-and-account-types.md).

## Scope (scan unit)

The entity a round iterates over: `asset`, `tradePair`, `contract`, `address`, `holding`, `pool`, or `accountType`. Usually inferred from the account type. See [Vaults and Account Types](200-beyond-spot/010-vaults-and-account-types.md).

## Slippage

The price that moves against you between quoting and filling a swap. Capped per swap by `slippageBps`, which the venue enforces at execution; there is no working profile-side guard for it today. See [DEX](200-beyond-spot/070-dex-swaps-and-liquidity.md).

## Sub-account

A named sub-account under a main exchange account; transfers route between them via the `fromSubAccount` / `toSubAccount` fields. See [Funding and Transfers](200-beyond-spot/020-funding-and-transfers.md).

## Target (convergence)

The declared end-state of a resource — a position size, borrowed amount, on-chain holding, account balance, or LP size. Each round the strategy emits one step toward it; within its tolerance it does nothing. See [Beyond Spot](200-beyond-spot/README.md).

## Vault alias

A profile-local name for a vault (e.g. `primary`, `eth`), declared under `vaults.aliases` and matched to an attached vault at startup. See [Vaults and Account Types](200-beyond-spot/010-vaults-and-account-types.md).
