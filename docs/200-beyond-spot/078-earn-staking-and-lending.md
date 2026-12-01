# Earn, Staking and Lending

> **Prerequisite:** [Vaults and Account Types](010-vaults-and-account-types.md). Earn targets live on exchange vaults and are walked by the asset scope or the `accountType` scope. Lending and staking targets live on chain vaults; see [Blockchain Wallets](050-blockchain-wallets.md) for the `chainState` block they build on.

Most exchanges offer **earn**: money set aside in an offering that pays a rate a year. A **flexible** offering can be taken out at any time; a **committed** one is locked for a number of days. A profile can name how much of an asset to keep in earn and in which offering, and an earn action brings it there round by round, like any other [target](../140-glossary.md#target-convergence).

Lending and staking on chains work the same way. A `lent` block names how much of a token an address keeps supplied to, or borrowed from, a lending arrangement (Aave v3, Spark), and a `staked` block how much it keeps staked (Lido, Rocket Pool); `actionsLending` and `actionsStaking` bring them there round by round, and a loan can be repaid by itself when its health factor falls. See [Lending and staking on chains](#lending-and-staking-on-chains).

## Where earn works

Money goes into and out of earn through the vault, on **Binance, Bitfinex, Bitget, Bybit, Crypto.com, Gate.io, Kraken, KuCoin, OKX and WhiteBit**. Gemini's holdings can be read, but money cannot be moved in or out through the vault, so an earn action there is refused. Bitfinex and WhiteBit give a holding back only whole; the others can give back part of it. On Bitfinex, money on offer and money lent but not yet used count as held, beside money lent and in use, so an earn action does not offer the same money twice; taking money back cancels an offer or closes a loan.

Require it on the vault alias with `capEarn`:

```jsonc
"vaults": {
  "aliases": {
    "main": {
      "default": true,
      "include": ["binance"],
      "exclude": [],
      "matchAuto": true,
      "matchManual": false,
      "tolerancePercentage": 1.0,
      "requires": { "capSpot": true, "capEarn": true }
    }
  }
}
```

## Keeping money in earn: the `earned` block

Declare one entry per asset and offering you want to keep money in:

```jsonc
"earned": {
  "usdtFlex": {
    "vault":   "main",                                  // optional; the default vault when left out
    "product": { "asset": "USDT", "kind": "flexible" },
    "target":  { "amountStrategy": "fixedQuantity", "amountValue": 500, "maxAmount": 1000 },
    "tolerance": "2%"
  },
  "usdtBest": {
    "product":   { "asset": "USDT", "kind": "best", "maxCommittedDays": 30 },
    "target":    { "amountStrategy": "fixedQuantity", "amountValue": "40%" },
    "tolerance": 5,
    "switchGap": "1%",                                  // move only for at least 1% more a year
    "switchAfterDays": 7,                               // and not again within 7 days
    "redeemCommittedEarly": false                       // leave a committed holding in until it matures
  }
}
```

| Field | Meaning |
| --- | --- |
| `vault` | A vault alias from the [`vaults` block](010-vaults-and-account-types.md#declaring-vaults--the-vaults-block). The default vault when left out, also in a profile with no `vaults` block. |
| `product.asset` | **Required.** The asset put into earn, as the vault names it. |
| `product.kind` | Which offering the money goes into. `flexible`: the best-paying offering that can be taken out at any time. `committed`: the best-paying offering locked for exactly `committedDays` days. `best`: the best-paying offering that is flexible or locked for at most `maxCommittedDays` days (flexible only when that is left out). |
| `product.productId` | Instead of `kind`, one offering by the venue's own id. Writing both is refused. |
| `product.committedDays` | Required with `committed` and read only there. A whole number of 1 or more; a lock of no days is a flexible offering. |
| `product.maxCommittedDays` | Read only with `best`. A whole number of days, 0 or more. |
| `target.amountStrategy` / `amountValue` | How much to keep in earn. `fixedQuantity`: an amount of the asset, or a percentage of what the asset comes to on the vault. `fixedNotional`: a value in the vault's portfolio asset, or a percentage of the asset's value on the vault; it needs the asset's last price against the portfolio asset. `fromMetric` / `fromExpression`: computed, see below. |
| `target.maxAmount` | Optional cap, a number or a percentage of what the asset comes to on the vault. It wins over the target. |
| `tolerance` | **Required.** A number, or a percentage of the target. Within it nothing is put in or taken out. |
| `switchGap` | Read only with `best`. How much more a year another offering must pay before money moves to it, as a fraction like the rates (`0.01`) or as `"1%"`. Defaults to 0. |
| `switchAfterDays` | Read only with `best`. Days to wait after a move before the next one. Defaults to 0. |
| `redeemCommittedEarly` | Optional, `false` when left out. A committed holding is left in until it matures, also where the venue would let it out early, and a holding whose maturity the venue does not state counts as not yet matured. Set `true` to let a lower target or a better offering take a committed holding out early wherever the venue allows it, giving up whatever the venue keeps back for that. Refused on an entry that can hold only flexible offerings: `flexible`, or `best` with `maxCommittedDays` left out or 0. |

What the asset "comes to on the vault" is its spot balance plus what is held in earn, where the venue's balance does not already include earn. Unknown keys are refused at load, so a misspelled field never goes unnoticed.

A [computed amount](030-margin-trading.md#computed-amounts) reads its metrics for the asset being walked. Reached from an asset state, an earn action hands it that asset. Reached from the `default` state there is no walked asset, so it can read constants, pinned readings (such as one with `route.earned`) and readings that never look at an asset, as elsewhere in Part II.

## Bringing it there: `actionsEarn`

```jsonc
"actionsEarn": {
  "keepUsdtFlex": { "earned": "usdtFlex" }   // one entry, a list ["usdtFlex", "usdtBest"], or leave it out for all of them
}
```

`earned` names the entries the action keeps. Leave it out to keep every entry of the `earned` block. A name the block does not declare is refused at load, and so is an `actionsEarn` in a profile with no `earned` block.

Each time the action runs, it makes at most one move per entry:

| Situation | What it does |
| --- | --- |
| Short of the target, beyond the tolerance | Subscribes into the best-paying open offering the entry chooses from, no more than the offering takes and the wallet has free, rounded down to the offering's step. Below the offering's minimum it waits until there is more. With no open offering to choose, the entry fails with a message saying so. |
| Over the target, beyond the tolerance | Redeems from the worst-paying holding the entry chooses from that can give money back, a committed one only once it has matured unless the entry sets `redeemCommittedEarly`, taking it out whole when the excess is all that is left of it or more. On a venue that gives holdings back only whole, a holding larger than the excess plus the tolerance is left alone, and the one chosen is always asked for whole. |
| Within the tolerance, `best` only | When an open offering pays at least `switchGap` more a year than a holding, and `switchAfterDays` have passed since the last move, takes the worst-paying such holding out whole, a committed one only on the same terms as above. Once the money shows in the wallet, a later round puts it into the better offering. |

After a move, the entry waits two minutes and reads its holdings afresh before it is weighed again, so a venue that is slow to show a new holding is not paid into twice. A move the venue refused, or whose answer was lost, waits the same way, since it may still have reached the venue, and the holdings and the wallet are read again. Holdings are read at most once a minute, per asset, or once for all of them on a venue that lists every holding at once; offerings are read every five minutes, and again right before a subscribe. A committed holding stays in until it matures, and so does one the venue cannot give back yet, so a lower target may not be reached until then. Where the venue's own amount still counts what it is already handing back (Kraken while a holding unbonds or waits to leave, KuCoin while a redemption is processed, OKX while an on-chain earn order is redeemed, whole or in part, and Bybit while a fixed-term holding is let out early), the entry counts each holding less that part, so it does not ask for the same excess again, and sizes a redeem on what is left. What the asset comes to on the vault still counts that part until it lands. In [fake mode](../140-glossary.md#fake-mode) both moves are held back: the action runs its checks, answers success and sends nothing.

### Where it runs

- **From an asset state**, the action keeps the entries whose asset is the asset being walked, on whichever vault each names.
- **From the `default` state**, it is walked by the `accountType` [scope](010-vaults-and-account-types.md#scopes-and-scan-units), one unit per vault that has an entry, and each unit keeps its own vault's entries. A profile with an `earned` block and an earn action walks this scope even with no `accountTypes` block. The target has no direction, so it is kept once per unit, not per side. A transfer action reached from this scope acts only on its own vault's unit, and only in a profile with an `accountTypes` block, as before.

```jsonc
"states": {
  "default": {
    "check":     "earnOffers.bestRatePerYear > 0.03",   // only while some USDT offering pays more than 3% a year
    "onTrue":    "keepUsdtFlex",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
}
```

## Readings: `earned` and `earnOffers`

Two groups of [simple metrics](../040-metrics/020-simple-metrics.md) read the holdings and the offerings:

```jsonc
"metricsSimple": {
  "earned": {
    "subscribed":  { "route": { "earned": "usdtFlex" } },   // what the entry holds
    "ratePerYear": { "route": { "earned": "usdtFlex" } }
  },
  "earnOffers": {
    "bestRatePerYear": { "targetAsset": "USDT", "maxCommittedDays": 30 }
  }
}
```

| Reading | Value |
| --- | --- |
| `earned.subscribed` | The amount of the asset held in earn. |
| `earned.redeemable` | Of that, what the venue would let out now, a committed holding it lets out early included. |
| `earned.ratePerYear` | What the holdings pay a year, as a fraction (`0.05` is 5%), weighted by amount. Unavailable with nothing held. |
| `earned.committedDays` | The longest lock among the holdings, 0 when all of it is flexible. Unavailable with nothing held. |
| `earned.maturesInSecs` | Seconds until the first locked holding comes free, 0 once it is due. Unavailable with no locked holding. |
| `earned.canSubscribe` | `1` when the offering money would go into now is open, `0` otherwise. Without `route.earned`, `1` when any offering in the asset is open. |
| `earned.minimumAmount` | The smallest amount the offering money would go into now takes. Without `route.earned`, that of the best-paying open offering. |
| `earnOffers.bestRatePerYear` | The best rate a year among the asset's open offerings, as a fraction. |
| `earnOffers.bestCommittedDays` | The lock of that best offering, 0 when it is flexible. |

The holdings readings (`subscribed`, `redeemable`, `ratePerYear`, `committedDays`, `maturesInSecs`) are unavailable, not 0, on a vault whose venue offers no reading of its earn holdings, and the offerings readings likewise on one whose venue lists no offerings.

What a reading is about:

- **`route.earned`** pins a reading to an entry of the `earned` block: its vault, its asset and the offerings it chooses from. A pinned reading answers in every scope. Naming another vault than the entry's, with `route.vault` or `targetVault`, is refused when the strategy starts, and so is a name the block does not declare.
- **Without it**, a reading covers all of one asset's holdings or offerings on the reading's vault: the asset being walked in the asset scope, or the one named with `targetAsset`. Outside the asset scope a reading with neither is unavailable.
- **`maxCommittedDays`**, on the `earnOffers` readings only, counts only offerings that are flexible or locked for at most that many days. It is refused on the `earned` readings and together with `route.earned`, whose entry already says which offerings count.

The readings use the same reading cycle as the action, so a round that reads and then acts asks the venue once.

## Money on its way out

When the venue is already handing part of a holding back, the vault's earn holdings in the platform show that part in a **Redeeming** column beside the amount, in the holdings list and in the redeem form's holding picker. Binance's locked products, OKX's on-chain earn, Bybit's fixed-term products, KuCoin, Gate.io and Kraken fill it; elsewhere it reads 0, as the venue states no such figure.

A stake or subscription still settling shows in a **Settling** column of the extended layout: the part of the amount the venue does not let be taken back yet. Crypto.com fills it from its pending stake. A redeem asks for no more than is free, the amount less what is settling, and less what is being handed back where the venue still counts that part.

Where the venue's amount still counts that part, as on Kraken, KuCoin, OKX and Bybit, a redeem started from the platform that asks for more of a holding than is left once it is taken off is refused with the reason, naming how much is already on its way out. Asking for the whole holding works as before.

## Payouts in the vault's transactions

The interest and rewards earn holdings pay out are kept as **Earn Reward** transactions in the vault's transactions, in the earn account, each with the offering it was paid on, what the venue calls the payout, its rate where the venue gives one, and its worth in the portfolio asset. The node reads them from the venue's own payout history:

| Venue | What is read |
| --- | --- |
| Binance | Flexible rewards of every kind, and locked rewards |
| Bitfinex | Interest paid into the funding wallet |
| Bitget | Interest paid on flexible and fixed savings |
| Bybit | Flexible yield, once settled |
| Crypto.com | Staking rewards |
| Gate.io | Lending dividends |
| Gemini | Staking interest |
| Kraken | Earn rewards, and older staking rewards |
| OKX | Savings interest |
| WhiteBit | Interest on fixed plans |

KuCoin keeps no history of earn interest, so its payouts are not recorded. OKX's committed products and Bybit's fixed-term ones pay with the redemption and list no payouts of their own.

Payouts are read only while the vault holds something in earn, and until the time it held something has been read, whether or not a strategy drives the vault; a vault holding nothing asks for none. They are read at most once an hour, up to a moment two hours back so the venue has posted them all. The first reading reaches back as far as one request covers, a day on OKX, Kraken and Crypto.com and a week elsewhere, and a long gap is filled one window an hour. Each payout is recorded once, however often it is read. A reading the venue refuses waits an hour, then twice as long each time, at most six hours, and the first lasting refusal of a run is told to the platform as a warning. A vault whose API key is not granted earn asks for no payouts at all.

## Lending and staking on chains

### Where it works

| Family | Arrangement | Chains |
| --- | --- | --- |
| Lending | `aave-v3` | Ethereum, Arbitrum, Avalanche, Base, BNB Chain, Celo, Gnosis, Linea, Optimism, Polygon, Scroll, Sonic |
| Lending | `sparklend` | Ethereum, Gnosis |
| Staking | `lido`, `rocketpool` | Ethereum |

A vault offers these arrangements only when it is granted `capLending` or `capStaking`; require them on the alias so a vault without them stops the profile at startup. Every entry names a vault declared in the [`vaults` block](010-vaults-and-account-types.md#declaring-vaults--the-vaults-block) that has a [`chainState`](050-blockchain-wallets.md) block of its own, the alias marked `default` when left out, and an address from that block. The vault must hold the address's signing key, as every move is a transaction the address signs.

### Keeping money lent: the `lent` block

```jsonc
"chainState": {
  "eth": {
    "addresses":     { "main": { "address": "0xabc…", "isPrimary": true } },
    "trackedTokens": {
      "usdc": { "assetId": "0xA0b8…", "label": "USDC" },
      "weth": { "assetId": "0xC02a…", "label": "Wrapped Ether" }
    }
  }
},

"lent": {
  "usdcSupply": {
    "vault":       "eth",                     // optional; the default vault when left out
    "address":     "main",                    // optional; the vault's primary address, or its only one
    "arrangement": "aave-v3",
    "token":       "usdc",                    // a tracked token of the same vault
    "supplied":    { "amountStrategy": "fixedQuantity", "amountValue": "80%", "maxAmount": 20000 },
    "tolerance":   "2%"
  },
  "wethLoan": {
    "vault":       "eth",
    "arrangement": "aave-v3",
    "token":       "weth",
    "borrowed":    { "amountStrategy": "fixedQuantity", "amountValue": 1.5 },
    "tolerance":   0.05,
    "minHealthFactor":    1.5,                // under this, repay first
    "targetHealthFactor": 1.8                 // repay up to this, and borrow or withdraw no further
  }
}
```

| Field | Meaning |
| --- | --- |
| `vault` / `address` | Where the money is kept. Left out: the default vault, and its address marked `isPrimary` or its only one. With several addresses and none primary, name it. |
| `arrangement` | **Required.** `aave-v3` or `sparklend`, as the vault's chain offers it. A lending action keeping an entry whose arrangement the chain does not offer is refused when the strategy starts, naming the ones it does offer. |
| `token` | **Required.** A token alias from the same vault's `trackedTokens`. The chain's own money is lent through its wrapped token, so a token whose `assetId` is `native` is refused. |
| `supplied` | How much of the token to keep supplied, written like every other [amount](030-margin-trading.md#computed-amounts), with an optional `maxAmount` cap that wins over it. A percentage, of the amount or of the cap, is of what the address has of the token, in the wallet and supplied. |
| `borrowed` | How much of the token to keep borrowed, written the same way. It has nothing to take a share of, so a percentage amount or cap is refused. |
| `tolerance` | Required with `supplied` or `borrowed`, and refused without them. A number, or a percentage of the target. Within it nothing moves. |
| `minHealthFactor` / `targetHealthFactor` | Optional, and only together. Each is a number above 1, the target above the minimum. See [The health factors](#the-health-factors). |

An entry has to keep something: `supplied`, `borrowed` or the two health factors. Two entries keeping the same token at the same address and arrangement would undo each other, so the second is refused at load, as are unknown keys and an address or token the vault's chain block does not declare.

### The health factors

An arrangement's **health factor** is the address's collateral, scaled down by the arrangement's liquidation threshold, divided by its debt. At 1 or below, the loan may be liquidated. An entry that declares `minHealthFactor` and `targetHealthFactor` guards it:

- **Under the minimum, the action repays.** Before any other move on the address, it repays the entry's token toward the target, sizing the repay from the position's own figures: a debt `D` of the token at health factor `h` is repaid by `D * (1 - h / target)`. No more than the wallet holds is repaid. Where the token is only part of the debt, that falls short of the target, and the next turn repays again, never past it. With none of the token in the wallet, the round reports the health factor and that there is nothing to repay with.
- **A borrow or a withdrawal stops at the target.** While something is borrowed, a borrow toward `borrowed` takes no more than keeps the health factor at the target, and so does a withdrawal of supplied money that backs the loan. An address that owes only in other tokens cannot size a first borrow of this one against the target, so that borrow fails with a message saying so. An address that owes nothing yet makes its first borrow without this limit.

Name the factors on the entry of the token the address borrows: an entry repays only its own token's debt. The repay happens when a lending action that keeps the entry runs, so route a state to it on every round where the loan matters.

### Keeping money staked: the `staked` block

```jsonc
"staked": {
  "ethStake": {
    "vault":        "eth",                    // optional, as for "lent"
    "address":      "main",                   // optional, as for "lent"
    "arrangement":  "lido",                   // lido | rocketpool
    "target":       { "amountStrategy": "fixedQuantity", "amountValue": 2 },
    "tolerance":    0.05,
    "keepInWallet": 0.02                      // left in the wallet for fees; 0.01 when left out
  }
}
```

The amount is in the chain's own money (ETH), and a percentage is of what the address has, in the wallet and staked. An amount written as a worth (`fixedNotional`) is priced through a token of the vault whose `assetId` is `native`, so declare one: an entry whose target is written as a worth is refused at load when the vault's chain block has none. `target` is optional: without it the entry only claims what the arrangement has settled. `tolerance` is required with `target` and refused without it, and `keepInWallet` is zero or more. Two entries keeping the same stake at the same address are refused.

### Bringing them there: `actionsLending` and `actionsStaking`

```jsonc
"actionsLending": { "keepLent":   { "lent":   ["usdcSupply", "wethLoan"] } },   // or one name, or leave it out for all
"actionsStaking": { "keepStaked": { "staked": "ethStake" } }
```

An action keeps the entries it names, or every entry of its block when it names none. A name the block does not declare is refused at load, and so is an action in a profile without the block. Any other key, a `limits` block included, is refused.

Each time an action runs it makes at most one move per address:

| Action | What it does, in this order |
| --- | --- |
| Lending | Repays any entry under its minimum health factor. Otherwise, short of `supplied` beyond the tolerance, supplies what the wallet holds up to the gap; over it, withdraws the excess. Then, short of `borrowed`, borrows the gap; over it, repays from the wallet. Withdrawing all and repaying all use the arrangement's own word for all, so the interest accrued to the moment goes too; a repay of everything does so only when the wallet holds the debt and a tenth of a per cent more. |
| Staking | Claims a request the arrangement has settled. Otherwise, short of the target, stakes the gap, keeping `keepInWallet` back; too little to stake waits. Over it, asks for the excess back once the arrangement takes requests, all of it as read when the target is 0. Lido takes at most 1,000 stETH a request, so a larger amount goes as several requests in one instruction, at most 100 of them; more than that is refused with the limit named. Each request is claimed in turn once Lido has settled it. |

Every move is a transaction the address signs. An allowance is read before it is granted, and granted only when short (set to 0 first where the token insists); a move the chain's estimate says would fail is refused before any fee is spent; the vault keeps a record of each transaction and settles it from its receipt. After a move the address waits for the receipt and 30 seconds more before its next one. A move whose answer was lost on the way, to a timeout or an answer that could not be read, may still have reached the chain, so it is followed the same way, by its own transaction hash, rather than sent again behind itself. A move the chain refused, or one that could not be built or signed, waits two minutes, and the position is read again. A move not confirmed within 30 minutes is given up on, and the round says so. Positions are read at most once a minute per address and arrangement, and again after each move lands. In [fake mode](../140-glossary.md#fake-mode) every move is held back.

Where an action runs decides which entries it keeps:

- **From an asset state**, the entries whose token, or staked asset as the arrangement names it, is the asset being walked.
- **From the `default` state**, walked by the `address` [scope](010-vaults-and-account-types.md#scopes-and-scan-units) (one unit per address in a `chainState` block), the entries on that address; by the `holding` scope, those on its address (and, for lending, in its token); by the `accountType` scope, those on its vault. The targets have no direction, so they are kept once per unit.

A [computed amount](030-margin-trading.md#computed-amounts) here is worked out with no walked asset, wherever the action runs, so it reads constants, pinned readings and readings that never look at an asset.

### Readings: `lent` and `staked`

```jsonc
"metricsSimple": {
  "lent": {
    "healthFactor": { "route": { "lent": "wethLoan" } },
    "borrowed":     { "route": { "lent": "wethLoan" } }
  },
  "staked": {
    "amount":       { "route": { "staked": "ethStake" } }
  }
}
```

| Reading | Value |
| --- | --- |
| `lent.healthFactor` | The address's health factor under the entry's arrangement. Unavailable while nothing is borrowed. |
| `lent.supplied` | How much of the entry's token is supplied, 0 when none. |
| `lent.borrowed` | How much of the entry's token is borrowed, 0 when none. |
| `lent.supplyRatePerYear` | What supplying the token earns a year, as a fraction. Unavailable while the address has nothing of the token there. |
| `lent.borrowRatePerYear` | What borrowing the token costs a year, as a fraction. |
| `staked.amount` | What the stake is worth now, in the chain's own money. |
| `staked.pendingRequests` | What has been asked back and is still queued. |
| `staked.claimable` | What the arrangement has settled and is waiting to be claimed. |

A lending position is read whole or not at all: when any of the address's currencies cannot be read, the `lent` readings report the failure rather than reading 0, and so do the readings of an entry whose token the arrangement does not list.

Each reading follows the entry its route names with `route.lent` or `route.staked`, and answers in every scope. Leaving the route out, naming an entry the block does not declare, or naming another vault than the entry's is refused when the strategy starts. The readings use the same reading cycle as the actions.

### Tasks and warnings outside a strategy

The same moves can be started by hand as **tasks on a vault in the platform**: stake, request unstake and claim on Lido and Rocket Pool; supply, withdraw, borrow and repay on Aave v3 and Spark. They read what the chain will do before they act: a paused or full Lido stake is refused with the limit named, an allowance already granted is not granted again, and withdraw all and repay all are available.

The node also reads each address's lending position every five minutes, its health factor included, and tells the platform when a loan draws near liquidation: a warning the first time the health factor falls under 1.25, and an error the first time it falls under 1.1, naming the address, the arrangement and the factor. Each level is told once on the way down; a loan that recovers above 1.35 can be warned about again. A position with no loan, or a factor that could not be read, gives no warning. The warnings repay nothing by themselves; a loan is repaid on its own only by a strategy whose `lent` entry declares the health factors, as [above](#the-health-factors).

## What to watch

- Rates are fractions: `0.05` is 5% a year, and so is a `switchGap` of `0.05`. Write `"5%"` if you prefer.
- A committed holding stays in until it matures, so a lower target waits for it, unless the entry sets `redeemCommittedEarly` and the venue lets the holding out early.
- An earn action stops at the first entry that fails, so the entries after it wait for its next run.
- The two-minute wait after a move, accepted or not, is per entry; several entries on one asset each move once per pass.
- Fake mode holds subscribes and redeems back, so a paper run shows the decisions, never the interest. It holds lending and staking moves back the same way.
- A health factor is guarded only while a lending action that keeps the entry runs. Route a state to it every round, and keep `targetHealthFactor` well clear of `minHealthFactor`, since each repay is one transaction and the next waits for its receipt.
- A Lido request to unstake waits in Lido's queue before it can be claimed; `staked.pendingRequests` shows what is still waiting. Rocket Pool pays back at once, but only while it holds enough to cover the stake, so until then the excess stays staked.

## Next

- [Metrics and Limits Reference](080-metrics-and-limits-reference.md): the full catalog of new metric groups, `earned`, `earnOffers`, `lent` and `staked` among them.
