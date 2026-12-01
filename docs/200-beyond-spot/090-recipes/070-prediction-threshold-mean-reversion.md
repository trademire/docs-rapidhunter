# Prediction Markets: Threshold Mean Reversion

Fade overreactions on a long-dated "BTC above $X" prediction market: lay passive bids below the bid after a sharp probability drop, sell into the rebound, and stand down on a hard calendar deadline so resolution never catches you holding.

This recipe builds on the prediction-market setup in [Prediction Markets](../075-prediction-markets.md) (read it first) and introduces date-based stand-downs via [constant metrics](../../040-metrics/010-constant-metrics.md) plus the Yes/No two-sided equivalence that makes "shorting" possible without a short.

## Motivation

Long-dated threshold markets — "BTC above $105,000 on January 30," Polymarket style — are slow, opinionated instruments. Their probability drifts gently for days, then a headline or a sharp spot move yanks it several points in an hour. Because the instrument is a probability and not a price, those yanks are often overreactions: a 4% spot dip does not change the odds of a three-month threshold by 10 points, but thin books and momentum traders frequently print exactly that.

Mean reversion here means something more precise than on spot. A spot pair has no anchor — "oversold" is a story. A threshold market has two: the probability must stay in [0, 1], and barring news it should move roughly as fast as the underlying's *distance to the threshold* changes. When the printed probability gaps down much faster than spot justifies, patient bids below the panic tend to get paid. The trade: wait for a sharp window drop, bid passively below the post-drop bid (never chase), exit at a modest rebound, repeat.

Two cautions shape everything below. First, sometimes the drop *is* the news — resolution risk means the probability can walk to 0 and stay there, so position sizing and a probability band matter. Second, these books are thin: a market quoting 0.42/0.46 may have a few hundred dollars near the top. Passive `soft`-mode orders are not a style choice here; they are the only way to avoid paying the spread you are trying to harvest.

## The profile

Runnable: [`recipe-prediction-threshold-mean-reversion.jsonc`](../../examples/recipe-prediction-threshold-mean-reversion.jsonc). It targets a Polymarket threshold market and runs in [fake mode](../../140-glossary.md#fake-mode).

You need a **Polymarket** vault from the platform store: Wallet Private Key (required; trading credentials are derived from it automatically), plus an optional Funder Address, the proxy wallet that holds your funds. There is no account type to pick: the node works it out from the Funder Address. The asset is the **Yes outcome token id** copied from the platform's predictions listing; the pair is `<outcomeTokenId>/USDC`, and each Yes/No outcome has its own id. See [Pairs and units](../075-prediction-markets.md#pairs-and-units) for the Kalshi and Limitless equivalents.

### Highlights

The thresholds, the band, and the deadline all live in constants — including an ISO-8601 date, which Rapid Hunter converts to Unix seconds so it can be compared against the `now.totalSecs` metric:

```jsonc
"metricsConstant": {
  "dipPct": -8,             // window drop that counts as an overreaction
  "reboundPct": 4,          // exit gain target over average entry
  "probFloor": 0.15,        // no trading below this probability
  "probCeil": 0.85,         // no trading above this probability
  "exitBySecs": "2026-11-30T22:30:00"        // stand down for good at 22:30 UTC on 30 November - see the note below
},

"metricsSimple": {
  "now": { "totalSecs": true }
},

"metricsTemporal": {
  "probWindow": {
    "use": "marketSummary.lastPrice",
    "binSecs": 300,
    "counts": 24,           // 24 x 5 minutes = 2 hours of context
    "minimumBins": 6,
    "calculate": { "change": "change" }
  }
}
```

The entry is a small passive ladder that *starts* below the bid — the inner buy limit itself carries a 1% offset, so even the first rung never touches the spread:

```jsonc
"limitsSimple": {
  "innerBuy": { "refMetric": "marketSummary.bestBid", "percentageOffset": 1, "side": "buy" },
  "outerBuy": { "refMetric": "marketSummary.bestBid", "percentageOffset": 6, "side": "buy" }
},

"ordersLimitFunctional": {
  "reversionLadder": {
    "mode":   "soft",
    "counts": 3,
    "side":   "buy",
    "budget": "100%",
    "limits": { "inherit": true, "innerExtra": [], "outerExtra": [], "skippable": [] },
    "variable": "x",
    "price":    { "gapFunction": "1.5 * x", "unit": "%" },
    "budgetDistribution": {
      "enabled":      true,
      "normalize":    true,
      "distFunction": "x",        // deeper rungs get more budget
      "unit":         "%"
    }
  }
}
```

## Walkthrough

**The deadline gate comes first, on both sides.** `buyDeadline` checks `now.totalSecs < exitBySecs`. While true, the machine proceeds; once the cut-off passes, the buy side routes to `ordersSideCurrent.cancel_all` (pull every resting bid) and the sell side's `sellDeadline` routes straight to the `exitRebound` action (unload at the book, profit or not). Contracts expire — a profile that cannot say "we are done with this market" will eventually hold a binary through resolution.

> **What this gate does.** A date constant becomes Unix seconds, and `now.totalSecs` is the Unix time of the round, so the pair above is a **one-off** calendar deadline: once 22:30 UTC on 30 November passes, the strategy stands down for good, which is what a resolving contract needs. For a daily trading-hours limit instead, compare `now.hours` and `now.minutes`.

**The band keeps you out of the endgame.** `buyBand` requires `bestBid >= probFloor && bestAsk <= probCeil`. Below 0.15 or above 0.85 the market is no longer pricing uncertainty; it is pricing the resolution, and "mean" stops meaning anything. A drop from 0.12 to 0.06 is not an overreaction to fade — it is the outcome arriving. The band also sidesteps the worst of tick-granularity distortion at extreme prices.

**The trigger is a window drop, not a level.** `buyDip` fires when `probWindow.change <= dipPct` — the probability fell more than 8% (relative) across the two-hour window. Same mechanism as [Buy the Dip](../../015-recipes/010-buy-the-dip.md), retuned: five-minute bins over two hours catch the headline-shaped gap while ignoring per-print noise, and `minimumBins: 6` keeps the first half hour after launch in `onUnknown` (which routes to `misc.skip`, never `misc.pause`).

**Passive entry, scaled deeper.** The 3-rung `soft` ladder sits roughly 1.5%, 3%, and 4.5% below an inner limit that is itself 1% under the post-drop bid, with `distFunction: "x"` weighting budget toward the deeper rungs. If the panic continues through the ladder, the average entry improves; if the rebound starts immediately, only the smallest rung filled and the exit is quick. `orderStepPercentage: 0.3` keeps the ladder from churning every time the bid wobbles a tick.

**The exit is patient.** `sellRebound` uses the familiar `100 * (bestBid / avgBuyPrice) - 100 >= reboundPct` test against your actual average entry, and `exitRebound` posts one `soft` ask near the top of the book. Mean reversion on probabilities pays in small, frequent increments — a 0.40 entry exiting at 0.42 is a 5% round trip, which on these books is a good day's work per cycle.

### Two-sided by construction: the Yes/No equivalence

A binary market gives you a clean way to fade moves in *either* direction without any short-selling machinery. The Yes and No tokens of one market satisfy `price(Yes) + price(No) = 1` (minus spread), so **buying No at probability p is exactly the trade of shorting Yes at 1 - p**. On Kalshi this is explicit — `KXBTCD-26JAN3017-T105000-YES/USD` and `...-NO/USD` are two listed sides of one book, and a bid on NO at 0.38 is economically the same order as an offer on YES at 0.62. On Polymarket and Limitless, each outcome is its own token id, so you simply list the No token in `assetsSpecific` instead.

Practical upshot for this recipe: to fade upward overreactions (probability gaps *up* too fast), you do not add sell-side shorting logic — you run the very same profile against the opposite outcome token, whose price gapped *down*. One mental model, one code path, both directions. If you run both tokens of the same market simultaneously, remember they are perfectly anti-correlated: cap the combined budget as if it were one position, not two.

## Knobs

- **`dipPct`** — the overreaction bar. At `-8` on a 0.45 market you need a ~3.5-point drop in two hours. Tighten to `-12` for headline-only entries; loosen below `-5` and you are buying ordinary drift.
- **`reboundPct`** — patience versus turnover. Modest values (3-5) match how far thin books actually bounce; double-digit targets routinely decay back into losses while you wait.
- **`probFloor` / `probCeil`** — the no-trade band. Widen to [0.10, 0.90] only on deep markets; tighten to [0.25, 0.75] for long-shots where the tails are pure resolution bets.
- **`exitBySecs`** — the moment, in UTC, the strategy stands down for good. Set it ahead of the contract's resolution.
- **Ladder shape** (`counts`, `gapFunction`, `distFunction`) — deeper and steeper survives bigger panics but ties up budget; see the same trade-off in [DCA with Budget Scaling](../../015-recipes/030-dca-with-budget-scaling.md).

## Failure modes

- **The dip was information.** The probability gaps down, your ladder fills, and the market never comes back — because the move was right. The band, the small `compete`, and the deadline cap the damage, but no parameter removes this risk; it is the price of being a mean-reversion seller of panic. If a market keeps knifing through your full ladder, stop fading it.
- **Resolution and the deadline.** A forced exit close to resolution sells into the most one-sided book of the market's life, so you want to be out days early: set `exitBySecs` well ahead of the close, or gate on the market's own close with `outcome.secondsToClose` (for example `outcome.secondsToClose > 259200` for three days). After resolution the outcome stays loaded and its readings answer (`outcome.isOpen` 0, `outcome.payout` 1 or 0), but it no longer trades: expect skips and absorbed venue errors until you re-point the profile. Shares still held then are valued at what they paid; winning Polymarket shares count at 1 each until claimed: with the vault's Claim Winnings operation, by the vault itself when it is set to, or on Polymarket's site. The strategy does not claim; see [Claiming winnings](../075-prediction-markets.md#claiming-winnings-and-allowing-trading).
- **An outcome outside the venue's list.** Polymarket lists five pages of sampled markets in bulk. An outcome named in `fixed.assetsSpecific` is read on its own by its token id, so it trades even when it is not among them; the Limitless variant also needs the market's name in `fixed.marketNames`. See [Choosing outcomes](../075-prediction-markets.md#choosing-outcomes-fixedassetsspecific-and-fixedmarketnames).
- **Tick size versus the ladder.** Polymarket tick sizes vary per market (0.1 / 0.01 / 0.001 / 0.0001). On a coarse-tick market, rungs 1.5% apart at a 0.40 price may round to the *same* cent — the ladder collapses to one level with `orderCountPerPrice: 1`. Check the market's tick in the predictions listing and verify computed rung prices in fake mode.
- **Minimum order sizes.** With ~5 shares minimum on Polymarket, the shallowest rung of a 50-USDC ladder is fine at mid prices but can fall under the venue minimum near `probCeil`. If the console shows rejected smallest rungs, raise `compete` or reduce `counts`.
- **Fees on the Kalshi variant.** Kalshi's taker fee scales with `price * (1 - price)` and peaks at 0.50 — precisely where threshold markets spend most of their life. It now shows in `market.feeTakerPercentage`, and makers pay none on most Kalshi markets. This recipe's `soft` orders rest in the book, so they are usually makers; an order that takes the book pays the fee, and a 4% rebound target can lose a meaningful slice to it near the middle of the range. Add `market.feeTakerPercentage` to the rebound check, or widen `reboundPct` there. On Polymarket a taker fill carries the venue's fee while the fee readings stay at 0. See [Fees](../075-prediction-markets.md#fees).
- **Thin-book illusions.** A two-hour `change` computed from `lastPrice` can be one lonely 50-share print. If fake-mode entries look hair-triggered, lengthen `binSecs` or require depth: add a [`depthSideCurrent`](../../040-metrics/020-simple-metrics.md) metric to the entry check so you only fade drops that left actual bids behind.

## Where to go next

- Run the [Hourly Up-Down Momentum](060-prediction-hourly-updown-momentum.md) recipe alongside this one: momentum on expiring hourlies and reversion on long-dated thresholds are complementary temperaments sharing one vault.
- Replace the fixed token with [dynamic selection](../../030-assets-and-budget.md#dynamic-assets) bounded by `priceMin: 0.15` / `priceMax: 0.85` and a volume floor, and let the strategy fade overreactions across every listed threshold market that qualifies. Dynamic selection only sees the markets in the venue's bulk list.
- Add a `probWindow.avg` calculator and require the post-drop price to sit below the window average — a cheap "are we actually below the mean?" sanity gate. See [Temporal Metrics](../../040-metrics/050-temporal-metrics.md).
