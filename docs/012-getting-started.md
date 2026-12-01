# Getting Started

This page walks you through writing your first Rapid Hunter profile end-to-end. By the time you finish, you will have a profile that compiles, runs in [fake mode](140-glossary.md#fake-mode), and places passive buy orders on two assets — without spending a cent.

You should have read [Introduction](005-introduction.md) and [Core Concepts](008-core-concepts.md) first. Keep the [Glossary](140-glossary.md) open in another tab.

The completed profile lives at [`examples/first-profile.jsonc`](examples/first-profile.jsonc). You can copy it whole, or build it up section-by-section as you read.

## What you are building

A profile that:

- Trades on the [buy side](140-glossary.md#buy-side) only.
- Operates on two [fixed assets](140-glossary.md#fixed-asset): `BTC` and `ETH`.
- For each one, places a single passive limit order **0.5% below the best bid**.
- Cancels and re-places when the market moves more than 0.1%.
- Runs in [fake mode](140-glossary.md#fake-mode) so nothing reaches the exchange.

This is one of the simplest viable strategies: it sits below the market hoping for a dip, never crosses the spread, and risks nothing while you are learning the tool.

## Prerequisites

- The Rapid Hunter binary or platform integration, configured with exchange credentials held by Vault. (Profile syntax does not depend on which exchange, but the asset symbols must exist there.)
- A text editor that handles JSONC (JSON with comments). VS Code does this out of the box.
- A USDT balance on the exchange. You only need a tiny amount, since fake mode will not actually send orders.

## Step 1 — Profile scaffold

Create a new file `first-profile.jsonc` and start with the top-level settings:

```jsonc
{
  "portfolioAsset": "USDT",
  "useBuySide": true,
  "useSellSide": false,
  "fakeMode": true,
  "insistBuySideIfHold": false,
  "radarHours": 0
}
```

What you just did:

- **`portfolioAsset: "USDT"`** — All accounting and the default trading-pair suffix is USDT. So when you say "buy BTC," the [market](140-glossary.md#market) is `BTC/USDT`.
- **`useBuySide: true` / `useSellSide: false`** — Buy logic is active; sell logic is off. The strategy will not try to sell anything you hold.
- **`fakeMode: true`** — Critical for first runs. Rapid Hunter does all the work (scanning, metric measurement, state evaluation, order *intent* calculation) but suppresses the actual create/cancel requests, and any other action that would change the account. The limit orders it would place are kept in the strategy's own paper book, so the next rounds see them as they would real ones, and the strategy page lists them under Paper Trading, apart from the vault's real orders. A paper order fills at its own price once the market reaches it, and the fill moves the strategy's own view of the balances, never the vault's. The book and its fills start again whenever the strategy starts or its settings are saved. A paper run stops by itself 24 hours after each start, so you cannot accidentally leave it running forever; `fakeModeHours` sets another length, from 1 to 720 hours.
- **`insistBuySideIfHold: false`** — Standard for new profiles. Means "only buy assets that pass our filters; do not force a buy just because we already hold some."
- **`radarHours: 0`** — Do not keep measuring assets after they leave the filter. We are not using [temporal metrics](140-glossary.md#temporal-metric) yet, so this has no effect; setting it to `0` makes the intent explicit.

## Step 2 — Pick assets

Tell Rapid Hunter which markets to look at. We will use a `fixed` asset list of just BTC and ETH:

```jsonc
"forbidden": {},
"fixed": {
  "enabled": true,
  "duplex": false,
  "assetsSpecific": ["BTC", "ETH"]
},
"dynamic": { "enabled": false }
```

- **`forbidden: {}`** — Nothing forbidden. (You will fill this in for real strategies to exclude leveraged tokens like `BTC3L` or known-bad assets.)
- **`fixed.enabled: true`** — Turn on the fixed-asset list.
- **`fixed.duplex: false`** — On any given round, we never act on buy *and* sell for the same asset in the same pass. Since we have already disabled sell side globally, this is mostly cosmetic, but it is the safer default.
- **`fixed.assetsSpecific: ["BTC", "ETH"]`** — An array of asset symbols to include in the fixed list.
- **`dynamic.enabled: false`** — Do not pick assets dynamically. (Later you might enable this with price/volume/spread filters to operate over many more assets.)

For details on every field, see [Assets and Budget](030-assets-and-budget.md).

## Step 3 — Budget, one constant, and metrics

Allocate a budget and define the values the strategy will measure:

```jsonc
"budget": {
  "portfolio": "100%",
  "dust": 1,
  "default": {
    "compete": 10,
    "max": 10,
    "tolerance": 0,
    "keep": 0
  }
},
"metricsConstant": {
  "passiveBidPct": 0.5
},
"metricsSimple": {
  "marketSummary": {
    "bestBid": true,
    "bestAsk": true
  }
}
```

What is happening:

- **`budget.portfolio: "100%"`** — No single asset may use more than 100% of the USDT portfolio. It caps each asset, not the sum.
- **`budget.dust: 1`** — Less than 1 USDT held in any asset is treated as nothing.
- **`budget.default.compete: 10`** — For every asset, up to 10 USDT can sit in active competition (orders + holdings). With two assets, that caps total exposure at 20 USDT.
- **`metricsConstant.passiveBidPct: 0.5`** — A named [constant](140-glossary.md#constant-metric). We will reference this in our state check. By defining the number once here, you can tweak it later in one place instead of hunting through the profile.
- **`metricsSimple.marketSummary.bestBid` / `bestAsk: true`** — Two [simple metrics](140-glossary.md#simple-metric) from the orderbook summary. Rapid Hunter will fetch these every round for each asset. We need `bestBid` so we know where to place our order, and `bestAsk` so we can compute the current spread.

## Step 4 — Limits

A [limit](140-glossary.md#limit) defines a price boundary. Order distributions walk from an [inner limit](140-glossary.md#inner-limit) towards an [outer limit](140-glossary.md#outer-limit). For a buy order on a passive bid:

- The **inner limit** is the current best bid. We never want to bid *above* this (that would cross the spread and become an effective market order).
- The **outer limit** is some distance below, say 5% below best bid. We never want to bid *below* this (too far to ever fill).

```jsonc
"limitsSimple": {
  "atBestBid": {
    "refMetric": "marketSummary.bestBid",
    "percentageOffset": 0,
    "side": "buy"
  },
  "fivePctBelow": {
    "refMetric": "marketSummary.bestBid",
    "percentageOffset": 5,
    "side": "buy"
  }
}
```

In buy side, a positive `percentageOffset` moves *away from* the best price (i.e. *down*). So `atBestBid` stays at the best bid and `fivePctBelow` is 5% lower. Reference: [Limits](050-limits.md).

## Step 5 — Order distribution

Tell Rapid Hunter to place a single buy order, 0.5% worse than the inner limit:

```jsonc
"ordersLimitSimple": {
  "passiveBid": {
    "mode": "soft",
    "limits": {
      "inherit": true,
      "innerExtra": [],
      "outerExtra": [],
      "skippable": []
    },
    "price": "0.5%",
    "budget": "100%",
    "side": "buy"
  }
}
```

- **`mode: "soft"`** — Sit at the same price as the next existing buyer (do not undercut by a tick). Compare with `"hard"`, which would aggressively place one tick better. See [Order Distributions](060-order-distributions.md) for the full mode rundown.
- **`limits.inherit: true`** — Use whatever inner/outer limits the parent competition action provides.
- **`price: "0.5%"`** — Start at the inner limit, move 0.5% worse (i.e. 0.5% below best bid).
- **`budget: "100%"`** — Use the full per-asset budget (10 USDT) for this one order.
- **`side: "buy"`** — Only used in buy side.

## Step 6 — Competition action

A [competition action](140-glossary.md#competition-action) bundles limits, an order distribution, and per-asset speed/budget multipliers into a single named action your state machine can dispatch:

```jsonc
"actionsCompetition": {
  "placePassiveBid": {
    "budgetFactor": 1.0,
    "rateFactor": 1.0,
    "limitsInner": ["atBestBid"],
    "limitsOuter": ["fivePctBelow"],
    "limitsSkippable": [],
    "orderStepPercentage": 0.1,
    "orderCountPerPrice": 1,
    "orderDistribution": ["passiveBid"]
  }
}
```

- **`budgetFactor: 1.0`** — Do not scale the allocated budget.
- **`rateFactor: 1.0`** — Do not scale the per-asset rate limit.
- **`limitsInner: ["atBestBid"]`** — Use our `atBestBid` limit as the inner boundary.
- **`limitsOuter: ["fivePctBelow"]`** — Use `fivePctBelow` as the outer boundary.
- **`orderStepPercentage: 0.1`** — Only cancel+replace an existing order if the new computed price differs by more than 0.1% from the live one. This keeps churn low.
- **`orderCountPerPrice: 1`** — Never more than one of our orders at a single price.
- **`orderDistribution: ["passiveBid"]`** — Use the distribution we defined above.

## Step 7 — A two-state machine

The [state machine](140-glossary.md#state) is where decisions live. We will use two states:

1. **`checkSpread`** — only act when the market spread is below our `passiveBidPct` constant (a tight spread means our 0.5% offset is realistic).
2. **`tryPlace`** — guard that the orderbook actually has a best bid before we try to use it.

```jsonc
"states": {
  "checkSpread": {
    "check": "100 * (marketSummary.bestAsk - marketSummary.bestBid) / marketSummary.bestBid <= passiveBidPct",
    "onTrue":    "tryPlace",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "tryPlace": {
    "check": "marketSummary.bestBid > 0",
    "onTrue":    "placePassiveBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy": "checkSpread",
"stateBeginSell": "checkSpread"
```

A few things to notice:

- The first `check` is the percentage spread, computed inline from the two simple metrics, and compared against the `passiveBidPct` constant. Inline arithmetic in state checks works the same way it does in [Functional Metrics](040-metrics/040-functional-metrics.md).
- `onUnknown` covers cases where a metric is not ready yet (e.g., the first round before the orderbook has been fetched). We skip instead of pausing, so the strategy keeps running.
- `stateBeginSell` is set even though sell side is disabled. The strategy never actually evaluates it (because `useSellSide: false`), but specifying it is required by the schema.

## Step 8 — Rate limits and console

Two finishing touches:

```jsonc
"rateLimitations": {
  "sec": 0.1,
  "min": "+",
  "hour": "+",
  "day": "+"
},
"console": {
  "level": "competing"
}
```

- **`rateLimitations.sec: 0.1`** — Each asset is competed at most 0.1 times per second (i.e. once per 10 seconds). For a passive bidder there is no benefit to spinning faster. The actual achievable speed is also bounded by the exchange's own request limits, which Vault enforces on Rapid Hunter's behalf.
- **`console.level: "competing"`** — Print a row whenever competition takes place on an asset. Other levels: `none`, `basic`, `orderChange`, `detailed`. Start here; switch to `detailed` if something looks wrong.

## Run it

Save the file and start Rapid Hunter pointed at it. With `fakeMode: true`, you should see:

1. A startup banner identifying the profile.
2. Per-round console rows for BTC and ETH showing the state they ended in and whether `placePassiveBid` fired.
3. 24 hours after the first round, the strategy stops by itself because fake mode caps the run. Add `"fakeModeHours": 1` to the profile for a one-hour run.

What to look for:

- **Both assets reach `placePassiveBid`** — at least sometimes. If they always hit `misc.skip`, your spread check is too tight. Loosen `passiveBidPct` to `1.0` or `2.0` and try again.
- **No "limit unavailable" pauses** — if you see them, double-check that `atBestBid` and `fivePctBelow` both reference `marketSummary.bestBid` and that `bestBid` is set to `true` in the simple metrics block.
- **Order intents at sensible prices** — the console will print the would-be price for each fake order. It should be ~0.5% below the best bid.

When you are happy with the console output, flip `fakeMode` to `false` and start over with real orders — at modest budget.

## Next steps

- **Try changing one thing at a time.** Bump `compete` from `10` to `20`. Tighten `passiveBidPct` from `0.5` to `0.25`. Switch `mode` from `"soft"` to `"hard"`. Each change is a real research question.
- **Add a second asset filter.** Replace `fixed` with `dynamic` and pick assets by volume rank. See [Dynamic Assets](030-assets-and-budget.md#dynamic-assets).
- **Track price over time.** Define a [temporal metric](140-glossary.md#temporal-metric) for `marketSummary.bestBid` over a 5-minute window. See [Temporal Metrics](040-metrics/050-temporal-metrics.md).
- **Skim the reference.** Sections 020–130 of this manual cover every parameter group in depth. With Core Concepts and this tutorial behind you, they should read as natural extensions rather than walls of unfamiliar terms.
- **Go beyond spot (later).** Once spot trading feels comfortable, [Part II — Beyond Spot](200-beyond-spot/README.md) adds margin, futures, funding transfers, and on-chain/DEX trading — all built on the same profile pipeline you just learned.
