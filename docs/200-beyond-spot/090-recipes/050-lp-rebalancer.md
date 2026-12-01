# LP Rebalancer

Earn trading fees by providing concentrated liquidity, and keep the position **in range** automatically — re-ranging when price drifts away from the band.

> **Adding liquidity is not available yet**, so this recipe is a design reference rather than something to run today. Turning a liquidity target into the two token amounts a pool takes needs the pool's price and the bounds of its band, and that is not worked out; an add is refused with a message rather than sent and reverted on chain. Removing liquidity works. See [DEX](../070-dex-swaps-and-liquidity.md#liquidity-positions--lppositions--the-liquidity-verb-target-shaped).

## The profile

Runnable: [`recipe-lp-rebalancer.jsonc`](../../examples/recipe-lp-rebalancer.jsonc). A Uniswap V3 USDC/ETH position at ~40 % of portfolio, 5 % range, re-ranging at 10 % drift.

## Walkthrough

- **One LP target.** [`dexState.lpPositions.core`](../070-dex-swaps-and-liquidity.md#liquidity-positions--lppositions--the-liquidity-verb-target-shaped) declares `liquidityValue: "40%"`, `rangeWidth: "5%"`, and `rebalanceWhenDriftPct: 10`.
- **Idempotent convergence.** `actionsDex.syncLiquidity` (the `liquidity` verb) is meant to add or remove liquidity to hit the target and to re-range (remove + re-add at a fresh band) once price drifts past 10 %. Within target it does nothing. Today only the remove half acts; an add refuses.
- **Gas-aware.** The state `check` is a metric condition (`gasPrice.current <= 40`) that defers all liquidity work while gas is above 40 gwei, so you do not pay more in gas than the fees are worth.
- **Visibility.** `dexLpPosition.isInRange` / `feesEarned` and `dexPool.currentPriceTick` are read for the console.

## Knobs

- **`liquidityValue`** — how much capital to commit.
- **`rangeWidth`** — tighter ranges earn more fees per dollar in range but fall out of range sooner.
- **`rebalanceWhenDriftPct`** — how far price may wander before re-ranging; lower = tighter tracking, more gas.
- **Gas ceiling** — raise it in a hurry, lower it to be stingier.

## Failure modes

- **Re-range churn.** A narrow `rangeWidth` with a low `rebalanceWhenDriftPct` re-ranges constantly, and each re-range costs gas. Balance the two.
- **`rangeWidth` ignored.** It only applies to concentrated-liquidity pools (Uniswap / PancakeSwap / SushiSwap v3, Uniswap v4, Raydium CLMM, Orca Whirlpool); on v2-style pools it has no effect.
- **Impermanent loss.** Providing liquidity is not free money — a trending market can leave you worse off than holding. The fees have to outweigh it.
- **Metric availability.** Per-protocol LP analytics are still rolling out; treat `dexLpPosition` fields as best-effort and rely on the position's own convergence. See the [reference](../080-metrics-and-limits-reference.md#availability-summary).
- **Adds refuse.** While a liquidity target sits above what is live, every round refuses with a message instead of adding. Nothing is sent and no gas is spent, but the position never fills.
