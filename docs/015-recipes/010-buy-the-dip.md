# Buy the Dip

A simple mean-reversion strategy: when a tracked asset's price drops more than X% over a moving window, place a buy order. Take profit on the way up.

This recipe is the natural next step after the [Getting Started tutorial](../012-getting-started.md). It introduces [temporal metrics](../140-glossary.md#temporal-metric) for the first time.

## Motivation

Liquid assets often pull back briefly after a sharp run, then revert. If we can detect those pullbacks reliably and exit at modest profit, we capture the rebound without holding direction risk.

## The profile

Complete profile: [`docs/examples/recipe-buy-the-dip.jsonc`](../examples/recipe-buy-the-dip.jsonc). Highlights below.

```jsonc
"metricsConstant": {
  "dipThreshold":   -3.0,    // % drop needed to consider buying
  "takeProfitPct":   1.5,    // % above average buy price to sell
  "windowMins":      60      // lookback for the drop
},

"metricsSimple": {
  "marketSummary":  { "bestBid": true, "bestAsk": true, "lastPrice": { "approximate": true } },
  "balance":        { "avgBuyPrice": true, "converted_total": true }
},

"metricsTemporal": {
  "priceWindow": {
    "use":         "marketSummary.lastPrice",
    "binSecs":     60,
    "counts":      60,        // 60 bins × 60s = 60 minutes
    "minimumBins": 5,
    "calculate":   { "change": "change" }   // change over the whole window
  }
},

"states": {
  "checkBuy": {
    "check":     "priceWindow.change <= dipThreshold",
    "onTrue":    "scoopBid",
    "onFalse":   "checkSell",
    "onUnknown": "misc.skip"
  },
  "checkSell": {
    "check":     "100 * (marketSummary.bestBid / balance.avgBuyPrice) - 100 >= takeProfitPct",
    "onTrue":    "scoopAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
}
```

## Walkthrough

**Tracking the dip.** `priceWindow` watches `marketSummary.lastPrice` over a 60-minute window split into 60 one-minute bins (`binSecs: 60`, `counts: 60`). The `change` calculator gives the percent change from the start of the window to now. When that change goes below `dipThreshold` (a negative number), the asset has dropped enough to trigger our buy.

**Two states, two paths.** On every scan, `checkBuy` evaluates the temporal change. If we are in a dip, dispatch the buy [competition action](../140-glossary.md#competition-action) (`scoopBid`). If not, fall through to `checkSell`, which compares the current best bid to our `balance.avgBuyPrice` (i.e. average price across our actual trade history). If we are up enough, dispatch the sell action.

**Why temporal change vs storing the high.** Rapid Hunter does not have user-writable state across rounds — but it does have temporal metrics, which *are* round-spanning state. We get "remember the price an hour ago" for free.

**Why `balance.avgBuyPrice` for take-profit.** Comparing best bid to your actual buy basis (rather than a fixed price) makes the strategy robust across multiple fills at different prices.

## Knobs

- **`dipThreshold`** — how deep a pullback you require. Smaller magnitude (e.g. `-1.5`) fires more often, with smaller average gain per trade.
- **`takeProfitPct`** — how aggressively you exit. Lower → faster turnover, smaller per-trade gain.
- **`windowMins`** (and `priceWindow.counts`) — longer windows catch slower mean-reverting moves; shorter windows react to intraday noise.
- **Asset list** — start with 2–5 highly liquid majors. Adding low-cap tokens makes the strategy fragile (one bad news cycle = stuck position).

## Failure modes

- **Always in `misc.skip`** — your `dipThreshold` is too aggressive for the window. Watch the console with `level: "detailed"` and check what `priceWindow.change` actually reads.
- **Buys at the bottom, sells too late** — `takeProfitPct` is too high or your `mode` is `"hard"` (insistent on beating the orderbook). Use `"soft"` for passive exits.
- **Buy fills, then the asset keeps dropping** — known limitation of mean-reversion. Mitigate with a stop-loss state (extend the machine to a third state that triggers `actionsSimple.ordersSideCurrent.cancel_all` plus a market sell when the drop exceeds `2 × dipThreshold`).
- **Temporal not ready** — first few rounds will return `onUnknown` until enough bins accumulate (`minimumBins`). This is expected. Do not pause; skip.

## Where to go next

- Layer in a volume filter using [Dynamic Assets](../030-assets-and-budget.md#dynamic-assets) to auto-include liquid assets.
- Add a "tighten exit when held too long" branch using `balance.held` and a temporal duration metric.
