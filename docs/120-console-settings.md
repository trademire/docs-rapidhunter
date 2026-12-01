# Console Settings

This block controls how chatty Rapid Hunter is while it runs. The two main knobs are `level` (a global verbosity dial) and the per-column toggles in `columnsSimple` (what shows up in each per-asset row). Custom columns can also be added to surface specific metric values for debugging.

All operations happening during the round, as well as global view of competetition is reported to console (if enabled). The structure below allows users to customize the console settings in a way that a better debugging and analysis can be performed. Users can monitor evolution of competition for assets, and check out the related metrics, order distributions, actions, states, and so on.

```jsonc
"console": {                // Main structure for console settings
  "level": "competing",     // Level of details for all assets, showing only details of assets that are currently competing. Other options are 1) "none" for showing nothing 2) "basic" just simple info of all assets, 3) "orderChange" for detailed info when order change happens, 4) "competing" when competition takes place independent than order change or not, 5) "detailed" for all details in a debbugging fashion. In general it is good to keep the level as minimum as possible, for sake of clarity in console messages.
  "levelByAssets": {        // Level of details for specific assets
    "XRP": "detailed"       // Show always operations of "XRP" asset in details
  },
  "measurementVisibility": "none", // Do not show ("none") any details of measurements used for calculation of temporal metrics, in terms of bins and windows. For showing simple information, use "basic". For very detailed information, use "detailed". This is helpful for debugging and tracking the measurements.   
  "measurementMetricGroup": "all",  // In case measurements are displayed, show "all" related metric groups. Otherwise, for specific display of measurements, one can use a array format such as ["lastPrice10Mins", "group2", "group3"]
  "columnsSimple": {        // Simple columns of console table shown during competition, which can be customized depending. These columns can be displayed (true) or hidden (false)
    "market": true,         // market 
    "type": true,           // Asset competition type (and tag name if any)
    "score": true,          // Score
    "buyStatus": true,      // Last buy state and action (if any)
    "sellStatus": true,     // Last sell state and action (if any)
    "buyBudget": false,     // Current and target buy budget
    "sellBudget": false,    // Current and target sell budget
    "keepBudget": false,    // Current and target keep budget
    "dustBudget": false,    // Dust budget
    "sumBudget": true,      // Sum budget
    "partition": false,     // Partitioning information (price, volume, spread)
    "listing": false,       // Number of days since its listing
    "duration": true,       // Duration of competition for target asset
    "requests": false,      // Number of exchange requests performed
    "rate": false,          // Rate of competition
    "age": false            // Age of competition (i.e., 2 seconds ago)
  },
  "columnsCustom": {                      // In addition to simple columns, users can also display custom columns based on metrics and limits, for debugging and analysis purposes
    "testKolonu": {                       // Arbitrarily create a custom column named as "testKolonu" 
      "enabled": true,                    // Enable (true) displaying this column, otherwise (false) hidden
      "use": "marketSummary.bestBid",     // Display value of "marketSummary.bestBid" metric
      "lazy": true,                       // Lazy mode, which does not explicitly perform computations (nor sending requests) but instead show the value if such a metric is computed earlier during the competition. If not lazy, necessary computations/requests might be incurred
      "precision": 8,                     // Precision after decimal point
      "rounding": false,                  // Enable (true) or disable (false) rounding
      "beautify": false                   // Beautify (true) or keep as it is (false). It can be usedul to display large numbers
    }
  }
}
```

Only `use` is required in a custom column - it names what the column shows. Leave the rest out and the column is displayed, computed along with everything else, at automatic precision, rounded, as a plain number.

Set `level: "detailed"` while debugging, then dial back to `"competing"` or `"basic"` for production. The FAQ has [tips on what each level shows](145-faq.md#where-do-i-see-errors).

