# Momentum Scalper

Place a thin ladder of buy orders just below the best bid, in `hard` mode. Repeat on many volatile assets selected dynamically. Aim for many small wins.

This recipe introduces [functional limit order distributions](../060-order-distributions.md#functional-limit-order-distributions), [dynamic asset selection](../030-assets-and-budget.md#dynamic-assets), and aggressive [rate limits](../140-glossary.md#rate-limitations).

## Motivation

Volatile, mid-cap crypto markets have constant churn near the top of the book. A scalper places multiple thin orders one tick better than other buyers (`hard` mode), accepts immediate fills, and resets often. Volume matters more than per-trade size.

## The profile

Complete profile: [`docs/examples/recipe-momentum-scalper.jsonc`](../examples/recipe-momentum-scalper.jsonc).

```jsonc
"dynamic": {
  "enabled":   true,
  "duplex":    true,
  "priceMin":  1e-6,
  "priceMax":  100,
  "volumeMin": 100000,   // USDT volume floor — only liquid pairs
  "volumeMax": "+",
  "spreadMin": 0.05,     // % — at least 5 bps of room
  "spreadMax": 2.0,      // skip wild markets
  "maxAssets": 10        // at most 10 found assets compete at once
},

"ordersLimitFunctional": {
  "ladder": {
    "mode":   "hard",
    "counts": 5,
    "side":   "buy",
    "budget": "100%",
    "limits": { "inherit": true, "innerExtra": [], "outerExtra": [], "skippable": [] },
    "variable": "x",
    "price":    { "gapFunction": "0.1 * x", "unit": "%" },
    "budgetDistribution": {
      "enabled":      true,
      "normalize":    true,
      "distFunction": "1.0 + 0.0 * x",  // equal sized - the step variable has to appear even when it changes nothing
      "unit": "%"
    }
  }
},

"rateLimitations": {
  "sec":  2,        // target up to 2 rounds/sec per asset
  "min":  30,
  "hour": "+",
  "day":  "+"
}
```

## Walkthrough

**Asset selection is dynamic.** We do not name assets up front. `dynamic.priceMin`/`priceMax` bound where to look; `volumeMin: 100000` filters out illiquid pairs; `spreadMin: 0.05` requires at least 5 bps of headroom; `spreadMax: 2.0` rejects wild markets where 5 ticks might be 1% of price. `maxAssets: 10` keeps at most ten found assets competing at once, so a busy market cannot spread the budget over every asset that passes the filters.

**Ladder of 5 orders.** `ordersLimitFunctional` with `counts: 5` and a gap function of `0.1 * x` puts the first order 0.1% below the inner limit and each next one 0.2%, 0.3%, 0.4% and 0.5% below the one before, since gaps compound: about 0.1%, 0.3%, 0.6%, 1.0% and 1.5% below the inner limit. `budgetDistribution` is enabled and uses `distFunction: "1.0 + 0.0 * x"` (constant - the step variable has to appear in the expression even where it changes nothing), normalized — meaning each order gets 1/5 of the per-asset budget. (Want bigger orders at lower prices? Change `distFunction` to `"x"`. Want the opposite? `"1.0 / x"`.)

**`mode: "hard"` is the soul of this strategy.** Hard mode places one tick better than the next-best other-bidder at each computed price level. We are aggressive: we would rather front-run the line by a tick than wait passively.

**Aggressive rate limits.** `sec: 2` lets each asset's competition cycle run twice a second. Combined with `orderStepPercentage: 0.05` inside the action (very small replacement threshold), the ladder repositions constantly.

> **Speed is also bounded by the exchange.** `rateLimitations` is the *target* speed; the actual achievable rate is the minimum of (this target, the exchange's per-key/per-IP request limits enforced by Vault, local processing throughput). Cranking `sec` higher than the exchange will allow does not buy you anything — Vault will throttle the requests and you will start seeing rate-limit errors that the `errorHandling` block has to absorb.

**A single state.** No deep state machine here — every round, if the orderbook is ready, place the ladder. `misc.skip` covers the warm-up.

## Knobs

- **`counts`** — width of the ladder. More orders = better fill coverage, more orderbook noise.
- **`gapFunction`** — shape of the ladder. `0.1 * x` is uniform spacing; `0.05 * x^2` fans out (closer near the top, farther near the bottom).
- **`budget.default.compete`** — total per-asset exposure. With many dynamic assets, total commitment = `compete × assets matched`. Keep this small.
- **Volume floor** — the most important risk knob. Raise `volumeMin` until console shows ~10–30 matched assets, not 200.

## Failure modes

- **All orders cancelled before filling** — your replacement threshold (`orderStepPercentage`) is too tight, or `rateLimitations.sec` is too high. Slow down with `sec: 0.5`.
- **You are stuck in 50+ assets** — `volumeMin` is too low. Raise the floor; the console's filter rejection counts tell you exactly how many were filtered out.
- **Exchange rate-limits us** — drop `rateLimitations.sec` and possibly enable `errorHandling.always` with `skipAndScheduleSecs: 30`. See [Error Handling](../110-error-handling.md).
- **Capital drift to bad assets** — momentum scalpers will accumulate dust in random markets. Add a daily sweep state that issues `actionsSimple.ordersSideCurrent.cancel_all` and a market sell when `balance.held` is non-zero for more than N rounds.

## Where to go next

- Combine with the [Buy the Dip](010-buy-the-dip.md) sell-side state machine: scalp on the way up, exit on profit.
- Add a [custom scoring](../090-custom-scoring.md) section so the most volatile assets (by temporal `std`) get scanned first.
