# Architecture

This page is for readers who want to understand *how* Rapid Hunter does what it does under the hood. It is not required reading for writing profiles — [Core Concepts](008-core-concepts.md) is enough for that — but if you want to predict timing, debug latency, or reason about edge cases, this is the model.

## The execution loop

Rapid Hunter is fundamentally a single loop. Each iteration is a [round](140-glossary.md#round). One round, in full:

```mermaid
flowchart TD
    Start([Round starts])
    Filter[Filter assets<br/><i>forbidden, fixed, dynamic, partitions</i>]
    Score[Score and sort<br/><i>default or custom scoring</i>]
    Iter{For each asset, in score order}
    Sell{Sell side?<br/>has balance to sell?}
    SellSM[Run sell-side state machine]
    Buy{Buy side?<br/>has budget to buy?}
    BuySM[Run buy-side state machine]
    Sleep[Apply rate limits<br/><i>schedule next round per asset</i>]
    End([Round ends])
    Start --> Filter --> Score --> Iter
    Iter -->|next asset| Sell
    Sell -->|yes| SellSM --> Buy
    Sell -->|no| Buy
    Buy -->|yes| BuySM
    Buy -->|no| Iter
    BuySM --> Iter
    Iter -->|done| Sleep --> End --> Start
```

Two properties matter:

- **Assets are evaluated sequentially within a round**, not in parallel. Score order is global; the highest-scored asset is touched first.
- **Sell side is evaluated before buy side for each asset.** This is not a global pass (we do not do *all* sell sides first, then *all* buy sides). It is interleaved per-asset.

## Metric computation lifecycle

Metrics are evaluated lazily by default. The state machine asks for `marketSummary.bestBid` only when an expression that references it is reached. If the same metric is referenced by three different `check` expressions during the same scan of the same asset, it is fetched once and cached for that scan.

Three lifecycle stages:

1. **Round start.** A scan begins for an asset. The metric cache is empty for this scan.
2. **First reference.** When the state machine evaluates a `check` that needs the metric, Rapid Hunter computes it. For [simple metrics](140-glossary.md#simple-metric) this may mean a network call to the exchange via Vault (orderbook depth, recent trades, etc.). The value is stored in the scan's metric cache.
3. **Subsequent references.** Reads hit the cache. No further work.

[Derived](140-glossary.md#derived-metric), [functional](140-glossary.md#functional-metric), and [final](140-glossary.md#final-metric) metrics compose the cached values from their dependencies. [Alternative metrics](140-glossary.md#alternative-metric) only consult their fallback chain when the primary value is missing.

[Temporal metrics](140-glossary.md#temporal-metric) are different — they have *cross-round* state. Their moving window is maintained continuously by a background measurement loop independent of state-machine evaluation. When a state references a temporal value, it reads from the existing window; the read is essentially free.

## Order management

Once a state machine routes to a competition action, the order management layer takes over. It computes what set of orders the action *wants* to exist (the **target grid**), compares it to what currently exists at the exchange (the **live grid**), and emits create/cancel requests to make them match.

```mermaid
flowchart LR
    Action[Competition action<br/>fires for an asset/side]
    Compute[Compute target grid<br/><i>order distributions × limits</i>]
    Fetch[Snapshot live grid<br/><i>our existing orders on the exchange</i>]
    Diff[Diff target vs live<br/><i>respecting orderStepPercentage</i>]
    Issue[Issue create / cancel requests<br/><i>only what is needed</i>]
    Done([Done])
    Action --> Compute
    Compute --> Diff
    Fetch --> Diff
    Diff --> Issue --> Done
```

`orderStepPercentage` is the diff's tolerance. If the target price for an existing order differs by less than `orderStepPercentage`, the live order is kept as-is rather than cancelled and re-issued. This dramatically reduces request volume on a fast-moving market.

`orderCountPerPrice` further compresses the target grid: if an order distribution would place three orders at the same exchange-quantised price, they are collapsed into one larger order before the diff.

## Rate limits and scheduling

`rateLimitations` is enforced **per asset**, with the strictest of `sec`/`min`/`hour`/`day` winning. After an asset is scanned, Rapid Hunter records the timestamp and computes the earliest moment it is allowed to be scanned again. If a round arrives before that moment, the asset is skipped silently.

Independently, every exchange imposes its own request limits (per-second, per-minute, per-IP, per-API-key). Vault enforces those on Rapid Hunter's behalf — so the effective competition speed is always the minimum of (profile `rateLimitations`, exchange request limits enforced by Vault, local processing throughput).

For high-frequency profiles, this means most rounds touch only a subset of your asset list. That is by design — the loop runs as fast as it can; rate limits keep individual assets from saturating exchange request quotas.

`errorHandling.skipAndScheduleSecs` works the same way: when an error is caught, the failing asset is put in a cool-down window before being scanned again, while the loop continues with other assets.

## Custom scoring

When [custom scoring](090-custom-scoring.md) is enabled, the asset ordering at the top of each round is recomputed using the metric values gathered in the previous round. The first round is therefore an exception: there are no prior metric values yet, so the strategy takes no action and only measures.

This is why a fresh process running a custom-scored profile appears "idle" for one round before doing anything visible.

## Putting the timing together

The total wall-clock cost of one round is roughly:

```
filter_time + score_time
+ sum over scanned assets of:
    (sell side scan time + buy side scan time)
+ post-round bookkeeping
```

The dominant term is per-asset scan time, which in turn is dominated by network round-trips (through Vault) for any uncached [simple metric](140-glossary.md#simple-metric) the state machine touches. The single biggest lever you have to speed up rounds is *not* requesting metrics the strategy does not strictly need — every entry in `metricsSimple` set to `true` is a potential request.

If you ever wonder why a round is slow, check the console with `level: "detailed"` and watch which metric reads correspond to which asset scans. The expensive ones — depth, trade history — are the usual suspects.
