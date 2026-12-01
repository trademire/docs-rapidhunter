# DEX: Swaps and Liquidity

> **Prerequisite:** [Blockchain Wallets and Transfers](050-blockchain-wallets.md). DEX work runs on a chain vault, in the `pool` scope, and needs the `capChainDexSwap` / `capChainDexLiquidity` capabilities.

On a chain vault, Rapid Hunter can trade on decentralized exchanges: **swap** one token for another (a quasi-market-order), and **provide liquidity** as a converged position. Like other chain entities, pools are provisioned at the platform level; the profile declares and validates them.

## Declaring pools — `dexState.pools`

```jsonc
"dexState": {
  "eth": {                                  // keyed by chain-vault alias
    "pools": {
      "uniUsdcEth": {
        "poolAddress": "0x8ad599c3A0…",
        "label":       "uniV3 USDC/ETH 0.05%",
        "protocol":    "uniswap-v3",        // see supported protocols below
        "tokenA":      "usdc",              // token aliases from chainState.trackedTokens
        "tokenB":      "eth"
      }
    },
    "lpPositions": { /* see Liquidity below */ }
  }
}
```

`tokenA` / `tokenB` are token aliases declared in `chainState.trackedTokens`. `protocol` must be one of the identifiers below — use the **exact** name for your pool (an unknown value is rejected at startup):

| Chain family | Supported `protocol` values |
| --- | --- |
| EVM AMMs | `uniswap-v2`, `uniswap-v3`, `uniswap-v4`, `pancakeswap-v2`, `pancakeswap-v3`, `sushiswap-v2`, `sushiswap-v3` |
| Solana | `raydium-cpmm`, `raydium-clmm`, `orca-whirlpool`, `jupiter` |

PancakeSwap and SushiSwap are **first-class**, not configured as "Uniswap" — although they are Uniswap-style AMMs, the engine routes each through its own router and uses the matching maths, so name the protocol exactly (e.g. `pancakeswap-v3` for a PancakeSwap V3 pool on BSC).

## Swaps — `swapImmediate` (event-shaped)

A swap is a one-shot, like a market order. It **fires whenever the state routes to it**, so gate it on a condition that stops being true afterwards (a balance threshold, a price band, a cooldown).

```jsonc
"actionsDex": {
  "swapUsdcToEth": {
    "verb":              "swapImmediate",
    "route":             { "vault": "eth" },
    "fromAddress":       "main",
    "dexIdentifier":     "uniswap-v3",       // the protocol to swap on
    "fromTokenContract": "usdc",             // token aliases
    "toTokenContract":   "eth",
    "amountStrategy":    "fixedQuantity", "amountValue": 500,
    "slippageBps":       30,                  // max acceptable slippage, basis points
    "deadlineSecs":      60                   // revert if not filled within 60s
  }
}
```

| Field | Meaning |
| --- | --- |
| `dexIdentifier` | The protocol to swap on, such as `uniswap-v3`. Not a pool alias - the pool is found from the two token contracts below. |
| `fromTokenContract` / `toTokenContract` | Token aliases for the in/out legs. |
| `amountStrategy` / `amountValue` | How much of the input token to swap (`fixedQuantity`, `fixedNotional`, `fromMetric`, `fromExpression`). See [Computed amounts](030-margin-trading.md#computed-amounts) for what the computed ones can read outside the asset scope. |
| `slippageBps` | **Required.** Maximum slippage tolerated, in basis points. The engine turns this into a floor under the swap's *output*, priced from the pool. A swap without one would have no floor at all, so a profile that omits it is refused at load. |
| `deadlineSecs` | Transaction deadline, in seconds. Defaults to 600 when omitted. |

## Liquidity positions — `lpPositions` + the `liquidity` verb (target-shaped)

An LP position is a **converged resource**: declare the liquidity you want, and the strategy adds or removes to reach it.

```jsonc
"dexState": {
  "eth": {
    "pools": { /* uniUsdcEth as above */ },
    "lpPositions": {
      "uniV3UsdcEthCore": {
        "pool":        "uniUsdcEth",
        "fromAddress": "main",
        "target": {
          "liquidityStrategy":     "fixedNotional",  // value/percent of the vault portfolio
          "liquidityValue":        "20%",
          "rangeWidth":            "5%",              // concentrated-liquidity band (V3/V4/CLMM); ignored for V2
          "rebalanceWhenDriftPct": 10                  // re-range when price drifts 10% from the band centre
        }
      }
    }
  }
}
```

```jsonc
"actionsDex": {
  "syncLiquidity": { "verb": "liquidity", "route": { "vault": "eth" }, "lpPositions": ["uniV3UsdcEthCore"] }
}
```

Each round, the `liquidity` verb diffs live liquidity vs target and emits a remove when the live position is above target. Within target it does nothing.

> **Adding liquidity is not available yet.** The figure being converged is an amount of liquidity, while the pool has to be handed an amount of each of its two tokens, and turning the one into the other needs the pool's price and the bounds of its band. That is not worked out, so an add is refused with a message rather than sent and reverted on chain at the cost of gas. Removing works. A target above the live position therefore refuses each round until the figures can be worked out; set the target at or below what is live, or drive the position through the pool's own interface for now.

## DEX metrics

```jsonc
"metricsSimple": {
  "dexPool": {
    "priceTokenAPerB": true, "priceTokenBPerA": true,
    "reserveA": true, "reserveB": true,        // 0 for concentrated-liquidity pools
    "currentPriceTick": true, "totalLiquidity": true, "feeBps": true, "volume24h": false
  },
  "dexLpPosition": {
    "tokenAAmount": true, "tokenBAmount": true, "valueInMain": true,
    "feesEarned": true, "isInRange": true       // 0/1, V3+ only
  },
  "dexQuote": { "expectedOut": true, "priceImpactBps": true, "routeHops": false }
}
```

A `dexPool` reading is about a pool, named by `poolAlias` in its route. A `dexLpPosition` reading is about a liquidity position, and its route's `poolAlias` names the position (the `lpPositions` entry), not its pool. In the `pool` scope, what the route leaves out comes from the unit being walked, which brings its vault, its pool and its liquidity position, so a bare `dexPool.priceTokenAPerB` or `dexLpPosition.isInRange` in a pool-scope `check` reads the position being walked. Elsewhere, name them in the route, or the reading is unavailable. A route that names one always wins.

**Price impact cannot be guarded from a profile today.** The whole `dexQuote` group is a stub: `priceImpactBps` and `expectedOut` are declared, parse, and then read as unavailable on every round, because nothing populates the quote cache they would come from. A `check` written over either one never passes, so it does not weaken a swap - it stops it happening at all.

What does protect a swap today is the execution-level `slippageBps` on the swap itself, which the venue enforces at the moment of the trade and which is not a profile-side guard at all. Set it deliberately rather than leaving the default. Gate the state on readings that do work - gas, and how much there is to swap:

```jsonc
"check": "gasPrice.current <= 40 && chainHoldings.amountHuman > 600"
```

> **Named limit helpers and action limits are refused.** `slippageCap` and the other named helpers are parsed and checked, but nothing works them out, so a guard written that way would look attached and never fire. A profile declaring one is refused at load time, as is a `limits` block on `actionsDex`, `actionsChain`, `actionsBorrow` or `actionsPosition`. Put the guard in the state `check`, as above. Note that a non-asset `check` can only read some metric families - see [what a non-asset state check can read](080-metrics-and-limits-reference.md#what-a-non-asset-state-check-can-read).

> **Availability.** Pool prices are computed on demand and are dependable. The `dexQuote` group is **not**: `expectedOut` and `priceImpactBps` have no source behind them and read as unavailable every round, so never gate on either. Per-protocol LP-position fetch and the local price oracle are still rolling out, so `dexLpPosition` fields and `volume24h` are best-effort. Build production swaps on `slippageBps`, enforced at execution by the venue. See the [reference](080-metrics-and-limits-reference.md#new-metric-groups-metricssimple).

## Worked example

[`example-dex-swap.jsonc`](../examples/example-dex-swap.jsonc) — convert surplus USDC into ETH on a Uniswap V3 pool, but only when gas is cheap, price impact is acceptable, and there is enough USDC to be worth swapping.

## What to watch

- `swapImmediate` is event-shaped — without a gate it swaps every round. For "hold a ratio", prefer holdings convergence with `swapVia` (see [Blockchain Wallets](050-blockchain-wallets.md#holdings-convergence-target-shaped)) or an LP position.
- A swap needs a price to protect itself with. The pool it runs through is the one your `dexState` declares for that protocol and token pair, and the floor under the output is priced from that pool's own snapshot. Until the snapshot has arrived the swap is not sent — it waits for the next round rather than going out unprotected.
- A swap or a liquidity change waits for the last chain write of its sending address to settle, as a contract call does, so a balance reading that has not caught up with it yet does not send it twice.
- A removal from a Uniswap **v3** style position asks for at least what the pool's price gives for that liquidity, less 0.5%, so it cannot be taken for its whole value on the way; when the pool's price cannot be read, nothing is sent.
- A Uniswap **v4** swap of a token needs no `approve` action: the vault first lets Permit2 take exactly the amount, then has Permit2 let the router take it for thirty days. Each goes out in place of the swap and is waited for, so the swap itself goes out a round or two later. A **v2** or **v3** swap of a token still needs the token approved to the router (see [On-chain DCA](090-recipes/040-onchain-dca-via-dex.md)).
- The owner agrees to those Permit2 grants first. A chain vault's general settings set **Permit2 allowances** to *Ask me each time* (the default), *Agree ahead for the tokens listed, ask for the rest*, or *Agree to all of them ahead*. A swap or an addition sent from the platform carries its own agreement when its form's *I agree to the Permit2 allowances this needs* box is ticked. A strategy cannot ask, so it sends only the grants agreed ahead; any other is refused as *Allowance not agreed* and nothing is sent. Allowances that still read as missing after every grant they can need are not sent again.
- Declare exactly one pool per protocol and token pair. Two pools matching the same three leave the engine no way to choose, and it refuses rather than guessing.
- Token decimals must be known before a chain amount can be formed. A token whose metadata has not been read yet has its swap, transfer or approval held back rather than sent with an assumed figure.
- `rangeWidth` only matters for concentrated-liquidity pools — Uniswap / PancakeSwap / SushiSwap **v3**, Uniswap **v4**, Raydium **CLMM**, Orca Whirlpool; it is ignored for v2-style pools.
- Pools and tokens must be declared in `dexState` / `chainState` and exist on the live vault.

## Next

- [Prediction Markets](075-prediction-markets.md): outcomes on Polymarket, Kalshi and Limitless, traded as spot pairs.
- [Metrics and Limits Reference](080-metrics-and-limits-reference.md) — the full catalog of new metric groups and limit helpers.
