# Futures Leverage Scalper

Hold a tight, leveraged perpetual long and keep it converged every round, with hard risk guards that stand the position management down before liquidation or over-leverage.

## The profile

Runnable: [`recipe-futures-leverage-scalper.jsonc`](../../examples/recipe-futures-leverage-scalper.jsonc). A 3× isolated BTC perpetual long at ~50 % notional, on Binance's `binance-futures-usdtm` vault under `futures-usdtm`.

## Walkthrough

- **One position target.** [`positions.btcScalp`](../040-futures-and-perpetuals.md#positions-as-a-resource--the-positions-block) declares `side: "long"`, `leverage: 3`, isolated margin, and a 3 % size tolerance. `actionsPosition.reconcile` walks the live position toward it.
- **Re-converges fast.** The `contract` scope enters at `long` / `short` / `flat` (by live side), each routing to the `reconcile` action. The position converges within its own tolerance, and `rateFactor: 2.0` lets it act briskly.
- **Risk guards.** The `long` and `short` checks stand the strategy down above 3× leverage or within 15 % of liquidation; `flat` has nothing open to guard, so it only waits for a readable price. A venue that does not report the readings sends the check to `onUnknown`, which parks on `misc.skip` rather than trading blind.
- **Funding aware.** `fundingRate.currentRate` is read so you can extend the logic to trim when funding turns against the long.

## Knobs

- **`leverage`** and **`sizeValue`** — the core risk/return dials. Higher leverage tightens the liquidation band; size scales exposure.
- **`tolerance.size`** — smaller re-converges more aggressively (more orders), larger lets the position breathe.
- **The `0.15` in the `long` / `short` checks** — your safety margin; widen it to back off earlier.
- **Exit on demand** — flip `target.side` to `"flat"` and the next reconcile closes the position in one step.

## Failure modes

- **Liquidation.** Leverage too high for the asset's volatility will blow through the liquidation-distance condition between rounds. Keep leverage modest and the guard generous.
- **Isolated margin.** `marginAmount*` is required for `marginMode: "isolated"`; for `cross` it is refused at load. It is money, a share of the futures account's equity: `17%` is the position's own margin at 3x on a 50% size, and a little more, so opening adds only that little. Written as `100%` it would ask for the whole wallet as this position's margin.
- **Position mode refused.** The target is one-way, and the strategy puts the account in one-way mode before the first opening. A venue that refuses the switch, as Binance, Bybit and OKX do while the account holds positions or open orders, keeps the position from opening for the rest of the run. Clear the account or switch it on the venue, then start the strategy again.
- **Funding drag.** A persistently adverse `fundingRate.currentRate` erodes a held position even when price is flat — read it and react.
