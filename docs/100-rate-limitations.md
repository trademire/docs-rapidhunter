# Rate Limitations

Rate limits are a *speed governor* per asset. They cap how many times the strategy can compete on a given asset per second, minute, hour, and day. The strictest of the four values wins.

**Leave the block out and a limit still applies**: sixty competitions a minute per asset, with the second, hour and day windows unbounded. That is a brake against a runaway profile rather than a tuned figure, so a strategy meant to act faster than once a second per asset has to say so. Declaring the block replaces all four windows with what you write.

Without any rate limitation, the strategy performs operations at the maximum speed allowed by the exchange request limitations, provided that local processing in the strategy is not a limiting factor. However, users might find it useful to customize the speed of competition per asset basis, especially for the strategy configurations where not-too-much changes is intentionally needed. When enabled, the strategy aims to achieve rate limitations given below per asset basis. In case of very fast rounds, these assets are scheduled to following rounds to meet the target speeds. 

```jsonc
"rateLimitations": {  // Main structure for rate limitations
    "sec": 0.01,    // Try to compete 0.01 times per second for target asset, AND
    "min": 6,       // Try to compete 6 times per minute for target asset, AND
    "hour": "+",    // Try to compete unlimited times per hour for target asset, AND
    "day": "+"      // Try to compete unlimited times per day for target asset.
  }
},
```

The same governor holds back the non-asset scopes. A contract, holding, address, pool, trade pair or account-type entry is a scanned thing in its own right, so the caps above space out how often each one is walked — which is what turns an event-shaped action such as a swap into a cadence.

The same pace also spaces out a round that had nothing to do. When no asset was competed - an empty vault, or every asset skipped - the next round waits as long as one competition takes at these caps, rather than starting again at once. Fake mode (`fakeMode`) follows the same pace.

> Not the same as [`radarHours`](020-portfolio-and-activation.md). `rateLimitations` caps competition *speed*; `radarHours` controls how long temporal metric *measurements* persist after an asset stops being competed. See the [FAQ](145-faq.md#how-is-radarhours-different-from-ratelimitations).

