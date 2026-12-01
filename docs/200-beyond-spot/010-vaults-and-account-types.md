# Vaults and Account Types

> **Read this first.** Every other chapter in [Part II](README.md) builds on the vocabulary introduced here: vaults, capabilities, account types, scopes, and the `route` qualifier. None of it changes spot behaviour — a profile that omits all of these blocks runs exactly as the core manual describes.

The core manual treats [Vault](../140-glossary.md#vault) as a single TradeMire service that holds your exchange key and brokers requests. That is the common case: one vault, one spot account. This chapter generalises it. A profile can drive **several vaults at once**, each vault can expose **several account types** (spot, margin, futures, …), and a vault can even be a **blockchain endpoint** rather than an exchange. The rest of Part II then operates within this frame.

## From one vault to many

A **vault** is a named connection the platform brokers on your behalf — a centralized-exchange (CEX) account, or a blockchain (chain) endpoint. In a profile you refer to vaults by **alias** (a profile-local name you choose, like `primary` or `eth`), not by the underlying exchange. At startup the strategy matches each alias to the vaults actually attached to your node and validates that each one can do what the alias asks for.

```mermaid
graph TD
    P[Profile] --> A1["alias: primary<br/><i>CEX — spot + margin</i>"]
    P --> A2["alias: eth<br/><i>chain — wallet + DEX</i>"]
    A1 --> V1[(Binance account<br/>via Vault)]
    A2 --> V2[(Ethereum endpoint<br/>via Vault)]
```

If you declare nothing, the profile runs in **single-default-vault** mode: the one attached vault is the default, the account type is `spot`, and the scan unit is the asset — i.e. today's behaviour.

## Declaring vaults — the `vaults` block

```jsonc
"vaults": {
  "unique": true,                 // Each alias resolves to a distinct attached vault. This is how the strategy behaves; "false" is refused rather than quietly ignored
  "aliases": {                    // optional; omit entirely to keep single-default-vault mode
    "primary": {                  // an alias you choose
      "default": true,            // exactly one alias is the default (used when a block omits "route.vault")
      "include": ["binance"],     // which attached exchanges this alias may match: "*" for any, or a list of shortnames
      "exclude": [],              // exchanges to exclude (string or array); must not overlap "include"
      "matchAuto": true,          // required, but not applied yet (see "Matching symbols across vaults")
      "matchManual": false,       // required, but not applied yet
      "tolerancePercentage": 1.0, // required, 0 to 500, but not applied yet
      "requires": {               // optional capability gate (see below)
        "capSpot": true,
        "capMarginCross": true
      }
    },
    "eth": {
      "default": false,
      "include": ["ethereum"],    // a chain shortname for a chain-type vault
      "exclude": [],
      "matchAuto": true,
      "matchManual": false,
      "tolerancePercentage": 1.0,
      "requires": { "capChain": true, "capChainDexSwap": true }
    }
  }
}
```

Inside an alias, these fields are **required**: `default`, `include`, `exclude`, `matchAuto`, `matchManual`, `tolerancePercentage`. Only `requires` is optional. The `vaults` block as a whole is optional, and so is the `aliases` sub-object — omit them and you stay in single-default-vault mode.

| Field | Meaning |
| --- | --- |
| `default` | Boolean. Exactly **one** alias must be `true`. Blocks that don't name a vault in their `route` use this one. |
| `include` | `"*"` (any attached exchange/chain) or an array of venue shortnames (e.g. `["binance","okx"]`). The alias matches an attached vault from this set. |
| `exclude` | A shortname or array to exclude. An entry cannot appear in both `include` and `exclude`. |
| `matchAuto` / `matchManual` | Booleans, meant to say how the same asset is recognised across vaults: by its symbol, or through explicit maps. Read and checked when the profile loads, but not applied yet (next section). |
| `tolerancePercentage` | `0` to `500`, meant as the price gap allowed when two venues' books are treated as the same asset. Read and checked when the profile loads, but not applied yet. |
| `requires` | Optional capability gate, validated at startup (below). |

**How vaults take aliases.** When the strategy starts, its attached vaults are matched to the aliases one to one. Aliases that list their venues in `include` are matched first, then aliases open to any venue (`"*"`), so an open alias cannot take a vault that a named one needs. Each vault takes one alias, and the vaults are taken in a fixed order, by venue and then by vault id, so the same vaults take the same aliases on every start. Every attached vault has to take an alias, or the strategy stops with "Failed to match vault aliases in profile to actual attached vaults".

### Matching symbols across vaults

When a profile spans two exchanges, "BTC here" and "BTC there" have to be the same asset. `matchAuto` is meant to pair identical symbols automatically, and where venues disagree on a ticker (e.g. `BTC` vs `XBT`), `matchManual: true` is meant to apply an explicit map:

```jsonc
"vaults": {
  "aliases": { /* … as above … */ },
  "symbolMatchings": [
    {
      "from": "binance",          // source venue shortname
      "to":   "kraken",           // destination venue shortname
      "maps": { "BTC": "XBT" }    // one-to-one symbol remaps (both directions are derived)
    }
  ]
}
```

`symbolMatchings` is an optional array; each entry names a source and a destination venue and maps their symbols one to one.

**None of this is applied yet.** The keys and the maps are read and checked when the profile loads, and nothing uses them afterwards: a reading on another vault reads the asset by the same name, and picks the market it quotes in as [Target Vault](../040-metrics/030-derived-metrics.md#target-vault) describes. Where venues spell an asset differently, pin the reading on the other vault to that venue's name with `targetAsset`.

## Capabilities — the `requires` gate

A vault only offers what your TradeMire account has enabled for it. The optional `requires` block on an alias is a **promise check**: at startup, once the alias has been matched to a vault, every capability named there is checked against what the platform granted that vault. An unmet requirement stops the profile (or, under lax mode, is downgraded to a warning). This catches "my profile asks for futures but this vault has none" before any order is placed.

The check runs *after* the `include` / `exclude` lists have chosen which vault the alias takes — it does not influence that choice. An alias whose vault falls short is an error to fix, not a hint to pick a different vault.

Two cases warn instead of stopping the profile:

- **A name this engine does not know.** New capabilities can reach the platform before the engine learns them, so an unrecognised name is reported and skipped rather than refused. Watch for that warning: it is also what a **misspelled** capability looks like, and a misspelled requirement is never enforced.
- **No grant delivered.** If the platform sent no capability record for the vault, nothing has been narrowed and there is nothing to check against. The requirement is reported as unchecked rather than read as met.

Capability names are platform-defined and **case-sensitive** — note `USDTM`, `USDCM`, `CoinM`. The full set:

| Capability | Enables |
| --- | --- |
| `capSpot` | Spot trading. |
| `capFunding` | The funding account, where transfers land. |
| `capMarginCross` / `capMarginIsolated` / `capMarginPortfolio` | Cross / isolated / portfolio margin and borrow-repay. |
| `capFuturesUSDTM` / `capFuturesCoinM` / `capFuturesUSDCM` | Futures by settlement currency. |
| `capPerpetualsUSDTM` / `capPerpetualsCoinM` | Perpetual swaps. |
| `capOptions` | Options. |
| `capPrediction` | Outcomes of a prediction market. Met when the vault's venue is a prediction market, such as Polymarket, Kalshi or Limitless, and the vault holds `capSpot`, since outcomes trade through the venue's spot account. The platform does not send it in the vault's grant; the engine answers it from the venue. |
| `capEarn` | Money set aside to earn a return rather than to trade with. Used by the [`earned` block and `actionsEarn`](078-earn-staking-and-lending.md). |
| `capUnifiedAccount` / `capUnifiedCollateral` | Which trading families share one wallet. Never both at once. |
| `capStaking` / `capLending` | Money put behind the running of a chain; money lent out on a chain and borrowed against. |
| `capTransferMain2Main` / `capTransferMain2Sub` / `capTransferSub2Main` / `capTransferSub2Sub` / `capTransferExternal` | The transfer paths in [Funding and Transfers](020-funding-and-transfers.md). |
| `capChain` | Chain-vault operations (balances and reads). |
| `capChainNativeTransfer` / `capChainTokenTransfer` | On-chain native and token transfers. |
| `capChainContractCall` / `capChainDexSwap` / `capChainDexLiquidity` | Contract calls, DEX swaps, and liquidity. |
| `capReadTransactions` / `capReadSubAccounts` | Reads some venues sell as a scope of their own. These start granted rather than withheld. |

> **Not yet enforced.** `requires` is checked against the vault, as described above. It is *not* yet cross-checked against the rest of your profile: a metric or action that needs a capability the routed alias never declared is currently accepted. Treat `requires` as a guard on the vault and as documentation of what the profile uses, not as a completeness check on your own declarations.

## Account types

A single CEX vault holds **several balance/order buckets**. Spot is one; margin and futures are others. Rapid Hunter names them with kebab-case **account-type aliases**:

| Alias | Account type | Notes |
| --- | --- | --- |
| `spot` | Spot wallet | The default when `route.accType` is omitted. |
| `funding` / `funding-crypto` / `funding-fiat` | Funding (non-trading) wallet | Where deposits land; see [Funding and Transfers](020-funding-and-transfers.md). |
| `margin-cross` / `margin-isolated` / `margin-portfolio` | Margin accounts | See [Margin Trading](030-margin-trading.md). |
| `futures-usdtm` / `futures-coinm` / `futures-usdcm` | Futures, by settlement currency | See [Futures and Perpetuals](040-futures-and-perpetuals.md). Most venues trade their perpetuals here too, beside their dated contracts. |
| `perpetuals-usdtm` / `perpetuals-coinm` | Perpetual swaps | On venues that keep perpetuals apart: Phemex (`perpetuals-usdtm`) and Deribit (`perpetuals-coinm`). Same chapter. |
| `unified` | Filter sentinel | Selects "any account type"; not a real bucket. |
| `options` | Reserved | Placeholder; no profile blocks operate on it yet. |

These aliases mirror the platform's internal account-type codes (for reference: `spot`=210, `margin-cross`=320, `margin-isolated`=310, `funding`=100, `futures-usdtm`=402, `perpetuals-usdtm`=412, …). **You only ever write the alias**; the codes are platform-internal.

### The `accountTypes` block — utilisation caps

`accountTypes` declares which buckets a vault uses and caps how much of the vault's portfolio each may consume. It is **declaration-only** — it carries no allocation target. (Moving balances *into* a bucket is the job of [`actionsTransfer`](020-funding-and-transfers.md), not this block.)

```jsonc
"accountTypes": {
  "primary": {                          // keyed by vault alias
    "spot":             { "utilisation": "60%" },
    "margin-cross":     { "utilisation": "100%" },
    "futures-usdtm":    { "utilisation": "50%" }   // where the vault trades futures too, as an OKX or Bybit vault does
  },
}
```

The `utilisation` cap multiplies onto your normal [budget cascade](../008-core-concepts.md#budget-cascade): a 60 % cap on `spot` means competition there can use at most 60 % of what the cascade would otherwise allocate.

**Chain vaults do not appear here.** The buckets this block caps are exchange account types, and a chain vault has none - what it holds is described by its own [`chainState`](050-blockchain-wallets.md) block instead. So a profile whose only vault is a chain vault has no `accountTypes` block at all, and naming one for a chain vault is refused when the profile loads.

## Scopes and scan units

In the core manual, each [round](../140-glossary.md#round) scans **assets**. Beyond spot, the *thing* a round iterates over depends on the account type. Rapid Hunter calls this the **scope** (or scan unit). There are seven:

| Scope | Iterates over | Used by |
| --- | --- | --- |
| `asset` | base asset symbol (e.g. `BTC`) | spot, funding, cross-margin |
| `tradePair` | a pair (e.g. `BTC/USDT`) | isolated margin |
| `contract` | a contract symbol (e.g. `BTCUSDT`) | futures, perpetuals |
| `address` | an owned address alias | chain sends, lending and staking |
| `holding` | an `(address, token)` pair | chain balances |
| `pool` | a DEX pool alias | DEX swaps and liquidity |
| `accountType` | a vault's account-type buckets, one unit per vault | cross-account allocation, earn targets |

The scope is normally **inferred** from the account type a block is routed to (cross-margin → `asset`, isolated → `tradePair`, futures → `contract`, chain caps → `address`/`holding`, DEX → `pool`). You rarely set it by hand; when you do, it's via the `route` qualifier below.

## Routing downstream blocks — the `route` object

Any metric, limit, order distribution, action, or target can carry an optional `route` to pin **which vault, account type, and scope** it operates on:

```jsonc
"route": {
  "vault":          "primary",        // alias; defaults to the "default" vault
  "accType":        "margin-cross",   // defaults to "spot"
  "scope":          "asset",          // usually inferred from accType
  "addressAlias":   "main",           // chain scopes only
  "tokenAlias":     "usdc",           // chain holding scope
  "poolAlias":      "uniUsdcEth",     // DEX scope
  "contractSymbol": "BTCUSDT",        // futures scope
  "earned":         "usdtFlex",       // earn readings only: an entry of the earned block
  "lent":           "wethLoan",       // lending readings only: an entry of the lent block
  "staked":         "ethStake"        // staking readings only: an entry of the staked block
}
```

Omit `route` entirely and a block targets the **default vault, spot account, asset scope** — i.e. the spot behaviour you already know. You only add the keys you need; everything else falls back to the default.

A route that names no vault acts on the default vault: the alias marked `default`, or, in a profile with no `vaults` block, the one vault the strategy runs on, which the engine calls `default`. This holds for transfers, loans, positions, chain calls, swaps and their targets, and for `earned` entries. `lent` and `staked` entries take the alias marked `default` the same way, but need a `vaults` block, as their vault must carry a `chainState` block.

## State-machine entry per scope

The **asset scope** (spot, cross-margin, funding) starts the [state machine](../080-states-and-start.md) exactly as the core manual describes — with `stateBeginBuy` / `stateBeginSell` / `stateBeginTags` / `stateBeginForbidden`. (Equivalently, you may nest those under a `stateBegin.asset` object: `{ "buy": …, "sell": …, "tags": …, "forbidden": … }` — the two forms are interchangeable; don't use both at once.) This is unchanged for spot.

The **other scopes do not use `stateBegin`.** Each starts from a **conventionally-named entry state** that you define in your own `states` block; the engine looks it up by a fixed name:

| Scope | Entry state(s) you define |
| --- | --- |
| `accountType`, `holding`, `address`, `pool`, `tradePair` | a state named `default` |
| `contract` (futures / perpetuals) | states named `long`, `short`, `flat` — the engine enters the one matching the **live position** side |

So a transfer, chain, or DEX profile defines a state called `default`; a futures profile defines `long` / `short` / `flat` (usually all routing to the same position-reconcile action):

```jsonc
// Transfer / chain / DEX (non-asset) profile — the engine enters at "default":
"metricsSimple": {
  "accountBalance": { "total": { "targetAsset": "USDT", "route": { "accType": "spot" } } }   // pinned: no asset is walked here
},
"states": {
  "default": { "check": "accountBalance.total >= 0", "onTrue": "topUpSpot", "onFalse": "misc.skip", "onUnknown": "misc.skip" }
}

// Futures (contract scope) — the engine enters at long / short / flat by live side:
"metricsSimple": {
  "position": { "markPrice": { "route": { "contractSymbol": "BTCUSDT" } } }                 // pinned to the contract
},
"states": {
  "flat":  { "check": "position.markPrice > 0", "onTrue": "reconcileBtcPerp", "onFalse": "misc.skip", "onUnknown": "misc.skip" },
  "long":  { "check": "position.markPrice > 0", "onTrue": "reconcileBtcPerp", "onFalse": "misc.skip", "onUnknown": "misc.skip" },
  "short": { "check": "position.markPrice > 0", "onTrue": "reconcileBtcPerp", "onFalse": "misc.skip", "onUnknown": "misc.skip" }
}
```

**Readings in these scopes.** No asset is walked in these scopes, so a reading about an asset, such as a balance or a market price, needs `targetAsset` in its declaration, and a position reading needs `route.contractSymbol`. Left unpinned it reads as unavailable, and the state takes `onUnknown` every round.

**Order and competition actions outside the asset scope.** A competition action, and a simple order action such as `ordersSideCurrent.cancel_all`, trades a tracked asset's pair. Reached from a `default` state it does nothing, and the unit's row in the round report names the action and says so. From the contract scope's `long`, `short` and `flat` states it runs for the **base asset of the contract**:

- The base is the venue's own name for it where the venue's catalog of contracts gives one; otherwise it is read off the symbol, so `BTCUSDT`, `BTC-USD-SWAP` and `ETH_USDT` give `BTC`, `BTC` and `ETH`. The base of every contract in the `positions` block is tracked from load, even when nothing selects it for trading. Where no tracked asset matches, the action does nothing and the unit's row names the contract.
- Its orders are worked out in coins of the asset, at its price per coin, and go to the venue counted in the contract's own size: on OKX's `BTC-USDT-SWAP`, which holds 0.01 BTC a contract, an order for 0.5 BTC goes out as 50 contracts, rounded down to the contract's step. What the venue took is read back in coins, so budgets, balances and the round report stay in coins. An inverse contract gets no orders, and the unit's row says why; a contract the vault does not list yet waits for its listing. A contract counted in a thousand coins (`1000PEPEUSDT`) matches no tracked asset, as its price is per thousand coins.
- The action prices and checks its orders against the coin's own market on the same vault, so it places orders only where the vault lists that market beside the contract, as the OKX, Gate.io, Bybit and Bitget vaults do. The KuCoin, MEXC, HTX and Kraken Futures vaults list no markets, so there it places nothing; a position there is closed through its target (see [Futures and Perpetuals](040-futures-and-perpetuals.md#converging-it--actionsposition)).
- The action runs for that asset as the asset scope would run it, but its orders take the contract's route: the `positions` entry's vault, account type and contract symbol.
- A distribution places orders only on the side its `side` names, and a `reduceOnly` one only where it closes the live position: a reduce-only sell on a long, a reduce-only buy on a short, sized from what the position holds and valued at its mark price. Each reduce-only order is checked against the coins the position holds, not against a spot holding, and cut to what is left of them, so a ladder never closes more than is held. On a flat contract a reduce-only distribution places nothing.
- An opening buy draws on the futures wallet the contract settles in, where the vault lists that asset among its futures balances. It aims at the asset's [budget](../030-assets-and-budget.md), its `compete` taken as a share of that wallet's worth or as an amount, up to its `max`, less the worth of the long already held, and it uses no more than the wallet has available. On a vault that keeps no such wallet it is budgeted from spot, as in the asset scope. A sell that is not reduce-only is still sized from, and checked against, what the vault holds of the coin on spot, so with none held there it places nothing; open a short with a position target.
- The asset's own standing orders are left alone, and no order is added on a side of the contract that already has one open, or had one placed in the last minute that the vault may not list yet.
- A simple order action has no side of its own here, so it runs on both sides of the asset. It cancels the asset's tracked orders, not the contract's, as the engine does not follow futures orders yet.

`misc.skip` and `misc.pause` work from any state and stay quiet. To close a futures position outright, a `flat` target on its `positions` entry, converged by its `actionsPosition`, remains the simplest way.

A profile that uses only non-asset scopes needs **no** `stateBegin` block at all — and since `useBuySide` / `useSellSide` default to `false`, no asset entry states are required either. (If you do include a `stateBegin` block, it must contain an `asset` sub-object.)

## Backwards compatibility

Everything above is opt-in. The minimum-viable spine is *nothing*: omit `vaults`, `accountTypes`, `route`, and `stateBegin`, and the strategy runs the single-default-vault, spot-account, asset-scope path the core manual documents. Add blocks only for the capabilities you want.

## What to watch

- **Exactly one** alias has `default: true`. Two defaults (or none, with multiple aliases) is an error.
- An alias's `requires` must match the attached vault — a mismatch stops the profile at startup, by design.
- `accountTypes` caps **utilisation**; it does not *fund* a bucket. Use [`actionsTransfer`](020-funding-and-transfers.md) to move balances.
- If a metric reads as unavailable, check that its `route` points at a vault the platform actually granted the capability for. Adding the capability to that alias's `requires` will not grant it — it only makes the shortfall stop the profile at startup instead of surfacing later.
- A non-asset scope starts from a state named `default` (or `long`/`short`/`flat` for the contract scope) — define it in `states`. `stateBegin` configures only the asset scope. The profile is checked for these when it loads, so a missing entry state is reported once at startup rather than failing silently on every round.
- Each of these scopes walks its state machine **once** per scan unit. What they declare is a target, and the direction is implicit in the gap between what is held and what was asked for, so there is no separate buy and sell side the way the asset scope has.

## Next

- [Funding and Transfers](020-funding-and-transfers.md) — the smallest new domain; exercises vaults, account types, and routing on their own.
- Companion profile: [`example-multi-vault-spine.jsonc`](../examples/example-multi-vault-spine.jsonc).
