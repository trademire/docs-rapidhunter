# On-Chain DCA via DEX

Dollar-cost-average into ETH by swapping a fixed amount of USDC on a schedule, directly on-chain — skipping the buy whenever gas is expensive or funds run low.

## The profile

Runnable: [`recipe-onchain-dca-via-dex.jsonc`](../../examples/recipe-onchain-dca-via-dex.jsonc). 100 USDC → ETH, at most once per hour.

## Walkthrough

- **Chain vault + pool.** An `ethereum` vault declares the tokens and a Uniswap V3 USDC/ETH [pool](../070-dex-swaps-and-liquidity.md#declaring-pools--dexstatepools).
- **The buy.** `actionsDex.dcaBuyEth` is a [`swapImmediate`](../070-dex-swaps-and-liquidity.md#swaps--swapimmediate-event-shaped) of 100 USDC with a 50 bps slippage cap and a 120 s deadline.
- **Scheduling.** `swapImmediate` is event-shaped — it fires whenever the state routes to it. The `rateLimitations.hour: 1` cap turns "every round" into "once per hour", giving the DCA cadence. The state `check` is a **metric** condition (`gasPrice.current <= 35`) that skips the buy when gas is expensive.
- **Pool scope.** The pool scope enters at the state named `default` (no `stateBegin` block).

## Knobs

- **`amountValue`** — the per-buy size.
- **Cadence** — `rateLimitations.hour` / `day` set the DCA frequency (e.g. `day: 1` for daily).
- **`slippageBps`** and the gas threshold in the `check` — how much price impact and gas you tolerate per buy.

## Failure modes

- **It floods.** Without the `hour` rate limit and the gates, an event-shaped swap fires every round. The schedule lives in `rateLimitations`, not in the action.
- **Allowance.** The pool's router must be allowed to pull USDC. If swaps revert on allowance, add a one-time [`approve`](../050-blockchain-wallets.md#sending-value-event-shaped) action for the router before the first swap.
- **Thin pools / high slippage.** A tight `slippageBps` on an illiquid pool will simply skip — widen it or pick a deeper pool.
