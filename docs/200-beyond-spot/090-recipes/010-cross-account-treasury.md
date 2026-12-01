# Cross-Account Treasury

Keep a trading wallet at a target working balance, sourced from — and swept back to — the funding wallet. The desk always has capital to deploy, nothing sits idle, and a move only happens when the balance drifts outside a tolerance band.

## The profile

Runnable: [`recipe-cross-account-treasury.jsonc`](../../examples/recipe-cross-account-treasury.jsonc). Target: about 5 000 USDT in the spot wallet.

## Walkthrough

- **Vault and buckets.** One CEX vault declares `funding` and `spot` in [`accountTypes`](../010-vaults-and-account-types.md#the-accounttypes-block--utilisation-caps).
- **One bidirectional transfer.** [`keepSpotAt`](../020-funding-and-transfers.md#moving-money--actionstransfer) aims for 5 000 USDT in `spot`, drawn from `funding`, with `side: "either"` — it tops spot up when low and returns the surplus when high. It moves nothing while spot is within 100 of target.
- **A metric gate.** The `accountType` scope enters at the state named `default`, whose `check` is a metric condition (`accountBalance.total >= 0` — "act once balances are known"); no `stateBegin` block is needed. The reading is declared with `"targetAsset": "USDT"` and `"route": { "accType": "spot" }`: no asset is walked in this scope, so without the asset the reading would be unavailable, the state would take `onUnknown` and the transfer would never run. Because the transfer already stays quiet within its band, the check is just permission to manage — put a real condition here (for example, only in calm markets) if you want one.

## Knobs

- **`target` / `tolerance`** — the working balance and the band around it. Widen the band to rebalance less often.
- **`side`** — `either` holds spot at the target both ways; `to-positive` only ever tops it up.
- **More buckets** — to manage margin or futures wallets too, add another `actionsTransfer` action (with its own target) and a state for it. Each transfer is independent.

## Failure modes

- **It moves the wrong way.** Re-check `side`: `to-positive` only fills, `from-positive` only drains, `either` does both.
- **Constant churn.** A `tolerance` too tight for normal balance wobble transfers every round — widen it.
- **Nothing happens.** Confirm `capTransferMain2Main` is in the vault's `requires`.
