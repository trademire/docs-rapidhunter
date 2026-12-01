# Metrics and Limits Reference

> A single catalog of every metric group and functional-limit helper that Part II adds. Each domain chapter introduces these in context; this page is the lookup table. The spot metric kinds and the spot `040-metrics/` pages are unchanged.

## How the new metrics fit

The eight existing metric kinds (`constant`, `simple`, `platform`, `derived`, `functional`, `temporal`, `alternative`, `final`) are **structurally unchanged**. Part II only:

- adds new **groups** to the closed `metricsSimple` catalog (below), and
- adds one new **kind**, the open-catalog [`metricsContract`](060-contract-calls.md#reading-contract-state--metricscontract).

Derived, functional, temporal, alternative, and final metrics can consume the new simple metrics exactly as they consume the spot ones — no new syntax. Every field resolves to a **number**; two-state flags (`isLong`, `isInRange`, …) are exposed as `0`/`1`. Categorical values (sides, modes, protocols) live in target shapes and entity declarations, never in metrics.

Each group belongs to a surface the routed vault has to offer: `position.leverage` needs `capFuturesUSDTM` (or `capPerpetualsUSDTM` on a venue that keeps perpetuals apart) or similar on the vault behind the routed alias. Declare it in that alias's [`requires`](010-vaults-and-account-types.md#capabilities--the-requires-gate) so the profile stops at startup if the vault falls short. The engine does not yet work the requirement out for you from the metrics you use, so a group referenced without the matching `requires` entry is accepted and fails later at the venue instead.

## New metric groups (`metricsSimple`)

`✓` = on by default · `·` = present but off by default. **Availability** flags whether the live value is dependable today (see [the summary](#availability-summary)).

| Group | Scope | Fields | Availability | Chapter |
| --- | --- | --- | --- | --- |
| `accountBalance` | accountType | `total`✓ `free`✓ `locked`✓ `borrowed`· `equityShare`· | reliable (`total`/`free`/`locked`) | [Funding](020-funding-and-transfers.md) |
| `marginHealth` | asset / tradePair | `marginLevel`✓ `marginRatio`✓ `totalEquity`✓ `freeMargin`✓ `usedMargin`✓ `warningLevel`· `liquidationLevel`· | venue-deferred | [Margin](030-margin-trading.md) |
| `borrowed` | asset / tradePair | `amount`✓ `interestAccrued`✓ `currentRate`✓ `rateUpdatedAt`· `maxBorrowable`· | `amount` reliable; rates venue-deferred | [Margin](030-margin-trading.md) |
| `position` | contract | `size`✓ `isLong`✓ `isShort`✓ `isFlat`✓ `entryPrice`✓ `markPrice`✓ `unrealisedPnl`✓ `leverage`✓ `isIsolated`✓ `marginAmount`✓ `liquidationPrice`✓ `contractSize`✓ `realisedPnl`· `adlRank`· | core fields reliable; `realisedPnl`/`adlRank` deferred | [Futures](040-futures-and-perpetuals.md) |
| `fundingRate` | contract | `currentRate`✓ `nextPredicted`✓ `lastPaidAmount`✓ `lastPaidTime`✓ `intervalSeconds`· | `currentRate` reliable; rest venue-deferred | [Futures](040-futures-and-perpetuals.md) |
| `markPrice` | contract | `value`✓ `timestamp`· | `value` reliable; `timestamp` **not yet emitted** | [Futures](040-futures-and-perpetuals.md) |
| `openInterest` | contract | `contracts`✓ `notionalUsd`· `longShortRatio`· | **not yet emitted** | [Futures](040-futures-and-perpetuals.md) |
| `indexPrice` | contract | `value`✓ `constituentCount`· | **not yet emitted** | [Futures](040-futures-and-perpetuals.md) |
| `chainHoldings` | holding | `amountHuman`✓ `valueInMain`✓ `amountInteger`· `lastSeenBlock`· `totalValueInMain`· | `amountHuman`/`valueInMain` reliable | [Blockchain](050-blockchain-wallets.md) |
| `tokenPrice` | token | `spotInMain`✓ `fairValue`· | `spotInMain` best-effort (oracle rolling out); `fairValue` **not yet emitted** | [Blockchain](050-blockchain-wallets.md) |
| `gasPrice` | chain-wide | `current`✓ `trendShort`· `blobBase`· | `current` reliable; `trendShort` / `blobBase` **not yet emitted** | [Blockchain](050-blockchain-wallets.md) |
| `chainTx` | address | `lastNonceUsed`· `lastTimestamp`· | informational | [Blockchain](050-blockchain-wallets.md) |
| `dexPool` | pool | `priceTokenAPerB`✓ `priceTokenBPerA`✓ `reserveA`✓ `reserveB`✓ `currentPriceTick`✓ `totalLiquidity`✓ `feeBps`✓ `volume24h`· | prices reliable; `volume24h` needs an index | [DEX](070-dex-swaps-and-liquidity.md) |
| `dexLpPosition` | pool | `tokenAAmount`✓ `tokenBAmount`✓ `valueInMain`✓ `feesEarned`✓ `isInRange`✓ `lowerTick`· `upperTick`· | per-protocol fetch rolling out | [DEX](070-dex-swaps-and-liquidity.md) |
| `dexQuote` | pool | `expectedOut`✓ `priceImpactBps`✓ `routeHops`· | computed on demand; best-effort | [DEX](070-dex-swaps-and-liquidity.md) |
| `earned` | asset, or the entry named by `route.earned` | `subscribed`✓ `redeemable`✓ `ratePerYear`✓ `committedDays`✓ `maturesInSecs`✓ `canSubscribe`✓ `minimumAmount`✓ | as the venue reports its earn holdings and offerings | [Earn](078-earn-staking-and-lending.md) |
| `earnOffers` | asset, or the entry named by `route.earned` | `bestRatePerYear`✓ `bestCommittedDays`✓ (optional `maxCommittedDays`) | as the venue reports its offerings | [Earn](078-earn-staking-and-lending.md) |
| `lent` | the entry named by `route.lent`, in any scope | `healthFactor`✓ `supplied`✓ `borrowed`✓ `supplyRatePerYear`✓ `borrowRatePerYear`✓ | read from the chain, at most once a minute per address | [Earn](078-earn-staking-and-lending.md#readings-lent-and-staked) |
| `staked` | the entry named by `route.staked`, in any scope | `amount`✓ `pendingRequests`✓ `claimable`✓ | read from the chain, at most once a minute per address | [Earn](078-earn-staking-and-lending.md#readings-lent-and-staked) |
| `outcome` | asset | `secondsToClose`✓ `isOpen`✓ `payout`✓ `impliedProbability`✓ | read on Polymarket, Kalshi and Limitless | [Prediction Markets](075-prediction-markets.md) |

`metricsSimple` stays a **closed catalog**: you cannot invent groups or fields. For arbitrary on-chain reads use [`metricsContract`](060-contract-calls.md#reading-contract-state--metricscontract); such a read can be named in a state `check`, a functional metric or limit, a final metric, or as a `contractCall`'s `liveMetric`. Derived metrics are read before it, so they cannot use it.

## Functional-limit helpers

> **Not available yet — a profile declaring one is refused.** Every helper below has its name and the shape of its arguments read and checked, and there the matter ends: nothing works the helper out, so a limit written this way would be accepted, reported as sound, and never once consulted. Since these guards stand between a position and its liquidation, they are refused at load time rather than accepted silently. Two things follow, both of which the Part II chapters show worked through:
>
> - Write the guard as an **expression over metrics in the state `check`**, using the `metricsSimple` groups listed above.
> - A `limits` block on `actionsBorrow`, `actionsPosition`, `actionsChain` or `actionsDex` is refused for the same reason: nothing consults it. The spot families (`actionsCompetition`, and the `ordersLimit*` / `ordersMarket*` blocks) are unaffected and their limits work as documented in [Limits](../050-limits.md).
>
> The string-expression form of `limitsFunctional` documented in [Limits](../050-limits.md#functional-limits) is unaffected and remains the way to write a functional limit.

Part II adds these helper forms to `limitsFunctional`, written as `{ "fn": "<name>", "args": [ … ] }`. Each is intended to return a boolean (`0`/`1`) and to be referenced **by name inside an action's `limits` block**. The table below records the intended signature of each, for when they are worked out.

| Helper | Signature | True when | Chapter |
| --- | --- | --- | --- |
| `liquidationDistance` | `(positionName, pct)` | the position is within `pct` of its liquidation price | [Futures](040-futures-and-perpetuals.md) |
| `leverageCap` | `(positionName, maxLev)` | the position's leverage exceeds `maxLev` | [Futures](040-futures-and-perpetuals.md) |
| `marginHealthFloor` | `(vaultAlias, accType, floor)` | margin health on that account is below `floor` | [Margin](030-margin-trading.md) |
| `gasCeilingGwei` | `(chainAlias, maxGwei)` | the chain's current gas exceeds `maxGwei` | [Blockchain](050-blockchain-wallets.md) |
| `slippageCap` | `(swapActionName, maxBps)` | the named swap's simulated price impact exceeds `maxBps` | [DEX](070-dex-swaps-and-liquidity.md) |
| `chainBalanceFloor` | `(chainVault, addressAlias, tokenAlias, floor)` | the `(address, token)` balance is below `floor` | [Blockchain](050-blockchain-wallets.md) |
| `positionDrifted` | `(positionName)` | the `positions.<name>` target is outside its tolerance | [Futures](040-futures-and-perpetuals.md) |
| `borrowedDrifted` | `(borrowedName)` | the `borrowed.<name>` target is outside its tolerance | [Margin](030-margin-trading.md) |
| `holdingDrifted` | `(chainVault, addressAlias, tokenAlias)` | the holding is outside its declared tolerance | [Blockchain](050-blockchain-wallets.md) |
| `transferTargetUnmet` | `(transferActionName)` | the `actionsTransfer.<name>` is outside its action-level tolerance | [Funding](020-funding-and-transfers.md) |
| `contractCallTargetUnmet` | `(contractCallActionName)` | the `actionsChain.contractCall.<name>` is outside its tolerance | [Contract Calls](060-contract-calls.md) |

The `*Drifted` / `*Unmet` helpers are intended to report whether a named target is outside its own tolerance band, so one action can stand down based on another target's state. They are refused today along with the rest of the table.

## What a non-asset state `check` can read

A state `check` in a non-asset scope - anything entering at `default`, `long`, `short` or `flat` - is evaluated against a scan unit rather than an asset, and **not every metric family can answer there**.

| In a non-asset `check` | Families |
| --- | --- |
| Answers | `metricsConstant`, `metricsSimple`, `metricsPlatform`, `metricsFunctional`, `metricsContract`, and numeric literals |
| Answers if what it wraps does | `metricsDerived`, `metricsAlternative` |
| Reads as unavailable | `metricsTemporal` |

`metricsContract` reads the chain, so it answers in every scope. A derived metric hands the scope through to the simple metric it wraps, and an alternative metric tries its preferred reading and then its options the same way - so both answer wherever the reading underneath them does, and read as unavailable where it does not. A temporal metric measures a window per tracked asset, so outside the asset scope there is no window to read and it is always unavailable.

A family that cannot answer does not fail the profile; it reads as unavailable, which sends the state to its `onUnknown` route like any other reading a venue does not report. Give every guarded state an `onUnknown` and the unit parks instead of acting on a number nobody has.

```jsonc
// Both work: simple metrics and constants, compared against each other or against literals
"check": "position.leverage <= 5 && marginHealth.marginLevel > 1.5"
"check": "position.leverage <= maxLeverage"     // maxLeverage declared in metricsConstant

// Always routes to onUnknown here: a temporal metric has no window outside the asset scope
"check": "position.leverage <= leverage10Mins.avg"
```

> **Pin what a reading is about.** Outside the asset scope, a reading that needs an asset and names none reads as unavailable rather than answering for some other asset, and so does one whose asset pin is only a suffix to add to the walked asset. Pin such a reading in its settings: `route.contractSymbol` for a position or a funding rate, `targetAsset` for a reading about one asset. Chain and pool readings work the other way: what their route leaves out (vault, address, token, pool, liquidity position) comes from the unit being walked, so a bare `chainHoldings.amountHuman` in the holding scope reads the holding being walked - see [Chain metrics](050-blockchain-wallets.md#chain-metrics) and [DEX metrics](070-dex-swaps-and-liquidity.md#dex-metrics). A route that names one still wins. A reading's vault can also be written as `targetVault` beside the route; it is the same pin, and naming two different vaults on one reading is refused at load.

> **Chain-only profiles.** A profile that declares no markets has no tracked assets, so every reading that needs one is unavailable and its state takes the `onUnknown` route. Readings that never look at an asset answer as usual: the `now`, `exchange`, `vaultPortfolio`, `vaultBudget`, `vaultOrders`, `gasPrice`, `chainTx`, `chainHoldings`, `tokenPrice`, `dexPool` and `dexLpPosition` groups, and contract readings. A `contractCall` reads its live reading and its metric arguments for the unit being walked as well.

## Availability summary

- **Reliable today:** `accountBalance.total`/`free`/`locked`; `borrowed.amount`; `position.size`/`leverage`/`markPrice`/`liquidationPrice`/`contractSize`/`isLong`/`isShort`/`isFlat`; `fundingRate.currentRate`; `markPrice.value`; `chainHoldings.amountHuman`/`valueInMain`; `gasPrice.current`; `dexPool` prices/reserves/`feeBps`.
- **Venue-deferred (schema present; value may be unavailable on some venues):** `outcome.secondsToClose`/`payout` where a venue names no close or result; the `marginHealth` numbers; `borrowed.currentRate`/`maxBorrowable`; `position.realisedPnl`/`adlRank`; `fundingRate.nextPredicted`/`lastPaidAmount`/`lastPaidTime`; `tokenPrice.spotInMain`; `dexLpPosition.*`; `dexQuote.*`; `dexPool.volume24h`.
- **Not yet emitted (reserved):** the entire `openInterest` and `indexPrice` groups, plus `markPrice.timestamp`, `tokenPrice.fairValue`, `gasPrice.trendShort` and `gasPrice.blobBase` — these parse, and then read as unavailable on every round, so a `check` that depends on one always routes to `onUnknown`. Do not build logic on them.

Build hard risk controls on the reliable fields, and give every state an `onUnknown` route so a missing value never strands the strategy.

## Readings that must name their account

Most groups belong to one surface: a position is a futures idea, a borrowing is a margin one, so the engine knows which account to read without being told. **`accountBalance` is the exception** — the same five fields exist on spot, funding, margin and futures alike, so a reading that does not say which one it means cannot be answered. Every `accountBalance` metric therefore has to name an account type in its route:

```jsonc
"metricsSimple": {
  "accountBalance": {
    "total": { "targetAsset": "USDT", "route": { "accType": "spot" } }    // say which wallet, and which asset, is being read
  }
}
```

Leave the account type out and the metric is refused at load with a message saying so, rather than quietly reading the spot wallet and giving you a number from an account you did not mean. That also makes a field like `accountBalance.borrowed` honest: routed to spot it correctly reads zero, because a spot wallet borrows nothing. Name the asset too with `targetAsset`: in the asset scope a reading without one reads the asset being walked, and outside it, where no asset is walked, it reads as unavailable.

## See also

- [Vaults and Account Types](010-vaults-and-account-types.md) for `route`, scopes, and capability gating.
- [Limits](../050-limits.md) for the spot limit grammar these helpers extend.
