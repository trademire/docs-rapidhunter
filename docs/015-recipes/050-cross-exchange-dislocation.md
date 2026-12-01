# Cross-Exchange Dislocation

A relative-value strategy: buy on the exchange you are connected to while its price sits meaningfully **below the same asset's price across every other exchange**, and sell once that gap closes.

This is the first recipe that cannot be written with local data alone. It introduces [platform metrics](../040-metrics/025-platform-metrics.md), including a [projection](../140-glossary.md#projection) and a venue pin.

## Motivation

The same asset does not trade at the same price everywhere. Liquidity thins out, a large order sweeps one book, a withdrawal queue backs up, and for a few minutes one exchange prints a price the rest of the market does not agree with. Those gaps close, because arbitrageurs close them.

You cannot see any of this from one exchange connection. Your own orderbook looks perfectly normal while it is 1% cheap relative to everywhere else, because "cheap relative to everywhere else" is not a number your exchange publishes. The platform does publish it, as a cross-exchange aggregate, and that single number is the whole strategy.

Note what this is **not**: it is not arbitrage. You are not buying on one venue and simultaneously selling on another, and you are not moving assets between exchanges. You buy on the cheap venue and wait for it to rejoin the rest of the market, holding the position in the meantime.

## The profile

Complete profile: [`docs/examples/recipe-cross-exchange-dislocation.jsonc`](../examples/recipe-cross-exchange-dislocation.jsonc). Highlights below.

```jsonc
"metricsConstant": {
  "dislocationEntry":   -0.75,   // % below the aggregate before we buy
  "dislocationConfirm": -0.40,   // % below the aggregate the platform must also have seen
  "reversionExit":      -0.10,   // gap considered closed once we are within this of the aggregate
  "takeProfitPct":       0.50,   // % above average buy price required to sell
  "minExchanges":        5       // how many venues the aggregate must be built from
},

"metricsPlatform": {
  "aggLast": {                                  // The cross-exchange aggregate: no venue pinned
    "use": "markets.ticker.lastPrice"
  },
  "curLast": {                                  // The platform's own reading of the exchange we run on
    "use": "markets.ticker.lastPrice",
    "override": { "venue": "current" }
  },
  "exchangeCount": {                            // How many venues went into the aggregate
    "use": "markets.ticker.nrOfExchanges"
  },
  "tagIsBluechip": {                            // A list of category tags, reduced to a yes/no
    "use": "assets.assetProfile.tags",
    "project": { "contains": "bluechip" }
  }
},

"metricsFunctional": {
  "dislocationPct": "100.0 * (marketSummary.lastPrice / aggLast) - 100.0",     // Live local price vs the aggregate
  "venueGapPct":    "100.0 * (curLast / aggLast) - 100.0",                     // Platform's view of the same gap
  "profitPct":      "100.0 * (marketSummary.bestBid / balance.avgBuyPrice) - 100.0"
},

"states": {
  "gateAsset": {
    "check":     "tagIsBluechip == 1 && exchangeCount >= minExchanges",
    "onTrue":    "checkDislocation",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkDislocation": {
    "check":     "dislocationPct <= dislocationEntry && venueGapPct <= dislocationConfirm",
    "onTrue":    "dislocationBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkReversion": {
    "check":     "dislocationPct >= reversionExit && profitPct >= takeProfitPct",
    "onTrue":    "reversionAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "gateAsset",
"stateBeginSell": "checkReversion"
```

## Walkthrough

**One field, two metrics, two meanings.** `aggLast` and `curLast` both read `markets.ticker.lastPrice`. The only difference is that `curLast` pins `venue` to `"current"` while `aggLast` pins nothing at all, which makes it the aggregate over every venue the platform tracks. That is the entire trick behind the recipe: two meanings need two names, so they are written as two declarations.

**Two views of the same gap, on purpose.** `dislocationPct` compares your **live local** last price against the aggregate. It is as fresh as your exchange connection, and it is what triggers the trade. `venueGapPct` compares the **platform's** reading of your exchange against the same aggregate. It is refreshed on a schedule, so it lags a little, and that lag is useful: it means the platform also saw your venue trading low, not just one odd local print. Requiring both keeps a single bad tick from buying for you. `dislocationConfirm` is deliberately looser than `dislocationEntry` for exactly that reason.

**The breadth gate matters more than it looks.** An "aggregate" over two venues is just a second opinion, and half of it may be your own exchange. `exchangeCount >= minExchanges` refuses to trade unless the aggregate is built from enough venues to mean something. Skipping this gate is the single most common way to lose money on this idea.

**A projection turns a list into a gate.** `assets.assetProfile.tags` is a list of words, and no metric in Rapid Hunter can hold a list. `"project": { "contains": "bluechip" }` reduces it to `1` or `0` at declaration time, so `tagIsBluechip == 1` reads like any other check. The gate keeps the strategy on assets whose cross-exchange price is genuinely well sampled. See [Projections](../040-metrics/025-platform-metrics.md#projections).

**The exit is the entry, reversed.** `checkReversion` fires when `dislocationPct` has climbed back to within `reversionExit` of the aggregate, which is the gap closing, **and** `profitPct` clears `takeProfitPct` against your actual average buy price. Both conditions, because a gap can close by the rest of the market falling to meet you rather than your venue rising, and that is not a profit.

**Different entry states per side.** `stateBeginBuy` enters at the gate, so the buy path always re-checks breadth and tags. `stateBeginSell` enters straight at `checkReversion`, so an asset you already hold can always be exited even if it would no longer pass the gate today. Gating your own exit is a trap worth avoiding.

**Refresh pace looks after itself.** Nothing here says how often each number is re-read, and nothing needs to. `aggLast` and `curLast` start on a few-second cycle because the platform publishes those prices as fast-moving; the tag list starts on an hourly one because it is not. From there each one stretches while its answer keeps coming back the same and snaps back the moment it moves, so a quiet asset stops costing what a busy one costs. See [Freshness and cost](../040-metrics/025-platform-metrics.md#freshness-and-cost).

## Knobs

- **`dislocationEntry`** - how large a gap you insist on. Smaller magnitude (say `-0.30`) fires far more often, and much of it will be measurement noise rather than real dislocation. Larger magnitude trades rarely and cleanly.
- **`dislocationConfirm`** - how strictly the platform must agree with your local read. Set it equal to `dislocationEntry` for a strict two-source rule, or loosen it toward `0` to trade more on the live price alone.
- **`minExchanges`** - the breadth floor. Raise it for thinly listed assets. On a five-major asset list, `5` is comfortable.
- **`reversionExit`** / **`takeProfitPct`** - how patiently you wait for the gap to close, and the profit you require anyway. Lowering `takeProfitPct` turns over faster and gives back more to fees.
- **How often the aggregate refreshes** - the practical speed limit of the whole strategy, since you cannot react to a gap faster than the aggregate is re-read. This is not something you set: it starts from the pace the platform publishes for that value and quickens or slows itself according to how often the price is seen to move.
- **Asset list** - liquid majors listed nearly everywhere. Dislocation on a thin token usually means the token is thin, not mispriced.

## Failure modes

- **Never leaves `misc.skip`** - most likely the breadth or tag gate. Run with `console.level: "detailed"` and read `exchangeCount` and `tagIsBluechip` first; if either has no value, the platform data has not arrived yet and the first few rounds are expected to skip.
- **Fires constantly on one asset** - your exchange is simply priced differently from the rest of the market for a structural reason (a regional premium, a different quote currency behind the scenes, a withdrawal freeze). That is not a gap that closes. Remove the asset.
- **Buys, then the gap widens** - the reason your venue was cheap was real news that had not reached the aggregate yet. This is the honest risk of the strategy. Bound it with the per-asset budget, and consider a stop branch that cancels and sells when `dislocationPct` falls below roughly twice `dislocationEntry`.
- **Buys but never sells** - `takeProfitPct` and `reversionExit` are both being demanded at once. Check whether the gap closed downward (the market came to you). Loosen `takeProfitPct` or add a time-based exit using `tradesSideCurrent.last_durationHours`.
- **The profile stops loading after having worked for months** - a field it names has probably been retired or renamed in the platform catalog. A name the platform no longer publishes is refused rather than left empty, so you get a failed deploy you can act on instead of a strategy that runs and quietly never trades. Compare your paths against the [Platform Metrics Reference](../040-metrics/026-platform-metrics-reference.md) and update the declaration.
- **Tempted to route unknown to `misc.pause`** - reasonable for the buy path if you would rather be told loudly than trade blind, but do not do it on the sell path: pausing while you are holding blocks your own exit.

## Where to go next

- Swap `curLast` for a named venue (`"override": { "venue": "binance" }`) and you have a two-venue screen instead of a venue-against-market one.
- Wrap `dislocationPct` in a [temporal metric](../040-metrics/050-temporal-metrics.md) and require the gap to have persisted across several bins, which filters noise harder than the two-source rule does.
- Add a macro gate: read a market-wide series such as Bitcoin dominance and stand down when the whole market is moving, since everything dislocates at once during a broad move.
- Layer in [custom scoring](../090-custom-scoring.md) on `dislocationPct` so the widest gap in the round is funded first.
