# States and Start

> Learning by example? [Getting Started](012-getting-started.md) walks through a complete profile that defines a two-state machine and the initial states.

> **Required once either side is switched on.** A profile that sets `useBuySide` or `useSellSide` must declare `states`, because a side that is switched on has nowhere to begin without a state machine and would otherwise walk from nothing. Leave both sides off and `states` may be omitted.

States concept is a very essential part of strategy design, allowing users to define their own finite state machines on target assets, thus giving possibility to have unlimited type of strategies in high speed, without any programming knowledge. In a given round during the strategy run, all assets of interest in the exchange are scanned and their states should be determined (first in sell side then in buy side) prior to taking an action. In a given round for a specific asset, the strategy starts from initial/begin state (described below) and check out the conditions, and depending on the result of the condition (true, false, unknown) next state can be checked or an action can be taken. This logic is totally up to user to design. The structure is given as follows:

```jsonc
"states": {
  "wild": {                                       // Arbitrarily define a state named as "wild"
    "check": "potentialGainPercentage >= 10.0",   // Check whether the value of "potentialGainPercentage" for current asset is exceeding (or equal to) the value of 10.0
    "onTrue": "competeWild",                      // If check result is true, execute "competeWild" action
    "onFalse": "conditional",                     // If check result is false, go to "conditional" state
    "onUnknown": "misc.pause"                     // If check result is unknown, perform "misc.pause" action thus stopping the strategy
  },
  "conditional": {                                // Arbitrarily define a state named as "conditional"
    "check": "potentialGainPercentage >= 1.0",    // ...
    "onTrue": "misc.pause",                       // ...
    "onFalse": "rush",                            // ...
    "onUnknown": "misc.pause"                     // ...
  },
  "rush": {                                     // Arbitrarily define a state named as "rush"
    "check": "orderLossValue <= orderLossTarget && tradesSideCross.last_durationHours <= 100.0",
    "onTrue": "misc.pause",                     // ...
    "onFalse": "misc.pause",                    // ...
    "onUnknown": "misc.pause"                   // ...
  }
},
```

### A tiny worked example

Imagine an asset where `potentialGainPercentage` evaluates to `5.0` (between the two thresholds). Tracing the round:

1. Start at `wild`. Check `5.0 >= 10.0` → `false`. Route via `onFalse` to `conditional`.
2. At `conditional`, check `5.0 >= 1.0` → `true`. Route via `onTrue` to `misc.pause`.
3. The strategy pauses for this asset.

If `potentialGainPercentage` had no value at all (e.g. a metric not yet ready), the first check would be `unknown`, and the asset would route immediately to `misc.pause` from the `wild` state — never reaching `conditional`.

This "fall through" pattern — each state's `onFalse` chains to a narrower check — is how you express "try the most aggressive case first, then progressively softer cases."

### Sharing a state between branches

Several branches may lead to the same state, whether they leave one state or several. A step every route passes through - a venue count, a market regime - is then written once and shared, rather than copied under each branch. This buy side reaches its venue check by three routes:

```jsonc
"states": {
  "guardLoss": {                                  // The buy side starts here
    "check": "openGainPct <= stopLossPct",
    "onTrue": "ordersSideCurrent.cancel_all",
    "onFalse": "gateRegimeOn",                    // Both outcomes go on to the same state
    "onUnknown": "gateRegimeOn"
  },
  "gateRegimeOn": {
    "check": "regimeGate >= 1",                   // Is the market regime filter switched on?
    "onTrue": "gateRegimeTrend",
    "onFalse": "gateVenues",                      // Off: straight to the venue check
    "onUnknown": "gateVenues"
  },
  "gateRegimeTrend": {
    "check": "btcSpreadPct >= 0",                 // On: the market has to be rising first
    "onTrue": "gateVenues",                       // ...then the same venue check
    "onFalse": "ordersSideCurrent.cancel_all",
    "onUnknown": "ordersSideCurrent.cancel_all"
  },
  "gateVenues": {                                 // Reached by three branches, written once
    "check": "venueCount >= minVenues",
    "onTrue": "signalBid",                        // Buy through the competition action
    "onFalse": "ordersSideCurrent.cancel_all",
    "onUnknown": "ordersSideCurrent.cancel_all"
  }
}
```

An asset still walks a single path per side and round, so a shared state is checked once on that path. Sharing saves writing a state twice, not running it twice.

### No loops

What a profile may not do is lead back round. Following the branches from any state has to end at an action, so a branch that comes back to a state already on its way is refused when the profile loads, even where no begin state reaches that part. The error names the branch that closes the loop:

```text
Invalid "states->gateVenues->onFalse" parameter in profile file: it leads back to state "guardLoss", which would loop
```

Point that branch at an action, or at a state further on. A state that names itself in a branch is refused the same way, with a message of its own.

One walk passes through at most 100 states. A route still on a state after that many steps ends without an action: an asset is reported as failed for that round, and the other scopes take no action.

## Conditions from the tuning page

A catalog strategy can take part of its logic as conditions its user builds on the tuning page, instead of numbers in a fixed check. The catalog names a **hook state** for each place conditions go, such as `checkEntry` on the buy side, and the tuning page writes that state's `check` from the user's rules. The state's `onTrue`, `onFalse` and `onUnknown` stay as the catalog wrote them.

- Every condition is a signal on a candle length, held at most or at least to a number. All of a place's conditions have to hold, joined with `&&`.
- The signals offered come from the indicators the platform API publishes, so a new indicator is offered as soon as it is published: a reading one threshold fits on every asset as it is, a price level as the price's gap to it in percent, and a convergence line such as MACD through its histogram as a percent of the price.
- A signal is read once per asset and candle length however many conditions use it. A signal read for one asset only, such as Bitcoin's trend, or for the whole market, such as the Fear and Greed index, is read once for all assets.
- The readings, values and thresholds are written under names starting with `sig_`, and every save clears them and writes them again.
- A place left without conditions never passes: its check becomes `sig_off > 0`, with `sig_off` a constant of 0.
- A signal with no value this round, such as an indicator without enough history, sends the check down its `onUnknown` branch. In its first round the strategy says once which reading holds buys back, and for a platform reading still short of its candles until about when. When such a reading has held an asset's buys back for a whole day, it says so again, naming the check and the reading. The platform keeps both as a "Buys await readings" warning with the strategy's issues.

### Rules of its own for one asset

A catalog can also let each picked asset carry conditions and a budget of its own. For each such asset the tuning page writes:

- a tag holding that asset alone, `sig_t_<asset>` in `fixed.tags`, with per-tag begin states in `stateBeginTags` (or `stateBegin.asset.tags` when the profile uses the unified block);
- a buy gate `sig_g_<asset>` as the tag's buy begin: passing goes on to the preset's own buy begin state, failing or unknown cancels the asset's buy orders;
- a sell exit `sig_x_<asset>` as the tag's sell begin: passing sells, otherwise the preset's own sell begin state runs, so a stop loss still applies;
- the asset's budget in `budget.byAssetsSpecific`, capped like every asset's budget.

The asset's readings are pinned to its market (`override.pair`), so each is read once whatever the strategy trades. A catalog offering this owns the tags, their begin states and the per-asset budgets: a hand-written one is replaced on the next save.

## Operators in `check` expressions

As seen in the example above, with `"check"` structure in a given state, we are making set of comparisons, and depending on the result, we go to next state or perform an action (simple or competition action). As mentioned earlier, the strategy checks out all assets of interest and determine states of assets with necessary actions to be taken. Comparison and other supported mathematical operators are given as follows, which can be used for the checks:

| Operator  | Description  								| Priority
|-----------|-----------------------------|-------------------
| `&&`	    | logical AND		  						|  1
| `\|\|`	  | logical OR      		        |  2
| `<=`	    | less or equal 		          |  4
| `>=`	    | greater or equal		        |  4
| `!=`	    | not equal 								  |  4
| `==`	    | equal								  	    |  4
| `>`		    | greater than 								|  4
| `<`		    | less than 								  |  4
| `+`		    | addition 									  |  5
| `-`		    | subtraction 						    |  5
| `*`		    | multiplication 					    |  6
| `/`		    | division 								    |  6
| `^`			  | raise x to the power of y   |  7

Higher priority binds tighter. So `a > b && c < d` parses as `(a > b) && (c < d)`, and `a + b * c` parses as `a + (b * c)`. Parenthesise anything you are unsure about.

On the other hand, while all state logic defined in the structure above, there is a need of initial/begin states when scanning an asset, both for sell and buy side.
```jsonc
"stateBeginBuy": "wild",    // Initially start with "wild" state for buy side, provided that scanned target asset is of interest (fixed, dynamic, etc)
"stateBeginSell": "wild",   // Initially start with "wild" state for sell side, provided that we have enough quantity for scanned target asset
"stateBeginTags": {         // For tagged assets, initial states can be customized for interventions, allowing users to treat such assets in a totally different logic
  "special": {              // Use a customized initial state for assets tagged as "special" (recall that KCS asset is tagged as "special" in this documentation)
    "enabled": true,        // Enable this customization
    "buy": "conditional",   // Use "conditional" for initial state in buy side of assets tagged as "special"
    "sell": "conditional"   // Use "conditional" for initial state in sell side of assets tagged as "special"
  }
}
```

> **A state takes no `route`.** Nothing consults one, so writing it is refused at load rather than quietly ignored. Route the metrics the `check` reads, or the action the state dispatches.

> **Going further.** State machines also drive non-asset scopes — contracts, addresses, holdings, pools, and account types. Those scopes start from conventionally-named entry states (`default`, or `long`/`short`/`flat` for contracts), while the asset scope keeps using `stateBeginBuy` / `stateBeginSell` / `stateBeginTags` as documented here. See [Vaults and Account Types](200-beyond-spot/010-vaults-and-account-types.md#state-machine-entry-per-scope).

