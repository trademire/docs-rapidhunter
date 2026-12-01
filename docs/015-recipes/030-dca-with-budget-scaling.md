# DCA with Budget Scaling

Accumulate a position in a small set of "premium" assets by placing a ladder of buy orders at progressively lower prices, with progressively **larger** sizes. The deeper the dip, the more aggressive the buy.

This recipe introduces [tagged assets](../140-glossary.md#tag), the [budget cascade](../008-core-concepts.md#budget-cascade) (`byTags`), and non-uniform `budgetDistribution`.

## Motivation

Dollar-cost averaging works best when you do not dump your whole budget at the first opportunity. By weighting deeper-priced orders more heavily, you average down efficiently if the market keeps dropping and avoid full deployment on a shallow pullback.

## The profile

Complete profile: [`docs/examples/recipe-dca-with-budget-scaling.jsonc`](../examples/recipe-dca-with-budget-scaling.jsonc).

```jsonc
"fixed": {
  "enabled": true,
  "duplex":  false,
  "assetsSpecific": ["BTC", "ETH"],
  "tags": {
    "premium": ["BTC", "ETH"]
  }
},

"budget": {
  "portfolio": "100%",
  "dust": 1,
  "default": { "compete": 0, "max": 0, "tolerance": 0, "keep": 0 },
  "byTags": {
    "premium": { "compete": 200, "max": 200, "tolerance": 0, "keep": 0 }
  }
},

"ordersLimitFunctional": {
  "dcaLadder": {
    "mode":   "soft",
    "counts": 5,
    "side":   "buy",
    "budget": "100%",
    "limits": { "inherit": true, "innerExtra": [], "outerExtra": [], "skippable": [] },
    "variable": "x",
    "price":    { "gapFunction": "x", "unit": "%" },   // 1%, 2%, 3%, 4%, 5% below
    "budgetDistribution": {
      "enabled":      true,
      "normalize":    true,
      "distFunction": "x * x",                          // 1, 4, 9, 16, 25 → normalized
      "unit":         "%"
    }
  }
}
```

## Walkthrough

**Tagged budget.** `fixed.tags.premium = ["BTC", "ETH"]` labels the two assets. In `budget`, the `default` sets `compete: 0` (nothing for untagged assets) and `byTags.premium` overrides with `200` USDT per tagged asset. The [cascade](../008-core-concepts.md#budget-cascade) means BTC and ETH each get 200 USDT to work with; everything else gets nothing.

**Increasing-size ladder.** `gapFunction: "x"` puts the first order 1% below the inner limit and each next one 2%, 3%, 4% and 5% below the one before, since gaps compound: about 1%, 3.0%, 5.9%, 9.7% and 14.2% below the inner limit. `distFunction: "x * x"` sets relative weights to 1, 4, 9, 16, 25, which `normalize: true` then scales to percentages of the per-asset budget — about 1.8%, 7.3%, 16.4%, 29.1%, 45.5% respectively.

That weighting matters. If price drops 2% you commit 1.8 + 7.3 = 9.1% of the budget. If it drops 5% you commit all of it. The strategy cannot fully deploy on a 1% pullback by accident.

**`mode: "soft"`.** No tick-by-tick aggression here. We are patient — sit at the same price as the next existing buyer.

**No sell side.** This is a pure accumulator. You would run it for weeks while waiting for the price targets to fill. Sell-side logic, if you want it, is a separate state machine or even a separate profile pointed at the same assets.

## Knobs

- **`compete` (per tag)** — total budget per premium asset. Start small.
- **`gapFunction`** — spread of the ladder. `x` gives 1%/2%/3%/4%/5%; `2 * x` doubles the spacing.
- **`distFunction`** — the heart of the recipe. `x * x` is "bias toward lower prices." `x` is "linear bias." `1.0` is "uniform DCA."
- **Tag membership** — add or remove assets from the `premium` tag without touching the budget cascade.

## Failure modes

- **Top order keeps filling, lower ones do not** — your `gapFunction` is too tight for the typical volatility. Widen to `2 * x` or `3 * x`.
- **Nothing fills for days** — `mode: "soft"` is intentionally patient. If you want faster fills, switch to `"hard"`, or move the ladder closer (`gapFunction: "0.3 * x"`).
- **Hold accumulates without exit** — by design. Add a sell-side state machine using `balance.avgBuyPrice` (see [Buy the Dip](010-buy-the-dip.md) for the pattern) once you are ready.
- **Untagged asset still trades** — the `default.compete: 0` ensures untagged assets get no budget. If you see one trading, check whether it is tagged.

## Where to go next

- Try a *two-tier* DCA: a `core` tag for very large cap (BTC/ETH) at 5% gaps, plus a `satellite` tag for smaller caps at 10% gaps.
- Layer a stop-loss state using a temporal change metric over a long window (e.g. 24h). See [Buy the Dip](010-buy-the-dip.md) for the temporal pattern.
