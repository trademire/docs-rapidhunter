# Alternative Metrics
Alternative metrics allow users to assign alternative values/metrics to a target metric, in situations where the value of target metric is not available or undefined. This way, smooth operations of strategy in the absence of original value could be achieved, and whenever the value of target metric is available, it is then used.

```jsonc
"metricsAlternative": {
  "lastPriceApprox": {                // Arbitrarily define an alternative metric named as "lastPriceApprox"
    "use": "marketSummary.lastPrice", // Use "marketSummary.lastPrice" as main metric
    "options": [                      // Options in the absence of value of main metric
      "marketSummary.bestBid",       // Alternatively "marketSummary.bestBid" can be used
      "marketSummary.bestAsk"        // Alternatively "marketSummary.bestAsk" can be used
    ],
    "type": "first",                  // Pick first available value of metrics from "options" according to ordering. For the moment, there is only "first" type.
    "freshnessSecs": "+"              // When alternative value is active (meaning no value for the main metric), how often that value should be refreshed in terms of seconds? For no refresh use "+".
  }
},
```

