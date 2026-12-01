# Risk-Managed Grid

A grid of buy and sell orders at fixed price levels on range-bound assets, with a [custom limit](../050-limits.md#custom-limits) that tightens as positions age, and an [error-handling](../110-error-handling.md) circuit breaker that pauses on exchange instability.

This recipe introduces [custom limits](../140-glossary.md#limit), [custom order distributions](../060-order-distributions.md#custom-limit-order-distributions), and the `errorHandling` section.

## Motivation

In a sideways market, you can profit from oscillation by leaving standing orders above and below the current price. The trick is to (a) not over-deploy if the range breaks, and (b) survive exchange outages without leaking position. This recipe handles both.

## The profile

Complete profile: [`docs/examples/recipe-risk-managed-grid.jsonc`](../examples/recipe-risk-managed-grid.jsonc).

```jsonc
"limitsCustom": {
  "ageDefendedInner": {
    "baseMetric": "tradesSideCurrent.last_durationHours",
    "baseValues":     [   0,    1,   12,   48,  168 ],
    "priceMetric":    "marketSummary.bestBid",
    "percentageOffsets":[  0,  0.5,   1,    2,    5 ],
    "side": "buy"
  }
},

"ordersLimitCustom": {
  "buyGrid": {
    "mode":   "hard",
    "counts": 4,
    "side":   "buy",
    "budget": "100%",
    "limits": { "inherit": true, "innerExtra": [], "outerExtra": [], "skippable": [] },
    "price": { "gaps": [ 0.5, 1.0, 2.0, 4.0 ], "unit": "%" },
    "budgetDistribution": {
      "enabled":   true,
      "normalize": true,
      "vals":      [ 1, 1, 2, 4 ],
      "unit":      "%"
    }
  }
},

"errorHandling": {
  "roundPauseThreshold": "20%",
  "specific": {
    "maintenance": {
      "enabled": true,
      "assets":  "all",
      "endpointOnly": true,
      "catches": ["maintenance", "unavailable"],
      "skipAndScheduleSecs": 300
    }
  },
  "always": {
    "enabled": true,
    "assets":  "all",
    "endpointOnly": true,
    "skipAndScheduleSecs": 60
  }
}
```

## Walkthrough

**Custom inner limit that tightens with age.** `ageDefendedInner` is a [custom limit](../050-limits.md#custom-limits). The `baseMetric` is `tradesSideCurrent.last_durationHours` — how long since our last trade on this asset. We map five anchor points: at 0 hours the limit sits at best bid (offset 0); after 1 hour, 0.5% below; after 12h, 1%; after 48h, 2%; after a week, 5%. Linear interpolation fills the gaps.

Net effect: fresh assets get aggressive bids; stale assets get progressively more conservative. The strategy "gives up" gracefully on assets that are not moving.

**Explicit grid via `ordersLimitCustom`.** Four buy orders with gaps of 0.5%, 1%, 2% and 4%, each taken from the order before, so they compound: about 0.5%, 1.5%, 3.5% and 7.3% below the inner limit. Budget weights `[1, 1, 2, 4]` (normalized) give 12.5%/12.5%/25%/50% of the per-asset budget — heavier on the deeper orders, same shape as DCA but with hand-tuned spacing.

**Circuit breaker.** `errorHandling.roundPauseThreshold: "20%"` pauses the whole strategy if more than 20% of competed assets fail in one round (catches exchange-wide outages immediately). `specific.maintenance` catches the word "maintenance" or "unavailable" in error messages and schedules retries 5 minutes later. `always` catches everything else and retries 1 minute later. The strategy survives glitches without operator intervention.

**Tag-driven asset list.** Same pattern as DCA: a `core` tag holds the gridded assets, default budget is 0 elsewhere.

**A loss stop per asset.** Each asset's budget counts its holding at today's price, so a falling asset is refilled after every drop. `guardLoss` is the buy begin state: `openGainPct` compares the best bid with the asset's average buy price, and once the asset is down more than `stopBuyLossPct` its buy orders are cancelled. With nothing held the reading is unknown and the grid goes on to `ready`. An asset's total cost then stays under its budget ÷ (1 − stopBuyLossPct / 100): 125 for a budget of 100 at 20%. The asset is kept, not sold, until it recovers.

**Several assets.** The grid runs on every asset of the tag with the same budget per asset and the same loss stop. Keep `budget.portfolio` at `"100%"` so the per-asset budget is always the one that applies: a lower share of a vault that grows when one asset pumps would raise every asset's budget. Fixed price bounds suit one asset only; with several, the loss stop does the floor's job.

## Knobs

- **`ageDefendedInner.baseValues` / `percentageOffsets`** — how aggressively the grid retreats with age. Steeper retreat = quicker exit from non-performing assets.
- **`price.gaps`** — the grid spacing. Tighter = more fills, smaller per-trade gain.
- **`budgetDistribution.vals`** — bias of the grid. `[1, 1, 1, 1]` = uniform; `[1, 1, 2, 4]` = bottom-weighted; `[4, 2, 1, 1]` = top-weighted (rarely a good idea on a buy grid).
- **`roundPauseThreshold`** — sensitivity of the global circuit breaker. Lower threshold = more cautious pausing.
- **`stopBuyLossPct`** — how far an asset may fall below its average buy price before the grid stops buying it. Lower = less money tied up in a falling asset, fewer refills.

## Failure modes

- **Grid never fills the deeper orders** — the asset has not actually dipped far enough. Either widen the range or accept the partial deployment as a feature.
- **Strategy keeps pausing on minor errors** — `roundPauseThreshold` is too low, or specific error categories are not being caught. Look at `console.level: "detailed"` to see the actual error strings, then add them to `catches`.
- **Stale assets accumulate** — `ageDefendedInner` will retreat to 5% under best bid by week one, but it never actually *sells*. Add a sell-side state that uses a high-duration check + `actionsSimple.ordersSideCurrent.cancel_all`.
- **Custom limit returns no value** — happens when there are no recent trades for the asset (so `last_durationHours` is undefined). Add the limit to `limitsSkippable` in the competition action, or fall back via an [alternative metric](../040-metrics/060-alternative-metrics.md).

## Where to go next

- Mirror the grid on the sell side: a symmetric `sellGrid` above best ask, fed from `balance.held` so you only attempt to sell what you have actually accumulated.
- Add a [temporal](../140-glossary.md#temporal-metric) volatility check (`std` calculator over 24h) — disable the grid when volatility is too high, since grids underperform in trending markets.
- Layer in [custom scoring](../090-custom-scoring.md) to prioritise assets where you already have a small position.
