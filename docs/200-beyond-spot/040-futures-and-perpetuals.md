# Futures and Perpetuals

> **Prerequisite:** [Vaults and Account Types](010-vaults-and-account-types.md). Futures use the `futures-*` / `perpetuals-*` account types, the `contract` scope, and the `route` qualifier.

A futures or perpetual **position** is the cleanest example of the target-and-converge model. You do not place position orders by hand; you **declare the position you want** — side, size, leverage, margin mode — and the strategy emits whatever orders move the live position toward it.

## Account types and contracts

A vault can host several futures account types in parallel: `futures-usdtm`, `futures-coinm`, `futures-usdcm`, and the perpetual swaps `perpetuals-usdtm` / `perpetuals-coinm`. Each scans in the `contract` [scope](010-vaults-and-account-types.md#scopes-and-scan-units) — the scan unit is a `contractSymbol` such as `BTCUSDT`. Each venue files its contracts under one of them. The USDT-margined perpetuals of Binance (`BTCUSDT` and the like, on its `binance-futures-usdtm` vault), Bybit, OKX, KuCoin, Gate.io, Bitget, MEXC, BingX, Kraken Futures, WhiteBit, Bitfinex, HTX, HitBTC and Crypto.com trade under `futures-usdtm`, beside their dated contracts, while `perpetuals-usdtm` serves Phemex, which keeps perpetuals apart. Hyperliquid, Backpack and Coinbase International trade their USDC-margined perpetuals under `futures-usdcm`, Deribit every contract under `perpetuals-coinm`, and Bybit its inverse contracts under `futures-coinm`. Declare the matching capability on the vault alias (`capFuturesUSDTM` for `futures-usdtm`, `capPerpetualsUSDTM` for `perpetuals-usdtm`, …). The platform's contract listing files each contract the same way, so a contract picked there, or in a strategy's contract dropdown, carries the account type its vault trades it under: a USDT-margined perpetual is listed under `futures-usdtm`.

**Vaults that trade futures alone.** Binance's `binance-futures-usdtm` vault and the KuCoin, MEXC, HTX and Kraken Futures vaults have no spot side, so nothing asks them for spot balances or spot orders. The KuCoin, MEXC, HTX and Kraken Futures vaults list no spot markets either: a strategy starts on them without any, their asset scope has nothing to walk, and their contract scope runs on what the futures side gives, the contract listing, positions, funding readings and the futures wallet. A reading that needs a spot market reads as unavailable there.

**Bitcoin on KuCoin and Kraken Futures.** Both venues write Bitcoin as XBT, in contract symbols such as `XBTUSDTM` and `PF_XBTUSD`. The vault reads it as BTC, as the platform's contract listing does: a contract's base and settlement, the futures wallet and funding payments all say BTC. Write the contract symbol as the venue spells it and the asset as `BTC`. A Kraken Futures inverse contract, such as the `PI_XBTUSD` perpetual, settles in its base, Bitcoin.

## Positions as a resource — the `positions` block

Declare one entry per intended position:

```jsonc
"positions": {
  "btcPerpLong": {
    "route":          { "vault": "primary", "accType": "futures-usdtm" },
    "contractSymbol": "BTCUSDT",
    "target": {
      "side":                 "long",           // long | short | flat
      "sizeStrategy":         "fixedNotional",  // fixedNotional | fixedQuantity | fromMetric | fromExpression
      "sizeValue":            "80%",            // a worth: 80% of the futures account's equity
      "leverage":             5,
      "marginMode":           "isolated",       // cross | isolated
      "marginAmountStrategy": "fixedNotional",  // isolated only; refused with cross
      "marginAmountValue":    "50%",            // isolated only, refused with cross: 50% of the equity, as money
      "positionMode":         "one-way"         // one-way | hedge
    },
    "tolerance": { "size": "5%", "leverage": 0, "margin": "5%" }
  }
}
```

| Field | Meaning |
| --- | --- |
| `contractSymbol` | The venue's contract identifier (e.g. `BTCUSDT`, `BTC-USD-SWAP`). |
| `target.side` | `long`, `short`, or `flat`. `flat` means "be out of this contract". Anything else is refused at load, `one-way` included: one-way is the account's position mode, set with `positionMode`. |
| `target.sizeStrategy` / `sizeValue` | The desired size, counted in contracts. `fixedNotional` is a worth, a value in the settlement currency or a percentage of the futures account's equity, turned into contracts at the worth of one contract: its price times its contract size on a linear contract, its contract size in the quote on an inverse one, so a contract of one coin converts at its price. The price is the live position's mark, or the contract's last traded price while nothing is open, and the contract size comes from the vault's list of contracts, so a contract the vault does not list yet is refused with a message. `fixedQuantity` and the computed `fromMetric`/`fromExpression` are contracts as they stand; a computed size divides by `position.contractSize` to count contracts of any size (see [Counting a computed size in contracts](#counting-a-computed-size-in-contracts), and [Computed amounts](030-margin-trading.md#computed-amounts) for what it can read in the contract scope). |
| `target.leverage` | Desired leverage. |
| `target.marginMode` | `cross` or `isolated`, sent with the leverage just before the position opens. `marginAmount*` is required with isolated and refused with cross. |
| `target.marginAmountStrategy` / `marginAmountValue` | Isolated only: the margin the position keeps, as money in the settlement currency. `fixedNotional` is that much money, or a percentage of the futures account's equity; it is not divided by any price. |
| `target.positionMode` | `one-way` or `hedge` (see [Hedge mode](#hedge-mode)). The futures account is put in this mode on the venue before the first opening of a run; see [Position mode and margin mode](#position-mode-and-margin-mode). |
| `tolerance.size` / `leverage` / `margin` | Per-dimension dead-bands; within them, nothing is emitted. Each is a number in its own unit (contracts, times, money) or a percentage of the target: `"size": "5%"` lets the size drift by 5% of the target size, `"margin": "5%"` by 5% of the target margin. A `flat` target has no size to take a percentage of, so a percentage size tolerance there closes any size left open. |

### Counting a computed size in contracts

A size worked out with `fromMetric` or `fromExpression` reaches the venue as a number of contracts, and one contract holds what its venue lists: one coin on Binance's `BTCUSDT`, 0.01 BTC on OKX's `BTC-USDT-SWAP`, 0.0001 BTC on Gate.io's `BTC_USDT`. Divide by `position.contractSize`, and the same expression asks for the same exposure on every venue:

| Written from | Size in contracts |
| --- | --- |
| A worth, on a linear contract | `worth / (position.markPrice * position.contractSize)` |
| A worth, on an inverse contract | `worth / position.contractSize` |
| An amount of the coin | `amount / position.contractSize` |

`position.contractSize` is one contract's size as the vault's list of contracts carries it: the amount of the base one contract holds on a linear contract, of the quote on an inverse one, and 1 where the venue gives none. It is read from that list without asking the venue, so it answers with nothing open, and it reads as unavailable for a contract the vault does not list yet; a `flat` check that also asks for `position.contractSize > 0` then waits instead of opening. Pin it with `route.contractSymbol`, as the other position readings.

The same factor turns contracts back into coins: a linear position holds `position.size * position.contractSize` of its base, so a worth or an isolated margin worked out from `position.size` needs it, as in `abs(position.size) * position.contractSize * position.entryPrice / 3` for the margin of a 3x position. A margin written as a worth is money already and needs no contract size.

### Converging it — `actionsPosition`

```jsonc
"actionsPosition": {
  "reconcileBtcPerp": {
    "positions":  ["btcPerpLong"],
    "rateFactor": 1.0
  }
}
```

> **No `limits` block here.** Nothing consults one on `actionsPosition`, so declaring it is refused at load rather than accepted as a guard that never fires. Risk guards such as `perpNearLiq` or `noOverLeverage` belong in the state `check` — see [Position metrics and risk guards](#position-metrics-and-risk-guards) below. The same applies to `actionsBorrow`, `actionsChain` and `actionsDex`.

Each round, for every referenced position, the strategy diffs live vs target and sends what closes the gap:

| Drift | Emitted step |
| --- | --- |
| No position open, target not `flat` | Put the account in the target's position mode (once per run), set the leverage together with the margin mode, open the position, and on isolated margin add only what the target margin asks beyond what the venue sets aside for the position at its leverage; with no price to value it, as for a computed size, a later round's margin step settles it. A size that could not be worked out, such as an expression reading something unknown or dividing by a price of nothing, opens nothing and the round reports it as an error; a size of nothing, below nought or inside the size tolerance opens nothing without a word. Neither sends the mode or the leverage. |
| Live side ≠ target side | Close the live position; a later round opens the target side |
| `target.side: "flat"` while live size ≠ 0 | A close-position order (not a reduce ladder) |
| Live size ≠ target size | Orders that walk the size toward the target. On a one-way account a change that runs against the net size and is no larger than it goes reduce-only; any other, such as selling to grow a short, goes as a plain order, and so does every opening. A hedge leg is grown or reduced on its own side. A change to a size of nothing closes the position, and that round leaves its leverage and margin alone. A size that could not be worked out changes nothing. |
| Live leverage ≠ target | Set leverage, in the margin mode the live position already has |
| Live margin ≠ target (isolated target on an isolated position) | Set position margin |

Within every tolerance band the diff is empty and nothing is sent.

**Closing on a condition.** Since a size of nothing closes the position through this same reconcile, a `long` or `short` target can close without changing its side. Multiply its computed size by a reading that is 1 while the position should stay and 0 once it should go, such as `"kept": "1 - (position.markPrice <= stopPrice)"` in `metricsFunctional`, with a size of `kept * worth / (position.markPrice * position.contractSize)`. When `kept` turns to 0 the reconcile takes the whole position back at the market price, reduce-only on a one-way account, and a flat contract opens nothing until it turns back to 1.

## Position mode and margin mode

A target's `positionMode` and `marginMode` reach the venue before a position opens:

- **Position mode.** Before the first opening on a contract in a run, the strategy asks the venue to put the futures account in the target's mode. Where the venue reports the account's mode, it is read first and nothing is sent when it already matches. The answer is kept for the rest of the run, per account type and contract, so later openings do not ask again, and each start of the strategy asks afresh. Binance (USD-M and COIN-M), Bybit, OKX, Bitget, Gate, BingX, HTX, MEXC, KuCoin and Phemex switch the mode; on Binance and KuCoin it belongs to the whole futures account, on Phemex to each contract. The other futures venues offer no switch, so the account stays in the mode it is in and the opening goes ahead.
- **A refused switch holds the contract back.** Some venues, Binance, Bybit and OKX among them, refuse to switch while the account holds positions or open orders. The position action then fails with the venue's reason, and nothing opens on that contract for the rest of the run, without the venue being asked again; start the strategy again once the account can switch. A lost connection or a busy venue is not a refusal: a later round asks again.
- **Margin mode.** `marginMode` is sent together with the leverage, just before the position opens, and the opening order carries it too on the venues that read it from the order (OKX, Bitget and MEXC). A position already open keeps the margin mode it has: a later leverage change, the orders that resize it and its close are sent in that mode, and a changed `marginMode` takes effect from the next opening. To move a live position to the other margin mode, close it with a `flat` target first.

In [fake mode](../140-glossary.md#fake-mode) neither is sent.

## Hedge mode

In `one-way` mode a contract holds a single net position. The strategy finds it as one position, long above 0 and short below, compares its size with the target as that net position, and sends every order, close and margin change for it under the venue's one-way side. In `hedge` mode it can hold a long **and** a short leg simultaneously — declare **two** entries with the same `contractSymbol`, opposite `side`, and `positionMode: "hedge"`. The engine puts the account in hedge mode before the first leg opens, as [above](#position-mode-and-margin-mode). On a venue that offers no switch, put the account in hedge mode yourself, since in one-way mode the venue nets the two legs into one:

```jsonc
"positions": {
  "btcLongLeg":  { "route": { "accType": "futures-usdtm" }, "contractSymbol": "BTCUSDT",
                   "target": { "side": "long",  "sizeStrategy": "fixedQuantity", "sizeValue": 0.3, "leverage": 3, "marginMode": "cross", "positionMode": "hedge" },
                   "tolerance": { "size": "5%", "leverage": 0 } },
  "btcShortLeg": { "route": { "accType": "futures-usdtm" }, "contractSymbol": "BTCUSDT",
                   "target": { "side": "short", "sizeStrategy": "fixedQuantity", "sizeValue": 0.2, "leverage": 3, "marginMode": "cross", "positionMode": "hedge" },
                   "tolerance": { "size": "5%", "leverage": 0 } }
}
```

Each leg is opened and closed the way its venue names legs. On HTX, selling down a long leg closes that much of it rather than opening a short leg, and on a hedged account an order that names no leg, such as one from an order distribution, opens a leg in its own direction, or closes one when it is reduce-only. On Bitget, a leg's orders name the leg by its side and say whether they open or close it, and the close of a leg is recorded as the sale or purchase it is.

## Funding rates

Perpetuals exchange a periodic **funding** payment between longs and shorts. Read it with the `fundingRate` group (scope = `contract`):

```jsonc
"metricsSimple": {
  "fundingRate": {
    "currentRate":     true,    // rate for the current funding interval
    "nextPredicted":   true,
    "lastPaidAmount":  true,
    "lastPaidTime":    true,
    "intervalSeconds": false     // the funding interval the venue states, in seconds
  }
}
```

`currentRate` is the rate for one funding interval, as a fraction of the position's worth, and `intervalSeconds` is that interval as the venue states it for the contract: Binance, Bybit, OKX, Bitget, Gate.io, BingX, HTX, KuCoin, MEXC and Kraken Futures state one, and eight hours is taken only where a venue states none. Venues fund every hour, every four hours or every eight, so compare two venues' rates over the same time, for instance per eight hours: `fundingRate.currentRate * 28800 / fundingRate.intervalSeconds`. On Kraken Futures the rate is the venue's relative rate, and the interval is measured back to the rate listed before it (four hours where the venue lists only one). Every Kraken Futures perpetual pays funding, its inverse ones such as `PI_XBTUSD` included, while a contract with a last trading date pays none. The funding readings are asked again once they are ten seconds old, the pace a contract's market figures keep, and vaults and strategies on one node reading the same contract share one request.

A funding-aware strategy gates position changes on `fundingRate.currentRate` — e.g. trim a long when funding turns sharply against it, or run a **funding-capture** position when the rate is favourable. With two vaults you can pair a perp position on one venue against spot on another to harvest funding (a classic basis trade); name each leg as its own venue spells it, since no symbol matching across vaults is applied yet.

> **Availability.** `fundingRate.currentRate` is the reliable field. `nextPredicted`, `lastPaidAmount`, and `lastPaidTime` are populated per venue and may read as unavailable today — treat them as best-effort. See the [reference](080-metrics-and-limits-reference.md#new-metric-groups-metricssimple).

## Position metrics and risk guards

```jsonc
"metricsSimple": {
  "position": {
    "size":             true,   // signed; a hedged contract reads as its two legs netted
    "isLong":           true,   // 0/1
    "isShort":          true,
    "isFlat":           true,
    "entryPrice":       true,
    "markPrice":        true,
    "unrealisedPnl":    true,
    "leverage":         true,
    "liquidationPrice": true,
    "marginAmount":     true,   // isolated only
    "contractSize":     true,   // one contract's size as the venue lists it, known with nothing open
    "realisedPnl":      false,
    "adlRank":          false
  }
}
```

With nothing open on the contract, `position.markPrice` and `markPrice.value` read the contract's last traded price, from the venue's futures market figures, asked again once ten seconds old; so a `flat` state can wait for a price, as below. An open position reads its own mark, and with both legs of a hedged contract open `position.markPrice` reads as unavailable.

Write both risk guards as expressions over these readings, in the state `check` that routes to the position action:

```jsonc
// Within 20 % of liquidation, or above 5x leverage, stands the strategy down
"check": "position.leverage <= 5 && (position.markPrice - position.liquidationPrice) / position.markPrice > 0.20"
```

Mirror the subtraction for a short, where liquidation sits **above** the mark: `(position.liquidationPrice - position.markPrice) / position.markPrice > 0.20`.

> **The named limit helpers are refused.** `liquidationDistance`, `leverageCap`, `marginHealthFloor`, `gasCeilingGwei`, `slippageCap` and `chainBalanceFloor` are parsed and checked, but nothing works them out, so a guard written that way would look attached and never fire. A profile declaring one is refused at load time. The same goes for a `limits` block on `actionsPosition`, `actionsBorrow`, `actionsChain` or `actionsDex`: nothing consults it, so it is refused too. Write the guard as an expression over metrics, as above. Note that a non-asset `check` can only read some metric families - see [what a non-asset state check can read](080-metrics-and-limits-reference.md#what-a-non-asset-state-check-can-read).

> **Availability.** `realisedPnl` and `adlRank` are off by default and venue-specific; do not build core logic on them yet. `size`, `leverage`, `markPrice`, `liquidationPrice`, `contractSize` and the `isLong`/`isShort`/`isFlat` flags are the dependable fields.

## Manual order control (optional)

The declarative position target covers most needs. If you want hand-shaped futures order grids, route an [order distribution](../060-order-distributions.md) to a futures account type; futures orders additionally accept `reduceOnly`, which is **off unless you write it** - the value every venue uses for an order that opens a position. Reach for this only when the position target's convergence is not expressive enough.

A competition action reached from the `long`, `short` and `flat` states below runs for the contract's base asset, and its orders take the contract's route; [State-machine entry per scope](010-vaults-and-account-types.md#state-machine-entry-per-scope) says how. There a distribution places orders only on the side it names, and a reduce-only one only where it closes the live position, so one action can carry a buy grid that opens and a reduce-only sell grid on the same contract. Its orders are counted in the contract's own size, an opening buy is budgeted from the futures wallet, and a reduce-only order never closes more than the position holds. It needs the coin's own market on the same vault, which the KuCoin, MEXC, HTX and Kraken Futures vaults do not list; there, close on a condition through the position target, as [above](#converging-it--actionsposition), which works on every venue. That pair is refused when an asset-scope begin state leads to the action, since the asset scope places every distribution on both sides; see [distributions that route differently](../060-order-distributions.md#distributions-that-route-differently).

## Driving it from the state machine

Positions are entered in the `contract` scope, and the engine picks the entry by the **live position side** — so you define states named `long`, `short`, and `flat` (no `stateBegin` block). Each `check` is a **metric** condition, and since the position action converges within its own tolerance, the check is just a readiness gate; all three route to the same reconcile:

```jsonc
"states": {
  // Flat: nothing open to guard, so only wait for a price before opening
  "flat":  { "check": "position.markPrice > 0", "onTrue": "reconcileBtcPerp", "onFalse": "misc.skip", "onUnknown": "misc.skip" },

  // Open: stand down if leverage has crept past 5x or the mark is within 20 % of liquidation
  "long":  { "check": "position.leverage <= 5 && (position.markPrice - position.liquidationPrice) / position.markPrice > 0.20", "onTrue": "reconcileBtcPerp", "onFalse": "misc.skip", "onUnknown": "misc.skip" },
  "short": { "check": "position.leverage <= 5 && (position.liquidationPrice - position.markPrice) / position.markPrice > 0.20", "onTrue": "reconcileBtcPerp", "onFalse": "misc.skip", "onUnknown": "misc.skip" }
}
```

The `flat` entry opens the position when you are out; `long` / `short` manage or close it — all reconcile toward the declared target. Because the action's `limits` block is not consulted, the risk guard lives in these checks.

## Worked example

[`example-futures-position.jsonc`](../examples/example-futures-position.jsonc) — maintain a 5× BTC perpetual long at 80 % notional, with liquidation-distance and leverage guards, plus a funding-rate read.

## What to watch

- A `flat` target closes the position in one step (not a slow reduce ladder) — intended for "get me out".
- `marginAmount*` is required with `marginMode: "isolated"` and refused at load with cross.
- Hedge mode needs `positionMode: "hedge"` on **both** legs and two entries on the same contract. The engine switches the account where the venue offers it; elsewhere set hedge mode on the venue yourself.
- Positions that share a futures account should agree on `positionMode` where the mode belongs to the whole account. A switch the venue refuses keeps that contract from opening until the strategy is started again.
- On a hedged contract, `size` nets the two legs and `isLong` / `isShort` / `isFlat` answer for the contract as a whole. The per-leg readings — `entryPrice`, `markPrice`, `leverage`, `liquidationPrice`, `marginAmount`, `unrealisedPnl`, `realisedPnl`, `adlRank`, `isIsolated` — name one position, so while both legs are open they read as unavailable rather than picking a leg for you. Gate on them only where you hold a single leg.
- Every metric that reads from a non-spot account needs `route.accType`. Left unwritten a route means spot, which for these would never produce a value, so a profile that omits it is refused at load rather than running blind.
- Pair every leveraged position with a liquidation-distance condition in its state `check`, as shown above; perpetual liquidation is unforgiving.

## Next

- [Blockchain Wallets and Transfers](050-blockchain-wallets.md) — chain vaults, holdings, and on-chain transfers.
