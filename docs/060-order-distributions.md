# Order Distributions

> Learning by example? [Getting Started](012-getting-started.md) covers a simple limit distribution; the [Momentum Scalper](015-recipes/020-momentum-scalper.md) recipe shows a functional ladder; the [Risk-Managed Grid](015-recipes/040-risk-managed-grid.md) recipe shows a custom grid.

Order distributions are structures that can allow users to define single or multiple orders, in buy or sell sides, in terms of market and limit orders. For a given competition action (detailed in next sections) there is a possibility of using multiple order distributions as final order distribution. The strategy calculates this final grid, and determines whether to create new order(s) or cancel existing one(s), depending on this desired final distribution. 

## Order placement modes

Every limit order distribution declares a `mode` that controls how its computed price is reconciled with the public orderbook. The five modes form a decision rubric:

| Mode | Behaviour | Use when… |
| --- | --- | --- |
| **`soft`** | Sit at the nearest existing price of others; no new price group. If none exists, create a new one. | You want to *follow* the line, not lead it. Patient strategies. |
| **`softer`** | Like `soft`, but if no existing price fits, fall back to the existing worst price (instead of creating a new one). | Very passive accumulators that prefer to wait at the back of the queue. |
| **`hard`** | Beat the nearest other-price by one tick (create a new price group at that tick). | You want to be first in line. Most scalpers and competitive market-makers. |
| **`harder`** | Like `hard`, but if no existing price fits, hold at worst-price-plus-one-tick rather than creating a new group. | Aggressive but quota-aware: do not escalate unnecessarily. |
| **`direct`** | Use the locally computed price verbatim, ignore the orderbook. | The price formula is meaningful on its own (e.g. fixed grid levels). |

In one line: `soft` follows others, `hard` beats others by one tick, `direct` ignores others. The `softer`/`harder` variants only differ in their fallback when the orderbook is too thin to behave normally.

## Simple Market Order Distributions
Simple market order distributions are used to define single market orders, which can be used in both sides of competition.

```jsonc
"ordersMarketSimple": {   // Main structure for simple market order distributions
  "oms01": {              // Define a distribution as "oms01" 
    "budget": 400.0,      // Use budget of 400 USDT, out of allocated budget to target asset (otherwise remaining budget)
    "side": "buy"         // Can be used in buy side
  },
  "oms02": {              // Define a distribution as "oms02" 
    "budget": "50%",      // Use budget of 50%, out of allocated budget to target asset (otherwise remaining budget)
    "side": "both"        // Can be used in both sides
  }
},
```
## Simple Limit Order Distributions
Simple limit order distributions are used to define single limit orders, which can be used in both sides of competition.

```jsonc
"ordersLimitSimple": {      // Main structure for simple limit order distributions
  "ols01": {                // Define a distribution as "ols01"
    "mode": "hard",         // Place orders in "hard" mode (other options are: "soft", "softer", "hard", "harder", "direct"). See the mode rubric above.
    "limits": {             // Specify  limits
      "inherit": true,      // Account for the limits possessed by the action using this order distribution
      "innerExtra": [       // Specify more inner limits to this distribution
        // Empty               
      ],
      "outerExtra": [       // Specify more outer limits to this distribution
        // Empty
      ],
      "skippable": [        // Defines which limits are skippable for computation (when there is no value or not-a-number), otherwise strategy would pause
        // Empty
      ]
    },
    "price": "2.0%",        // Put a price 2% worse than the final/worst of inner limits  but not exceeding the final/worst of outer limits.
    "budget": 4.4,          // Use 4.4 USDT from the allocated budget given to target asset. Percentage values such as "10%" can be also used.
    "side": "both"          // Can be used in both sides of the competition
  }
},
```

In the structure above, `ols01` distribution generates a price `2%` worse than the final/worst of inner limits  but not exceeding the final/worst of outer limits. For example in buy side, if final inner limit is `200` and final outer limit is `50`, the price would be first computed as `200 - 200*0.02 = 196` USDT, then it will be approximated according to the mode specified.

Note that due to API limitations, most exchanges do not provide a complete view of the orderbook, which is why the `softer`/`harder` variants exist — they handle the case where Rapid Hunter cannot see enough of the book to approximate cleanly.

## Functional Limit Order Distributions
Functional limit order distributions are used to define single or multiple limit orders, according to price gap generation and budget distribution functions.

> Worked examples: [Momentum Scalper](015-recipes/020-momentum-scalper.md) (uniform ladder) and [DCA with Budget Scaling](015-recipes/030-dca-with-budget-scaling.md) (quadratic-weighted ladder).

```jsonc
"ordersLimitFunctional": {  // Main structure for functional limit order distributions
  "olf01": {                // Define a distribution as "ofs01"
    "mode": "soft",         // Use "soft" mode for the orders. See the mode rubric above.
    "counts": 5,            // Generate up to 5 orders, if possible
    "side": "both",         // Can be used in both sides of competition (buy/sell)
    "mergeBelowMinimum": true,  // Optional, true when left out. Parts below the market minimum are merged into the part before them
    "budget": "100%",       // Allocate 100% of the budget to this distribution, from allocated budget of target asset
    "limits": {             // Specify  limits
      "inherit": true,      // Use existing limits of competition action (described in next sections) calling this distribution
      "innerExtra": [       // Specify more inner limits to this distribution
                            // ...               
      ],
      "outerExtra": [       // Specify more extra limits to this distribution
                            // ...
      ],
      "skippable": [        // Defines which limits are skippable for computation (when there is no value or not-a-number), otherwise strategy would pause
        // Empty
      ]
    },
    "variable": "x",              // Use variable "x" for generation functions of price and budget (i.e., x = 1, 2, 3, 4, 5). Any name works as long as it is not a metric name and does not contain "_X", which is reserved
    "price": {                    // Define price gap behaviour between orders
      "gapFunction": "1.0 * x",   // Starting from the final inner limit, place orders with the following gap function. In each iteration (x = 1 for first order, x = 2 for second order, ...) it worsens the price (decrease in buy side, increase in sell side), measured from the previous order's price, so gaps compound
      "unit": "%"                 // Gaps are specified in percentage of the previous order's price (namely "%") otherwise (namely "val") absolute values in terms of portfolio asset USDT is considered. Absolute value should be avoided especially when competing in all assets of the exchange as USDT might lead to unexpected price offers. For fixed assets, however, it could be helpful.
    },
    "budgetDistribution": {       // Define budget distribution behaviour among orders
      "enabled": false,           // Not enabled (false) thus uniformly distributing budget across orders. Otherwise (false) customize the budget according to specifications here.
      "normalize":	true,         // If true, it normalizes summation of all values generated by "distFunction" below to 100% of the budget and compute the actual budget of each of them accordingly.
      "distFunction": "1.0 * x",  // Defines budget distribution function, with each iteration (x = 1 for first order, x = 2 for second order, ...) computing budget of the order 
      "unit": "%"                 // "%", "val", or "asset". It defines unit of value generated by distribution function in percentage (namely "%"), absolute values of portfolio asset (namely "val"), absolute value in terms of competing asset quantity (namely "asset") could be used. Note that "asset" should be carefully considered when competing in multiple assets, due to lack of generalization.
    }
  }
},
```
**Parts too small for the market are merged.** When sharing the budget out over `counts` would leave a part below the market's minimum order - its minimum total or minimum size, after fees and rounding - that part is folded into the one before it, so a small budget places fewer, bigger orders rather than none. The console says how many parts became how many orders. Merging applies when the budget is shared out evenly or normalized; write `"mergeBelowMinimum": false` to keep every part as declared, even when some of them cannot be placed. Custom limit order distributions below behave the same way.

**Short money is shared over the whole ladder.** When the money left is below what the parts ask for, every part is first scaled down to it together, so the shallow parts do not take it all and leave the deep ones with nothing; merging then works on the scaled parts. If even one merged order stays under the minimum, the console says the money left is below the market minimum, and the platform keeps a "Cash below market minimum" warning with the strategy's issues. A functional distribution also spends only what each part's order costs once its size is rounded down to the market's lot, and adds the rest to the next part.

## Custom Limit Order Distributions
Custom limit order distributions are used to define single or multiple limit orders, according to manually defined price gaps as well as manually defined budgets.

> Worked example: [Risk-Managed Grid](015-recipes/040-risk-managed-grid.md) uses a 4-level custom grid with hand-tuned gaps and budget weights.

```jsonc
"ordersLimitCustom": {  // Main structure for custom limit order distributions
  "olc01": {            // Define a distribution as "olc01"
    "mode": "soft",     // Use "soft" mode for the orders. See the mode rubric above.
    "counts": 5,        // Generate up to 5 orders, if possible
    "side": "both",     // Can be used in both sides of competition (buy/sell)
    "mergeBelowMinimum": true,  // Optional, true when left out. Parts below the market minimum are merged into the part before them
    "budget": "100%",   // Allocate 100% of the budget to this distribution, from allocated budget of target asset
    "limits": {         // Specify  limits
      "inherit": true,  // Use existing limits of competition action (described in next sections) calling this distribution
      "innerExtra": [   // Specify more inner limits to this distribution
                        // ...
      ],
      "outerExtra": [   // Specify more outer limits to this distribution
                        // ...
      ],
      "skippable": [    // Defines which limits are skippable for computation (when there is no value or not-a-number), otherwise strategy would pause
        // Empty
      ]
    },
    "price": {          // Define price gap behaviour between orders
      "gaps": [         // Defines custom gap values in terms of percentage. The first gap is taken from the final inner limit and each next one from the previous order's price, so gaps compound. In cases of multiple orders but single gap definition, this gap is applied to all order prices.
        10.0            // Worsen 10% each time an order is computed
      ],
      "unit": "%"       // Gaps are specified in percentage of the previous order's price (namely "%") otherwise (namely "val") absolute values in terms of portfolio asset USDT is considered. Absolute value should be avoided especially when competing in all assets of the exchange as USDT might lead to unexpected price offers. For fixed assets, however, it could be helpful.
    },
    "budgetDistribution": {  // Define budget distribution behaviour among orders
      "enabled": false,     // Not enabled (false) thus uniformly distributing budget across orders. Otherwise (false) customize the budget according to specifications here.
      "normalize":	true,   // If true, it normalizes all values specified in "vals" to 100% of the budget and compute the actual budget of them accordingly.
      "vals": [             // Defines budget values (to be normalized or not, in different units). If single value is specified but not 5, it is then assumed for all orders.
        2, 7, 3, 4, 6       // Assign 2, 7, 3, 4, 6 to budget distribution of five orders.
      ],
      "unit": "%"         // "%", "val", or "asset". It defines unit of value generated by distribution function in percentage (namely "%"), absolute values of portfolio asset (namely "val"), absolute value in terms of competing asset quantity (namely "asset") could be used. Note that "asset" should be carefully considered when competing in multiple assets, due to lack of generalization. 
    }
  }
},
```

> **Going further.** An order distribution can be routed to a non-spot account type with `route` (e.g. a margin or futures bucket), and futures orders may set `reduceOnly`. For futures, though, you usually declare a **position target** and let the strategy emit the orders - see [Futures and Perpetuals](200-beyond-spot/040-futures-and-perpetuals.md) and the [Beyond Spot overview](200-beyond-spot/README.md).

## Distributions that route differently

Orders placed on one side of a market keep the route of the first distribution that reaches it. So two distributions of one competition action that target the same market but route differently (another account type or vault, or one `reduceOnly` and the other not) are refused at load when they name the same side, as one of them would be ignored.

Two such distributions on opposite sides, such as a buy grid that opens a futures position and a reduce-only sell grid that closes it, load when the action is reached only from the contract scope's `long`, `short` and `flat` states, which place each distribution on the side its `side` names. They are refused when an asset-scope begin state (buy, sell, forbidden, or a tag's) leads to the action, since the asset scope places every distribution on both sides. See [Futures and Perpetuals](200-beyond-spot/040-futures-and-perpetuals.md#manual-order-control-optional).

