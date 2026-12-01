# Prediction Markets: Hourly Up-Down Momentum

Trade the final stretch of an hourly "BTC up or down" prediction market: join the leading side once its probability is high and still climbing, cap the budget hard, and be flat again before the contract closes.

This recipe introduces **prediction-market vaults** (Polymarket, Kalshi, Limitless), wall-clock gating with the [`now` metric group](../../040-metrics/020-simple-metrics.md), and a forced-exit [state machine](../../140-glossary.md#state) built around a contract that expires every hour.

## Motivation

An hourly up-down market asks one question — "will BTC close this hour above its open?" — and resolves it sixty minutes later. Each side of the question trades as an **outcome token** priced between 0 and 1: a share of the winning side pays exactly 1 unit of the quote asset (USDC on Limitless and Polymarket, USD on Kalshi), a share of the losing side pays 0. The price *is* the market's probability estimate.

That changes what momentum means. On a spot pair, a 2% move says little about where price ends the day. On an hourly binary, the probability must finish at 0 or 1 within the hour — so in the final stretch, a leading side tends to keep drifting toward certainty as the remaining time for a reversal evaporates. Buying the leader at 0.62 with fifteen minutes left is a bet that "ahead now" converts to "ahead at the close" more often than 62% of the time. The edge, when it exists, is small and mechanical: enter late (when the picture is clearer), demand that the probability is still rising (not just high), and never hold into the close unless you intend to take resolution risk.

The flip side is brutal and worth stating up front: a losing side goes to **zero**, not "down a bit." Every entry must therefore be small, time-boxed, and backed by an exit chain that fires without hesitation. That is exactly what the state machine is for.

## The profile

Runnable: [`recipe-prediction-hourly-updown-momentum.jsonc`](../../examples/recipe-prediction-hourly-updown-momentum.jsonc). It targets a Limitless hourly BTC market and runs in [fake mode](../../140-glossary.md#fake-mode).

### What you need first: a prediction vault

Prediction markets trade through a prediction vault on Polymarket, Kalshi or Limitless, added in the platform store. [Prediction Markets](../075-prediction-markets.md) covers the setup: the credentials each provider asks for, how outcomes are named as pairs, ticks and minimums, the approvals a wallet needs, outcomes outside a venue's list, and the readings for close time and result. Read it first. One point matters most here: the asset is the outcome token id (or the Kalshi ticker) copied from the platform's predictions listing. Hourly and daily BTC/ETH up-down markets are Limitless's specialty, which is why this recipe defaults there.

### Highlights

The asset list is the outcome token id, and the [portfolio asset](../../140-glossary.md#portfolio-asset) is the quote side of the pair:

```jsonc
"portfolioAsset": "USDC",

"vaults": {
  "aliases": {
    "predict": {
      "default": true,
      "include": ["limitless"],     // or ["kalshi"] with portfolioAsset "USD"
      "exclude": [],
      "matchAuto": true,
      "matchManual": false,
      "tolerancePercentage": 1.0,
      "requires": { "capPrediction": true }   // a prediction venue, with the spot grant
    }
  }
},

"fixed": {
  "enabled": true,
  "duplex": true,
  "assetsSpecific": [
    // placeholder, not a real market - paste your market's token id here
    "70000000000000000000000000000000000000000000000000000000000000000000000001"
  ]
}
```

That 77-78 digit number is not a formatting accident: on Polymarket and Limitless every Yes/No outcome is identified by its token id, and that id *is* the asset symbol — there is no shorter name. Copy the exact id for your market from the platform's predictions listing rather than typing it. (Kalshi differs: its outcomes use readable tickers like `KXBTCD-26JAN3017-T105000-YES`.) The alias requires [`capPrediction`](../010-vaults-and-account-types.md#capabilities--the-requires-gate), which only a vault on a prediction venue that holds the spot grant meets.

All decision thresholds live in [constants](../../140-glossary.md#constant-metric), and the wall clock is just another metric:

```jsonc
"metricsConstant": {
  "entryProb": 0.62,        // join only at/above this probability
  "stopProb": 0.55,         // momentum failed — exit
  "takeProfitPct": 6,       // exit on a 6% gain over average entry
  "windowStartMin": 35,     // no entries before minute 35
  "standDownMin": 54        // from minute 54: cancel bids, clear out
},

"metricsSimple": {
  "now": { "minutes": true }    // minute of the hour, 0..59
},

"metricsTemporal": {
  "probWindow": {
    "use": "marketSummary.lastPrice",
    "binSecs": 30,
    "counts": 10,             // 5 minutes of drift context
    "minimumBins": 4,
    "calculate": { "change": "change" }
  }
}
```

The exits that have to happen price themselves at the best bid, so they take the bids already waiting instead of resting an ask that may never fill:

```jsonc
"limitsSimple": {
  "rushSellInner": { "refMetric": "marketSummary.bestBid", "percentageOffset": 0, "side": "sell" },
  "rushSellOuter": { "refMetric": "marketSummary.bestAsk", "percentageOffset": 0, "side": "sell" }
},

"ordersLimitSimple": {
  "rushExit": {
    "mode": "direct",         // the computed price as it is: the best bid
    "limits": { "inherit": true, "innerExtra": [], "outerExtra": [], "skippable": [] },
    "price": "0%",
    "budget": "100%",
    "side": "sell"
  }
}
```

## Walkthrough

**The buy chain is three gates deep.** `buyWindow` checks `now.minutes >= windowStartMin && now.minutes < standDownMin` — the strategy only hunts in the minute-35-to-54 stretch, when the hourly picture has mostly formed but there is still time to get filled and get out. `buyThreshold` then requires `marketSummary.bestBid >= entryProb`: we want a clear leader, not a coin flip. `buyDrift` finally requires `probWindow.change > 0` over the last five minutes — high *and still rising*. Only then does the `joinLeader` [competition action](../../140-glossary.md#competition-action) place a single `hard`-mode bid at the top of the book.

**The stand-down is wired into `onFalse`.** When `buyWindow` reads false — before the window opens or after `standDownMin` — the buy side routes straight to the simple action `ordersSideCurrent.cancel_all` (declared in `actionsSimple`), so no resting bid survives outside the window. Early in the hour this cancels nothing and costs nothing; late in the hour it is the difference between a controlled exit and an accidental fill at minute 58.

**The sell chain is an exit ladder in priority order.** `sellForcedExit` fires first: at or past `standDownMin`, dump via `exitAtBid` regardless of profit — this profile does not hold through resolution. Otherwise `sellStop` checks whether the bid has sunk back to `stopProb` (the momentum thesis failed; a binary that slips from 0.62 toward 0.50 is telling you the hour is back in play). Only then does `sellTakeProfit` look for the pleasant case, the same `100 * (bestBid / avgBuyPrice) - 100 >= takeProfitPct` comparison used in [Buy the Dip](../../015-recipes/010-buy-the-dip.md). The forced exit and the stop both sell through `exitAtBid`, a `direct` order at the best bid: when this strategy wants out, an ask that waits for a buyer in the last thin minutes is no exit. Only the take-profit posts a `hard` ask through `exitShares`, as a gain can wait for a buyer.

**Why `change` works on probabilities.** The temporal `change` calculator reports percent change of the window's close versus its open. On a 0.60 token, a move to 0.63 reads as +5 — perfectly serviceable as "the leader is still gaining." No new metric kinds are needed; prices between 0 and 1 flow through [temporal metrics](../../040-metrics/050-temporal-metrics.md) like any other price.

**One contract per session, or the whole series.** `fixed.assetsSpecific` pins one specific hourly contract. When the hour rolls over, that market resolves and a *new* token id (or Kalshi ticker) takes its place, and a pinned outcome does not chase it: pick the next contract in the predictions listing, update the one id in `assetsSpecific`, and relaunch, treating the profile as a per-session tool. To follow the hours instead, name the series in place of the contract, as a [series](../075-prediction-markets.md#following-a-series-fixedseries):

```jsonc
"fixed": {
  "enabled": true,
  "duplex": true,
  "assetsSpecific": [],
  "series": {
    "market": { "series": "btc-hourly-price", "side": "yes", "price": 0.5 }   // Limitless's hourly BTC series, the Up side
  }
}
```

The strategy then trades the contract open now and picks the next one once it closes. On Kalshi, name a series ticker such as `KXBTCD` with `portfolioAsset` `"USD"`; on Polymarket, the series' slug or id.

**The Kalshi variant.** Switch `include` to `["kalshi"]`, `portfolioAsset` to `"USD"`, and the asset to the ticker leg, e.g. `KXBTCD-26JAN3017-T105000-YES` (the `-YES` and `-NO` legs are separate assets). Write the outcome as the listing names it, without the `/USD`: [asset names](../../030-assets-and-budget.md#asset-names) may carry its dashes, and a dot where a strike has one. Mind two differences: prices move in whole cents, so at 0.62 one tick is about 1.6% of price — percentage offsets and `orderStepPercentage` below that granularity simply behave as "one tick." And Kalshi charges takers a fee that scales with `price * (1 - price)`, largest near 0.50 — it eats thin scalps around the coin-flip zone, which is one more reason this recipe enters at 0.62 rather than 0.51. The fee now shows in `market.feeTakerPercentage`; makers pay none on most Kalshi markets. See [Fees](../075-prediction-markets.md#fees).

## Knobs

- **`entryProb`** — the conviction bar. Raising it toward 0.70 means fewer, safer entries with less room left to profit (you are paying 0.70 for a maximum of 1.00). Lowering it toward 0.55 turns the strategy into coin-flip chasing; do not.
- **`windowStartMin` / `standDownMin`** — the session shape. A later start sees a clearer picture but fewer opportunities; pushing `standDownMin` past ~57 risks unfilled exits in a fast book. Keep at least a 3-4 minute buffer before the close.
- **`stopProb`** — the failure line. The gap between `entryProb` and `stopProb` is your per-trade risk in probability terms; 5-7 points is sensible for hourlies.
- **`probWindow`** (`binSecs` x `counts`) — drift memory. Shorter windows (2-3 minutes) react faster but get faked out by single prints; longer windows make the drift gate lag the entry threshold.
- **`budget.default.compete`** — the only knob that decides how much you can lose in one bad hour. A losing side pays zero; size like it.

## Failure modes

- **Holding through resolution.** If the strategy is down and `standDownMin` arrives, `exitAtBid` sells into the best bid — which can be ugly, but the alternative is a binary settlement at 0 or 1. If you see positions surviving past minute 55 in the console, either the bids were too thin to take the whole position or the exit is not priced at the bid: check that `rushSellInner` references `bestBid` with offset 0, that `rushExit` keeps `direct` mode, and that the action's `orderStepPercentage` is not freezing updates.
- **The contract rolled and the profile went quiet.** After the hour closes, the pinned outcome stays loaded and its [readings](../075-prediction-markets.md#readings-close-time-status-result-and-probability) keep answering (`outcome.isOpen` reads 0, `outcome.payout` 1 or 0 once resolved), but it no longer trades; expect skips or venue errors in the console (absorbed by `errorHandling.always`). That is the cue to re-point `assetsSpecific` at the next hourly contract, as a pinned outcome does not find it; with the series named in `fixed.series` the strategy moves on by itself.
- **Held through resolution.** If the forced exit could not sell everything, the shares are still held when the result comes in. Kalshi settles them by itself. On Limitless and Polymarket winning shares stay in the wallet and count at 1 each in the vault's value until they are claimed, with the vault's Claim Winnings operation, by the vault itself when **Claim winnings by itself** is on, or on the venue's own site; the strategy does not claim. See [Claiming winnings](../075-prediction-markets.md#claiming-winnings-and-allowing-trading). Losing shares are worth nothing.
- **The outcome is not in the venue's list.** Limitless lists only its 250 highest-value markets, and a fresh hourly market may not be among them. An outcome named in `assetsSpecific` is read on its own, but Limitless finds its market only by name: if the console says its market does not exist, add the outcome to `fixed.marketNames` with its market's name (the platform writes it when you pick the outcome from its listing). Kalshi and Polymarket outcomes load by their ticker or id alone. See [Choosing outcomes](../075-prediction-markets.md#choosing-outcomes-fixedassetsspecific-and-fixedmarketnames).
- **Entries at 0.9+.** If you loosen the time window but keep `entryProb` modest, late-hour leaders will often already trade at 0.90+, where the remaining upside cannot pay for the occasional reversal to zero. If console fills cluster above ~0.80, tighten `standDownMin` or add an upper probability bound to `buyThreshold` (e.g. `&& marketSummary.bestBid <= 0.85`).
- **Tick coarseness eats the logic.** On Kalshi, `0.1%` price steps and a 6% take-profit translate to a handful of cents. Verify in fake mode that computed order prices actually differ by at least one tick between rounds; if the console shows constant cancel/replace churn at the same cent, raise `orderStepPercentage`.
- **No budget on Limitless.** Limitless does not report USDC, so the node reads the wallet's USDC from the chain, through the vault's Base RPC Link or, without one, Base's public link. If the vault shows no USDC and the strategy never bids, check that the USDC sits on the wallet whose key the vault holds, on Base.
- **Minimum size rejections.** Polymarket commonly wants ~5 shares per order; at 0.62 that is ~3.1 USDC, so a `compete` of 25 split across entries is fine — but if you shrink the budget or ladder the entry, watch for venue rejections on the smallest rungs. Limitless sets its minimum per market, in shares, and the node reads it from the order book.
- **Fees are not in the exit thresholds.** The forced exit and the stop sell at the best bid, so they take the book and pay the taker fee where there is one: on Kalshi, `market.feeTakerPercentage`, and on Polymarket the fee its fills carry. The take-profit posts a resting ask and pays none on most markets. Neither `takeProfitPct` nor `stopProb` counts the fee; add `market.feeTakerPercentage` to the take-profit check if you run the Kalshi variant near 0.50.
- **Refused buys on a wallet that signs for itself.** On Polymarket and Limitless the wallet must have allowed the venue's contracts to take its cash, pUSD on Polymarket and USDC on Limitless, which the venue's site does on the first trade there and the strategy does not do. A Polymarket refusal says so. See [Approvals](../075-prediction-markets.md#approvals).
- **A paper run outlives the contract.** A paper run lasts 24 hours unless `fakeModeHours` says otherwise, so the pinned hourly market closes long before the run ends and the strategy goes quiet on it. Set `"fakeModeHours": 1` to stop with the hour, or re-point `assetsSpecific` and save, which starts the paper book and its clock again. With `fixed.series` the run moves from hour to hour for as long as it lasts. Paper orders fill once the book reaches their price, so the take-profit, the stop and the forced exit all run on paper; the fills are whole and never wait in a queue, which flatters a thin hourly book.

## Where to go next

- The companion recipe, [Threshold Mean Reversion](070-prediction-threshold-mean-reversion.md), fades probability overreactions on long-dated markets — the opposite temperament, same plumbing — and covers the Yes/No two-sided equivalence in detail.
- Add a `probWindow.std` calculator and require low volatility before entering — drift on a calm book is worth more than drift through chop. See [Temporal Metrics](../../040-metrics/050-temporal-metrics.md).
- If you run the strategy every hour, keep per-session notes via [Reporting](../../130-reporting.md) so entry/exit thresholds can be tuned on data instead of memory.
- Gate on the market's own close instead of the minute of the hour: `outcome.secondsToClose` counts down to the close the venue names, so the same profile fits a market that does not close on the hour.
