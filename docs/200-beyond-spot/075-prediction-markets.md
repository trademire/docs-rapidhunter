# Prediction Markets

> **Prerequisite:** [Vaults and Account Types](010-vaults-and-account-types.md). A prediction market trades through a prediction vault, and its outcomes trade as spot pairs in the asset scope.

A prediction market asks a question, such as "will BTC close this hour above its open?", and pays on the answer. Each possible answer is an **outcome**, traded as a share priced between 0 and 1 of the quote asset. A share of the winning outcome pays exactly 1; a share of a losing outcome pays 0. The price is the market's estimate of the probability.

Rapid Hunter trades outcomes on **Polymarket**, **Kalshi** and **Limitless** through a prediction vault. Once the vault is attached, an outcome is an ordinary spot pair: the same metrics, limits, order distributions, actions and states you already know apply. This chapter covers what is particular to prediction markets. The recipes [Hourly Up-Down Momentum](090-recipes/060-prediction-hourly-updown-momentum.md) and [Threshold Mean Reversion](090-recipes/070-prediction-threshold-mean-reversion.md) put it to work.

## Vaults and credentials

In the platform store you add a vault and choose the provider: **polymarket**, **kalshi** or **limitless**. The node talks to the provider's API directly, so trading builds, signs and broadcasts no blockchain transactions. Only claiming winnings and allowing trading do, through the vault's own RPC link; see [Claiming winnings and allowing trading](#claiming-winnings-and-allowing-trading). (Interacting with market contracts directly on chain is the other route, covered in [Contract Calls](060-contract-calls.md).)

| Provider | Credentials | Notes |
| --- | --- | --- |
| Polymarket | Wallet Private Key (required), Funder Address (optional), Polygon RPC Link (optional) | The wallet key signs the orders; trading credentials are derived from it automatically. The Funder Address is the proxy wallet that holds your funds, shown on your Polymarket profile. Leave it blank when the signing wallet holds the funds itself. The Polygon RPC Link, a Polygon network RPC link from any provider, is what claims and approvals are sent through; without it the vault trades but cannot claim. |
| Kalshi | API Key ID (required), Private Key (PEM) (required) | Both come from the API key you create on your Kalshi account page: the identifier shown next to the key, and the private key file downloaded when the key was created, pasted whole. An RSA key and an Ed25519 key both sign. The vault reads and trades the account's primary subaccount, or the one subaccount a key is restricted to: its open orders, fills and settlements are read for that subaccount, as its balance and positions are. Regulated US exchange. |
| Limitless | Personal API Key (required), Wallet Private Key (required), Base RPC Link (optional) | The personal API key is created on your Limitless account page and is needed for balances and orders. The wallet key signs the orders, on the Base network. The Base RPC Link is what claims and approvals are sent through, and what the wallet's ETH is read through; the USDC is read without it, see below. |

Polymarket has no field for the account type: the node works it out from the Funder Address, as Polymarket's own client does. With no funder, the wallet signs for itself and holds the funds. A funder equal to the proxy wallet Polymarket derives from your wallet means an email-login account, and one equal to the safe Polymarket deploys for your wallet a browser-wallet account. A funder equal to one of the deposit wallets Polymarket deploys for your wallet is that deposit wallet, and any other funder is taken as a deposit wallet your key acts for as a session key; both sign their orders the way a deposit wallet reads them, from order version 2 on. A mistyped Funder Address therefore lands there too: its orders are refused, and the refusal says the funder was taken for such a wallet. None of this is a login flow: email-login accounts export their wallet key once from Polymarket's account settings, and trading never asks for codes or confirmations afterwards.

**Polymarket's order versions.** Polymarket signs each order in the version its venue asks for. The node reads that version from the venue once and keeps it, taking version 2 when the venue names none or cannot be read. Version 2 orders go to Polymarket's version 2 exchanges, an outcome of a market on its second protocol is signed as version 3, and version 1 keeps the old exchanges. An order the venue turns away as signed in the wrong version is signed once more, in the version read anew. From version 2 on the venue settles in pUSD rather than USDC.e: the cash the vault reads, and what Allow Trading lets the venue take, is pUSD, while the vault's pairs and balances keep calling it USDC.

Cash differs per venue. Polymarket reports your cash itself, pUSD named USDC, and Kalshi your USD. Limitless reports no USDC balance at all, so the node reads the USDC your wallet holds straight from the chain: through the vault's **Base RPC Link** when it names one (a Base network RPC link from any provider, for example Alchemy), and otherwise through Base's own public link, so a strategy on Limitless sees its USDC with nothing to set up. The public link limits how often it may be asked, so the node asks it at most once every five seconds per vault, and a reading that fails counts as no cash until the next one. The wallet's ETH, which pays the network fee of claims and approvals, is read only through the vault's own Base RPC Link.

Require the venue on the vault alias with [`capPrediction`](010-vaults-and-account-types.md#capabilities--the-requires-gate), which only a vault on a prediction venue that holds the spot grant meets:

```jsonc
"portfolioAsset": "USDC",                // "USD" on Kalshi

"vaults": {
  "aliases": {
    "predict": {
      "default": true,
      "include": ["polymarket"],         // or ["kalshi"], or ["limitless"]
      "exclude": [],
      "matchAuto": true,
      "matchManual": false,
      "tolerancePercentage": 1.0,
      "requires": { "capPrediction": true }
    }
  }
}
```

## Pairs and units

The [portfolio asset](../140-glossary.md#portfolio-asset) is the quote side of the pair, and the asset is the outcome itself:

| Provider | Trade pair | Tick | Minimum | Quote |
| --- | --- | --- | --- | --- |
| Polymarket | `<outcomeTokenId>/USDC`, the long decimal token id; each Yes/No outcome has its own id | Varies per market: 0.1 / 0.01 / 0.005 / 0.0025 / 0.001 / 0.0001, each order's cash amount carrying the decimals the venue takes at that tick | Commonly around 5 shares | USDC, which is pUSD from order version 2 on |
| Kalshi | `<MARKET_TICKER>-YES/USD` or `<MARKET_TICKER>-NO/USD`, e.g. `KXBTCD-26JAN3017-T105000-YES/USD` | 0.01 (1 cent), prices 0.01–0.99 | 1 contract, or a hundredth of one on a market that trades fractions | USD |
| Limitless | `<outcomeTokenId>/USDC` | 0.001 | Set per market and read from its order book, in shares | USDC on Base |

On Polymarket and Limitless the token id, a number of 77 or 78 digits, *is* the asset name; there is no shorter one. An outcome of a market on Polymarket's second protocol goes by its position id, a long number of the same kind. Kalshi outcomes use readable tickers, and the `-YES` and `-NO` legs are separate assets. Write the outcome without its quote: [asset names](../030-assets-and-budget.md#asset-names) may carry dashes and dots, so a Kalshi ticker loads as the venue spells it. You do not have to hunt for ids by hand: the platform's predictions listing shows each outcome's exact trade pair, ready to copy into a profile.

Prices are probabilities in the quote asset per share, and quantities are shares (contracts on Kalshi). The Yes and No outcomes of one market add up to about 1, so buying No at a price `p` is the same trade as selling Yes at `1 - p`; [Threshold Mean Reversion](090-recipes/070-prediction-threshold-mean-reversion.md#two-sided-by-construction-the-yesno-equivalence) uses this to fade moves in both directions without a short.

`balance.total` counts the shares held, and an outcome not held reads 0. The vault reads every holding: Kalshi contracts held in fractions as well as whole ones, every Polymarket holding of a hundredth of a share or more, second-protocol positions included, page after page past the first 500 positions, and the shares of Limitless's order book markets, grouped markets included. Kalshi's positions are read page after page; a listing still going after a hundred pages fails the reading, and the vault keeps its last balances rather than taking the contracts left out as sold. The shares held in Limitless's automated market maker markets are read too, under the ids Limitless gives their market's positions, but nothing trades them, as the node trades only order book markets.

The three venues report one figure per outcome and keep nothing apart for open orders, so the vault moves the shares its own open sell orders still hold out of the free amount: `balance.held` counts them and `balance.available` leaves them out, so a strategy does not offer the same shares twice. The total is unchanged, and the strategy's paper orders, which never reach the vault, are not counted. A sale the vault places is held from the moment it is placed, for what the venue's answer to it says is still resting: a sale that filled whole as it was placed holds nothing, one that filled in part holds what is left, and its fills are read with the next reading of open orders. Where the answer says nothing of it, as when a Polymarket match is delayed, the whole sale is held until that reading. One placed elsewhere, on the venue's own site for instance, and a fill show from the vault's next reading of its open orders, which on Limitless covers only the markets the vault reads.

## Choosing outcomes: `fixed.assetsSpecific` and `fixed.marketNames`

The venues list only part of their markets in bulk: Kalshi eight crypto series, Polymarket five pages of its sampled markets, Limitless its 250 highest-value markets. An outcome named in `fixed.assetsSpecific` does not depend on those lists. On a prediction venue the engine reads each named outcome on its own, in each market the profile trades in, after every list read and at most every five minutes, so its rules, close time and result stay current, also once its market has closed. It does not depend on the platform's listing either, so an outcome that has left the listing still trades.

Polymarket and Kalshi find an outcome by its id or ticker alone; Polymarket finds a second-protocol outcome by its position id, among open and closed markets alike. Limitless finds a market outside its list only by the market's own name, so a profile gives it in `fixed.marketNames`, keyed by the outcome:

```jsonc
"fixed": {
  "enabled": true,
  "duplex": true,
  "assetsSpecific": [
    // placeholder, not a real market - paste your market's token id here
    "70000000000000000000000000000000000000000000000000000000000000000000000001"
  ],
  "marketNames": {
    // Limitless only: the venue's name for the outcome's market (placeholder)
    "70000000000000000000000000000000000000000000000000000000000000000000000001": "btc-up-or-down-placeholder"
  }
}
```

The platform writes `marketNames` for you when you pick an outcome from its predictions listing. A name may hold letters, digits, underscores, dashes and dots. [Dynamic selection](../030-assets-and-budget.md#dynamic-assets) only ever sees the venues' bulk lists, so an outcome outside them has to be named.

None of the three venues publishes a list of assets, so the strategy takes its assets from the venue's markets: an outcome, and its quote, is listed while one of its markets is. The venues' lists run to thousands of outcomes, so on a prediction venue the strategy follows only the outcomes the profile names (in `fixed.assetsSpecific`, series picks included) and those the vault holds. A profile that selects assets itself, through dynamic selection or `fixed.assetsPrefixInterval`, keeps every outcome of the lists. Decided contracts, and contracts closed for more than a day, leave the node's market lists unless a vault on the venue holds them or something read them on their own within the last day, as happens to every named outcome and series pick on each market read.

## Following a series: `fixed.series`

An hourly or daily market closes every session, and the next session is a new market with outcomes of its own. Kalshi, Limitless and Polymarket group such recurring markets in a **series**. Instead of pinning one outcome, a profile can name the series in the `fixed` block, and the strategy trades the contract open now and moves on to the next one when it closes:

```jsonc
"fixed": {
  "enabled": true,
  "duplex": true,
  "assetsSpecific": [],
  "series": {
    "market": {                  // an alias you choose
      "series": "KXBTCD",        // the venue's name of the series
      "side":   "yes",           // optional; "yes" (the default) or "no"
      "price":  0.5              // optional; above 0 and below 1, 0.5 when left out
    }
  }
}
```

| Key | Meaning |
| --- | --- |
| `series` | **Required.** The venue's name of the series: a Kalshi series ticker such as `KXBTCD`, the stable name Limitless gives a recurring series, such as `btc-hourly-price`, or a Polymarket series' slug or numeric id. |
| `side` | `"yes"`, the default, trades the venue's first outcome: the `-YES` leg on Kalshi, Up on an up-or-down market. `"no"` trades the other one. |
| `price` | Picks the contract: of the contracts that close first, the one whose side is priced nearest it. 0.5, the default, is the contract nearest the money; a price near 1 picks one the side is all but sure to win. |

Any other key in an entry is refused at load, so a misspelt `side` cannot leave the series trading the outcome you meant to bet against. A series is read on the default vault, whose venue has to list series: Kalshi, Limitless and Polymarket do, and a profile naming a series on any other venue is refused at load.

How it runs, at the start of every round:

- **Picking.** With no contract picked, the strategy reads the series, at most once a minute, and picks among the contracts that take orders and close ahead: those that close first, and of them the one whose side is priced nearest `price`. On Kalshi a series such as `KXBTCD` lists every strike of its open sessions at once; on Limitless the stable name points at the market open now, or at its ladder of strikes; on Polymarket the series' open events are read, up to five pages of them, each market of two outcomes being one contract, its first outcome priced at the middle of its best bid and ask, else at its listed price, else at its last trade. The pick's market is read on its own the same round, like any named outcome, and the console says which contract now trades and when it closes.
- **Rolling over.** Once the venue closes or decides the contract, or its close passes, it steps aside and the next one is picked. A series with no open contract is said once in the console, then read again every minute.
- **Held contracts.** The contract it leaves stays in the fixed list while the vault holds its shares and its result is not known, so the profile's states keep managing them, for instance selling what is left. Once sold, or decided, it leaves the list, and [claiming](#claiming-winnings-and-allowing-trading) takes over.
- **Picks are named outcomes.** Each pick joins `fixed.assetsSpecific`, so everything that reads the fixed list treats it as a named outcome, and `fixed.enabled` has to be `true` as for any named outcome.
- **Changing the profile.** A series renamed, or turned to its other side, starts over from its next contract. A series taken out of the profile keeps its held contracts in the list until they are gone.

In a catalog strategy's settings a series is chosen with a series picker. It browses the platform's predictions listing narrowed to contracts that recur in a series, and a contract picked there gives its series. Polymarket contracts name their series' slug in the listing, so Polymarket series are offered too. A Limitless series, which the listing does not name, is typed by its stable name.

## Approvals

Kalshi needs none. On Polymarket and Limitless a wallet that signs for itself must have allowed the venue's contracts to take its cash, pUSD on Polymarket and USDC on Limitless, and to move its outcome shares before an order can fill. The venue's own site sends these approvals once, when the wallet first trades there, and so does the vault's **Allow Trading** operation (see [Claiming winnings and allowing trading](#claiming-winnings-and-allowing-trading)), so a wallet that has never traded on the venue's site can be set up from the platform. It is needed once per wallet.

- **Polymarket.** Email-login and browser-wallet accounts trade through a proxy wallet whose approvals Polymarket usually sets up. A wallet without a Funder Address signs for itself and needs them. Polymarket answers "not enough balance" for both money short and an approval missing; the node reads what each exchange contract may take, so a refused buy says when the approval is the cause, and a refused sale on a wallet that signs for itself says the approval to move its shares may be missing. Polymarket also keeps its own reading of a wallet's cash and allowances: once Allow Trading has finished, the vault asks it to read the cash again, and the outcome's shares when the operation names one, and an order it refuses for money or an allowance short is sent once more after it has read them again.
- **Limitless.** The wallet always signs for itself, so it always needs the approvals. Limitless also answers alike for money short and an approval missing, so the node checks: a refused buy reads what the exchange may take (and the fee module, where the fee is taken in USDC), a refused sale whether the exchange (and, on a multi-outcome market, its adapter) may move the shares, and the refusal names the approval that is missing. This check reads the chain through the vault's Base RPC Link, or Base's public link without one.

Paper trading never sends an order, so a missing approval shows only once the strategy runs live.

## Readings: close time, status, result and probability

The `outcome` group reads what a prediction market carries beyond its book. Each reading is about the outcome being walked in the asset scope, like any spot reading:

```jsonc
"metricsSimple": {
  "outcome": {
    "secondsToClose":     true,   // seconds until trading stops; below zero once closed
    "isOpen":             true,   // 1 while the market trades, 0 once it has stopped
    "payout":             true,   // what one share paid: 1 won, 0 lost
    "impliedProbability": true    // the chance the market puts on the outcome, 0 to 1
  }
}
```

| Reading | Value |
| --- | --- |
| `outcome.secondsToClose` | Seconds until the close the venue names. Below zero once closed; unavailable where the venue names no close. |
| `outcome.isOpen` | `1` while the market trades, `0` once it has stopped. |
| `outcome.payout` | What one share paid at the result: `1` for the winning outcome, `0` for a losing one. Unavailable until the market is resolved. |
| `outcome.impliedProbability` | Once resolved, the payout. Before that, the middle of the best bid and the best ask, read from the order book where the venue's tickers carry no best prices, or the last price when one side is missing. Kept between 0 and 1. |

The close and the result come from the venue: Kalshi's close time and result, Polymarket's end date and the winning token of a closed market, and Limitless's expiration and winning outcome.

A close time makes a deadline part of the market instead of a calendar constant. For example, stand down five minutes before the close:

```jsonc
"check": "outcome.secondsToClose > 300 && outcome.isOpen == 1"
```

To read the same question on another prediction vault, pin a derived reading to that vault and that outcome. The outcome has to be one the other vault has loaded: in its venue's bulk list, or named in `fixed.assetsSpecific`.

```jsonc
"metricsDerived": {
  "kalshiYesProbability": {
    "use": "outcome.impliedProbability",
    "override": {
      "targetAsset":  "KXBTCD-26JAN3017-T105000-YES",   // placeholder ticker
      "targetMarket": "USD",
      "route":        { "vault": "kalshi" }
    }
  }
}
```

## Resolution

When a market resolves, `outcome.isOpen` reads `0`, `outcome.payout` reads `1` or `0`, and the vault values the outcome's shares at what they paid: one unit of the quote asset per winning share and nothing per losing one, instead of the last price they traded at. The outcome stays loaded, so its readings keep answering while the shares are held.

What happens to the shares then depends on the venue. Kalshi settles them by itself. On Polymarket and Limitless winning shares stay in the wallet as tokens until someone claims them: on the venue's own site, or with the vault's **Claim Winnings** operation, which the vault can also run by itself (see [Claiming winnings and allowing trading](#claiming-winnings-and-allowing-trading)). A strategy does not claim. Until the shares are claimed they count at 1 each in the vault's value.

What a resolved position paid is kept as a **Prediction Settlement** transaction in the vault's transactions: its market, the outcome it paid on and that outcome's asset where the node knows it, how it was paid, the amount, the fee and the shares it closed. Each venue's own record is read:

- **Kalshi**: its settlements, one per settled market, with the revenue and the fee.
- **Polymarket**: the redemptions and merges of the wallet that holds the funds. A redemption lists each outcome on its own row, a losing one paying nothing, and none carries a fee.
- **Limitless**: its claims and merges.

A merge turns one share of each outcome of a market back into one unit of cash. Settlements are read about once an hour, whether or not a strategy drives the vault, up to a moment an hour back; the first reading looks back a week. Each payout is recorded once, however often it is read, and a reading the venue refuses waits an hour, then twice as long each time, at most six hours.

A strategy should stop trading an outcome before it resolves: gate entries on `outcome.secondsToClose`, and route exits so they fire while there are still bids to take. A pinned outcome does not move on to the next market of a series: re-point `fixed.assetsSpecific` when a market closes, or name the series in [`fixed.series`](#following-a-series-fixedseries) and the strategy moves on by itself.

## Claiming winnings and allowing trading

Two operations send transactions from a Polymarket or Limitless vault. Start either from the operations of a Polymarket or Limitless contract in the platform, for that contract's market or for every market. Kalshi needs neither: it pays out by itself and takes no approvals.

| Operation | What it does |
| --- | --- |
| **Claim Winnings** | Collects the cash resolved markets paid for the shares the vault holds: the contract's market, or every resolved market held, at most 20 per run. Shares that all lost are left alone, as claiming them would only spend a fee. A Polymarket or Limitless market is claimed only while the wallet still holds its shares on chain, so a payout the venue still lists after it was claimed is not claimed again. Polymarket pays its claims in pUSD: a market of conditional tokens is claimed through Polymarket's collateral adapter, the one for multi-outcome markets where it is one, and a market on its second protocol through Polymarket's router, one outcome at a time, an approval the claim needs and the wallet lacks being granted first. A venue still on order version 1 claims as before, in USDC.e. A resolved Limitless market whose details the node cannot read, or a grouped one that names no adapter, is left for a later claim with a note saying so. A resolved market of Limitless's automated market maker is claimed the same way, straight from the shares contract, as its shares are positions there too. With nothing to claim, it fails and says why. |
| **Allow Trading** | Lets the venue's contracts take the wallet's cash and move its shares. On Limitless these are its exchange contracts, taking USDC. On Polymarket, from order version 2 on, it grants the list Polymarket's own setup grants, its exchanges, collateral adapters, router, automatic claiming and modules, taking pUSD; on version 1, the old exchanges and adapter, taking USDC.e. It reads what is allowed already and grants only what is missing, so a wallet already set up sends nothing. |

Both are signed with the vault's wallet key and sent through the vault's own chain link: the **Polygon RPC Link** on Polymarket, the **Base RPC Link** on Limitless. A vault without its link is refused before anything is read. A transaction the chain's estimate says would fail is refused before any fee is spent, and each transaction is confirmed before the next is signed. The signing wallet pays the network fee, in POL on Polymarket and in ETH on Limitless, so keep a little there. On an email-login Polymarket account that is the wallet whose key you exported, not the proxy wallet that holds the funds, so put a little POL on it. The vault sends these itself rather than through Polymarket's relayer, which needs keys the vault does not hold; for an email-login account the calls go through its proxy wallet, and for a browser-wallet account through its Safe, sent by the signing wallet as the owner. For a deposit wallet both operations are refused with the reason, as Polymarket sends its approvals and claims through that relayer: allow trading and claim on Polymarket's site.

**Claim winnings by itself.** Turn on **Claim winnings by itself** in a Polymarket or Limitless vault's general details (`autoClaimPredictions`, off until the owner turns it on) and the vault claims without being asked. Between the platform's tasks, every ten minutes, it checks whether the market of an outcome it holds has paid, and once an hour it also asks the venue's own positions, for markets the node does not follow; either starts a claim of everything waiting. The platform is told when a claim was sent, and when one could not be, after which the vault waits an hour before trying again. Nothing to claim is silent. The cash then shows in the balances, and the payout in the vault's transactions as a Prediction Settlement once the hourly reading has it.

## Fees

| Provider | What the fee readings show | Own fills |
| --- | --- | --- |
| Kalshi | `market.feeTakerPercentage` reads the taker fee: 7% of the price times one minus the price per contract, times the multiplier of the market's series, which as a share of the money spent is that multiple of 7% of one minus the price. `market.feeMakerPercentage` reads a quarter of it on a series that charges makers, half on one that charges combination makers, and 0 on the rest, as makers pay none on most markets. Each market takes its event's own fee terms where it has them, else its series', read once an hour, and its fees are set from its price when the market list is read. A series with a flat fee table, and a market whose terms could not be read, keep the general rate and no maker fee. | Carry the fee the venue charged. |
| Polymarket | Both read 0, as most markets charge no fee. | A taker fill carries the venue's fee, the fee rate times the cheaper of the price and its complement, times the shares, in USDC. Makers pay none. |
| Limitless | Both read 0, as the venue gives no way to work out an order's fee before it is placed. | A fill of the node's own order that matched as the order was placed carries the fee the venue's answer stated, in the outcome's shares or in USDC. A fill matched later, while the order rested, pays no fee, and a fill of an order placed outside the node carries none. |

A take-profit check does not include fees unless you write them in. On Kalshi, where the fee is largest near 0.50, add it to the target, for instance `100 * (marketSummary.bestBid / balance.avgBuyPrice) - 100 >= takeProfitPct + market.feeTakerPercentage`, with `market.feeTakerPercentage` declared in `metricsSimple`.

## Paper mode

[Fake mode](../140-glossary.md#fake-mode) works on prediction vaults as on any spot vault. A paper limit order fills once the book reaches its price, a paper market order fills at once, and the maker fee (taker for a market order) is taken, so a Kalshi market order pays its taker fee on paper too. The fills are whole and never wait in a queue, which flatters a thin prediction book. Approvals are never exercised, since no order reaches the venue. A paper run lasts 24 hours unless `fakeModeHours` (1 to 720) says otherwise; match it to the life of the market you are testing. With `fixed.series` the run moves from contract to contract for as long as it lasts.

## Next

- [Earn, Staking and Lending](078-earn-staking-and-lending.md): money kept in a venue's earn offerings, and money lent and staked on chains.
