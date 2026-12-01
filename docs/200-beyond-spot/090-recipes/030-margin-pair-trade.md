# Margin Pair Trade

Go long one asset and short another on the same cross-margin account — a market-neutral bet on the *spread* between them rather than on market direction. Here: long BTC, short ETH.

## The profile

Runnable: [`recipe-margin-pair-trade.jsonc`](../../examples/recipe-margin-pair-trade.jsonc).

## Walkthrough

- **Shorting via borrow.** You cannot sell what you do not hold, so the short leg starts with a [`borrowed`](../030-margin-trading.md#borrow-targets--the-borrowed-block) target on ETH (`actionsBorrow.reconcileEth`). Once borrowed, ETH can be sold.
- **One leg per asset, pinned by tags.** `fixed.tags` tags BTC as `longLeg` and ETH as `shortLeg`. The [`stateBegin.asset.tags`](../010-vaults-and-account-types.md#state-machine-entry-per-scope) map (asset scope) sends BTC's buy side to `doLong`; for ETH it reconciles the borrow on the buy-side scan (`doBorrow`) and sells ETH short on the sell-side scan (`doShort`). Unused sides go to an `idle` state. Every state `check` is a **metric** condition (`marketSummary.bestBid`/`bestAsk`), never a limit.
- **Margin orders.** `longBtc` and `shortEth` are ordinary [competition actions](../../070-actions.md), just routed to `accType: "margin-cross"`.
- **Health gate.** The borrow's `default` state checks `marginHealth.marginLevel > 1.5`, so it stands down when the shared collateral gets thin, and parks on `misc.skip` when the venue does not report the reading.

## Knobs

- **The pair** — change the tagged assets and the borrowed asset to trade a different spread.
- **`borrowed.target`** — sizes the short leg; `maxAmount` is the hard ceiling.
- **Leg budgets** (`budget.default.compete`) and the limit offsets — how aggressively each leg quotes.
- **Health floor** — raise it for a wider safety margin on the shared collateral.

## Failure modes

- **Short leg never opens.** Shorting needs borrow capacity and `capMarginCross`; check the `borrowed` reconcile is firing and `marginThin` is not permanently true.
- **Shared liquidation.** Cross-margin pools collateral across both legs — a sharp move in *either* asset can threaten the account. Keep leverage implicit-low and watch `marginHealth`.
- **Both sides active.** `useSellSide` must be `true` for the short leg; the `idle` state is what keeps each asset to a single leg.
