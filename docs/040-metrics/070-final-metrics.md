# Final Metrics
Final metrics allow combining previously defined constant, simple, platform, derived, functional, temporal, and alternative metrics into a single equation to create a new metric. An example structure is as follows:

```jsonc
  "metricsFinal": { 
    "indicator1": "min(lastPrice10Mins.mx, lastPriceApprox)",  // Arbitrarily define a final metric called "indicator1", and use two earlier defined metrics in its expression, resulting of minimum value of these two metrics
  },
```

