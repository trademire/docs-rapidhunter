# Assets and Budget

> Learning by example? [Getting Started](012-getting-started.md) walks through a complete profile that uses these fields.

This section covers two related decisions: **which assets** the strategy considers, and **how much** of your portfolio it is allowed to commit to each one. Asset selection happens in layers (forbidden → fixed/dynamic → partitions); budget is then allocated with a cascade (default → volume partitions → tags → specific assets).

## Forbidden Assets
```jsonc
"forbidden": {
  "newListingDays": 1.2, // Assets listed within 1.2 days are considered newlisted, therefore no competition would take place
  "assetsSpecific": {    // Map of specific assets (and their related markets) that are forbidden to compete
    "BTC": "buy",        // Forbids competition in buy side for BTC (i.e., BTC/USDT, BTC/ETH, BTC/DOGE, etc) 
    "ETH_B": "both",     // Forbids competition in both sides (buy and sell) for ETH_B asset
    "XRP_S": "both"      // ..
  },
  "assetsPostfix": {    // Specifices which assets matching the postfix are forbidden to compete
    "3L": "sell",       // Assets those names ending with "3L" are forbidden to compete in sell side
    "3S": "both",       // Assets those names ending with "3S" are forbidden to compete in both sides
    "4L": "both",       // ...
    "4S": "both"        // ...
  }
},
```

## Fixed Assets
```jsonc
"fixed": {
  "enabled": false,       // Enables (`true`) or disables (`false`) competition in fixed assets
  "duplex": true,         // If enabled (`true`) an asset can be competed both in buy and sell side at the same side, otherwise (`false`) only single side at a time
  "onlyPartition": false, // Enable competition in fixed assets, only if these assets are in the selected partitions
  "onlyDynamic": false,   // Enable competition in fixed assets, only if these assets are also passing dynamic selection filters of price, volume, and spread
  "outsideAssets": "manage", // What happens to held assets outside this list: "manage" (default), "ignore" or "cancelOrders" - see below
  "assetsSpecific": [     // It includes array of fixed assets to be competed 
    "BTC"                 // Competition to buy and/or sell of BTC is allowed in BTC/USDT market (as USDT is the portfolio asset), if market exists
  ],
  "assetsPrefixInterval": [ // For available list of assets in a target exchange, it allows alphabetic filter to be applied to select fixed markets
    "A",                  // Start alphabetically from assets those their first letter being A (i.e., A/USDT, B/USDT, ...)
    "C"                   // End alphabetically by assets those their first letter being C (i.e., ,... B/USDT, C/USDT)
  ],
  "tags": {               // It allows users to assign tags to a specific set of assets
    "special": [          // Define a tag arbitrarily called "special"
      "KCS"               // Asset with symbol "KCS" is tagged as "special"
    ]
  }  
},
```

### Asset names

An asset name may hold letters, digits, underscores, dashes and dots, so an asset can be written as the venue spells it, such as the Kalshi outcome `KXBTCD-26JAN3017-T105000-YES`. This holds wherever a profile names an asset: `fixed.assetsSpecific`, the members of a tag, the keys of `forbidden.assetsSpecific` and of `budget.byAssetsSpecific`, and the asset lists of [error handling](110-error-handling.md). Names you choose yourself, for metrics, limits, states, actions and tags, keep to letters, digits and underscores, since a dash in an expression is a subtraction.

### Assets outside the list

The account behind a vault can hold assets the strategy was never given: assets bought by hand, assets removed from the list, leftovers of an earlier strategy. By default the strategy manages them like its own: its sell side runs on every asset the account holds, and a state that routes to "cancel all" cancels open orders on an asset whoever placed them. `outsideAssets` changes that for a strategy that trades only the assets it names.

| `outsideAssets` | A held asset outside the list | Its open orders | Counted in the `portfolio` base |
| --- | --- | --- | --- |
| `"manage"` (default) | May be sold, like a listed asset | May be cancelled by the state machine | Yes |
| `"ignore"` | Never touched | Left alone, also those opened before the asset was removed | No |
| `"cancelOrders"` | Not traded | Cancelled once, directly, without the state machine | No |

- "In the list" means `assetsSpecific` or `assetsPrefixInterval`. A listed asset that is forbidden to buy stays in the list.
- An asset outside the list under `"ignore"` or `"cancelOrders"` is not measured, does not ask for platform readings and is shown as `outside` in the console.
- The key needs `dynamic.enabled: false`. An asset found by discovery can drop out of the filters after a buy and still has to be sold, so the profile is refused when the key asks for `"ignore"` or `"cancelOrders"` with discovery on.
- Adding an asset you already hold hands the whole holding to the strategy, priced at the account's average buy price.

## Dynamic Assets
```jsonc
"dynamic": {
  "enabled": false,     // Enables (`true`) or disables (`false`) competition in dynamically filtered assets
  "duplex": true,      // If enabled (`true`) a dynamic asset can be competed both in buy and sell side at the same round, otherwise (`false`) only single side at a time
  "priceMin": 1e-8,    // Minimum price criterion should be: 1e-8 (meaning 0.00000001), AND
  "priceMax": "+",     // Maximum price criterion should be with no limites, AND
  "volumeMin": 0,      // Minimum volume criterion should 0.0
  "volumeMax": "+",    // Maximum volume criterion should be unlimited, AND
  "spreadMin": 1e-8,   // Minimum simple spread should be 0.00000001%, AND
  "spreadMax": "+",    // Maximum simple spread should be unlimited.
  "maxAssets": "+"     // Most found assets competing for buys at once: a positive integer, or "+" for no cap - see below
},
```

**All six bounds are required once `enabled` is `true`.** Discovery picks assets by price, volume and spread, so a profile that switches it on without saying what range it wants is refused rather than given a range of someone else's choosing. Use `"+"` for "no upper bound" where you genuinely want everything above the floor. Leave `dynamic` out altogether, or set `enabled` to `false`, and the bounds are not asked for.

### Capping found assets

With a budget per asset, discovery that finds forty assets can put forty budgets to work. `maxAssets` caps how many found assets compete for buys at the same time.

- A positive integer is the cap. `"+"`, or leaving the key out, means no cap.
- A found asset that holds a balance or has open buy orders keeps its place first, then an asset that already had a place keeps it while it passes the filters. Free places go to the assets with the highest volume. Places do not move as volumes shift, so orders are not cancelled and placed again.
- An asset beyond the cap gets no buy, but a balance it already holds is still sold.
- Picked assets (`fixed.enabled` with a list) never take a place and are never capped.
- On the tuning page, the plan's asset limit sets this cap for a strategy that finds its assets.

### Picked assets, traded while liquid

`fixed.onlyDynamic: true` with `dynamic.enabled: false` trades the listed assets only while they pass the six bounds above. A listed asset that drops out of them gets no buy until it passes again, and what it already holds is still sold. The tuning page calls this "Assets I pick, while liquid".

### Cascade Partitioning
**Partition By Price**
```jsonc
"partitionByPrice": {
  "enabled": false,  // Enable assets partitioning by price (`true`) otherwise  (`false`) closed
  "pieces": 5,       // Divide all assets into 5 partitions (in ascending order of price) with equal number of members
  "select": [        // In these partitions, select assets of specified pieces/partitions.
    3,               // 3. piece/partition
    2                // ...
  ]
},
```

**Partition By Volume**
```jsonc
"partitionByVolume": {
  "enabled": false,    // Enable assets partitioning by volume (`true`) otherwise  (`false`) closed
  "pieces": 5,         // Having partitioned by price earlier (otherwise all assets in a single piece), further divide all given assets into 5 partitions (in ascending order of volume) with equal number of members
  "select": [           // In these partitions, select assets of specified pieces/partitions. The piece 0 is a special/extra piece representing assets with 0 or unknown volume.
    0,                  // Select assets with no volume
    2,                  // 2. piece/partition selected
    3,                  // ...
  ]
},
```

**Partition By Spread**
```jsonc
"partitionBySpread": {
  "enabled": false,    // Enable assets partitioning by simple spread (`true`) otherwise  (`false`) closed
  "pieces": 2,         // Having partitioned by price and volume earlier (otherwise all assets in a single piece), further divide all given assets into 5 partitions (in ascending order of simple spread) with equal number of members.
  "select": [          // In these partitions, select assets of specified pieces/partitions. Values run from 1 to "pieces"; unlike volume, spread has no piece 0.
    1,                 // 1. piece/partition selected
    2                  // ...
  ]
},
```

### What selection means when you band nothing

Selection is the candidate list the buy budget competes over. Banding narrows it; it does not create it. **Declare no `partitionBy*` block, or leave them all disabled, and every tradable asset is selected** — which is what you want from a profile that does not filter by price, volume or spread. Only assets that cannot be traded at all are left out: delisted, no market, forbidden to buy, or carrying no price yet.

`pieces: 1` is a legitimate setting, not a way of writing "off":

- On **price** and **spread**, one piece means one band holding everything, so `select: [1]` keeps every asset that passed those basic checks.
- On **volume**, one piece is a cheap two-way filter, because piece 0 still exists: `select: [1]` keeps assets that report a volume, `select: [0]` keeps only those that do not, and `select: [0, 1]` keeps both. No sorting is done, so it costs nothing on a wide asset list.

An asset's band is worked out fresh every round, so one that loses its volume moves to piece 0 and leaves the candidate list if you did not select 0 — it is not held in the band it happened to occupy earlier.

## Budget

Budget allocation follows a **precedence cascade**. For any given asset, Rapid Hunter walks the layers from least to most specific, and the most specific match wins:

```
default → byVolumePartitions → byTags → byAssetsSpecific
```

- **`default`** applies to everything that does not match a more specific entry.
- **`byVolumePartitions`** overrides for assets in the listed volume partition.
- **`byTags`** overrides for assets carrying the named tag.
- **`byAssetsSpecific`** overrides for individual asset symbols.

So an asset that is tagged `premium` *and* matches volume partition `4` *and* appears in `byAssetsSpecific` will get the `byAssetsSpecific` budget; the other rules do not apply to it. Each cascade level can override `compete`, `max`, `tolerance`, and `keep` independently, and **a key you leave out keeps the value from `default`** - so changing one figure does not mean restating the other three. See the [budget cascade concept diagram](008-core-concepts.md#budget-cascade) for a visual.

```jsonc
"budget": {
  "portfolio":  "100%",       // The most any one asset may use, as an absolute value (such as `100` USDT) or a share of the portfolio (such as `"100%"`)
  "dust": 1,                  // Defines value of dust amount as 1 USDT, thus any asset with value below this threshold is considered non existent. 
  "default": {                // Default consumable budget per asset (provided that there is enough budget in the vault, and no further restriction specified later on)   
      "compete": "5%",        // Consume up to 5% of portfolio while computing in buy and sell
      "max": 200,             // If compete amount is given as percentage, this parameter sets an upper bound in terms of absolute portfolio value in USDT. For no upper bound, use `"+"`.
      "tolerance": "1%",      // Compete budget in an asset can be overridden in the states logic depending on the situation, up to a tolerance value defined here, either in percentage or absolute value of USDT.
      "keep": 0               // Defines how much of a given asset can be kept without competition nor ordering, either in absolute value or percentage form (such as "10%").
  },
  "byVolumePartitions": {     // Allocates budget by volume partitions
    "4": {                    // Piece/partition number 4 specifications
      "compete": 50,          // Allocate up to 50 USDT for buy and sell in total
      "max": "+",             // No maximum limit
      "tolerance": 0.0,       // No tolerance for exceeding the budget
      "keep":  10.0           // Keep 10 USDT of the asset on the side, without any competition
    },
    "2": {                    // ..
      "compete": 5,           // ..
      "max": "+", 
      "tolerance": 0.0,
      "keep":  0.0 
    },
    "3": {
      "compete": 10,          // ..
      "max": "+", 
      "tolerance": 0.0,
      "keep":  0.0 
    }
  },
   "byTags": {                 // Allocates budget by specific tagged assets (overrides settings of budget by volume partitions, if overlaps)  
    "special": {               // Define allocation for "special" tag
      "compete": 100,          
      "max": "+",             
      "tolerance": 0.0,       
      "keep":  500.0          
    }
  }, 
  "byAssetsSpecific": {       // Allocates budget by specific assets (overrides settings of budget by volume partitions and tags, if overlaps)
    "XRP": {                  // Define allocation for "XRP" asset
      "compete": 100,          
      "max": "+",             
      "tolerance": 0.0,       
      "keep":  500.0          
    }
  }
},
```

**`portfolio` caps each asset, not the sum.** It is worked out again from the portfolio's value at every sync, and each asset's `compete` is held below it. Assets buy from the same free balance, first come, first served, so several assets together can use more than `portfolio`. To bound the total, size `compete` so that the number of assets times `compete` stays within what you are prepared to commit.

