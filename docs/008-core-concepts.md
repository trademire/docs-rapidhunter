# Core Concepts

This page gives you the mental model behind Rapid Hunter. Read it once and the reference sections will make immediate sense.

## Orderbook basics

A crypto exchange matches buyers and sellers using an **orderbook** for each trading pair (e.g. `EJD/USDT`). The orderbook has two stacks:

- **Bids** — buy offers, sorted from highest price down.
- **Asks** — sell offers, sorted from lowest price up.

The top of each stack is the best price on that side:

- **Best bid** (`bestBid`) — the highest price anyone is currently willing to pay.
- **Best ask** (`bestAsk`) — the lowest price anyone is currently willing to sell at.

The gap between them is the **spread**:

```
spread = 100 * (bestAsk - bestBid) / bestAsk    (as a percentage)
```

Prices are quantised to the exchange's **tick size** — the smallest legal price increment for that pair (e.g. `0.00000001 USDT`). You cannot place an order at a price between ticks; `bestBid + tick` is the next legal price above `bestBid`.

Multiple orders can sit at the same price. The orders at one price form a **price group** (Rapid Hunter calls these groups "ranks" when counting them). Rank 1 in the bids is the best bid; rank 2 is the price one tick worse; and so on. The same applies to asks.

```mermaid
graph LR
    subgraph "Asks (sells)"
        A3["rank 3: 1.0003"]
        A2["rank 2: 1.0002"]
        A1["rank 1: 1.0001 ← bestAsk"]
    end
    subgraph "Bids (buys)"
        B1["rank 1: 0.9999 ← bestBid"]
        B2["rank 2: 0.9998"]
        B3["rank 3: 0.9997"]
    end
    A1 -.-> B1
    classDef spread fill:#fef3c7,stroke:#92400e
    class A1,B1 spread
```

The shaded gap between rank 1 ask and rank 1 bid is the spread.

## Sides: buy, sell, current, cross

Rapid Hunter operates on both sides of the orderbook independently. Many metrics and parameters refer to a **side**, but there are two ways to name the side:

| Phrase used in the docs | What it means |
| --- | --- |
| `useBuySide` / `useSellSide` | Toggle whether the strategy acts on that side at all. |
| **Current side** | The side currently being evaluated for a given asset in a given round. The first time an asset is touched in a round, it is the sell side (if it has a balance to sell); the second time, the buy side. |
| **Cross side** | The opposite of the current side. If current is buy, cross is sell. |
| **Buy side / Sell side** (in metric names) | Forced to that specific side regardless of which one is currently being evaluated. |

This is why metric groups like `depthSideCurrent` and `depthSideCross` exist alongside `depthSideBuy` and `depthSideSell`: the first two follow the round's flow; the last two are pinned.

## The round / scan loop

Rapid Hunter runs a continuous loop. Each pass is a **round**. In one round:

```mermaid
flowchart TD
    A[1. Pick assets of interest<br/>forbidden, fixed, dynamic, partitions]
    B[2. Score and sort them]
    C[3. For each asset in score order:<br/>evaluate sell side first, then buy side]
    D[4. For each side, walk the state machine<br/>until it reaches an action]
    E[5. Execute the action<br/>place or cancel orders via Vault]
    F[6. Move on to the next asset]
    G([Round ends → start next round])
    A --> B --> C --> D --> E --> F --> C
    F -.->|all assets done| G
    G -.->|loop| A
```

Two things to notice: sell side is evaluated before buy side for each asset, and the asset list is rebuilt every round (it is not static).

## The profile pipeline

A profile is layered. Each layer can reference everything from the layers above it:

```mermaid
graph TD
    A[Assets & Budget<br/><i>which markets, how much money</i>]
    B[Metrics<br/><i>measure things</i>]
    C[Limits<br/><i>compute price boundaries</i>]
    D[Order Distributions<br/><i>shape sets of orders</i>]
    E[Actions<br/><i>simple ops + competition actions</i>]
    F[States<br/><i>conditional logic</i>]
    A --> B --> C --> D --> E --> F
    F -.->|references back| B
    F -.->|invokes| E
```

You define them in this order in your profile. A state's `check` expression can reference any metric; an action can use any limit or order distribution; a limit can use any metric. The dotted arrows show that states pull data from metrics and dispatch actions.

There are eight kinds of metric, layered by what they can depend on:

```
constant → simple → platform → derived → functional → temporal → alternative → final
```

Each kind can use everything to its left. Constants are just numbers you name; simple metrics fetch fresh data from the exchange; platform metrics fetch values the platform already holds, such as cross-exchange aggregates; derived metrics tweak simple-metric parameters; functional metrics combine metrics with math; temporal metrics track other metrics over a moving time window; alternatives provide fallbacks for missing values; final metrics compose everything into a single expression.

## State machines

Rapid Hunter's decision logic is a **state machine** evaluated per asset per side per round. A state has the shape:

```jsonc
"wild": {
  "check":     "potentialGainPercentage >= 10.0",
  "onTrue":    "competeWild",      // execute this action
  "onFalse":   "conditional",      // jump to this state
  "onUnknown": "misc.pause"        // perform this simple action (e.g. pause)
}
```

`check` is an expression that returns `true`, `false`, or unknown (e.g. when a metric is not ready). Each outcome routes to either another state or to an action. Several outcomes may route to the same state, but no route may come back to a state already on its way - see [Sharing a state between branches](080-states-and-start.md#sharing-a-state-between-branches).

```mermaid
flowchart TD
    Start(["Round starts<br/>stateBeginBuy / stateBeginSell"])
    Start --> Wild{"wild<br/>potentialGainPercentage >= 10?"}
    Wild -- true --> CW["action: competeWild"]
    Wild -- false --> Cond{"conditional<br/>potentialGainPercentage >= 1?"}
    Wild -- unknown --> Pause["action: misc.pause"]
    Cond -- true --> Pause
    Cond -- false --> Rush{"rush<br/>orderLossValue <= ...?"}
    Cond -- unknown --> Pause
    Rush -- any --> Pause
    style CW fill:#86efac
    style Pause fill:#fca5a5
```

Initial states are configured separately for buy and sell, via `stateBeginBuy` and `stateBeginSell`. Tagged assets can override the initial state with `stateBeginTags`.

## Temporal windows and bins

A **temporal metric** does not just read a value once; it tracks how that value changes over time. The mechanism is a **moving window** divided into **bins**. Bins lie side-by-side along the time axis from oldest to newest; together they make up the window:

```mermaid
flowchart LR
    classDef bin fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef oldest fill:#fca5a5,stroke:#dc2626,color:#7f1d1d
    classDef newest fill:#86efac,stroke:#16a34a,color:#14532d
    B1["bin 1<br/>oldest<br/>(−10 min)"]:::oldest
    B2["bin 2"]:::bin
    B3["bin 3"]:::bin
    B4["bin 4"]:::bin
    B5["bin 5"]:::bin
    B6["bin 6"]:::bin
    B7["bin 7"]:::bin
    B8["bin 8"]:::bin
    B9["bin 9"]:::bin
    B10["bin 10<br/>newest<br/>(now)"]:::newest
    B1 --> B2 --> B3 --> B4 --> B5 --> B6 --> B7 --> B8 --> B9 --> B10
```

In the example above, `binSecs: 60` and `counts: 10` describes a 10-bin window where each bin holds 60 seconds of measurements (10 minutes total). As time advances the oldest bin falls out on the left and a new bin enters on the right.

Inside a bin Rapid Hunter records every measurement of the underlying metric. Calculators like `high`, `low`, `avg`, `std`, `change`, `wlen` operate either on a single bin, on a selected range of bins, or on the whole window. Selectors (`bin{1}`, `bins{-3,−1}`, `bins{open > close}`) carve out which bins to compute over. See the [Temporal Metrics reference](040-metrics/050-temporal-metrics.md) for the full calculator menu.

## Budget cascade

Budget allocation is layered. When the strategy decides how much portfolio value to use for asset `EJD`, it walks the cascade and the first specific match wins:

```mermaid
flowchart LR
    Default["default<br/><i>applies to all assets</i>"]
    Volume["byVolumePartitions<br/><i>by volume bucket</i>"]
    Tags["byTags<br/><i>by user-defined tag</i>"]
    Specific["byAssetsSpecific<br/><i>by asset symbol</i>"]
    Default --> Volume --> Tags --> Specific
    style Default fill:#e0e7ff
    style Specific fill:#a7f3d0
```

If `EJD` matches an entry in `byAssetsSpecific`, that wins. Otherwise check `byTags`. Otherwise check the volume partition it falls into. Otherwise use `default`. Each level can override `compete`, `max`, `tolerance`, and `keep` independently.

## Next steps

Now that you have the mental model:

- Skim the **[General Overview](010-overview.md)** to see every top-level parameter group at a glance.
- Use the **[Glossary](140-glossary.md)** any time a term feels unfamiliar.
- Dive into the reference sections (020 through 130) in any order — they assume you understand this page.
