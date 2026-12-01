# Derived Metrics
Derived metrics allow users to customize simple metrics by changing existing parameter values, and moreover with some additional parameters they can be used to measure values in other assets and markets. An example of structure is given as follows:

```jsonc
"metricsDerived": {
  "depthSideCurrentAvgPrice5": {          // Arbitrarily define a derived metric name called as k "depthSideCurrentAvgPrice5"
    "use": "depthSideCurrent.avg_price",  // Use simple metric of "depthSideCurrent.avg_price" as target to customize
    "override": {                         // Set of parameters to customize is defined here
      "rankStart": 2,                     // Override rank start as 2
      "rankEnd": 3,                       // Override rank end as 3
      "count": 2,                         // [Optional] Cover at most 2 levels from rank start (1 to 1000); leave it out for no cap
      "my": false,                        // Do not include my orders
      "others": true,                     // Include others orders
      "targetAsset": "ETH",   // [Optional] Target asset is automatic if not defined and takes the current asset symbol, otherwise forced to a specific symbol in a fixed manner 
      "targetMarket": "BTC"   // [Optional] Target market is automatic if not defined and takes the current portfolio asset symbol (i.e., USDT), otherwise forced to a specific symbol in a fixed manner. The symbol pair of targetAsset/targetMarket defines a target trading pair for the metric.
    }
  }
},
```

> **A route belongs inside `override`.** Writing `route` beside `use`, at the top of the derived metric, is refused at load. Nothing reads it there, whereas inside `override` it reaches the simple metric underneath and does what you meant - naming the vault, account type or contract the reading comes from.

As mentioned above, `"override": {...}` structure allows users to modify/override parameters of simple metrics, thus enabling them to have multiple metrics based on various configuration of simple metrics. Simple metrics without any parameter (i.e., `bestBid` in `marketSummary` group has only value of `true`) does not require any customization, except target asset and market (optional) described below. 

[Platform metrics](025-platform-metrics.md) are valid `use` targets as well, so a platform metric already declared can be copied here with one of its parameters changed. Note that the venue of a platform metric is not overridable this way: pin the venue where the platform metric itself is declared, and declare a second platform metric if you need a second venue.

## Target Asset and Market Customization
Simple and derived metrics, if target asset and market are not customized, take automatically the symbol of current asset in competition round and market of portfolio (i.e., USDT market). If specified as in the example above (where the metric is forced to gather data from ETH/BTC market), users can then check out a specific asset and market, thus enabling them to design more complex strategies.  


These optional parameters, meaning  `"targetAsset" ` and   `"targetMarket"` can be used in the following metric or metric groups, when defining a derived metric:
- `balance.avgBuyPrice` metric
- `balance.available`, `balance.held`, `balance.total` and their converted forms, which take only `"targetAsset"`: pinned, they read that asset in every scope, also in the asset scope, where another asset is walked
- All metrics in `ordersSideCurrent`, `ordersSideCross`, `ordersSideBuy`, and `ordersSideSell` groups   
- All metrics in `depthSideCurrent`, `depthSideCross`, `depthSideBuy`, `depthSideSell` groups
- All metrics in `tradesSideCurrent`, `tradesSideCross`, `tradesSideBuy`, `tradesSideSell` groups
- Metrics of `exchange.volumeOfCompetingAssets`, `exchange.volumeOfFeasibleAssets`, `exchange.volumeOfFeasibleAssets`, `exchange.volumeOfSelectedAssets`, `exchange.volumeOfUnselectedAssets` take only `"targetMarket"` parameter in consideration.

## Target Vault
A simple or derived metric reads from the strategy's default vault. To read it from another vault of the profile, pin it to that vault's alias from the [`vaults` block](../200-beyond-spot/010-vaults-and-account-types.md#declaring-vaults--the-vaults-block). There are two spellings of the same pin, `targetVault` and `vault` inside `route`, and either goes inside `override`:

```jsonc
"metricsDerived": {
  "polyBestBid": {                        // The best bid of the same asset, read on the vault with alias "poly"
    "use": "marketSummary.bestBid",
    "override": {
      "route": { "vault": "poly" }        // Same as "targetVault": "poly"
    }
  }
},
```

Writing both is accepted when they name the same alias; naming two different vaults is refused when the profile loads. An alias that matches none of the profile's vaults is refused too. The same pin works on a simple metric, written in its own settings (see [Simple Metrics](020-simple-metrics.md#reading-from-another-vault)).

A reading on another vault that names no `targetMarket` quotes in the portfolio asset where that vault has markets in it, and otherwise in the first of the profile's `markets`, in the order written, that the vault quotes in, judged from the markets it listed when the profile loaded. A vault quoting in none of them keeps the portfolio asset. So in a Kalshi profile (portfolio asset USD) whose `markets` also list `USDC`, a reading pinned to a Polymarket vault reads the outcome's USDC market without naming it. A `targetMarket` written is used as written, and has to be one of the profile's `markets`. The asset is read by the same name on the other vault, as no symbol matching across vaults is applied: pin `targetAsset` to the other venue's spelling where it differs.

