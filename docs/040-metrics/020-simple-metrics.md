# Simple Metrics
Simple metrics enable users to gather public and private data from exchange and other sources, and are listed here (and in the profile) for documentation purposes. Their parameters can be altered but new metrics cannot be introduced by the users. Basic metrics are very fundamental to build more complex metrics named as derived, functional, temporal, alternative, and final metrics (all described in next sections).

> `metricsSimple` is a **fixed** catalog — the groups and fields below are the whole of it, and you only switch them on. For readings outside it, [Platform Metrics](025-platform-metrics.md) is an [open catalog](025-platform-metrics.md#an-open-catalog) of values published by the TradeMire platform, where you name each entry yourself.

```jsonc
"metricsSimple": {
  "marketSummary": {                // Metric group about market summary and ticker. If target asset is "EJD", then the market summary is about "EJD/USDT" pair as our portfolio unit is USDT.
    "volume": true,                 // Volume in 24 hours
    "lastPrice": {                  // Last price
      "approximate": true           // If last price not available, enable approximation via "bidPrice" and "askPrice"
    },
    "bestBid": true,                // Best bid price in buy side
    "bestAsk": true,                // Best ask price in sell side
    "bestPriceSideCurrent": true,   // Best price in current side (best bid price if competing in buy side, best ask price if competing sell side)
    "bestPriceSideCross": true,     // Best price in cross side (best ask price if competing in buy side, best bid price if competing sell side)
    "spreadSimple": true,           // Simple spread in terms of percentage: (100 * bestBid/bestAsk) - 100
    "lowPrice24H": true,            // Lowest price within 24 hours (not supported by all exchanges)
    "highPrice24H": true,           // Highest price within 24 hours (not supported by all exchanges)
    "change": true,                 // Change within 24 hours (last price now compared to open price)
    "partitionPrice": true,         // Calculated partition/piece number by price
    "partitionVolume": true,        // Calculated partition/piece number by volume 
    "partitionSpread": true         // Calculated partition/piece number by simple spread
  },
  "market": {                   // Metric group about market limitations, i.e., for EJD/USDT pair if the current scanned asset is EJD.
    "minPrice": true,           // Minimum allowed price, i.e., 0.00000001 USDT
    "minQuantity": true,        // Minimum allowed quantity, i.e., 0.1 EJD
    "minTotal": true,           // Minimum allowed total (price * quantity), i.e., 0.2 USDT
    "tickPrice": true,          // Tick size for price increment, i.e., 0.00000001 USDT
    "tickQuantity": true,       // Tick size for quantity increment, i.e., 0.1 EJD
    "tickTotal": true,          // Tick size for total increment, i.e., 0.45 USDT
    "digitsPrice": true,        // Allowed price digits after decimal, i.e., 8 digits
    "digitsQuantity": true,     // Allowed quantity digits after decimal, i.e., 1 digits
    "digitsTotal": true,        // Allowed total (price * quantity) digits after decimal, i.e., 2 digits
    "maxPrice": true,           // Maximum allowed price, i.e., 100.00000000 USDT
    "maxQuantity": true,        // Maximum allowed quantity, i.e., 5000.00 EJD
    "maxTotal": true,           // Maximum allowed total (price * quantity), i.e., 1000000.0 USDT
    "feeMakerPercentage": true, // Maker fee (in percentage) provided by the exchange or assumed otherwise
    "feeTakerPercentage": true, // Taker fee (in percentage) provided by the exchange or assumed otherwise
  },
  "vaultPortfolio": {               // Metric group about total vault portfolio
    "available": true,              // Available portfolio in USDT, not including  other assets nor buy orders
    "held": true,                   // Total portfolio value held by buy orders
    "others": true,                 // Total portfolio value held by other assets than USDT
    "total": true                   // Total portfolio value
  },
  "vaultOrders": {                  // Metric group about total vault orders
    "nrOfBoths": true,              // Number of both buy and sell orders
    "nrOfBuys": true,               // Number of buy orders
    "nrOfSells": true               // Number of sell orders
  },
  "vaultBudget": {                  // Metric group about vault budget
    "current": true,                // Current budget (in terms of USDT) allocated to competition and orders
    "target": true                  // Target budget (in terms of USDT) desired to be allocated to competition and orders
  },
  "balance": {                      // Metric group about asset balances
    "available": true,              // Available asset balance (in terms of asset quantity)
    "held": true,                   // Balance held by sell orders  (in terms of asset quantity) and other reasons
    "total": true,                  // Total balance (in terms of asset quantity)
    "converted_available": true,    // Available asset balance (converted to portfolio unit USDT)
    "converted_held": true,         // Balance held by sell orders  (converted to portfolio unit USDT) and other reasons
    "converted_total": true,        // Available asset balance (converted to portfolio unit USDT)
    "avgBuyPrice": true             // Average buy price of the asset given trade history. If the target asset is EJD, then EJD/USDT trade history is traversed to compute this value, in terms of portfolio unit.
  },  
  "budget": {                       // Metric group about budget assigned to target asset
    "buyCurrent": true,             // Current budget used by buy orders
    "buyTarget": true,              // Target budget for buy orders
    "sellCurrent": true,            // Current budget used by sell orders
    "sellTarget": true,             // Target budget for sell orders
    "keepCurrent": true,            // Current keep budget (value not used by sell orders)
    "keepTarget": true,             // Target keep budget (value not used by sell orders)
    "sumCurrent": true,             // Current sum budget (combination of current buy and sell budget)
    "sumTarget": true,              // Target sum budget (combination of target buy and sell budget)
    "dust": true                    // Calculated dust value (defined earlier by the user or dictated by the market limitations, whichever is higher)
  },
  "ordersSideCurrent": {            // Metrics group about target asset orders in current side (buy orders when in buy side, sell orders when in sell side)
    "best_price": true,             // Price among all orders of price group that is ranked as the best
    "best_quantity": true,          // Quantity among all orders of price group that is ranked as the best
    "best_total": true,             // Total (price * quantity) among all orders of price group that is ranked as the best
    "best_rank": true,              // Rank/ordering of price group that is ranked as best
    "avg_price": {                  // Average price of orders in a given rank interval
      "rankStart": 1,               // First price level covered, counted from 1 at the best price (1 to 1000)
      "rankEnd": "+"                // Last price level covered (1 to 1000), or "+" for every level
    }, 
    "sum_quantity": {               // Sum quantity of orders in a given rank interval
      "rankStart": 1,               // First price level covered, counted from 1 at the best price (1 to 1000)
      "rankEnd": "+"                // Last price level covered (1 to 1000), or "+" for every level
    },
    "sum_total": {                  // Sum total (price * quantity) of orders in a given rank interval
      "rankStart": 1,               // First price level covered, counted from 1 at the best price (1 to 1000)
      "rankEnd": "+"                // Last price level covered (1 to 1000), or "+" for every level
    },
    "worst_price": true,            // Price among all orders of price group that is ranked as the worst
    "worst_quantity": true,         // Quantity among all orders of price group that is ranked the worst
    "worst_total": true,            // Total (price * quantity) among all orders of price group that is ranked as the worst
    "worst_rank": true,             // Rank/ordering of price group that is ranked as the worst
    "nrOfOrders": true,             // Total number of orders independent than whether there are multiple orders in a given price or not
    "nrOfGroups": true,             // Total number of price groups occupied by orders
    "newest_durationHours": true,    // Duration since the newest created order, in fraction of hours
    "oldest_durationHours": true,    // Duration since the oldest created order, in fraction of hours
  },
  "ordersSideCross": {              // Metrics group about target asset orders in cross side (sell orders when in buy side, buy orders when in sell side)
    "best_price": true,             // Price among all orders of price group that is ranked as the best
    "best_quantity": true,          // Quantity among all orders of price group that is ranked as the best
    "best_total": true,             // Total (price * quantity) among all orders of price group that is ranked as the best
    "best_rank": true,              // Rank/ordering of price group that is ranked as best
    "avg_price": {                  // Average price of orders in a given rank interval
      "rankStart": 1,               // First price level covered, counted from 1 at the best price (1 to 1000)
      "rankEnd": "+"                // Last price level covered (1 to 1000), or "+" for every level
    }, 
    "sum_quantity": {               // Sum quantity of orders in a given rank interval
      "rankStart": 1,               // First price level covered, counted from 1 at the best price (1 to 1000)
      "rankEnd": "+"                // Last price level covered (1 to 1000), or "+" for every level
    },
    "sum_total": {                  // Sum total (price * quantity) of orders in a given rank interval
      "rankStart": 1,               // First price level covered, counted from 1 at the best price (1 to 1000)
      "rankEnd": "+"                // Last price level covered (1 to 1000), or "+" for every level
    },
    "worst_price": true,            // Price among all orders of price group that is ranked as the worst
    "worst_quantity": true,         // Quantity among all orders of price group that is ranked the worst
    "worst_total": true,            // Total (price * quantity) among all orders of price group that is ranked as the worst
    "worst_rank": true,             // Rank/ordering of price group that is ranked as the worst
    "nrOfOrders": true,             // Total number of orders independent than whether there are multiple orders in a given price or not
    "nrOfGroups": true,             // Total number of price groups occupied by orders
    "newest_durationHours": true,    // Duration since the newest created order, in fraction of hours
    "oldest_durationHours": true,    // Duration since the oldest created order, in fraction of hours
  },
  "ordersSideBuy": {
    // ...
    // Similar metrics to group of "ordersSideCurrent" but always computing for buy side
    // ...
  },
  "ordersSideSell": {
    // ...
    // Similar metrics to group of "ordersSideCurrent" but always computing for sell side
    // ...
  },
  "depthSideCurrent": {             // Metrics group about target asset public depth (orderbook) in current side (buy orders when in buy side, sell orders when in sell side)
    "avg_price": {                  // Average price in orderbook given ranking and other filters
      "rankStart": 1,               // First price level covered, counted from 1 at the best price; a negative rank counts back from the worst level (-1 is the worst level)
      "rankEnd": "+",               // Last price level covered, counted the same way, or "+" for every level
      "count": 1,                   // [Optional] At most this many levels (1 to 1000) from the first one, stopping at rankEnd if that comes first; 1 here reads the best level alone
      "my": true,                   // Consider my orders in target asset when computing
      "others": true                // Consider others' orders in target asset when computing
    },
    "sum_quantity": {               // Sum quantity in orderbook given ranking and other filters
      "rankStart": 1,               // First price level covered, counted from 1 at the best price; a negative rank counts back from the worst level (-1 is the worst level)
      "rankEnd": "+",               // Last price level covered, counted the same way, or "+" for every level
      "count": 1,                   // [Optional] At most this many levels (1 to 1000) from the first one, stopping at rankEnd if that comes first; 1 here reads the best level alone
      "my": true,                   // Consider my orders in target asset when computing
      "others": true                // Consider others' orders in target asset when computing
    },
    "sum_total": {                  // Sum total (price * quantity) in orderbook given ranking and other filters
      "rankStart": 1,               // First price level covered, counted from 1 at the best price; a negative rank counts back from the worst level (-1 is the worst level)
      "rankEnd": "+",               // Last price level covered, counted the same way, or "+" for every level
      "count": 1,                   // [Optional] At most this many levels (1 to 1000) from the first one, stopping at rankEnd if that comes first; 1 here reads the best level alone
      "my": true,                   // Consider my orders in target asset when computing
      "others": true                // Consider others' orders in target asset when computing
    },
    "estimatedPrice": {             // Estimated price in orderbook given a budget and filters
      "budget": "100%",             // Use all sum budget of target asset  (i.e., "100%") when emulating the consumption. Absolute value i.e., "1000" USDT can be also provided
      "othersOnly": true            // Only consider others' orders in consumption but not my orders (true), otherwise (false) 
    },
    "estimatedQuantity": {          // Estimated required quantity in orderbook given a price shake percentage and other filters
      "priceShakePercentage": 2.0,  // Target price shake percentage
      "othersOnly": true            // Only consider others' orders in consumption but not my orders (true), otherwise (false) 
    },
    "estimatedTotal": {             // Estimated required total (price * quantity) in orderbook given a price shake percentage and other filters
      "priceShakePercentage": 2.0,  // Target price shake percentage
      "othersOnly": true            // Only consider others' orders in consumption but not my orders (true), otherwise (false) 
    },
    "rankMax": true                 // Total number of ranks available in order book (note that while orderbook might be large, exchanges might return a limited number of depth due to resource and API limitations)
  },
  "depthSideCross": {               // Metrics group about target asset public depth (orderbook) in cross side (sell orders when in buy side, buy orders when in sell side)
    "avg_price": {                  // Average price in orderbook given ranking and other filters
      "rankStart": 1,               // First price level covered, counted from 1 at the best price; a negative rank counts back from the worst level (-1 is the worst level)
      "rankEnd": "+",               // Last price level covered, counted the same way, or "+" for every level
      "count": 1,                   // [Optional] At most this many levels (1 to 1000) from the first one, stopping at rankEnd if that comes first; 1 here reads the best level alone
      "my": true,                   // Consider my orders in target asset when computing
      "others": true                // Consider others' orders in target asset when computing
    },
    "sum_quantity": {               // Sum quantity in orderbook given ranking and other filters
      "rankStart": 1,               // First price level covered, counted from 1 at the best price; a negative rank counts back from the worst level (-1 is the worst level)
      "rankEnd": "+",               // Last price level covered, counted the same way, or "+" for every level
      "count": 1,                   // [Optional] At most this many levels (1 to 1000) from the first one, stopping at rankEnd if that comes first; 1 here reads the best level alone
      "my": true,                   // Consider my orders in target asset when computing
      "others": true                // Consider others' orders in target asset when computing
    },
    "sum_total": {                  // Sum total (price * quantity) in orderbook given ranking and other filters
      "rankStart": 1,               // First price level covered, counted from 1 at the best price; a negative rank counts back from the worst level (-1 is the worst level)
      "rankEnd": "+",               // Last price level covered, counted the same way, or "+" for every level
      "count": 1,                   // [Optional] At most this many levels (1 to 1000) from the first one, stopping at rankEnd if that comes first; 1 here reads the best level alone
      "my": true,                   // Consider my orders in target asset when computing
      "others": true                // Consider others' orders in target asset when computing
    },
    "estimatedPrice": {             // Estimated price in orderbook given a budget and filters
      "budget": "100%",             // Use all sum budget of target asset  (i.e., "100%") when emulating the consumption. Absolute value i.e., "1000" USDT can be also provided
      "othersOnly": true            // Only consider others' orders in consumption but not my orders (true), otherwise (false) 
    },
    "estimatedQuantity": {          // Estimated required quantity in orderbook given a price shake percentage and other filters
      "priceShakePercentage": 2.0,  // Target price shake percentage
      "othersOnly": true            // Only consider others' orders in consumption but not my orders (true), otherwise (false) 
    },
    "estimatedTotal": {             // Estimated required total (price * quantity) in orderbook given a price shake percentage and other filters
      "priceShakePercentage": 2.0,  // Target price shake percentage
      "othersOnly": true            // Only consider others' orders in consumption but not my orders (true), otherwise (false) 
    },
    "rankMax": true                 // Total number of ranks available in order book (note that while orderbook might be large, exchanges might return a limited number of depth due to resource and API limitations)
  },
  "depthSideBuy": {
    // ...
    // Similar metrics to group of "depthSideCurrent" but always computing for buy side
    // ...
  },
  "depthSideSell": {
    // ...
    // Similar metrics to group of "depthSideCurrent" but always computing for sell side
    // ...
  },
  "tradesSideCurrent": {          // Metrics group about target asset history of trades in current side (buy trades when in buy side, sell trades when in sell side)
    "last_price": true,           // Price of last trade
    "last_quantity": true,        // Quantity of last trade
    "last_total": true,           // Total (price * quantity) of last trade
    "last_durationHours": true,   // Duration since the last trade in terms of fractional hours
    "avg_priceByAge": {           // Average price of trades performed in a specific time window 
      "mins": 60                  // Calculates average price of trades happened in last 60 minutes
    },
    "avg_priceByBudget": {        // Average price of trades up to a specified budget iterated backward history 
      "percentage": 100           // Consider 100% of sum budget allocated to target asset and go backwards in history to calculate the average price
    },
    "durationHoursByBudget": {    // Duration since the oldest trade given budget constraint iterated backwards in history 
      "percentage": 100           // Consider 100% of sum budget allocated to target asset and go backwards in history to find the oldest trade then its duration
    },
    "ownThisHour": true,          // 1 when this strategy traded on this side, or placed an order on it still open, since the UTC hour began, otherwise 0
    "ownToday": true,             // The same since the UTC day began
    "ownThisWeek": true,          // The same since the UTC week began, on Monday
    "ownThisMonth": true          // The same since the UTC month began
  },
  "tradesSideCross": {            // Metrics group about target asset history of trades in cross side (sell trades when in buy side, buy trades when in sell side)
    "last_price": true,           // Price of last trade
    "last_quantity": true,        // Quantity of last trade
    "last_total": true,           // Total (price * quantity) of last trade
    "last_durationHours": {       // Duration since the last trade in terms of fractional hours
      "ownOnly": false            // true counts only trades of orders this strategy placed, leaving out manual ones and those of a strategy that ran on the vault before
    },
    "avg_priceByAge": {           // Average price of trades performed in a specific time window 
      "mins": 60                  // Calculates average price of trades happened in last 60 minutes
    },
    "avg_priceByBudget": {        // Average price of trades up to a specified budget iterated backward history 
      "percentage": 100           // Consider 100% of sum budget allocated to target asset and go backwards in history to calculate the average price
    },
    "durationHoursByBudget": {    // Duration since the oldest trade given budget constraint iterated backwards in history 
      "percentage": 100           // Consider 100% of sum budget allocated to target asset and go backwards in history to find the oldest trade then its duration
    },
    "ownThisHour": true,          // 1 when this strategy traded on the cross side, or placed an order on it still open, since the UTC hour began, otherwise 0
    "ownToday": true,             // The same since the UTC day began
    "ownThisWeek": true,          // The same since the UTC week began, on Monday
    "ownThisMonth": true          // The same since the UTC month began
  },
  "tradesSideBuy": {
    // ...
    // Similar metrics to group of "tradesSideCurrent" but always computing for buy side
    // ...
  },
  "tradesSideSell": {
    // ...
    // Similar metrics to group of "tradesSideCurrent" but always computing for sell side
    // ...
  },
  "exchange": {                       // Metric group about general exchange statistics
    "volumeOfFeasibleAssets": true,   // Total volume of feasible assets (assets with target market i.e., EJD asset having EJD/USDT market)
    "volumeOfSelectedAssets": {       // Total volume of feasible assets that are selected by partitioning filter
      "fixed": true,                  // Include fixed filtered assets
      "dynamic": true,                // Include dynamically filtered assets
      "none": true                    // Include assets which are not fixed neither dynamic
    },
    "volumeOfUnselectedAssets": {     // Total volume of feasible assets that are not selected by partitioning filter
      "fixed": true,                  // Include fixed filtered assets
      "dynamic": true,                // Include dynamically filtered assets
      "none": true                    // Include assets which are not fixed neither dynamic
    },
    "volumeOfCompetingAssets": true,  // Total volume of feasible assets that are in competition (either having a quantity or open buy orders)
    "nrOfListedAssets": true,         // Number of listed assets with their target markets and not delisted
    "nrOfNoMarketAssets": true,       // Number of assets with no feasible target market
    "nrOfFeasibleAssets": true,       // Number of assets with feasible target market
    "nrOfSelectedAssets": {           // Number of feasible assets that are selected by partitioning filter
      "fixed": true,                  // Include fixed filtered assets
      "dynamic": true,                // Include dynamically filtered assets
      "none": true                    // Include assets which are not fixed neither dynamic
    },
    "nrOfUnselectedAssets": {         // Number of feasible assets that are not selected by partitioning filter
      "fixed": true,                  // Include fixed filtered assets
      "dynamic": true,                // Include dynamically filtered assets
      "none": true                    // Include assets which are not fixed neither dynamic
    },
    "nrOfCompetingAssets": true       // Number of feasible assets that are in competition (either having a quantity or open buy orders)
  },
  "now": {              // Metric group about current time (at the time of scanning the target asset)
    "totalSecs": true,  // Unix timestamp in seconds (i.e., 1734903655), meaning number of seconds since 1st of January 1970
    "seconds": true,    // Current seconds (0, 1, ..., 59)
    "minutes": true,    // Current minutes (0, 1, ..., 59)
    "hours": true,   	  // Current hours (0, 1, ..., 23)
    "day": true,        // Current day number (1, 2, .., 31)
    "dayOfWeek": true,  // Current day of week (1, 2, .., 7),  i.e., 1 is Monday, and 7 is Sunday
    "week": true,			  // Current week of year (1, 2, ..., 52)
    "month": true,   	  // Current month number (1, 2, .., 12), i.e., 1 is January and 12 is December
    "year": true  		  // Current year (2022, 2023, ...
  },  
},
```

## Rank ranges
The `avg_price`, `sum_quantity` and `sum_total` readings of the depth groups (`depthSideCurrent`, `depthSideCross`, `depthSideBuy`, `depthSideSell`) and of the order groups (`ordersSideCurrent`, `ordersSideCross`, `ordersSideBuy`, `ordersSideSell`) cover a range of price levels, or [ranks](../140-glossary.md#rank). On a depth reading the levels are those of the order book; on an order reading they are the prices of the strategy's own orders.

- Ranks count from 1 at the best price: rank 1 is the best level, rank 2 the next one, and so on. Both `rankStart` and `rankEnd` are required, and `rankStart` may not be greater than `rankEnd`.
- `rankEnd: "+"` covers every level to the end.
- **Depth readings:** a rank may also be negative, counting back from the worst level, so `-1` is the worst level itself and `-2` the one before it. Ranks run from -1000 to 1000 and are never 0. Since `rankStart` may not be greater than `rankEnd`, a negative `rankEnd` needs a negative `rankStart`; to run from a positive rank to the end, write `"+"`.
- **Depth readings:** the optional `count`, a whole number from 1 to 1000, caps how many levels are covered from the first one. The range stops after that many levels, or at `rankEnd` if that comes first. Leave `count` out for no cap; `"count": "+"`, which an earlier version of this manual showed, is refused.
- **Order readings:** ranks run from 1 to 1000 (with `"+"` for `rankEnd`). A negative rank is refused, and `count` is not read.

| Range | Covers |
| --- | --- |
| `"rankStart": 1, "rankEnd": 1` | The best level alone |
| `"rankStart": 1, "rankEnd": "+", "count": 1` | The best level alone (depth readings) |
| `"rankStart": 1, "rankEnd": "+", "count": 5` | The five best levels (depth readings) |
| `"rankStart": 2, "rankEnd": 3` | The second and third levels |
| `"rankStart": -3, "rankEnd": -1` | The three worst levels (depth readings) |
| `"rankStart": 1, "rankEnd": "+"` | Every level |

The worst level is the last one the venue returns: exchanges often send only part of a deep book, which `rankMax` shows.

## Reading from another vault
Every simple metric reads from the strategy's default vault. To read one from another vault of the profile, give the field an object that pins it with `targetVault`, or with `vault` inside `route`. Both are the same pin and take a vault alias from the [`vaults` block](../200-beyond-spot/010-vaults-and-account-types.md#declaring-vaults--the-vaults-block):

```jsonc
"marketSummary": {
  "bestBid": { "route": { "vault": "poly" } }   // Same as { "targetVault": "poly" }
}
```

Naming two different vaults on one field is refused when the profile loads, and so is an alias that matches none of the profile's vaults. A pinned field reads that vault only; to read the same field on two vaults, keep the field for one and add the other as a [derived metric](030-derived-metrics.md#target-vault). Where the other vault has no market in the portfolio asset, the field reads in that vault's own market, as [Target Vault](030-derived-metrics.md#target-vault) describes.

