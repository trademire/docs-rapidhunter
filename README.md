# TradeMire Rapid Hunter

TradeMire Rapid Hunter is a high-speed strategy allowing users to compete in a fixed or dynamic number of assets. With its customizable profile, users can define their own metrics, limits, actions, states such that a desired strategy behaviour in a given crypto exchange can be achieved in massive scale. The goal of this manual is to briefly describe the profile parameters of the strategy, totally implemented in JSON format without need of any programming knowledge. This reference manual aims to give users an understanding behind each of these parameters. In the descriptions below, double slash (`//`) followed by a text represents a comment of its respective parameter.

> **New here?** Start with the [Introduction](docs/005-introduction.md), then read [Core Concepts](docs/008-core-concepts.md), then walk through [Getting Started](docs/012-getting-started.md). Those three pages take you from zero to a runnable first profile. After that, browse the [Recipes](docs/015-recipes/README.md) for realistic strategy templates. Stuck? Check the [FAQ](docs/145-faq.md). Wondering how it all works under the hood? See [Architecture](docs/150-architecture.md). Keep the [Glossary](docs/140-glossary.md) handy throughout. Trading beyond spot — margin, futures, funding, or on-chain? That is covered in [Part II — Beyond Spot](docs/200-beyond-spot/README.md), once you are comfortable with the basics.

## Table of Contents

1. [Introduction](docs/005-introduction.md)
2. [Core Concepts](docs/008-core-concepts.md)
3. [General Overview](docs/010-overview.md)
4. [Getting Started](docs/012-getting-started.md)
5. [Recipes](docs/015-recipes/README.md)
   1. [Buy the Dip](docs/015-recipes/010-buy-the-dip.md)
   2. [Momentum Scalper](docs/015-recipes/020-momentum-scalper.md)
   3. [DCA with Budget Scaling](docs/015-recipes/030-dca-with-budget-scaling.md)
   4. [Risk-Managed Grid](docs/015-recipes/040-risk-managed-grid.md)
   5. [Cross-Exchange Dislocation](docs/015-recipes/050-cross-exchange-dislocation.md)
6. [Portfolio Asset and Buy/Sell Activation](docs/020-portfolio-and-activation.md)
7. [Assets and Budget](docs/030-assets-and-budget.md)
8. [Metrics](docs/040-metrics/README.md)
   1. [Constant Metrics](docs/040-metrics/010-constant-metrics.md)
   2. [Simple Metrics](docs/040-metrics/020-simple-metrics.md)
   3. [Platform Metrics](docs/040-metrics/025-platform-metrics.md)
   4. [Derived Metrics](docs/040-metrics/030-derived-metrics.md)
   5. [Functional Metrics](docs/040-metrics/040-functional-metrics.md)
   6. [Temporal Metrics](docs/040-metrics/050-temporal-metrics.md)
   7. [Alternative Metrics](docs/040-metrics/060-alternative-metrics.md)
   8. [Final Metrics](docs/040-metrics/070-final-metrics.md)
9. [Limits](docs/050-limits.md)
10. [Order Distributions](docs/060-order-distributions.md)
11. [Actions](docs/070-actions.md)
12. [States and Start](docs/080-states-and-start.md)
13. [Custom Scoring](docs/090-custom-scoring.md)
14. [Rate Limitations](docs/100-rate-limitations.md)
15. [Error Handling](docs/110-error-handling.md)
16. [Console Settings](docs/120-console-settings.md)
17. [Reporting](docs/130-reporting.md)
18. [Glossary](docs/140-glossary.md)
19. [FAQ](docs/145-faq.md)
20. [Architecture](docs/150-architecture.md)

> **Trading beyond spot?** See **[Part II — Beyond Spot](docs/200-beyond-spot/README.md)** (advanced) at the end of this page.

## Examples

Each runnable profile sits under [`docs/examples/`](docs/examples/):

- [`first-profile.jsonc`](docs/examples/first-profile.jsonc) — the profile built in [Getting Started](docs/012-getting-started.md).
- [`recipe-buy-the-dip.jsonc`](docs/examples/recipe-buy-the-dip.jsonc) — see [Buy the Dip](docs/015-recipes/010-buy-the-dip.md).
- [`recipe-momentum-scalper.jsonc`](docs/examples/recipe-momentum-scalper.jsonc) — see [Momentum Scalper](docs/015-recipes/020-momentum-scalper.md).
- [`recipe-dca-with-budget-scaling.jsonc`](docs/examples/recipe-dca-with-budget-scaling.jsonc) — see [DCA with Budget Scaling](docs/015-recipes/030-dca-with-budget-scaling.md).
- [`recipe-risk-managed-grid.jsonc`](docs/examples/recipe-risk-managed-grid.jsonc) — see [Risk-Managed Grid](docs/015-recipes/040-risk-managed-grid.md).
- [`recipe-cross-exchange-dislocation.jsonc`](docs/examples/recipe-cross-exchange-dislocation.jsonc) - see [Cross-Exchange Dislocation](docs/015-recipes/050-cross-exchange-dislocation.md).

## Part II — Beyond Spot (advanced)

> Optional and fully additive — the sections above are a complete spot-trading manual. These chapters add multi-vault, margin, futures, funding, and on-chain trading. Start with the [Beyond Spot overview](docs/200-beyond-spot/README.md).

- [Beyond Spot — overview](docs/200-beyond-spot/README.md)
  - [Vaults and Account Types](docs/200-beyond-spot/010-vaults-and-account-types.md)
  - [Funding and Transfers](docs/200-beyond-spot/020-funding-and-transfers.md)
  - [Margin Trading](docs/200-beyond-spot/030-margin-trading.md)
  - [Futures and Perpetuals](docs/200-beyond-spot/040-futures-and-perpetuals.md)
  - [Blockchain Wallets and Transfers](docs/200-beyond-spot/050-blockchain-wallets.md)
  - [Contract Calls](docs/200-beyond-spot/060-contract-calls.md)
  - [DEX: Swaps and Liquidity](docs/200-beyond-spot/070-dex-swaps-and-liquidity.md)
  - [Prediction Markets](docs/200-beyond-spot/075-prediction-markets.md)
  - [Earn, Staking and Lending](docs/200-beyond-spot/078-earn-staking-and-lending.md)
  - [Metrics and Limits Reference](docs/200-beyond-spot/080-metrics-and-limits-reference.md)
  - [Recipes (Advanced)](docs/200-beyond-spot/090-recipes/README.md)
    - [Cross-Account Treasury](docs/200-beyond-spot/090-recipes/010-cross-account-treasury.md)
    - [Futures Leverage Scalper](docs/200-beyond-spot/090-recipes/020-futures-leverage-scalper.md)
    - [Margin Pair Trade](docs/200-beyond-spot/090-recipes/030-margin-pair-trade.md)
    - [On-Chain DCA via DEX](docs/200-beyond-spot/090-recipes/040-onchain-dca-via-dex.md)
    - [LP Rebalancer](docs/200-beyond-spot/090-recipes/050-lp-rebalancer.md)
    - [Prediction Markets: Hourly Up-Down Momentum](docs/200-beyond-spot/090-recipes/060-prediction-hourly-updown-momentum.md)
    - [Prediction Markets: Threshold Mean Reversion](docs/200-beyond-spot/090-recipes/070-prediction-threshold-mean-reversion.md)

Advanced example profiles are linked from each chapter (and live under [`docs/examples/`](docs/examples/)).
