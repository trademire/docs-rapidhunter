# Limits

> Learning by example? [Getting Started](012-getting-started.md) walks through a complete profile that defines a pair of simple limits.

Limits are set of structures that provide inner  and outer boundries to order distributions (defined in next sections). This way, whenever order(s) are generated according to an order distribution, these limits are always respected. Inner limits are are used for the starting point of an order and is close to the best price of a given side, wherease outer limites are used to terminate the order distribution and far from the best price (closer to the worst price).

## Understanding inner vs outer

The terminology is symmetric across sides, but the price math flips depending on which side you are on. The same words mean different prices in buy vs sell:

| Side | Inner limit is… | Outer limit is… |
| --- | --- | --- |
| **Buy** | A **higher** price (closer to `bestBid`). | A **lower** price (further below `bestBid`). |
| **Sell** | A **lower** price (closer to `bestAsk`). | A **higher** price (further above `bestAsk`). |

Order distributions walk *from* the inner limit *toward* the outer limit. If you list multiple inner limits in a [competition action](070-actions.md#competition-actions), the strategy takes the more **conservative** of them (more conservative = worse on that side's price axis). Same for outer limits, but in the opposite direction. The rule of thumb: limits combine such that the resulting range is the *intersection* of all listed limits.

## Simple Limits
Simple metrics are purely based on a reference metric plus an offset in terms of percentage.

```jsonc
"limitsSimple": { 
  "limit1Bids": { // Arbitrarily define a simple limit as "limit1Bids"
    "refMetric": "marketSummary.bestPriceSideCurrent", // Use "marketSummary.bestPriceSideCurrent" metric as a reference point
    "percentageOffset": 4, // Add 4% more to value in sell side (or substract 4% more in buy side) to value returned by reference metric. The final value is then used as a limit point.
    "side": "buy"          // This limit can be used only in "buy" side. Other options are "sell" and "both"
  },
  "limit1Asks": {
    "refMetric": "marketSummary.bestPriceSideCurrent",
    "percentageOffset": 2,
    "side": "sell"        // This limit can be used in "sell" side
  },
  "limitConditionalStay": {
    "refMetric": "tradesSideCross.last_price",
    "percentageOffset": 3,
    "side": "both"        // This limit can be used in "both" sides
  },
  "limitRushStay": {
    "refMetric": "tradesSideCross.last_price",
    "percentageOffset": 1,
    "side": "both"
  },
  "limitRushWild": { 
    "refMetric": "rushWildLimit",
    "percentageOffset": 0,
    "side": "both"
  }
},
```

## Functional Limits
Functional limits allow users to define limits with complex set of equations that can include all kind of metrics.

```jsonc
"limitsFunctional": {
  "limFun1": "100 * (balance.avgBuyPrice / marketSummary.bestBid) - 100.0", //  Arbitrarily define a functional limit as "limFun1"
},
```

## Custom Limits
Custom limits enable users to define specific x/y points in a line, and remaining points are linearly interpolated. These x/y pairs is then used to determine the final limit value, by adding/subtracting `y` value to the price metric. This can be useful for scenarios where other types of limits are too complex or not sufficent for the desired behaviour in strategy.

```jsonc
"limitsCustom": {
  "limitLuckyShot": { // Arbitrarily define a custom limit as "limitLuckyShot"
    "baseMetric": "tradesSideCross.durationHoursByBudget", // For x-axis, use "tradesSideCross.durationHoursByBudget" metric (base metric)
    "baseValues": [ // Specify expected points in x-axis 
      0,        // x = 0 (initial) point
      2,        // x = 2
      15,       // x = 15 
      60,       // x = ...
      360,      // x = ...
      3600,     // x = ...
      6000      // x = 6000 
    ],
    "priceMetric": "marketSummary.bestPriceSideCurrent", // Use "marketSummary.bestPriceSideCurrent" metric for (price metric)
    "percentageOffsets": [ // Defines y-axis in terms of percentage offset to be added/subtracted to value of price metric
     100,    // when x = 0 then y should be 100% worse than price metric value 
      50,    // when x = 2 then y should be 50% worse than price metric value
      5,     // when x = 15 then y should be 5% worse than price metric value
      1,     // when x = 60 ...
      -2,    // when x = 360 then y should be 2% better than price metric value
      -5,    // when x = 3600 ...
      -20    // when x = 6000 ...
    ],
    "side": "both" // This limit can be used in both sides
  }
},
```

> **A limit takes no `route`.** Nothing consults one, so writing it is refused at load rather than quietly ignored. Route the [metric](040-metrics/README.md) the limit reads, or the [order distribution](060-order-distributions.md) that uses its result.

In the example of `limitLuckyShot` limit above, suppose that the value of base metric `tradesSideCross.durationHoursByBudget` is measured as `1.0` hours and the value of price metric `marketSummary.bestPriceSideCurrent` as `100.0` USDT for sake of simplicity.  Notice that the base metric falls into the interval of `0-2` hours, therefore related interval of percentage offsets is `100-50`. By linear interpolation, the estimated offset percentage is `75`. In this scenario, the final value of limit is obtained by 1) subtracting `75%` of price metric value from the metric valuue itself (when in buy side) which is `100 - 75 = 25` USDT, or 2) adding `75%` to price metric value itself (when in sell side) which is `100 + 75 = 175` USDT. 

