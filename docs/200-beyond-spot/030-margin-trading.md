# Margin Trading

> **Prerequisite:** [Vaults and Account Types](010-vaults-and-account-types.md). Margin uses the `margin-cross` / `margin-isolated` account types and the `route` qualifier.

Margin trading adds leverage by borrowing against collateral. In Rapid Hunter there are **two things to manage**, and they are independent:

1. **Orders on a margin account** — identical to spot competition, just routed to a `margin-*` account type.
2. **The borrowed amount** — a declarative *target* the strategy converges toward by borrowing or repaying.

## Cross vs isolated

| | `margin-cross` | `margin-isolated` |
| --- | --- | --- |
| Collateral | One shared pool across all pairs | Per-pair, ring-fenced |
| [Scope](010-vaults-and-account-types.md#scopes-and-scan-units) | `asset` (e.g. `BTC`) | `tradePair` (e.g. `BTC/USDT`) |
| Liquidation | Account-wide | Affects only that pair |
| `route` needs | `accType: "margin-cross"` | `accType: "margin-isolated"` + the pair |

Declare the capability on the vault alias: `capMarginCross` and/or `capMarginIsolated`.

## Trading on margin

Margin orders reuse the entire spot machinery — [limits](../050-limits.md), [order distributions](../060-order-distributions.md), and [competition actions](../070-actions.md). The only change is routing the competition action (and its distributions) to a margin account type:

```jsonc
"actionsCompetition": {
  "marginMakeBtc": {
    "route":             { "vault": "primary", "accType": "margin-cross" },
    "budgetFactor":      1.0,
    "rateFactor":        1.0,
    "limitsInner":       ["atBestBid"],
    "limitsOuter":       ["fivePctBelow"],
    "orderStepPercentage": 0.1,
    "orderCountPerPrice":  1,
    "orderDistribution": ["passiveBid"]
  }
}
```

For isolated margin, the pair comes from the `tradePair` scope; the borrow target carries it explicitly (below).

## Borrow targets — the `borrowed` block

The amount you have borrowed is a resource you converge, just like a position. Declare one entry per `(vault, accType, asset, isolatedTradePair)`:

```jsonc
"borrowed": {
  "usdtCrossBorrow": {
    "route":             { "vault": "primary", "accType": "margin-cross" },
    "asset":             "USDT",
    "isolatedTradePair": null,                 // null for cross; "BTC/USDT" for isolated
    "target": {
      "amountStrategy":  "fixedNotional",       // fixedNotional | fixedQuantity | fromMetric | fromExpression
      "amountValue":     "20%",                 // 20% of the account's equity, here
      "maxAmount":       "50%"                  // hard cap; never borrow beyond this
    },
    "tolerance": "2%"
  }
}
```

| Field | Meaning |
| --- | --- |
| `route.accType` | `margin-cross`, `margin-isolated`, or `margin-portfolio`. |
| `isolatedTradePair` | **Required** for `margin-isolated` (e.g. `"BTC/USDT"`); **must be `null`** otherwise. |
| `target.amountStrategy` / `amountValue` | How much to borrow. `fixedNotional` = a value/percent of equity; `fixedQuantity` = a raw amount; `fromMetric`/`fromExpression` = computed (see [Computed amounts](#computed-amounts)). |
| `target.maxAmount` | A hard ceiling, independent of the strategy. |
| `tolerance` | Dead-band; within it, no borrow/repay is emitted. |

### Computed amounts

Every amount in Part II is written as a strategy and a value: `amountStrategy` and `amountValue` here, `sizeStrategy` and `sizeValue` on a position, `marginAmountStrategy` and `marginAmountValue` for isolated margin, `liquidityStrategy` and `liquidityValue` on a liquidity position. Two of the strategies compute the amount:

- `fromMetric` names a metric in the value field: `"amountStrategy": "fromMetric", "amountValue": "wantedLoan"`.
- `fromExpression` takes an expression over metrics. Write it in the value field, `"amountStrategy": "fromExpression", "amountValue": "wantedLoan * 0.5"`, or in the matching expression field (`amountExpression`, `sizeExpression`, `marginAmountExpression`, `liquidityExpression`) instead. Writing it in both, or leaving it empty, is refused at load, and an expression field is refused with any other strategy.

> **What a computed amount can read outside the asset scope.** A computed amount reads its metrics for the asset being walked. Loans, positions, chain amounts, DEX amounts, and lending and staking targets are worked out outside the asset scope, and so is an earn target reached from the `default` state, where no asset is walked. There a computed amount can read constants, readings pinned to what they are about (`targetAsset`, `route.contractSymbol`, `route.earned`, `route.lent`, `route.staked`), and readings that never look at an asset, such as the `now`, `vaultPortfolio`, `gasPrice`, `chainHoldings`, `dexPool`, `lent` and `staked` groups and contract readings. A reading that needs the walked asset has nothing to read there, so pin it or leave it out.

### Converging it — `actionsBorrow`

An `actionsBorrow` action references one or more `borrowed` entries and converges them. **Direction is implicit:** if live < target it borrows; if live > target it repays.

```jsonc
"actionsBorrow": {
  "reconcileUsdtBorrow": {
    "borrowed":   ["usdtCrossBorrow"],
    "rateFactor": 1.0
  }
}
```

Borrowing is walked by the **trade-pair scope**, which enters at a state named `default` (see [State-machine entry per scope](010-vaults-and-account-types.md#state-machine-entry-per-scope)). Isolated entries get one scan unit per market; cross entries share a single unit, since they belong to no market. `stateBegin` configures the asset scope only, so routing a borrow action from there does nothing.

> **Limits are not read here yet.** `actionsBorrow` accepts a `limits` block but nothing consults it, so a guard written there would look attached and never fire. Declaring one is refused at load time rather than accepted silently — put the guard in the state `check` instead, as shown below. The same applies to `actionsPosition`, `actionsChain` and `actionsDex`.

## Margin-health metrics and the health guard

```jsonc
"metricsSimple": {
  "marginHealth": {
    "marginLevel":   true,    // higher is healthier (venue-specific)
    "marginRatio":   true,    // inverse, used by some venues
    "totalEquity":   true,
    "freeMargin":    true,
    "usedMargin":    true,
    "warningLevel":  false,
    "liquidationLevel": false
  },
  "borrowed": {
    "amount":          true,
    "interestAccrued": true,
    "currentRate":     true,   // hourly/daily borrow rate
    "rateUpdatedAt":   false,
    "maxBorrowable":   false
  }
}
```

Guard borrowing by reading margin health straight from the state `check`. The reading is a metric, so it belongs in an expression:

```jsonc
"states": {
  "default": {
    "check":     "marginHealth.marginLevel > 1.5",   // stand down when the account thins
    "onTrue":    "reconcileUsdtBorrow",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
}
```

A `check` that reads `unknown` routes to `onUnknown`, so a venue that does not report `marginLevel` parks the strategy on `misc.skip` rather than borrowing blind.

> **The named limit helpers are refused.** `marginHealthFloor`, `liquidationDistance`, `leverageCap`, `gasCeilingGwei`, `slippageCap` and `chainBalanceFloor` are parsed and checked, but nothing works them out, so a profile declaring one is refused at load time. Write the guard as an expression over metrics, as above. Note that a non-asset `check` can only read some metric families - see [what a non-asset state check can read](080-metrics-and-limits-reference.md#what-a-non-asset-state-check-can-read).

> **Availability.** The `marginHealth` numbers, `borrowed.currentRate`, and `maxBorrowable` are populated per venue and may read as unavailable on some exchanges today. Build hard risk limits on the fields your venue reports, and keep `skippable` on health-based limits so a missing value never strands the strategy. See the [reference](080-metrics-and-limits-reference.md#new-metric-groups-metricssimple).

## Driving it from the state machine

Cross-margin borrow lives in the `asset` scope; isolated in `tradePair`. A state's `check` is a **metric** condition. Because the borrow action already stays quiet within its tolerance, the check carries both your permission to manage it and your risk guard:

```jsonc
"states": {
  "manageBorrow": {
    "check":     "marketSummary.bestBid > 0 && marginHealth.marginLevel > 1.5",
    "onTrue":    "reconcileUsdtBorrow",          // name the actionsBorrow entry directly
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBegin": { "asset": { "buy": "manageBorrow", "sell": "manageBorrow" } }
```

State `check` expressions read **metrics** only — never limits. Since the action's `limits` block is not consulted, the margin-health guard has to live in the check, which is where the expression above puts it.

## Worked example

[`example-margin-borrow.jsonc`](../examples/example-margin-borrow.jsonc) — borrow USDT on cross-margin toward a 20 %-of-equity target (capped at 50 %), with a margin-health floor that suspends borrowing when the account is thin.

## What to watch

- For `margin-isolated`, `isolatedTradePair` is **required** and `route.accType` must be `margin-isolated`; for cross it must be `null`. A mismatch is rejected at startup.
- `maxAmount` is a safety cap that overrides the strategy — keep it conservative.
- Borrowing increases liquidation risk. Always gate the state that routes to `actionsBorrow` on a margin-health condition, as shown above; the named limit helpers that used to be suggested here are refused at load time.

## Next

- [Futures and Perpetuals](040-futures-and-perpetuals.md) — positions as a resource, leverage, and funding rates.
