# Error Handling

An error from the exchange, or from the strategy's own computation, can either pause the whole strategy or be absorbed and retried. The `errorHandling` block decides which: catch specific errors, retry after a delay, or only escalate when a share of assets are failing at once.

**Leave the block out and you get a tolerant policy, not a strict one.** A profile with no `errorHandling` behaves as though it had declared this:

- every error is caught, rather than stopping the strategy on the first one
- the round pauses only once **20&percnt;** of the competed assets are failing
- an error whose text mentions **maintenance** waits **60 seconds** on the asset it happened to, then tries again

That last rule exists because a venue in maintenance raises no error code of its own, so its own wording is the only thing that identifies it. Declare an `errorHandling` block and none of the above applies - what you write replaces it entirely, including the maintenance rule, which you have to restate if you still want it.

The structure below specifies what kind of errors can be handled under which conditions, and whether to pause or to postpone competition to a defined later time.


```jsonc
"errorHandling": {              // Main structure for error handling
  "roundPauseThreshold": "20%", // If errors occur for 20% of competed assets within a given round, pause immediately. This is a global threshold to avoid situations where exchange is constantly having technical issues (i.e., maintenance, systematic errors, internal server errors, complete shutdown)
  "always": {                   // Structure for always handling any kind of error, independent than its error message
    "enabled": true,            // Enable this feature (true), otherwise (`false`) disabled
    "assets": "all",            // It should apply to all assets, otherwise specific assets in an array can be given i.e., ["EJD", "MEH", "SEL", "OZG"]
    "endpointOnly": true,       // Handle only endpoint/exchange errors (true), otherwise (false) it handles endpoint plus strategy related errors
    "skipAndScheduleSecs": 60,  // If an error is catched/handled, then skip and try target asset again in 60 seconds
  },
  "specific": {                   // Structure for handling specific errors based on their error message content
    "maintenance": {              // Name this handling arbitrarily as "maintenance"
      "enabled": true,            // Enable this handler
      "assets": "all",            // It should apply to all assets, otherwise specific assets in an array can be given i.e., ["EJD", "MEH", "SEL", "OZG"]
      "endpointOnly": true,       // Handle only endpoint/exchange errors (true), otherwise (false) it handles endpoint plus strategy related errors
      "catches": ["maintenance"], // If there is a case-sensitive text of "maintenance" in error message, then it can handle the error. For multiplhe phrases spread across in a message, use an array such as ["phrase1", "phrase2"]
      "skipAndScheduleSecs": 60  // If an error is catched/handled, then skip and try target asset again in 60 seconds
    }
  }
}
```

The `always` block may be left out of a declared `errorHandling`, and its absence reads the same as writing it empty: **the catch-all is off**, so any error no `specific` handler matches pauses the strategy. That is the safe direction, not a shortcut - if you want a catch-all, write one. The `specific` handlers run first (highest priority); `always` is the catch-all fallback. `roundPauseThreshold` is the global circuit breaker that overrides everything else when a large fraction of assets fails in the same round. The [Risk-Managed Grid](015-recipes/040-risk-managed-grid.md) recipe shows this pattern in practice.

When several rules catch an error, the asset waits for the longest of their delays, and a delay never shortens a later time the asset was already given. The console names the rule that caught the error and says when the asset is tried again. Whatever the rules decide, an order the venue refused, or one that failed on the way, is also reported as a warning the platform keeps with the strategy's issues. The same failure again is reported at a falling pace - a minute apart at first, at most an hour.

When the venue refuses a buy for insufficient funds, the vault's free cash is taken as zero until its balances are read again, so no further buy is sent on figures the venue has just contradicted.

A write that moves money, such as a new order, a transfer between accounts, a margin loan or its repayment, a change of a position's margin, or a move into or out of earn, is not sent again while the venue may have acted on it. When its answer is lost on the way, to a timeout, a dropped connection, an empty answer or a gateway error page, it fails with its outcome unknown, and the error names the reading that settles it: the open orders and trades for an order, the balances of both accounts for a transfer, the margin loans for a loan, the position for its margin, the earn holdings for an earn move. A fault the venue reports of its own, an internal error or a timeout, leaves the outcome unknown the same way. It is sent again only when the request never reached the venue, or when the venue's answer shows it turned the request away untouched: a rate limit, a stale timestamp or nonce, a venue too busy or down for maintenance, or an expired session. Readings, cancels and settings such as leverage are tried again as before, and a chain transaction is broadcast once and never sent again.

