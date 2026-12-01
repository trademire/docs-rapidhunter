# Recipes (Advanced)

A cookbook of complete, runnable **Beyond Spot** strategies. Each combines the building blocks from [Part II](../README.md) into a working profile, with motivation, a walkthrough, the knobs worth turning, and the failure modes to watch.

Use them like the [spot recipes](../../015-recipes/README.md): copy the profile, run it in [fake mode](../../140-glossary.md#fake-mode) until the console reads the way you expect, then flip `fakeMode` to `false`.

## Pick a starting point

| Recipe | Domain | What it shows |
| --- | --- | --- |
| [Cross-Account Treasury](010-cross-account-treasury.md) | Transfers | Hold target allocations across spot / margin / perps with `actionsTransfer` |
| [Futures Leverage Scalper](020-futures-leverage-scalper.md) | Futures | A leveraged perpetual long maintained with liquidation & leverage guards |
| [Margin Pair Trade](030-margin-pair-trade.md) | Margin | Long one asset, short another (via borrow) on cross-margin |
| [On-Chain DCA via DEX](040-onchain-dca-via-dex.md) | Chain + DEX | Scheduled USDC→ETH swaps, gated by gas |
| [LP Rebalancer](050-lp-rebalancer.md) | DEX | Maintain and re-range a Uniswap V3 liquidity position |
| [Prediction: Hourly Up-Down Momentum](060-prediction-hourly-updown-momentum.md) | Predictions | Ride probability drift in the final stretch of an hourly BTC up-down contract |
| [Prediction: Threshold Mean Reversion](070-prediction-threshold-mean-reversion.md) | Predictions | Fade probability overreactions on long-dated threshold markets with passive bids |

## Before you run

- Read the [spine](../010-vaults-and-account-types.md) and the chapter for the recipe's domain.
- The recipe's capabilities must be enabled on your vault, and any chain entities (addresses, tokens, contracts, pools) must be provisioned at the platform level — the profile only declares and validates them.
- The prediction-market recipes need a prediction vault (provider **polymarket**, **kalshi**, or **limitless**) added in the platform store; trade pairs come from the platform's predictions listing. The setup is covered in [Prediction Markets](../075-prediction-markets.md); claiming winnings from the vault needs its Polygon RPC Link on Polymarket, or its Base RPC Link on Limitless.
- Numbers are illustrative. Tune sizes, targets, leverage, and tolerances to your own risk.

## Conventions

- All profiles set `"fakeMode": true`.
- Addresses, pool addresses, and contract addresses in the examples are placeholders — replace them with your provisioned entities.
- Each recipe links its runnable profile under [`docs/examples/`](../../examples/).
