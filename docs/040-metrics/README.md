# Metrics

> Learning by example? [Getting Started](../012-getting-started.md) walks through a complete profile that defines a constant metric and a simple metric.

This section describes the metric system used in the profile. Metrics are the strategy's eyes and ears — every decision starts from a metric value. There are eight kinds, arranged in a **dependency hierarchy**: each kind can use everything to its left as input.

```
constant → simple → platform → derived → functional → temporal → alternative → final
```

- **[Constant Metrics](010-constant-metrics.md)** — fixed numbers (and ISO dates) you name once and reuse anywhere.
- **[Simple Metrics](020-simple-metrics.md)** — the predefined data sources Rapid Hunter knows how to fetch: orderbook fields, your balances, recent trades, wall time. You do not add new simple metrics, but you toggle which ones to compute.
- **[Platform Metrics](025-platform-metrics.md)** - values fetched from the TradeMire platform instead of computed locally: cross-exchange aggregates, curated asset data, macro series. You choose the name and write the platform path once.
- **[Derived Metrics](030-derived-metrics.md)** — simple metrics with parameters overridden (rank ranges, target asset/market, etc.).
- **[Functional Metrics](040-functional-metrics.md)** — arithmetic and built-in functions over earlier metrics. The first place you can write `100 * (a / b) - 100` style expressions.
- **[Temporal Metrics](050-temporal-metrics.md)** — moving-window aggregations (`change`, `high`, `std`, etc.) over any of the above. The only kind that carries state across rounds.
- **[Alternative Metrics](060-alternative-metrics.md)** — fallback chains for when a primary metric has no value at the time of measurement.
- **[Final Metrics](070-final-metrics.md)** — top-of-stack composition that can reference *anything* defined above.

Platform metrics also cover ground no local measurement reaches: the usual **technical indicators**, already computed over the platform's own price history, **macro indices** composed from a basket of assets, and **[pool directives](025-platform-metrics.md#pool-directives)** - kill switches, sliders and per-asset tables your pool sets centrally, so a running strategy can be steered without being redeployed. All three are read the same way as any other platform value.

Alongside them sits one generated reference: **[Platform Metrics Reference](026-platform-metrics-reference.md)** - the current list of every platform category, field group, and field you can name in `metricsPlatform`.

## Naming a metric

You choose the name for every kind except simple metrics, which carry the name of the reading they fetch. A few rules apply to the name itself:

- **Letters, digits and underscores only.** Nothing else is accepted, since a dash would read as a subtraction in an expression. Asset names are looser and may also carry a dash or a dot; see [Asset names](../030-assets-and-budget.md#asset-names).
- **`_X` is reserved.** Expressions are rewritten internally into names of the form `_X0`, `_X1`, so a name containing `_X` anywhere is refused.
- **Built-in expression names are reserved.** The maths functions and constants the expression parser already answers to - `min`, `max`, `avg`, `sum`, `abs`, `log`, `exp`, `sqrt`, `sign`, the trigonometric family, `_pi`, `_e` - and every [temporal extractor](050-temporal-metrics.md) name cannot be used as a metric name.
- **Overlapping names are fine.** `dip` and `dipThreshold` can both exist. An expression binds whole names only, so neither is ever found inside the other, and neither is found inside a built-in like `marketSummary.lastPrice`.
- **Order of declaration matters.** An expression may only name metrics declared *before* it, in the order the blocks appear in the list above and the order the entries appear within a block. A metric may not name itself; that is refused at load rather than left to recurse.

For the mental model of how metrics flow into limits, actions, and states, see [Core Concepts › The profile pipeline](../008-core-concepts.md#the-profile-pipeline).
