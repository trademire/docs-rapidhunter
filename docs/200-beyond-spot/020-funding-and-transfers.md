# Funding and Transfers

> **Read first:** [Vaults and Account Types](010-vaults-and-account-types.md). This page uses vault aliases, account types, and the `route` qualifier from there.

A single exchange account is really several wallets: a non-trading **funding** wallet where deposits arrive, and trading wallets for spot, margin, and futures. Rapid Hunter can move money between these wallets for you — and between sub-accounts — so each part of your strategy always has the funds it needs. This is the simplest place to meet the idea behind every advanced feature: **you describe the balance you want, and Rapid Hunter keeps it that way.**

## The funding wallet

Deposits land in the funding wallet (`funding`, or its variants `funding-crypto` / `funding-fiat`), and withdrawals leave from it. The funding wallet does not trade. So a typical flow is: deposit arrives in funding → you move working capital into a trading wallet (spot, margin, or futures) → you trade → you sweep profits back to funding.

## Moving money — `actionsTransfer`

You do not write out individual transfers. Instead you state the balance you want a wallet to hold, and Rapid Hunter tops it up — or trims it — until the wallet matches. A transfer rule looks like this:

```jsonc
"actionsTransfer": {
  "topUpSpot": {
    "route":        { "vault": "primary" },  // optional; uses the default vault if omitted
    "from":         "funding",                // take money from here
    "to":           "spot",                   // put it here
    "asset":        "USDT",                   // which asset to move, or "*" for all (required)
    "target":       "1000",                   // the balance you want in the destination wallet
    "tolerance":    "50",                      // leave it alone while it is within 50 of target
    "stepStrategy": "deltaToTarget",          // move the shortfall toward the target
    "side":         "to-positive",            // only ever top the destination up (see below)
    "rateFactor":   1.0                        // speed multiplier, and it has to be stated
  }
}
```

| Setting | What it does |
| --- | --- |
| `from` / `to` | The wallets (account types) money moves between. |
| `asset` | The asset to move, or `"*"` for all tracked assets. **Required** — see [Which asset moves](#which-asset-moves). |
| `target` / `tolerance` | The balance you want in the `to` wallet, and how far off it may drift before Rapid Hunter acts. |
| `stepStrategy` | How it steps toward the target. `deltaToTarget` moves the shortfall; `setTarget` aims straight at the target. (`fixedValue` and `fixedPercent` are also accepted, for fixed-size steps.) |
| `side` | Which direction money may move. See [Which direction](#which-direction). |
| `fromSubAccount` / `toSubAccount` | Optional sub-account names — see [Sub-accounts](#sub-accounts). |
| `rateFactor` | A multiplier on the per-round speed, as with competition actions. It has no default and must be stated. |

**How a target is read.** A plain number is an absolute amount, so `"1000"` means "1000 of the asset". A percentage such as `"50%"` is measured against the **source** wallet's current balance — "move enough so the destination holds 50% of what the `from` wallet has".

**When it acts.** Each round, Rapid Hunter looks at the real balance in the destination wallet and compares it to your target. If they differ by more than the tolerance, it makes a single move to close the gap. If the wallet is already within tolerance, it does nothing at all — no transfer, no fee. You can therefore leave the rule running every round; it stays quiet until the balance actually drifts.

### Which asset moves

The `asset` setting is **required**, and takes one of two forms:

- **Name one asset** (e.g. `"USDT"`) and the rule manages just that asset.
- **Write `"*"`** and the rule manages **every asset you are tracking**. Rapid Hunter goes through your assets one at a time and brings the destination wallet to target for each — so a single rule can keep your whole portfolio's balances aligned across wallets, without you listing every asset.

Leaving it out is refused. On a rule that moves money, silence and "everything" must not be the same input: the wildcard has to be written on purpose, so that a forgotten field cannot quietly widen a transfer to the whole portfolio.

### Which direction

The `side` setting limits which way money is allowed to move:

| `side` | Money may move… | Use it for |
| --- | --- | --- |
| `to-positive` | only **into the destination** (top it up) | a floor: "keep at least this much here" |
| `from-positive` | only **back to the source** (drain the destination) | returning idle funds to a home wallet |
| `either` *(default)* | whichever way reaches the target | keeping a wallet at an exact balance |

So a "keep 1 000 USDT in spot" rule uses `to-positive`: if spot dips below target it is topped up, and if it happens to hold more, the rule leaves it be.

## Deciding when to move

A transfer only happens when your [state machine](../080-states-and-start.md) sends the wallet to it, just like placing an order. A state's `check` is a condition written from your [metrics](080-metrics-and-limits-reference.md#new-metric-groups-metricssimple) — the same kind of expression you already use for spot, built from metrics and constants. Because the transfer **already stays quiet while it is within tolerance**, the `check` is simply your permission to manage it: often just "act once the balances are known", though you can put any condition here (for example, only move money in calm markets).

```jsonc
"metricsSimple": {
  "accountBalance": {
    "total": { "targetAsset": "USDT", "route": { "accType": "spot" } }   // the USDT in the spot wallet
  }
},
"states": {
  "default": {                                   // accountType-scope profiles enter at the state named "default"
    "check":     "accountBalance.total >= 0",    // a metric condition (here: proceed once balances are known)
    "onTrue":    "topUpSpot",                     // refer to the transfer by its name
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
}
```

Three things to note:

- The `check` uses a **metric** (`accountBalance.total`), never a limit. State conditions are always built from metrics and constants.
- `onTrue` names the transfer directly (`"topUpSpot"`), the same way a spot state names a competition action.
- The reading names the asset it is about with `targetAsset`. No asset is walked in the `accountType` scope, so an unpinned `accountBalance.total` reads as unavailable, the state takes `onUnknown`, and the transfer never runs.

Moving money between wallets happens in the `accountType` [scope](010-vaults-and-account-types.md#scopes-and-scan-units), whose entry point is the state named **`default`** — so there is no `stateBegin` block (see [State-machine entry per scope](010-vaults-and-account-types.md#state-machine-entry-per-scope)). To manage several wallets, chain the conditions (from `default`, send `onFalse` to another state that checks the next wallet) — the first wallet that needs attention is handled, and the round moves on.

The scope walks one unit per vault: each vault with an [`accountTypes`](010-vaults-and-account-types.md#the-accounttypes-block--utilisation-caps) entry, and each vault a transfer routes to. A transfer acts only on its own vault's unit, so with several vaults each transfer runs once per pass, on its vault, whichever unit the state machine is walking. A profile needs an `accountTypes` block for its transfers to move anything: without one they do nothing, even when [earn](078-earn-staking-and-lending.md) entries make the scope walk.

## Sub-accounts

Many exchanges let one account hold **sub-accounts**. Rapid Hunter can move money between the main account and a named sub-account by adding `fromSubAccount` / `toSubAccount`:

```jsonc
"actionsTransfer": {
  "fundDeskA": {
    "route":         { "vault": "primary" },
    "from":          "spot", "fromSubAccount": "",        // empty = the main account
    "to":            "spot", "toSubAccount":   "deskA",   // a named sub-account
    "asset":         "USDT",
    "target":        "5000",
    "tolerance":     "100",
    "stepStrategy":  "deltaToTarget",
    "side":          "to-positive"
  }
}
```

An empty (or missing) sub-account name means the main account. Rapid Hunter picks the right path from which names you fill in, and each path needs its own permission on the vault:

| `fromSubAccount` | `toSubAccount` | Path | Permission |
| --- | --- | --- | --- |
| empty | empty | main ↔ main (between wallets) | `capTransferMain2Main` |
| empty | set | main → sub | `capTransferMain2Sub` |
| set | empty | sub → main | `capTransferSub2Main` |
| set | set | sub → sub | `capTransferSub2Sub` |

(Withdrawing off the platform entirely is a separate, on-chain step — see [Blockchain Wallets](050-blockchain-wallets.md) — and needs `capTransferExternal`.) Add whichever permissions you use to the vault alias's `requires` block.

## Reading wallet balances

To let the state machine see how full a wallet is, declare the `accountBalance` metrics. Each one names the asset it reads (`targetAsset`) and the wallet (`route.accType`); a reading without a wallet is refused at load, and one without an asset reads as unavailable outside the asset scope:

```jsonc
"metricsSimple": {
  "accountBalance": {
    "total":  { "targetAsset": "USDT", "route": { "accType": "spot" } },   // everything in the wallet
    "free":   { "targetAsset": "USDT", "route": { "accType": "spot" } },   // available for new orders or transfers
    "locked": { "targetAsset": "USDT", "route": { "accType": "spot" } }    // tied up in open orders or collateral
  }
}
```

`borrowed` (the borrowed portion, on margin wallets) and `equityShare` (this wallet's share of the vault's main-asset value) are declared the same way. A metric's name is its group and field, so each field reads one asset in one wallet; read another with a [derived metric](../040-metrics/030-derived-metrics.md) that overrides `targetAsset` and `route`.

> **Availability.** `total`, `free`, and `locked` are filled in wherever the exchange reports them. `borrowed` and `equityShare` are off by default and best treated as informational.

## Examples to copy

- [`example-cross-account-transfer.jsonc`](../examples/example-cross-account-transfer.jsonc) — keep a 1 000 USDT floor in the spot wallet, topped up from funding.
- [`example-sub-account-transfer.jsonc`](../examples/example-sub-account-transfer.jsonc) — fund a `deskA` sub-account from the main account.

## Common mistakes

- **It moves the wrong way (or not at all).** Check `side`: `to-positive` only fills the destination, `from-positive` only empties it. For a "keep at least X" floor you want `to-positive`.
- **It transfers constantly.** Your `tolerance` is too tight for normal balance wobble — widen it.
- **A percentage target surprises you.** `"50%"` is 50% of the **source** wallet, not of your whole portfolio. Use a plain number for a fixed amount.
- **Nothing happens.** Make sure the path's `capTransfer…` permission is listed in the vault's `requires`, and that the state's `check` is reaching `onTrue`.

## Next

- [Margin Trading](030-margin-trading.md) — borrowing against your balance, with health checks.
