# Platform Metrics

Every metric described so far is measured by the strategy itself, out of the single exchange connection it is running on. Platform metrics work the other way round: the value is **fetched from the TradeMire platform** and handed to the strategy ready to use.

That opens up six kinds of number a single exchange connection cannot produce:

- **Cross-exchange aggregates.** One price for an asset across every venue the platform tracks, rather than the price on your venue alone. This is what lets a profile ask "is my exchange cheap right now?".
- **Curated asset data.** The platform's own description of an asset: which chains it lives on, how it is categorised, whether it is still openly tradeable.
- **Technical indicators.** The usual indicators, already computed over the platform's own price history, so you read a finished number instead of tracking candles yourself. See [Technical indicators](#technical-indicators).
- **Macro series and indices.** Economy-wide readings such as policy interest rates, inflation, money supply and benchmark bond yields, plus composed indices built from a basket of assets. None of these belong to a trading pair, and therefore to no exchange.
- **History and totals.** Figures that would cost hundreds of requests, or minutes of computing, to rebuild from an exchange on every [round](../140-glossary.md#round).
- **[Pool directives](#pool-directives).** Controls your own pool keeps centrally - a kill switch, a slider, a table of per-asset instructions - so a running strategy can be steered without being redeployed. Not a market reading at all, but read the same way.

You do not configure a connection, a key, or a secret for any of this. When a strategy that declares platform metrics is deployed, the platform link is arranged for you behind the scenes. The interface underneath is the [platform API](../140-glossary.md#platform-api), the same data surface the platform's own tools read.

> **Looking for the list of what you can actually name?** The paths used as examples on this page are illustrative. For the exact list of categories, field groups and fields available right now, which parameters each one expects, and the kind of value it returns, see the **[Platform Metrics Reference](026-platform-metrics-reference.md)** — a generated appendix that tracks the current catalog.

## An open catalog

`metricsSimple` is a **fixed** catalog: the names are chosen by the strategy and you only switch them on. `metricsPlatform` is an **open** catalog, in the same spirit as `metricsDerived`: **you** choose the name, and the long platform path is written exactly once, in the declaration. Everywhere else you write your own short name, and it behaves like any other metric.

```jsonc
"metricsPlatform": {
  "aggLast": {                                      // Arbitrarily name a platform metric as "aggLast"
    "use": "markets.ticker.lastPrice"               // Read the last price from the platform. No venue is given, so this is the cross-exchange aggregate.
  },
  "binLast": {                                      // Arbitrarily name a second metric as "binLast", reading the very same field
    "use": "markets.ticker.lastPrice",              // Same field as above
    "override": {                                   // Parameters that are not the asset are pinned here
      "venue": "binance"                            // Always the Binance reading, no matter which exchange this strategy runs on
    }
  },
  "curLast": {                                      // Arbitrarily name a third metric as "curLast", again the same field
    "use": "markets.ticker.lastPrice",              // Same field as above
    "override": {
      "venue": "current"                            // The platform's reading for whichever exchange is being evaluated right now
    }
  },
  "usTenYear": {                                    // Arbitrarily name a metric as "usTenYear" for a market-wide series
    "use": "macro.macroValue.value",               // Read one observation out of the macro series catalog
    "override": {                                   // This field is not about an asset, so every selector it needs is pinned here
      "macroType": "bond_yield",                    // Which series family to read
      "country": "USA",                             // Which country the series belongs to
      "maturity": "10Y"                             // Which maturity, for series that have one
    }
  }
}
```

The first three declarations point at one and the same platform field, and still give you three independent metrics, because each one pins a different venue. That is the normal way to write a cross-exchange comparison.

## The four parts of a declaration

| Field | Required | What it does |
| --- | --- | --- |
| `use` | yes | The platform path, written as `"<category>.<fieldGroup>.<field>"`. Looked up in the platform's own catalog when the profile loads. |
| `override` | for some paths | Pins the choices only you can make: the `venue`, plus any selector the value needs of its own (such as `country`). See [Who supplies what](#who-supplies-what). |
| `project` | only for text, lists and grouped values | Reduces a non-numeric field to a single number. See [Projections](#projections) below. |

### Reading the path

A path has three parts, always in the same order.

- **Category** - the broad area of platform data. Nine of them carry readings: `assets`, `markets`, `exchanges`, `chains`, `macro`, `trading`, `vaults`, `strategies`, `pools`.
- **Field group** - a named bundle of related fields inside that category, such as `ticker`, `listing` or `assetProfile`. Written as one word, the way every other name in a profile is written. See [field group](../140-glossary.md#field-group).
- **Field** - the single value you want, such as `lastPrice`.

The first five categories describe the market at large and are public to everyone. The last four describe **your own** setup and activity: your vaults, your strategies, your trading history, and the [directives](#pool-directives) your pool keeps centrally. Those are read on behalf of the pool that owns the strategy, so no strategy can ever see another pool's private numbers, even when both happen to be running on the same machine.

> **Not everything the platform API serves is a metric.** Three of its categories are missing from the list above, and naming one is refused when the profile loads.
>
> - **Blockchain node access** passes a call straight to a chain and returns whatever the chain answered. That is an action, not a reading.
> - **Nodes** and **servers** describe the machines that run the work. You do not choose where your strategy runs, and it can move, so there is nothing there to measure.
>
> All three remain fully documented and callable in the platform's own help pages. They are simply not sources of metrics.

A handful of individual values are held back the same way, because they identify something rather than measure it: which pool owns a vault or a strategy, and which machine is hosting it. They still appear in the platform's help pages, but they cannot be named as a metric, and the [reference](026-platform-metrics-reference.md) lists only what can.

## Who supplies what

Behind every platform value there are some **parameters** the platform needs before it can answer. This is the part authors most often get wrong, so it is worth being exact: there are three kinds, and **only one of them is yours to write**.

| Kind | Who supplies it | Examples | Where it goes |
| --- | --- | --- | --- |
| **The scanned item** | The strategy, from the round | `symbol`, `pair`, `assetKey`, `marketKey` | Nowhere, normally. Writing one turns the metric into a [fixed reference](#the-asset-is-never-in-the-path). |
| **A selector** | **You**, in the declaration | `exchangeKey`, `chainId`, `macroType`, `country`, `interval`, `nodeId`, `vaultId` | `override` |
| **Fetching detail** | The strategy | paging, ordering, search terms | Nowhere. Never write it. |

The first kind is the rule already described above: whichever asset or pair the round is scanning is the one the value is read for, so naming it yourself would only fight the round. The third kind is how the value is fetched rather than which value it is, and the strategy decides it as part of choosing between one bulk request and many small ones.

That leaves **selectors**: choices nobody but you can make. A chain gas reading has to know *which chain*. An exchange profile has to know *which exchange*. A macro observation has to know *which series* and *which country*. There is no sensible default for any of them, so the strategy will not invent one.

### Finding out which selectors a value needs

The **Author supplies** column of the [Platform Metrics Reference](026-platform-metrics-reference.md) lists them per value, with the ones that have no default first and the rest marked `(optional)`. A dash means the value needs nothing from you beyond the path itself. The catalog browser in the strategy editor shows the same list and writes the declaration for you.

Two worked readings of that column:

- `markets.ticker.lastPrice` says `-`. Declare it and you are done; the asset comes from the round.
- `macro.macroValue.value` says `` `macroType`, `country`, `maturity` (optional) ``. So `macroType` and `country` must both be pinned, and `maturity` may be.

### Leaving a selector out is a load error

A required selector you did not pin is reported when the profile loads, naming the metric and the selector. You hear about it straight away rather than ending up with a metric that never produces a value.

```jsonc
"metricsPlatform": {
  "usCpi": {                                        // Missing the series family, so this is refused at load
    "use": "macro.macroValue.value",
    "override": {
      "country": "USA"                              // "macroType" is also required and is not here
    }
  }
}
```

The message reads: `metricsPlatform->usCpi->override->macroType: "macro.macroValue.value" needs this selector, and it cannot come from the item being scanned, so it has to be pinned here`.

The reverse is refused too: an `override` key the platform does not recognise for that value is also a load error, so a mistyped selector name is caught before the strategy runs.

## Pinning the venue

`override.venue` decides which exchange a market field is read for, and it has three forms.

| You write | You get |
| --- | --- |
| nothing at all | The **cross-exchange aggregate**: the platform's combined figure over every venue it tracks for that asset. |
| `"venue": "current"` | The platform's figure for **the exchange being evaluated** in this round. Follows the strategy wherever it runs. |
| `"venue": "binance"` | The platform's figure for **that one named exchange**, whichever exchange the strategy itself runs on. |

Two consequences worth holding on to. First, a profile that pins nothing is portable: move it to a different exchange and the aggregate is unchanged. Second, comparing a `"current"` metric against an unpinned one is exactly the shape of a dislocation test, and comparing two named venues against each other is the shape of an arbitrage screen. The [Cross-Exchange Dislocation](../015-recipes/050-cross-exchange-dislocation.md) recipe does the first of those end to end.

Venues are pinned **when you declare the metric**, and only there. There is no way to re-point an already declared platform metric at a different venue from inside a limit or a state; declare a second metric instead. That is what `aggLast`, `binLast` and `curLast` are in the example above.

### Where a venue may be pinned

`venue` is not accepted everywhere, and the **Venue pin** column of the [Platform Metrics Reference](026-platform-metrics-reference.md) says where. A `yes` there means one of two things is true:

- The value is published **both combined and exchange by exchange**, so the pin chooses between the two. In `markets` this is the ticker group, `markets.ticker.*`, and it is what makes the three-way table above possible. See [How a pinned ticker is read](#how-a-pinned-ticker-is-read).
- The value is published **per exchange only**, and naming the exchange is the whole point. This is the entire `exchanges.*` category, where the exchange is a required selector and `venue` is simply how you supply it.

In that second case `"venue"` and `"exchangeKey"` do the same job, and you write one or the other, not both:

```jsonc
"metricsPlatform": {
  "hereListed": {                                   // This exchange's own view of the asset, wherever the strategy runs
    "use": "exchanges.exchangeAsset.tradingEnabled",
    "override": {
      "venue": "current"                            // Follows the strategy, so the profile stays portable
    }
  },
  "binListed": {                                    // Binance's view of the asset, from any exchange
    "use": "exchanges.exchangeAsset.tradingEnabled",
    "override": {
      "exchangeKey": "binance"                      // The same selector, named outright
    }
  }
}
```

Prefer `"venue": "current"` over a hardcoded exchange whenever you mean "the exchange I am running on". It is the one form that survives being deployed somewhere else.

A `-` in the Venue pin column means the value has no per-exchange reading at all: a macro series, an asset profile, a chain gas price. Pinning a venue on one of those is a **load error** rather than a line that quietly does nothing, so you find out at load time instead of wondering why the pin made no difference.

### How a pinned ticker is read

An unpinned ticker reading is answered from the pair's combined ticker. A pinned one is answered from the pair's ticker **on each exchange**, read in one request for every exchange that trades the pair, and takes the figures of the exchange it pinned; `"current"` takes those of the exchange the strategy runs on. Three things follow:

- **An exchange that has not reported for 10 minutes has no figures.** That is the age at which the combined ticker stops counting it too, so an old price is never served as current. Until it reports again, a metric pinned to it on a price or volume field has no value and the check takes its `onUnknown` branch, while `hasPriceData` and `hasVolumeData` read 0, which is how to tell a quiet exchange apart.
- **An exchange that does not trade the pair** gives a metric pinned to it no value for that pair.
- **A pinned reading gives that exchange's own figures**: `pair`, `baseSymbol`, `quoteSymbol`, `lastPrice`, `change`, `bidPrice`, `askPrice`, `volume`, `spread`, `hasVolumeData`, `hasPriceData`, and `sourceDelaySecs` where the price is behind. `nrOfExchanges` counts the exchanges behind the combined ticker, so it has no value for a single exchange: read it without a venue pin.

## The asset is never in the path

Worth seeing concretely, since `override` is where this habit gets broken. Nothing in `use` needs to name an asset or a trading pair. With `"aggLast"` declared once, a round that scans `BTC`, then `ETH`, then `SOL` reads the aggregate last price of `BTC`, then of `ETH`, then of `SOL`. You write none of those symbols anywhere. This is exactly how `marketSummary.bestBid` behaves already.

That is the default and it is almost always what you want. There is one exception: if you pin the item's own identity in `override`, the reading stops following the round and becomes a **fixed reference** instead, fetched once for the whole round no matter how many items are scanned.

```jsonc
"metricsPlatform": {
  "aggLast": {                                      // Follows the round: the item being scanned
    "use": "markets.ticker.lastPrice"
  },
  "btcRefLast": {                                   // Fixed: always Bitcoin, whatever the round is scanning
    "use": "markets.ticker.lastPrice",
    "override": {
      "pair": "BTC/USDT"                            // Pinning the item's own identity is what fixes it
    }
  }
}
```

That is how you get a market-wide reference to measure the scanned asset against - `aggLast / btcRefLast` in a functional metric, for instance. Use it on purpose; pinning an item by accident is the one way to end up with a metric that reports the same number for every asset and looks broken.

A pinned pair is written with a slash, exactly as pairs are written everywhere else in a profile. The strategy adjusts it on the way out to whatever form the platform's addresses need, so there is nothing special to remember here.

## Projections

Here is the part that surprises most authors. **Every metric value in Rapid Hunter is a number.** Limits compare numbers, state checks compare numbers, temporal windows average numbers, scoring sorts on numbers. There is no text and no list anywhere in that chain.

Plenty of interesting platform fields are not numbers, though. An asset's category tags are a list. Its trading status is a word. A price broken down per quote currency is a group of values. To use one of those, you must say **how it becomes a number**, and you say it once, in the declaration, using `project`.

| Operator | Works on | You write | You get |
| --- | --- | --- | --- |
| none | a number | *omit `project`* | The value itself. |
| none | a yes/no field | *omit `project`* | `1` for yes, `0` for no. |
| `equals` | text | `{ "equals": "trading" }` | `1` when the text is exactly that, `0` otherwise. |
| `oneOf` | text | `{ "oneOf": ["trading", "auction"] }` | `1` when the text matches any entry in your list, `0` otherwise. |
| `length` | text | `{ "length": true }` | How many characters the text has. |
| `toNumber` | text | `{ "toNumber": true }` | The text read as a number. No value at all if it does not read as one. |
| `count` | list | `{ "count": true }` | How many entries the list has. |
| `sum` | list of numbers | `{ "sum": true }` | The total of the entries. |
| `avg` | list of numbers | `{ "avg": true }` | The mean of the entries. |
| `min` | list of numbers | `{ "min": true }` | The smallest entry. |
| `max` | list of numbers | `{ "max": true }` | The largest entry. |
| `at` | list of numbers | `{ "at": 1 }` | The entry at that position. `1` is the first entry. Use a negative number to count back from the end, so `-1` is the last entry. |
| `contains` | list | `{ "contains": "bluechip" }` | `1` when the list holds that entry, `0` otherwise. |
| `path` | grouped value | `{ "path": "usd", "toNumber": true }` | Picks a value out of a grouped field first (`"usd"`, or `"quote.usd"` to go deeper), then applies any operator above to whatever it found. |

Worked examples, in the order authors tend to need them:

```jsonc
"metricsPlatform": {
  "exchangeCount": {                            // Already a number, so no projection is needed
    "use": "assets.assetGet.nrOfExchanges"      // How many exchanges list this asset, whatever it is quoted in
  },
  "isTradeable": {                              // Already a yes/no field, so no projection is needed either
    "use": "markets.listing.openApiTrading"     // Reads as 1 when the asset can be traded openly, 0 when it cannot
  },
  "tagIsBluechip": {                            // A list reduced to a membership test
    "use": "assets.assetProfile.tags",         // The platform's category tags for this asset, which is a list of words
    "project": {
      "contains": "bluechip"                    // 1 when "bluechip" is one of the tags, 0 when it is not
    }
  },
  "quoteIsDollar": {                            // A word reduced to a match
    "use": "assets.assetGet.priceQuote",       // The currency the platform quotes this asset in, which is a word
    "project": {
      "oneOf": ["USD", "USDT"]                  // 1 when the quote is either of these, 0 for anything else
    }
  },
  "chainCount": {                               // A list reduced to its size
    "use": "assets.assetGet.chains",           // The chains the platform knows this asset on, which is a list
    "project": {
      "count": true                             // How many chains that is
    }
  }
}
```

Because these are plain numbers by the time anything else sees them, they read naturally in a check:

```jsonc
"states": {
  "gate": {
    "check": "tagIsBluechip == 1 && quoteIsDollar == 1 && exchangeCount >= 5",
    "onTrue":    "scoopBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
}
```

Two rules about `project`:

- **It must fit the field.** Asking for `avg` on a piece of text, or `equals` on a list, is rejected when the profile loads, and the message names the metric. The platform tells the strategy what kind of value each field holds, so this is caught before the strategy ever runs.
- **It is not optional for non-numbers.** A text or list field declared without a `project` is also a load error. There is no default, because a list can be turned into a number in several ways and only you know which one you meant.

## Technical indicators

The platform computes the common technical indicators for you, over its own price history, and publishes each one as a **plain number you read directly**. There are four groups, matching the four things you might want an indicator about:

| Group | Indicators for |
| --- | --- |
| `markets.marketIndicators` | the trading pair being scanned, across every venue |
| `assets.assetIndicators` | the asset being scanned, across every venue |
| `exchanges.exchangeMarketIndicators` | one named exchange's own view of the pair |
| `exchanges.exchangeAssetIndicators` | one named exchange's own view of the asset |

Each one arrives already calculated, so there is no price history to keep and nothing to recompute on your side between rounds. And because every indicator is its own number, **no projection is involved** - you name the value and you are done.

### Which indicators are available

**You pick an indicator by name, not by parameter.** The common lookbacks are published as separate readings, the way charting tools present them, so choosing the speed is choosing the field: `ema9_val` and `ema50_val` are two different values rather than one value with a setting. There is no bare `ema_val`, and naming one is a load error.

Each reading is `<name>_val`, with the number of candles behind it as `<name>_periods`. Until the history holds the whole lookback, only `<name>_periods` and `<name>_periodsNeeded` arrive: the candles there so far and the lookback the reading waits to fill. A strategy whose buys wait for such a reading says so in its first round, with the date the missing candles should have closed, and the platform keeps it with the strategy's issues. The **candle lengths** column is which values of `interval` that reading is answered on. The seven are `1m`, `5m`, `15m`, `1h`, `4h`, `1d` and `1w` - see [Choosing the candle length](#choosing-the-candle-length) for what each one means.

| Read as | What it measures | Candles | Candle lengths |
| --- | --- | --- | --- |
| `changePct_val` | Percentage change across the whole window | whole window | all seven |
| `changePct9_val`, `changePct12_val`, `changePct25_val` | The same change over a fixed lookback instead | 9, 12, 25 | all seven |
| `sma20_val` | Simple moving average of the closing price | 20 | all seven |
| `sma50_val` | The same average over a longer lookback | 50 | all but `1w` |
| `sma200_val` | The long trend line most desks quote | 200 | `1m`, `5m`, `15m`, `4h`, `1d` |
| `ema9_val`, `ema21_val` | Weighted average, so recent candles count for more | 9, 21 | all seven |
| `ema50_val` | The same weighted average, slower | 50 | all but `1w` |
| `rsi9_val`, `rsi14_val`, `rsi21_val` | Relative strength, between 0 and 100 | 9, 14, 21 | all seven |
| `atr7_val`, `atr14_val`, `atr21_val` | Average true range, how widely the price is swinging | 7, 14, 21 | all seven |
| `bollinger1sd_val`, `bollinger2sd_val`, `bollinger3sd_val` | Middle band, with `_upper` and `_lower` beside each | 20 | all seven |
| `rollingHigh10_val`, `rollingHigh20_val` | Highest price seen in the lookback | 10, 20 | all seven |
| `rollingHigh55_val` | The same high over a swing-sized lookback | 55 | all but `1w` |
| `rollingLow10_val`, `rollingLow20_val` | Lowest price seen in the lookback | 10, 20 | all seven |
| `rollingLow55_val` | The same low over a swing-sized lookback | 55 | all but `1w` |
| `rankPct20_val` | Where the latest close sits in its own recent range, as a percentage - near 100 beat almost everything in the lookback | 20 | all seven |
| `rankPct50_val` | The same rank over a longer lookback | 50 | all but `1w` |
| `macd_val`, `macd535_val` | Convergence line, with `_signal` and `_histogram` beside each | 26, 35 | all but `1w` |
| `vwap_val` | Volume weighted average price, folded over whole days | whole days | `5m`, `15m`, `1h`, `4h`, `1d` |
| `relativeVolume10_val`, `relativeVolume20_val` | Volume against its own recent readings, so `1.0` is ordinary | 10, 20 | `1d`, `1w` |
| `relativeVolume50_val` | The same pace over a longer lookback | 50 | `1d` |

The three Bollinger widths share one length and differ only in how far the bands sit from the middle - one, two or three standard deviations. Weighted averages stop at fifty candles: a two hundred candle weighted average never settles inside the history a candle length holds.

**Why a reading is missing from some candle lengths.** Each length keeps a bounded amount of history, so a lookback that would not fit is not offered rather than answered from too little. Weekly candles keep only about thirty-four of them, which is why every fifty-and-above lookback stops short of `1w`; hourly candles keep about sixty, which is why the two hundred candle average skips `1h` as well. Two readings are restricted for a second reason: the weighted price folds whole days, so it is served only where the candle length divides a day evenly and the history holds more than one day, and the volume pace compares a day's volume against previous days, so it is served only on the daily and weekly lengths where consecutive readings do not share most of their day.

Ask for a reading on a length it is not answered on and the metric simply has no value, exactly as an indicator without enough history has none - the profile still loads, and the check takes its `onUnknown` branch.

An indicator with more than one number to report publishes more than one field, each under its own name:

```jsonc
"bandUpper": {                                          // Nothing to route into, nothing to reduce
  "use": "markets.marketIndicators.bollinger2sd_upper",
  "override": { "interval": "1h" }
}
```

**Every reading in the table is genuinely computed, and reports nothing when it cannot be.** An asset with too little history produces no value for that indicator rather than an invented one, so the metric has no value for that round and any check touching it takes its `onUnknown` branch. That is the behaviour you want: a thinly traded asset stands the strategy down instead of feeding it a number that looks real.

**A reading is built from completed candles only.** The candle still forming takes no part, so a value does not drift for the rest of the candle and then walk back what you already acted on - it changes when a candle closes and holds still in between. There is nothing to configure here, and no variant that behaves the other way.

### What each indicator means

Beside each indicator's fields, the platform publishes what it measures and how it is usually read: a short name, a one-line explanation, how to read its value, its unit, whether one threshold means the same on every asset, its usual range, a first threshold, and the candle lengths it is answered on. They come in the help catalog under `indicators`, on their own from `GET /v1/help/indicators`, and with the platform API SDK as `platformApiV1IndicatorDetails`. The tuning page builds its condition picker from them, so an indicator the platform adds arrives there with its explanation.

Names starting with `sig_` belong to the conditions built on the tuning page (see [Conditions from the tuning page](../080-states-and-start.md#conditions-from-the-tuning-page)). Every save clears them and writes them again, so a hand-written metric with that prefix is lost.

### Choosing the candle length

You ask for a reading by **the length of one candle**, not by a named period. `interval` sets it, and the candle length decides how far back the calculation looks, since each length keeps a history of its own.

| `interval` | Each candle | Candles kept | Reaching back about |
| --- | --- | ---: | --- |
| `1m` | 1 minute | 480 | 8 hours |
| `5m` | 5 minutes | 720 | 2.5 days |
| `15m` | 15 minutes | 240 | 2.5 days |
| `1h` | 1 hour | 60 | 2.5 days |
| `4h` | 4 hours | 504 | 12 weeks |
| `1d` | 1 day | 240 | 8 months |
| `1w` | 1 week | 34 | 8 months |

Seven lengths, and `5m` is the one used when you leave `interval` out. A length outside this list is refused rather than quietly swapped for a nearby one, so a typo is caught rather than answered.

Several lengths reach back exactly as far as each other: `5m`, `15m` and `1h` all cover the same 2.5 days, and `1d` and `1w` both cover the same eight months. That repetition in the last column is not a mistake. Lengths that share a reach are built from one and the same stored history, cut into bigger or smaller candles, so they span it at different levels of detail. Choosing between them is choosing how fine the picture is, not how far back it goes.

Shorter candles react sooner and are noisier; longer ones are steadier and slower to turn. An indicator needs its own number of candles to be formed at all, which is why the deeper lookbacks are not offered on every length - see the **candle lengths** column of the table above - and why a short candle on a thinly traded asset often reports nothing even where it is offered.

Note that the counts above are how many candles are *kept*, not how many exist yet. A newly listed asset has as much history as it has been trading for, so a reading needing two hundred candles stays empty until two hundred of them have closed.

### Declaring one

Name the indicator field in `use`, pin the candle length you want, and that is the whole declaration:

```jsonc
"metricsPlatform": {
  "dayMove": {                                          // Arbitrarily name the reading
    "use": "markets.marketIndicators.changePct25_val",   // The computed change, already a number
    "override": { "interval": "1h" }                     // Twenty-five hourly candles, so about a day
  },
  "emaSlow": {                                           // A slower reading, so a second declaration
    "use": "markets.marketIndicators.ema21_val",
    "override": { "interval": "4h" }                     // Twenty-one four-hour candles, so about three days
  }
}
```

Two selectors are yours to state, and both are optional:

- **`interval`** - the length of one candle, as in the table above. Left out, the reading is taken on `5m` candles.
- **`indicatorKey`** - names a single indicator, for a caller that wants one figure on its own. A strategy does not need it and is better off leaving it out: every computed indicator arrives in one answer, and sharing that answer is what makes several declarations of one candle length cost a single request.

A complete runnable profile using all of this is at [`docs/examples/example-platform-indicators.jsonc`](../examples/example-platform-indicators.jsonc).

A few things to know:

- **The candle length belongs in the declaration, not in the name.** Two lengths of the same indicator are two declarations, exactly as two venues of the same price are - which is why `dayMove` and `emaSlow` above are separate readings.
- **Several indicators of one candle length cost one request.** They all come from the same answer, so declaring the change, the average and the range over the same length is one question, not three. Two lengths are two questions.
- **Names are matched whole.** An expression finds a metric by its whole name, a dot counting as part of the name, so `dayMove` and `dayMoveSlow` can sit side by side, as can an index and its breadth.
- **A misspelled field is a load error, not a quiet nothing.** `markets.marketIndicators.ema_val` is refused when the profile loads, because the lookback belongs in the name and the platform publishes `ema9_val`, `ema21_val` and `ema50_val`. Copy the name from the [reference](026-platform-metrics-reference.md).

## Macro indices

Alongside the individual macro series, the platform publishes **indices** - composed measures built from a basket of assets, each with its own weighting method. Three groups: one index, the list of them, and an index's candle history.

```jsonc
"metricsPlatform": {
  "cryptoIndex": {
    "use": "macro.macroIndexGet.lastValue",         // Latest computed value of the index
    "override": { "indexKey": "crypto20" }    // Which index, pinned by you
  },
  "cryptoIndexMove": {
    "use": "macro.macroIndexGet.change24h",         // How far it has moved in a day
    "override": { "indexKey": "crypto20" }
  },
  "cryptoIndexBreadth": {
    "use": "macro.macroIndexGet.nrOfConstituents",  // How many assets compose it
    "override": { "indexKey": "crypto20" }
  }
}
```

`lastValue`, `change24h` and `nrOfConstituents` are already numbers, so they need no projection. An index is about the market at large rather than about the asset being scanned, so - like any macro reading - it is the same for every asset in a round and is fetched once for the whole round.

The same runnable profile linked above gates on a macro index before it acts, so it shows both halves together.

**Gate on breadth, as with any composed figure.** An index built from a handful of assets is not saying much, and `nrOfConstituents` is how you check before leaning on it. The same is true of a cross-exchange aggregate built from only two venues.

**Some indices are published by somebody else, and say so.** The Fear and Greed index is recorded from its publisher rather than composed by the platform, and `macro.macroIndexGet.source` names whoever that is. An index with no source behind it is one the platform composes itself. Either way the value reads the same, but knowing which you are leaning on is worth a moment when an index drives an entry.

## Pool directives

The categories so far describe the market or your own trading. `pools` describes something different: **controls your pool keeps centrally, that you set outside the profile.** A directive is a kill switch, a slider, a threshold, a choice from a list, or a table of per-asset instructions - written once in the pool, read by every strategy that names it. It is how you steer a running strategy without redeploying it.

Each directive has a short name your pool gave it, and you pin that name in `override`:

```jsonc
"metricsPlatform": {
  "tradingEnabled": {
    "use": "pools.directiveValue.number",           // The value as a plain number
    "override": { "directiveKey": "trading-on" }    // Which directive, pinned by you
  }
}
```

### How each kind reads

A directive is one of six kinds, and the kind decides which field carries a usable value. You do not read the kind itself - it says how to read the value rather than being a reading - so you need to know which kind you are naming.

| Kind | `number` | `text` | `entries` |
| --- | --- | --- | --- |
| Switch - on or off | `1` or `0` | the on/off label | - |
| Slider - a bounded, stepped number | the number | the number with its unit | - |
| Number - a bounded number entered freely | the number | the number with its unit | - |
| Text - a short line of text | *nothing* | the text | - |
| Select - one of the declared choices | *nothing* | the **label** of the choice | - |
| Map - a set of named entries | *nothing* | a short summary only | the entries |

A switch is therefore the cheapest thing to gate on, because it is already a number:

```jsonc
"states": {
  "gate": {
    "check": "tradingEnabled == 1",
    "onTrue":    "scoopBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"          // A directive the pool has not set yet resolves to unknown
  }
}
```

A choice is text, so it needs a projection, and a table of entries needs a `path` to pick one out:

```jsonc
"metricsPlatform": {
  "riskIsHigh": {                                    // A choice reduced to a gate
    "use": "pools.directiveValue.text",
    "override": { "directiveKey": "risk-appetite" },
    "project": { "equals": "Aggressive" }            // 1 when that choice is in use, 0 otherwise
  },
  "perAssetCap": {                                   // One entry out of a table
    "use": "pools.directiveValue.entries",
    "override": { "directiveKey": "asset-caps" },
    "project": { "path": "BTC", "toNumber": true }   // The entry named BTC, read as a number
  }
}
```

### Three traps

- **A choice matches on its label, not its key.** `text` carries the readable name of the option, which is what the pool typed when defining it, not the short key underneath. Write `{ "equals": "Aggressive" }`, and expect the metric to stop matching if someone renames the label.
- **A table's `text` is a summary, not the value.** For a Map, `text` is the first few entries and a count of the rest, truncated. It is there so a listing can show something. Never project off it - use `entries` with a `path`.
- **The path is fixed per entry.** `{ "path": "BTC" }` names one entry when the profile loads, so a table of per-asset instructions cannot follow whichever asset the round is scanning. One metric reads one entry.

`updatedOn` is published beside the value, so a strategy can refuse to act on a directive nobody has touched in a long while. Reading a directive costs the pool's own allowance and is refreshed on the same terms as everything else on this page.

## Freshness and cost

Platform metrics are not read fresh from the platform every time an expression mentions them. That would be far too many requests. Instead:

- **Values are refreshed on a schedule.** Each declared metric has its own refresh clock. Between refreshes, every read in every state check returns the value from the last refresh, at no cost and with no waiting. This is why a state check never stalls on a platform metric.
- **Identical questions are asked once.** If two strategies on the same machine both want the aggregate last price of `BTC`, that is one request, and both read the result. Public data is shared this way across every strategy on the machine, so the more strategies you run, the cheaper each one gets.
- **Bulk beats one-by-one, automatically.** When a metric is needed for many assets, the strategy compares the cost of one list request covering all of them against the cost of one request per asset, and takes whichever is cheaper. You do not choose; it is decided when the profile loads and revisited when your asset list changes materially. A list request also warms up assets no metric has asked about yet, so it usually wins.
- **Only the assets the strategy can act on are asked about.** A value read per asset is asked for the assets the profile names, the assets your dynamic filters let through, and anything held or with an open order - never for every asset the exchange lists. When that is more than one pass may ask about, the next pass carries on where the last one stopped, spreading the assets over the value's own pace rather than asking in one burst.

**You do not set the refresh interval, and there is nothing to tune.** The strategy works out a pace for each value on its own and keeps adjusting it while it runs.

It starts from what the platform says about each value. Every value in the catalog comes with how often it actually changes, so a cross-exchange price begins on a few-second cycle while a macro series begins on an hourly one - without you writing either number.

From there it adapts to what it sees:

- **When an answer keeps arriving unchanged**, the interval stretches, a step at a time. A quiet asset stops costing what a busy one costs.
- **The moment an answer changes**, the interval snaps straight back to where it started, so a value that comes back to life is picked up at once rather than gradually.
- **The interval never leaves its band.** It never goes quicker than the request allowance permits, and never stretches past a bounded multiple of where it began. A value cannot drift into being hours stale just because it went quiet for a while.

Two consequences worth knowing:

- **Each platform value has its own request allowance, shared by every metric that reads it.** Several metrics reading the same value draw on one allowance, so their intervals are set together to fit inside it. Metrics asking for the *same thing* - the same value and the same selectors - are one request and are counted once. Where the platform answers every venue in one per-exchange listing, metrics pinned to four different venues of it ask the same thing and cost one request, each still reading its own venue's row; where the address takes the venue as a selector, each venue is a request of its own.
- **Timing is never a promise.** If your logic depends on a value being no older than some number of seconds, do not assume it. Compare against a value the strategy measures itself instead.
- **How fresh a value is and how far behind it is are different questions.** Refreshing tells you when the platform last asked. It says nothing about how old the answer was when it arrived. A share price given away for free is commonly a quarter of an hour behind the real market, so it can be freshly fetched and still describe a market that has moved on. Where that applies, the value carries `sourceDelaySecs` beside it, saying how many seconds behind it is. The field is absent when the price is of this moment, so its absence means live rather than unknown. Asset prices are live and carry nothing; share prices from a delayed feed carry their delay. If your logic should stand aside on an old price, read that value and check it rather than assuming.

## A name the platform does not publish is refused

If you write a `use` path the platform does not publish - a typo, or a field that has since been retired - **the profile does not load**. The message names the declaration and the path, and the strategy does not start.

A name the platform does not publish can never produce a value. Were it allowed to load, every check touching it would take its `onUnknown` branch for ever, and since that branch usually routes to a skip, the strategy would look healthy while never acting. The load error names the declaration to fix instead.

The same applies if the platform's list of what may be read cannot be reached at all: the profile is refused rather than started with names nobody could check.

The practical consequence: **after the platform retires or renames a field, a profile using it stops loading on its next deploy.** Check the [Platform Metrics Reference](026-platform-metrics-reference.md) for the current name and update the declaration.

## When there is no value

Even with every name correct, a platform metric can still have no value **for a given round**, and that is normal rather than a fault. Two ways it happens:

1. **The value has not arrived yet.** The first rounds after a start, before the first refresh completes.
2. **The platform has no reading for this item.** A thinly listed asset with no aggregate, a macro series with a gap, a field that does not apply to this asset. Note that this is about the *item*, not the metric: the reading exists, this asset just has nothing under it, and no amount of editing the profile changes that.

In both cases the metric has no value for that round, any check that touches it evaluates to **unknown**, and the state machine follows its `onUnknown` branch. That branch is where you decide what "I could not tell" should mean for your strategy. See [States and Start](../080-states-and-start.md) for how the three branches route, and consider whether an [alternative metric](060-alternative-metrics.md) with a locally computed fallback is a better answer than skipping.

A good habit: give every state that touches a platform metric an `onUnknown` you would be happy to see on the very first round.

## Using platform metrics elsewhere

Platform metrics sit between simple and derived metrics in the dependency chain:

```
constant → simple → platform → derived → functional → temporal → alternative → final
```

So everything to the right can use them:

```jsonc
"metricsFunctional": {
  "dislocationPct": "100.0 * (marketSummary.lastPrice / aggLast) - 100.0"   // How far my exchange sits below the cross-exchange aggregate, in percent
},

"metricsTemporal": {
  "domWindow": {                       // Track a platform metric over a moving window like any other metric
    "use":         "usTenYear",
    "binSecs":     300,
    "counts":      12,
    "minimumBins": 3,
    "calculate": { "change": "change" }
  }
}
```

They are also valid in [limits](../050-limits.md), in [custom scoring](../090-custom-scoring.md), in [reporting](../130-reporting.md), and as the `use` target of a [derived metric](030-derived-metrics.md) when you want a second copy with one parameter changed.

## What to watch

- **Names must be unique across the whole profile.** A platform metric name that is already taken by another metric is rejected when the profile loads. A name that merely *appears inside* another name is fine - expressions bind whole names - but short and distinctive still beats short and generic. See [Naming a metric](README.md#naming-a-metric) for the full set of rules.
- **Refresh timing is not yours to set, and is not a promise.** The strategy starts from the pace the platform publishes for each value and adapts it to how often the value actually changes. If timing matters to your strategy, do not assume any particular freshness.
- **A wrong or retired name stops the profile; a missing reading for one asset does not.** A path the platform does not publish is refused at load, since it could never produce a value. An asset that simply has no reading is different - the metric is fine, that item has nothing, and the check takes its unknown branch. A withdrawn platform link is a third case: the strategy stops and asks you to deploy it again.
- **The aggregate is only as good as its breadth.** An "aggregate" built from two venues is not much of an aggregate. If your logic leans on it, gate on a breadth field first: `markets.ticker.nrOfExchanges` counts the venues pricing this very pair, and `assets.assetGet.nrOfExchanges` the exchanges listing the asset in any market. A pair quoted in a local currency, such as XRP/TRY, sits on few venues even where the asset itself is listed almost everywhere, so a gate on how widely the asset is listed reads the asset.
- **Private categories follow the strategy's pool, not the machine's.** You cannot widen that, and you do not need to configure it.
- **A wrong `override` is a load error, a wrong *value* inside one is not.** A selector left out, a selector the platform does not know, and a venue pinned where there is no per-venue reading are all caught when the profile loads. A selector spelled right but pointing at something that does not exist - a chain identifier that is not a chain, a pair the platform does not list - can only be found out by asking, so it shows up as a metric with no value. If a new platform metric is permanently unknown, check the pinned values first.

## Next

- [Platform Metrics Reference](026-platform-metrics-reference.md) - the generated list of every category, field group and field, with the kind of value each returns.
- [Derived Metrics](030-derived-metrics.md) - overriding parameters, including on a platform metric.
- [Cross-Exchange Dislocation](../015-recipes/050-cross-exchange-dislocation.md) - a complete recipe that cannot be written without platform data.
