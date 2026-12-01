# Reporting

Reporting ships metric values out of Rapid Hunter to the platform, where they can be plotted, alerted on, or fed into downstream analysis. A metric is only reportable if it was actually computed during the round; nothing here forces extra measurement work that the strategy did not already do (unless you opt into eager mode).

Periodic reporting of metrics to the platform can be defined in the structure below. Note that for a metric to be reportable, it should be available/measured/calculated earlier according to strategy logic defined earlier, otherwise no reporting.

```jsonc
"reporting": {
  "enabled": true,    // Enable (true) or disable (false) reporting of metrics
  "mode": "lazy",     // Reporting mode of "lazy" or "eager". Lazy mode metrics are reported if calculated earlier during state tree computations, whereas eager mode reporting explicitly calculates metrics in competing/selected assets or non-selected assets subject to radar hours.
  "onlySpecificAssets": true, // Report only values of specific assets with metrics declared below (true), otherwise (false) report all eligible assets given the operating mode + always force reporting of specific assets
  "metrics": {        // Map of all reportable metrics with "name": true/false format, where false means no reporting
    "marketSummary.lastPrice": false, // Reporting of simple metric "marketSummary.lastPrice" is defined but no reporting
    "rushWildLimit": true,  // Report "rushWildLimit" from functional metrics, whenever there is a measurement on a given asset
    "lastPrice10Mins.x1": true  // Report "lastPrice10Mins.x1" from temporal metrics, whenever there is a measurement on a given asset
  },
  "specificAssets": { // Map of assets that we explicitly like to calculate and report to the platform
    "BTC": true,    // Enable metric reporting of "BTC" asset for the metrics defined above
    "ETH": false    // Define metric reporting of "ETH" but not activated (false)
  }
}
```

The `metrics` map may be left out of a declared `reporting` block; nothing is reported then, which is what an empty map already said.

**Lazy vs eager.** In `lazy` mode (default), only metrics that the state machine actually evaluated during the round get reported — zero extra cost. In `eager` mode, listed metrics are recomputed even if the state machine never read them. Use eager when you want continuous time series for plotting; use lazy when you only care about decisions the strategy actually made.

