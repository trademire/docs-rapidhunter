# Blockchain Wallets and Transfers

> **Prerequisite:** [Vaults and Account Types](010-vaults-and-account-types.md). On-chain work uses a **chain-type vault**, the `address` / `holding` scopes, and the `route` qualifier.

A chain vault is bound to one blockchain (Ethereum, Arbitrum, Optimism, Polygon, BSC, Base, Solana, …). Through it, Rapid Hunter can read balances/prices/gas, **converge per-address holdings** toward targets, and dispatch native/token transfers, approvals, and pre-signed transactions. Smart-contract reads and writes are covered separately in [Contract Calls](060-contract-calls.md); DEX work in [DEX](070-dex-swaps-and-liquidity.md).

A chain vault's entities — owned addresses, tracked tokens, contracts, DEX pools — are **provisioned once at the platform level** (UI/API). The profile only *declares and validates* them at startup; it never creates or removes them. Declare the capabilities you need on the vault alias: `capChain`, plus `capChainTokenTransfer`, `capChainContractCall`, `capChainDexSwap`, `capChainDexLiquidity`, `capTransferExternal` as appropriate.

## Declaring chain entities — the `chainState` block

```jsonc
"chainState": {
  "eth": {                                  // keyed by chain-vault alias
    "addresses": {
      "main": { "address": "0xabc…", "isPrimary": true, "label": "Main wallet" }
    },
    "trackedTokens": {
      "eth":  { "assetId": "native",  "label": "Ether" },          // "native" = the chain's native asset
      "usdc": { "assetId": "0xA0b8…", "label": "USDC", "atAddresses": ["main"] }
    },
    "contracts": {                          // optional; see Contract Calls chapter
      "lidoStaking": {
        "address": "0xae7a…", "label": "Lido stETH",
        "methods": { "stake": { "signature": "submit(address referral)" }, "unstake": { "signature": "withdraw(uint256)" } }
      }
    },
    "holdings": {                           // per-address, per-token convergence targets
      "main": {
        "eth":  { "target": { "amountStrategy": "fixedQuantity", "amountValue": 0.5  }, "tolerance": 0.05 },
        "usdc": { "target": { "amountStrategy": "fixedQuantity", "amountValue": 1000 }, "tolerance": 10   }
      }
    }
  }
}
```

| Sub-block | Keys | Notes |
| --- | --- | --- |
| `addresses.<alias>` | `address` (raw), `isPrimary`, `label` | Profile-local alias → a real chain address. |
| `trackedTokens.<alias>` | `assetId` (`"native"` or token contract), `label`, `atAddresses` | The tokens the strategy watches. |
| `contracts.<alias>` | `address`, `label`, `methods.<alias>` (`signature`, optional `outputs`) | Contracts the strategy reads/calls — see [Contract Calls](060-contract-calls.md). A method without a `signature` loads but cannot be read or called. |
| `holdings.<addr>.<token>` | `target` (`amountStrategy`/`amountValue`), `tolerance` | Desired balance per `(address, token)`. A [computed amount](030-margin-trading.md#computed-amounts) here reads only constants, pinned readings and readings that never look at an asset. |

Aliases everywhere keep raw hex out of your logic: addresses, tokens, contracts, and methods are all referenced by their profile-local names. Every declared entity must exist on the live vault or the profile is rejected at startup.

**The platform writes the primary address.** The address marked `isPrimary` is the one the chain vault itself signs from. When vaults join the strategy, and on every save of its profile, whoever makes it (the settings page, the profile editor, the assistant or a catalog upgrade), the platform writes the vault's own address there, on every alias the engine gives a chain vault, matching aliases as the engine does. An address typed there is written over, so a strategy cannot be pointed at a wallet its vault does not hold. An alias that two chain vaults or none could take is left as it is, the block's other addresses are never touched, and a save that cannot read the strategy's vaults is refused. A chain vault's own address cannot be changed through its general settings either. The engine checks it as well: when the strategy starts, each chain block's primary address is compared with the vault's own addresses, those it holds signing keys for and the one the platform names it by, and one the vault does not hold refuses the start, whatever the lax setting, with an error asking for the strategy to be saved again so the platform writes the vault's own address. The block's other addresses, a counterparty's or one only watched, are not checked.

## Holdings convergence (target-shaped)

The `holdings` declarations are convergence targets in the `holding` scope (scan unit = an `(address, token)` pair). The `actionsChain` **`holdings`** verb walks them:

```jsonc
"actionsChain": {
  "syncHoldings": {
    "verb":      "holdings",
    "route":     { "vault": "eth" },
    "addresses": ["main"],              // named aliases, or ["*"] for every owned address
    "swapVia":   "uniUsdcEth"
  }
}
```

Each round, for the scanned `(address, token)`, it compares live balance to target and, when drift exceeds `tolerance`, moves the gap by swapping the counter-token through the `swapVia` pool. Within tolerance, nothing happens — it is idempotent.

> **`addresses` is required.** Name the address aliases the action may move value on, or write `["*"]` for every address the vault owns. Leaving it out is refused rather than read as "all of them": on an action that moves value, a forgotten field must not quietly widen its reach to every wallet you hold.

> **`swapVia` is required.** With no pool to swap through there is nowhere for the holding to move to or from, and a holding cannot yet name a source address to draw on. An action that omits it refuses the convergence and says so, rather than sending the token from the address back to itself, which costs gas and leaves the drift where it was.

## Sending value (event-shaped)

Three chain verbs are **one-shot events**, not convergence steps. They fire **whenever the state routes to them**, so the state's `check` is your idempotency guard — gate them carefully or they repeat every round.

**Native / token transfer** — `transferImmediate`:

```jsonc
"actionsChain": {
  "sweepUsdc": {
    "verb": "transferImmediate", "route": { "vault": "eth" },
    "fromAddress": "main",                 // owned address alias
    "toAddress":   "0xTreasury…",          // an owned alias OR a raw external address
    "asset":       "usdc",                 // a tracked token alias from this chain's own block
    "amountStrategy": "fixedQuantity", "amountValue": 500
  }
}
```

Sending to a raw external address requires `capTransferExternal`. `asset` always names a **tracked token alias** from the same chain's block, never a contract or the word for the chain's own asset; to send the chain's native asset, track it with an alias whose `assetId` is `native` and name that alias here. It works on **any** chain, including non-EVM ones: on the Bitcoin chain a native send moves BTC; on Solana, SOL. For example, sweeping native BTC from a hot wallet to cold storage, where the tracked alias is `btc`:

```jsonc
"actionsChain": {
  "sweepToCold": {
    "verb": "transferImmediate", "route": { "vault": "btc" },
    "fromAddress": "hot",                  // an owned Bitcoin address alias
    "toAddress":   "bc1qcold…",            // a raw external Bitcoin address
    "asset":       "btc",                  // the tracked alias whose id is "native"
    "amountStrategy": "fixedQuantity", "amountValue": 0.1
  }
}
```

**Spender approval** — `approve` (grant an ERC-20 allowance before a contract can pull tokens):

```jsonc
"actionsChain": {
  "approveRouter": {
    "verb": "approve", "route": { "vault": "eth" },
    "fromAddress":     "main",
    "tokenContract":   "usdc",             // token alias to approve
    "spenderAddress":  "0xRouter…",        // raw spender contract address
    "amountStrategy":  "fixedQuantity", "amountValue": 1000000
  }
}
```

> **Name the approval amount outright.** A percentage `amountStrategy` on `approve` is refused. The allowance in force is not read anywhere yet, so a share of it works out to nothing, and approving nothing is the call that *takes an allowance away* — every later swap through that spender would then fail until something approved again. Use `fixedQuantity` or `fixedNotional`.

**Pre-signed broadcast** — `broadcastSignedImmediate` (forward bytes you signed offline):

```jsonc
"actionsChain": {
  "pushSigned": { "verb": "broadcastSignedImmediate", "route": { "vault": "eth" }, "signedBytesHex": "0x02f8…" }
}
```

## Chain metrics

```jsonc
"metricsSimple": {
  "chainHoldings": { "amountHuman": true, "valueInMain": true, "totalValueInMain": false },  // scope = holding
  "tokenPrice":    { "spotInMain": true },                                                    // per token
  "gasPrice":      { "current": true, "trendShort": false, "blobBase": false },               // chain-wide
  "chainTx":       { "lastNonceUsed": false, "lastTimestamp": false }                          // per address
}
```

Each chain reading is about one thing: a `chainHoldings` reading about an `(address, token)` holding, a `tokenPrice` reading about a token, a `chainTx` reading about an address. Its `route` can name them (`vault`, `addressAlias`, `tokenAlias`). What the route leaves out comes from the unit being walked: in the `holding` scope its vault, address and token, in the `address` scope its vault and address, and in the other non-asset scopes their vault. So in the holding scope a bare `chainHoldings.amountHuman` reads the holding being walked, while in the address scope it needs a `tokenAlias` in its route. A reading left without the address or token it needs reads as unavailable. A route that names one always wins.

A token's price, which `tokenPrice.spotInMain` reads and `chainHoldings.valueInMain`, `dexPool.totalLiquidity` and the lending, staking and chain actions value through, is worked out again once it is ten seconds old. While a new one cannot be worked out, the last good price is read.

Write on-chain risk guards as **metric** conditions in the state `check`. For example `gasPrice.current <= 40` to hold off while gas is dear, or in the holding scope `chainHoldings.amountHuman > 600` to leave small balances alone. The worked example gates its sweep exactly this way.

> **Named limit helpers and action limits are refused.** `gasCeilingGwei`, `chainBalanceFloor` and the other named helpers are parsed and checked, but nothing works them out, so a guard written that way would look attached and never fire. A profile declaring one is refused at load time, as is a `limits` block on `actionsChain`, `actionsDex`, `actionsBorrow` or `actionsPosition`. Put the guard in the state `check`, as above. Note that a non-asset `check` can only read some metric families - see [what a non-asset state check can read](080-metrics-and-limits-reference.md#what-a-non-asset-state-check-can-read).

> **Availability.** `chainHoldings.amountHuman`/`valueInMain`, `tokenPrice.spotInMain`, and `gasPrice.current` are the dependable fields. `totalValueInMain` and the `chainTx` fields are off by default and best treated as informational. `tokenPrice.fairValue`, `gasPrice.trendShort` and `gasPrice.blobBase` have no source behind them today: they parse, and then read as unavailable on every round, so a check that depends on one always routes to `onUnknown`.

## Worked examples

- [`example-onchain-holdings.jsonc`](../examples/example-onchain-holdings.jsonc) — track a wallet's USDC holding and sweep surplus to a treasury address **only when gas is cheap and the balance is high enough** (an event-shaped token transfer guarded by metric checks).
- [`example-bitcoin-send.jsonc`](../examples/example-bitcoin-send.jsonc) — send **native BTC** from a hot wallet to a cold-storage address on the **Bitcoin** chain, sweeping the balance down to a reserve.

## What to watch

- **Event-shaped verbs (`transferImmediate`, `approve`, `broadcastSignedImmediate`) are not idempotent.** Without a tight `check` they repeat every round. Prefer `holdings` convergence for "maintain a balance"; use the event verbs for genuine one-shots and gate them on a condition that becomes false after the action.
- Every alias (`address`, token, contract, method, pool) must be declared in `chainState` / `dexState` and exist on the live vault, or startup fails.
- External sends need `capTransferExternal`; contract calls need `capChainContractCall`; DEX needs the `capChainDex*` flags.

## Next

- [Contract Calls](060-contract-calls.md) — read any contract via `metricsContract`, and write via `contractCall` and the raw `contractCallRaw` escape hatch.
