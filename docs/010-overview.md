# General Overview

> If you are new to Rapid Hunter, read [Introduction](005-introduction.md) and [Core Concepts](008-core-concepts.md) first, then walk through [Getting Started](012-getting-started.md). For realistic strategy templates, browse the [Recipes](015-recipes/README.md). Stuck on a specific question, check the [FAQ](145-faq.md). For under-the-hood detail, see [Architecture](150-architecture.md). This page is a one-screen tour of every top-level parameter group. Unfamiliar terms link to the [Glossary](140-glossary.md).

The structure of profile could be summarized as follows, and details are given in the subsequent sections:

[**Portfolio Asset and Buy/Sell Activation**](020-portfolio-and-activation.md)
- `"portfolioAsset": "USDT",`: Describes which asset to be used to calculate the overall [portfolio](140-glossary.md#portfolio-asset) (i.e., "USDT"), and by default, [competition](140-glossary.md#competition) will take place in its related available [markets](140-glossary.md#market) (i.e., "X/USDT", "Y/USDT").
- `"useBuySide": true,`: If enabled (`true`) competition in [buy side](140-glossary.md#buy-side) will take place in related assets, otherwise (`false`) no competition will take place in any of assets and existing buy orders will be cancelled when strategy is running.
- `"useSellSide": true,`: If enabled (`true`) competition in [sell side](140-glossary.md#sell-side) will take place in related assets, otherwise (`false`) no competition will take place in any of assets and existing sell orders are cancelled when strategy is running.
- `"fakeMode": true,`: If enabled (`true`) it sends nothing that would change the account: no create/cancel order request, and none of the other actions (positions, leverage and margin, borrowing and repaying, transfers, chain calls, swaps and liquidity, earn, lending and staking). Instead it performs all necessary computations and gathers data in a sort of emulated mode, and its limit orders fill on paper once the market reaches their price. If [fake mode](140-glossary.md#fake-mode) is enabled, the strategy stops automatically (and intentionally) 24 hours after each start.
- `"fakeModeHours": 24,`: [Optional] How long a paper run lasts before it stops by itself, a whole number of hours from 1 to 720. Left out, a run lasts 24 hours. It is used only when `fakeMode` is on.
- `"insistBuySideIfHold": false`: If enabled (`true`) and an amount of an asset is held then the buy logic defined buy user is always enforced for that asset, otherwise  (`false`) the strategy checks buy logic of assets that are only [feasible](140-glossary.md#feasible-asset) (passing the filters defined by users). The standard behaviour is to keep this flag disabled and let the strategy to dynamically decide which market to enter and perform buy logic, however in some edge cases, users might be willing to force  (and execute buy logic) in some scenarios.

- `"radarHours": 0,`: Rapid Hunter keeps track of [temporal metrics](140-glossary.md#temporal-metric) (defined by the user, see next sections) in a [moving window](140-glossary.md#moving-window) fashion, measuring remote data in a time-series manner, which are then used to construct complex indicators dictated by the users. While these measurements take place automatically, and for all assets, in order to gain speed and reduce the complexity, some of these assets after certain time stop being measured automatically (i.e., if no buy opportunity, etc). [Radar hours](140-glossary.md#radar-hours) parameter allows users to tell strategy how many hours to still keep track of metrics of these outdated assets. Such a parameter can be useful especially when an asset that is not interesting might have a chance to become relevant again in a given time period, thus having these measurements already in place. 

- `"markets": [...],`: This is an optional structure if competition takes place only in markets quoted in the portfolio asset (i.e., "X/USDT", "Y/USDT"). In case of gathering information or manipulating orders in markets of several quote assets (i.e., "X/USDT", "X/BTC"), this structure should specify all these allowed quote assets, i.e., `"markets": ["USDT", "BTC"],` otherwise pausing the strategy.

[**Assets and Budget**](030-assets-and-budget.md)
- [`"forbidden": {...},`](030-assets-and-budget.md#forbidden-assets): Describes what assets are [forbidden](140-glossary.md#forbidden-asset) to compete in buy, sell, or both sides.
- [`"fixed": {...},`](030-assets-and-budget.md#fixed-assets):  [Fixed](140-glossary.md#fixed-asset) number of assets could be defined here for potential competition.
- [`"dynamic": {...},`](030-assets-and-budget.md#dynamic-assets): [Dynamic](140-glossary.md#dynamic-asset) number of assets could be used for potential competition, based on filters of price, volume, and [spread](140-glossary.md#spread) ranges defined in this structure.
- [`"partitionByPrice": {...},`](030-assets-and-budget.md#cascade-partitioning): Given large number of markets in a target exchange, assets can be divided into certain number of [partitions](140-glossary.md#partition) (by price) and selected ones could be used for potential competition.
- [`"partitionByVolume": {...},`](030-assets-and-budget.md#cascade-partitioning): Given large number of markets selected from price partitioning (or all markets if not), the selected assets can be further divided into certain number of partitions (by volume) and could be used for potential competition.
- [`"partitionBySpread": {...},`](030-assets-and-budget.md#cascade-partitioning): Given large number of markets selected from earlier sequential partitions (or all markets if not), assets can be divided into certain number of partitions (by spread) and could be used for potential competition. 
- [`"budget": {...},`](030-assets-and-budget.md#budget): This structure defines how much [budget](140-glossary.md#budget) should be allocated to competition in general and specifically to each asset.

[**Metrics**](040-metrics/README.md)
- [`"metricsConstant": {...},`](040-metrics/010-constant-metrics.md): [Constant metrics](140-glossary.md#constant-metric) could be defined here, enabling users to use these metrics in the next sections (other type of metrics, limits, actions, and states). This allows users to quickly change hard-coded values instead of going through all these numbers spread across the profile.
- [`"metricsSimple": {...},`](040-metrics/020-simple-metrics.md): [Simple metrics](140-glossary.md#simple-metric) related to public data (market summary, public [orderbook](140-glossary.md#order-book)), private data (orders, trade history, portfolio), exchange and others are explicitly listed for documentatation purposes to strategy designer, where their related parameters can be modified but addition/deletion of new simple metrics cannot be performed by users (as they are predefined by the strategy).
- [`"metricsPlatform": {...},`](040-metrics/025-platform-metrics.md): [Platform metrics](140-glossary.md#platform-metric) are values fetched from the platform rather than measured on the exchange the strategy is connected to, such as cross-exchange aggregated prices, curated asset data, and market-wide series. Users arbitrarily name each entry and write the platform data path once in the declaration, optionally pinning a venue and reducing text or list values to a number.
- [`"metricsDerived": {...},`](040-metrics/030-derived-metrics.md): [Derived metrics](140-glossary.md#derived-metric) are based on simple metrics with customized parameters, and are defined here. They also allow users to gather metrics in a fixed market instead of target market, by altering the default behaviour of derived simple metric.
- [`"metricsFunctional": {...},`](040-metrics/040-functional-metrics.md): Constant, simple, platform, and derived metrics can be used to construct complex [functional metrics](140-glossary.md#functional-metric) (with equations) in this structure.
- [`"metricsTemporal": {...},`](040-metrics/050-temporal-metrics.md): This section allows users to define [temporal metrics](140-glossary.md#temporal-metric) where simple, platform, derived, and functional metrics can be used for definition of temporal metrics. This way, evolution of simple/derived/functional metrics in a given moving time window is possible, thus allowing users to define very complex indicators that can be used in states and actions. 
- [`"metricsAlternative": {...},`](040-metrics/060-alternative-metrics.md): [Alternative metrics](140-glossary.md#alternative-metric) allow users to get an alternative value from other metrics in case the base/original metric has no value at the time of measurement.
- [`"metricsFinal": {...},`](040-metrics/070-final-metrics.md): [Final metrics](140-glossary.md#final-metric) allowing all previously declared metrics (constant, simple, platform, derived, functional, temporal, alternative) to be used in an expression.

[**Limits**](050-limits.md)
- [`"limitsSimple": {...},`](050-limits.md#simple-limits): It allows users to define simple [limits](140-glossary.md#limit) which are used to provide boundries to order distributions, based on metrics defined earlier.
- [`"limitsFunctional": {...},`](050-limits.md#functional-limits): It allows users to specify their limits in a functional manner with equations, based on metrics defined earlier.
- [`"limitsCustom": {...},`](050-limits.md#custom-limits): It allows users to define custom limits with linear interpolation of x/y points, based on metrics defined earlier.

[**Order Distributions**](060-order-distributions.md)
- [`"ordersMarketSimple": {...},`](060-order-distributions.md#simple-market-order-distributions): It includes user definitions of simple market [order distributions](140-glossary.md#order-distribution), where each order distribution represents a single market order operation.
- [`"ordersLimitSimple": {...},`](060-order-distributions.md#simple-limit-order-distributions): It includes user definitions of simple limit order distributions, where each order distribution represents a single limit order operation.
- [`"ordersLimitFunctional": {...},`](060-order-distributions.md#functional-limit-order-distributions): It includes user definitions of functional limit order distributions, where each order distribution can represents multiple order operations dictated by the price and budget functions.
- [`"ordersLimitCustom": {...},`](060-order-distributions.md#custom-limit-order-distributions): It includes user definitions of custom limit order distributions, where each order distribution represents multiple order operations dictated by the multiple price and budget values.

[**Actions**](070-actions.md)
- [`"actionsSimple": {...},`](070-actions.md#simple-actions): This section contains simple pre-defined [actions](140-glossary.md#action) that can be performed by the strategy during competition in a round, if specified by the user. The list is pre-defined and cannot be modified by the users.
- [`"actionsCompetition": {...},`](070-actions.md#competition-actions): This section contains user defined [competition actions](140-glossary.md#competition-action), allowing users to use complex order distributions defined earlier and make use of other kind of tasks (i.e., raising/reducing budget, increasing/decreasing the competition speed, enforcing limits over the order distribution, etc).

[**States and Start**](080-states-and-start.md)
- `"states": {...},`: [States](140-glossary.md#state) are user-defined structures, where a set of conditions can be checked, and depending on validity of conditions in a given state, next state could be checked or an action could be performed by the users. This allows users to define a complex state mechanisms (a decision graph, where several branches may share a state but none may loop back) with competition actions. State checks are applied to every candidate asset in a round, first in sell side (if possible) then buy side (if possible).
- `"stateBeginBuy": "...",`: It specifices which initial state (defined earlier by the user) to use for determining the state of an asset during the round, for buy side.
- `"stateBeginSell": "...",`: It specifices which initial state (defined earlier by the user) to use for determining the state of an asset during the round, for sell side.
- `"stateBeginTags": "...",`: While initial states are used for all assets, this structure allows users to specify initial states of manually [tagged](140-glossary.md#tag) assets (defined by users earlier), therefore making it possible to execute initial state decisions different than all other assets. 

[**Custom Scoring**](090-custom-scoring.md)
- `"scoringCustom": {...},`: Default scoring of each asset is done by checking out the distance between actual budget (including amount held and orders) and target budget, therefore prioritizing some assets than others in a given round when distributing the available resources/budget. This behaviour can be customized via [custom scoring](140-glossary.md#custom-scoring), in which users can define partitioning/grouping and scoring within group according to metrics defined earlier. This structure is in charge of these customizations.

[**Rate Limitations**](100-rate-limitations.md)
- `"rateLimitations": {...},`: Target competition speed per asset, in the granularity of seconds, minutes, hours, days, can be specified in this structure. This allows users to achieve high speed operations or slow down the competition depending on the desired behaviour. See [Rate Limitations](140-glossary.md#rate-limitations).

[**Error Handling**](110-error-handling.md)
- `"errorHandling": {...},`: Errors caused by the strategy or requests to exchange would by default cause the strategy to pause its operations, which might be desirable or not. This structure allows users to specify what kind of errors can be handled under which conditions, and depending on defined ruls, it enables users to specify whether to pause or schedule/postpone competition in a future predefined time.

[**Console Settings**](120-console-settings.md)
- `"console": {...},`: All operations happening during the round, as well as global view of competetition is reported to console (if enabled). This structure allows users to customize the console settings in a way that a better debugging and analysis can be performed. Users can monitor evolution of competition for assets, and check out the related metrics, order distributions, actions, states, and so on.

[**Reporting**](130-reporting.md)
- `"reporting": {...},`: Metrics that are already in the strategy catalog or defined by users could be periodically [reported](140-glossary.md#reporting) to the platform for further observation, plotting, and analytics.

---

> **Going further.** This page lists the spot parameter groups. The multi-vault, margin, futures, funding, and on-chain/DEX blocks — `vaults`, `accountTypes`, `positions`, `borrowed`, `chainState`, `dexState`, and the `actionsTransfer` / `actionsBorrow` / `actionsPosition` / `actionsChain` / `actionsDex` families — are covered in [Part II — Beyond Spot](200-beyond-spot/README.md).

