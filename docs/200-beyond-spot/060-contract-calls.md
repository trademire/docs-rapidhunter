# Contract Calls

> **Prerequisite:** [Blockchain Wallets and Transfers](050-blockchain-wallets.md). Contract interaction lives on a chain vault and uses the `contracts` declarations in `chainState`.

Beyond transfers, a chain vault can **read from and write to arbitrary smart contracts**. There are three tools:

- **Read** any contract value into a metric — `metricsContract`.
- **Write** to a *registered* contract method, idempotently, toward a target — `actionsChain` verb `contractCall`.
- **Write** to *any* contract by raw address and signature — `actionsChain` verb `contractCallRaw`, the escape hatch.

## Declaring a contract and its methods

A contract is declared once, under `chainState.<vault>.contracts`, and both readings and calls name it and its methods by alias. A method needs a `signature` before it can be read or called: one declared as `{}` is accepted when the profile loads, and then every reading or call on it fails with "has no stored signature".

```jsonc
"chainState": {
  "eth": {
    "contracts": {
      "vaultLimits": {
        "address": "0x1111111111111111111111111111111111111111",
        "label":   "On-chain spending limit",
        "methods": {
          "getSpendingLimit": { "signature": "getSpendingLimit(address owner)", "outputs": ["uint256 amount"] },
          "setSpendingLimit": { "signature": "setSpendingLimit(uint256 newLimit)" }
        }
      }
    }
  }
}
```

| Key | Meaning |
| --- | --- |
| `signature` | The method as the contract's ABI or source writes it, parameter names included: `"supply(address asset, uint256 amount, address onBehalfOf, uint16 referralCode)"`. The method is found from the types alone, so `"setSpendingLimit(uint256)"` calls the same method; the names are what lets named arguments be put in order. Words such as `memory` and `calldata` are skipped, and a type written `uint` or `int`, as Solidity source often writes it, is read as `uint256` or `int256`, lists such as `uint[]` included, since the method is found by its types in full. A signature that does not read as one is refused at load. |
| `outputs` | Optional. The names of what the method returns, in order, for readings that pick an output by name. `"uint256 amount"` and `"amount"` both name the output `amount`. |

### Named arguments

Readings and alias calls take their arguments as a named map, `"args": { "owner": "main" }`. The engine puts them in the order of the signature's parameters, whatever order the profile writes them in. When the reading or call runs:

- Every parameter needs an argument. A missing one is refused by name ("the argument "owner" of getSpendingLimit(address) is missing"), and so is a name that is not a parameter of the method.
- A signature that names no parameters takes an argument only when the method has a single parameter. Any other method is refused with a request to name its parameters in the signature, rather than guessing the order.

What an argument's value stands for:

| Value written | What the contract receives |
| --- | --- |
| A string naming an address alias, a tracked token alias or a contract alias of the same vault's `chainState` | That address. A tracked token gives its contract address. |
| A string naming a metric of the profile | The metric's value for the unit being walked, rounded to a whole number. A metric with no value yet refuses the call or reading, and so does a contract reading named back in its own arguments, directly or through another contract reading: there it has no value yet. |
| Any other string | The string as written, such as a raw `0x…` address. |
| A number | The number, which must be a whole number in the contract's own units (wei, or a token's smallest unit: 1 USDC with 6 decimals is `1000000`). A fraction is refused. A whole number written out plainly reaches the contract with every digit, up to 18446744073709551615; one of 9007199254740992 or more written with an exponent or a fraction (`1e18`), or past that bound, is refused at load. Write such a number as a string of digits, such as `"1000000000000000000"`, which is always sent exactly. |
| `true` / `false` | The flag. |

## Reading contract state — `metricsContract`

Unlike `metricsSimple` (a fixed catalog), `metricsContract` is an **open catalog**: you name each read entry, and the strategy reads that value from the chain.

```jsonc
"metricsContract": {
  "currentSpendingLimit": {
    "route":       { "vault": "eth" },
    "contract":    "vaultLimits",      // a contract alias from chainState.<vault>.contracts
    "method":      "getSpendingLimit", // a method alias on that contract
    "outputField": "amount",           // a name from the method's outputs, OR a position counted from zero, like "0"
    "args":        { "owner": "main" } // named args: alias / literal / metric name
  },
  "hasVoted42": {
    "route": { "vault": "eth" }, "contract": "governance", "method": "hasVoted",
    "outputField": "0",                                  // the first output, picked by position
    "args": { "proposalId": 42, "voter": "main" }
  }
}
```

| Field | Meaning |
| --- | --- |
| `route` | The vault the contract is on; the default vault when left out. That vault needs a `chainState` block declaring the contract. |
| `contract` / `method` | Aliases declared under `chainState.<vault>.contracts`. Both are checked at load. |
| `outputField` | **Required.** A name from the method's `outputs`, or a position counted from zero (`"0"`, `"1"`). A name the method does not list fails the reading. |
| `args` | Named arguments, as described above. Optional for a method without parameters. |

Each output is read as one 32-byte word of the contract's answer, counted from the start, and the whole word is read: a value as large as a rate in 27-decimal units reads right, kept to about 15 significant digits. The value is in the contract's own units, with no decimals applied, and a flag reads `0` or `1`. That suits numbers, flags and addresses, one or several of them. A `string`, `bytes` or array output is not read as such, since its word holds where the data sits rather than the data, so do not read one.

A contract reading is a metric like any other once declared: a state `check`, a functional metric, a functional limit or a final metric can name it, and a `contractCall` takes it as its `liveMetric`. Derived metrics are read before contract readings, so a derived metric cannot use one. A contract reading reads the chain, so it answers in every scope. Entry names follow the same rules as any other metric name - see [Naming a metric](../040-metrics/README.md#naming-a-metric).

## Writing to a registered contract — `contractCall`

`contractCall` is **target-shaped and idempotent**: it pairs a write method with a `liveMetric` (a `metricsContract` read of the resulting state), and only fires when the live value drifts from `target` beyond `tolerance`.

```jsonc
"actionsChain": {
  "ensureSpendingLimit": {
    "verb":         "contractCall",
    "route":        { "vault": "eth" },
    "fromAddress":  "main",                 // owned address alias (the vault signs)
    "contract":     "vaultLimits",          // contract + method aliases
    "method":       "setSpendingLimit",
    "target":       1000,                   // desired value of the live reading, in its own units
    "tolerance":    10,                     // a number, or a percentage of the target such as "1%"
    "liveMetric":   "currentSpendingLimit", // metricsContract read of the current value
    "amountArg":    "newLimit",             // the parameter that carries the amount
    "stepStrategy": "setTarget",            // setTarget: amount = target;  deltaToTarget: amount = target - live
    "args":         {}                      // any other named args
  }
}
```

| Field | Meaning |
| --- | --- |
| `fromAddress`, `contract`, `method` | Address/contract/method aliases. The method needs a `signature`. |
| `target` | The value `liveMetric` should read, as a number in that reading's units. A percentage target is refused at load when the call carries an amount, as the amount is counted in the reading's own units. |
| `tolerance` | The dead-band around the target: a number, or a percentage of the target. Within it, nothing is sent. |
| `liveMetric` | **Required.** A `metricsContract` entry naming the on-chain value this call drives. It is read for the unit being walked. |
| `amountArg` | **Optional.** The method parameter, named in the signature, that receives the amount. Write `_msgValue` instead to send the amount as the call's money. It keeps the units of the live reading it was worked out from (wei, when the reading counts the chain's money), rounded to a whole number like any amount; only a raw call's `msgValue` is written in whole coins. Omit it for a call that carries no amount. |
| `stepStrategy` | Required **iff** `amountArg` is present: `setTarget` sends the target; `deltaToTarget` sends the gap from the live reading to the target. The amount is rounded to a whole number of the contract's units. An amount of zero or less sends nothing, so with `deltaToTarget` a live reading above its target is left as it is. |
| `args` | The method's other named arguments. With `amountArg`, every parameter but the amount one. |

Because it is target-shaped, you can route to `contractCall` every round; it stays quiet until the on-chain value drifts. In [fake mode](../140-glossary.md#fake-mode) it runs its checks and sends nothing.

A contract reading reads the chain's latest state, which does not show a call still waiting to be mined, so the sending address waits for its last write to settle before a call goes out again; otherwise the same gap would be paid twice. The call is sent only once the last write from that address, a contract call or a [lending or staking move](078-earn-staking-and-lending.md#bringing-them-there-actionslending-and-actionsstaking), has its receipt and 30 seconds more have passed. After a call that failed the address waits two minutes; a call the chain refused is told on the round, and one not confirmed within 30 minutes is given up on, which the round says too. A paper run waits the same 30 seconds after each call.

## Writing to any contract — `contractCallRaw` (the escape hatch)

When a method is not worth registering — a prediction-market bet, a one-off lending action, a governance vote — call it **raw**. You keep `fromAddress` as an alias (the vault still owns the key), but pass the **raw contract address and method signature** and a **positional** argument list:

```jsonc
"actionsChain": {
  "placeBet": {
    "verb":            "contractCallRaw",
    "route":           { "vault": "eth" },
    "fromAddress":     "main",                           // owned address alias
    "contractAddress": "0xPredictionMarket…",            // RAW address, no alias resolution
    "methodSignature": "buy(uint256,uint8,uint256)",     // RAW signature
    "args":            [ 73, 1, 100000000 ],             // POSITIONAL: marketId, outcome, amount
    "msgValue":        0                                  // optional native value for payable methods
  }
}
```

| Field | Meaning |
| --- | --- |
| `fromAddress` | Owned address alias — the vault signs the transaction. |
| `contractAddress` | Raw `0x…` contract address (no alias). |
| `methodSignature` | Raw signature, e.g. `"castVote(uint256,uint8)"`. The node encodes `args` against it, and finds the method by the signature exactly as written, so write it as here: types only, in full (`uint256`, not `uint`), with no names or spaces. |
| `args` | **Positional** array of literals (string / number / boolean), in signature order. Strings are passed as written, never read as aliases or metrics. Numbers must be whole numbers in the contract's own units; a fraction is refused, and a large number follows the rule of a named argument: written out plainly, or as a string of digits. |
| `msgValue` | Optional native asset to forward (for payable methods), in whole coins of the chain; defaults to 0. |

`contractCallRaw` is **event-shaped** — it fires whenever the state routes to it. There is no built-in drift gate, so **your state `check` is the guard**. Gate it on something that changes once the call has taken effect: a contract reading of the very state the call changes, where the contract offers one (a `hasVoted` view before a vote), or a metric such as a tracked outcome-token balance via `chainHoldings` ("bet only while I hold none"), as the prediction-market example does. Where neither exists, bound retries with a [rate limit](../100-rate-limitations.md) and rely on the contract rejecting duplicates.

## Alias `contractCall` vs raw `contractCallRaw`

| | `contractCall` | `contractCallRaw` |
| --- | --- | --- |
| Contract / method | Aliases (registered in `chainState.contracts`, with a signature) | Raw address + raw signature |
| Arguments | Named map, put in the signature's order; aliases and metric names resolved | Positional array of literals |
| Shape | Target-shaped, **idempotent** (drift-gated via `liveMetric`) | Event-shaped, fires when routed |
| Best for | Setters/accumulators you reconcile to a target | Prediction markets, lending, voting, anything ad-hoc |
| Guard | Built-in (`target`/`tolerance`/`liveMetric`) | Your state `check` |

## Worked examples

- [`example-contract-call-alias.jsonc`](../examples/example-contract-call-alias.jsonc) — keep an on-chain spending limit equal to a target via a target-shaped `contractCall`.
- [`example-raw-contract-call-prediction-market.jsonc`](../examples/example-raw-contract-call-prediction-market.jsonc) — place a bet on a prediction-market contract via `contractCallRaw`, gated on the outcome-token balance (a `chainHoldings` metric) so it bets only once.
- [`example-raw-contract-call-voting.jsonc`](../examples/example-raw-contract-call-voting.jsonc) — cast a governance vote via `contractCallRaw`, gated on cheap gas and bounded by a daily rate limit. (A separate, self-contained example from the prediction-market one.)

> **Two ways to trade prediction markets.** The raw-call bet above interacts with the market contract directly on-chain — full control over every call parameter, and the only route for venues without a built-in provider. For **Polymarket**, **Kalshi**, and **Limitless** there is also a managed route: add a prediction vault in the platform store, and outcome tokens trade like ordinary spot pairs, with real orderbooks and exits and no transaction building. Pick whichever fits your workflow; the vault route is covered in [Prediction Markets](075-prediction-markets.md) and its recipes.

## What to watch

- Declare a `signature` on every method you read or call, with parameter names when it takes more than one argument. Without one the reading or call fails each round.
- `contractCallRaw` does not check anything for you — gate it on a reading that changes after the call (a contract reading or an outcome-token balance) and/or a rate limit, or it will resubmit every round.
- Numbers in arguments are whole numbers in the contract's own units, and contract readings come back in those units too; apply decimals yourself when comparing with human amounts. Write a large one out plainly, or as a string of digits: `1e18` is refused at load.
- A raw call still signs with the vault's key for `fromAddress`; only the contract address and signature are "raw".
- Contract interaction needs `capChainContractCall` on the vault alias.

## Next

- [DEX: Swaps and Liquidity](070-dex-swaps-and-liquidity.md) — pools, swaps, and liquidity positions.
