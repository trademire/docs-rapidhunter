# Platform metrics reference

Generated from the platform API help maps.

Every row is a value you can declare as a platform metric. The metric path in the first column is what you write in the declaration. The field group beside it is the name the platform files the value under, shown so a row can be matched against the platform's own help pages. The projection column lists the operators that turn the value into a number, since every metric value in a strategy is a number.

The author supplies column is what your declaration has to state for that value. It lists only the choices you alone can make - the asset or pair being scanned is filled in from the round, and paging and ordering are chosen for you, so neither is ever written by hand. A venue may be pinned only where the column says yes, which is where the value is published per exchange, or where it is published both combined and exchange by exchange. Where the exchange is a required selector, pinning a venue is how you supply it, so the exchange key does not need to be written twice.

## Projection operators by type

| Type | Operators | Result |
| --- | --- | --- |
| `number` | none needed | the value itself |
| `boolean` | none needed | zero or one |
| `string` | `equals`, `oneOf`, `length`, `toNumber` | zero or one, or the parsed number |
| `array` | `count`, `sum`, `avg`, `min`, `max`, `at`, `contains` | a number |
| `object` | `path` first, then any operator of the projected type | a number |

## Categories

| Category | Help path |
| --- | --- |
| `assets` | `/assets/help` |
| `markets` | `/markets/help` |
| `exchanges` | `/exchanges/help` |
| `chains` | `/chains/help` |
| `macro` | `/macro/help` |
| `trading` | `/trading/help` |
| `vaults` | `/vaults/help` |
| `strategies` | `/strategies/help` |
| `pools` | `/pool/help` |

## Assets (`assets`)

Help path: `/assets/help`

| Metric path | Field group | Field | Type | Item type | Projection | Author supplies | Venue pin | Rate limit | Shape |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `assets.assetList.symbol` | `asset-list[":symbol"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / min | list |
| `assets.assetList.name` | `asset-list[":symbol"]` | `name` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / min | list |
| `assets.assetList.logo` | `asset-list[":symbol"]` | `logo` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / min | list |
| `assets.assetList.assetType` | `asset-list[":symbol"]` | `assetType` | `number` | - | none needed | - | - | 10 / min | list |
| `assets.assetList.isListed` | `asset-list[":symbol"]` | `isListed` | `boolean` | - | none needed | - | - | 10 / min | list |
| `assets.assetList.lastPrice` | `asset-list[":symbol"]` | `lastPrice` | `number` | - | none needed | - | - | 10 / min | list |
| `assets.assetList.priceQuote` | `asset-list[":symbol"]` | `priceQuote` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / min | list |
| `assets.assetList.sourceDelaySecs` | `asset-list[":symbol"]` | `sourceDelaySecs` | `number` | - | none needed | - | - | 10 / min | list |
| `assets.assetGet.symbol` | `asset-get[":symbol"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `assets.assetGet.name` | `asset-get[":symbol"]` | `name` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `assets.assetGet.logo` | `asset-get[":symbol"]` | `logo` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `assets.assetGet.assetType` | `asset-get[":symbol"]` | `assetType` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.isListed` | `asset-get[":symbol"]` | `isListed` | `boolean` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.lastPrice` | `asset-get[":symbol"]` | `lastPrice` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.priceQuote` | `asset-get[":symbol"]` | `priceQuote` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `assets.assetGet.volume24h` | `asset-get[":symbol"]` | `volume24h` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.change24h` | `asset-get[":symbol"]` | `change24h` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.dominance` | `asset-get[":symbol"]` | `dominance` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.nrOfExchanges` | `asset-get[":symbol"]` | `nrOfExchanges` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.sourceDelaySecs` | `asset-get[":symbol"]` | `sourceDelaySecs` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.limits` | `asset-get[":symbol"]` | `limits` | `object` | - | path, then any operator of the projected type | - | - | 30 / min | single |
| `assets.assetGet.chains` | `asset-get[":symbol"]` | `chains` | `array` | `object` | count, sum, avg, min, max, at, contains | - | - | 30 / min | single |
| `assets.assetGet.limits.precision` | `asset-get[":symbol"].limits` | `precision` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.limits.orderMin` | `asset-get[":symbol"].limits` | `orderMin` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.limits.orderMax` | `asset-get[":symbol"].limits` | `orderMax` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.limits.depositMin` | `asset-get[":symbol"].limits` | `depositMin` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.limits.depositMax` | `asset-get[":symbol"].limits` | `depositMax` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.limits.withdrawalMin` | `asset-get[":symbol"].limits` | `withdrawalMin` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.limits.withdrawalMax` | `asset-get[":symbol"].limits` | `withdrawalMax` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.chains.network` | `asset-get[":symbol"].chains[":network"]` | `network` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `assets.assetGet.chains.contractAddress` | `asset-get[":symbol"].chains[":network"]` | `contractAddress` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `assets.assetGet.chains.depositEnabled` | `asset-get[":symbol"].chains[":network"]` | `depositEnabled` | `boolean` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.chains.withdrawEnabled` | `asset-get[":symbol"].chains[":network"]` | `withdrawEnabled` | `boolean` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.chains.withdrawFee` | `asset-get[":symbol"].chains[":network"]` | `withdrawFee` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.chains.withdrawMin` | `asset-get[":symbol"].chains[":network"]` | `withdrawMin` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.chains.withdrawMax` | `asset-get[":symbol"].chains[":network"]` | `withdrawMax` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.chains.depositMin` | `asset-get[":symbol"].chains[":network"]` | `depositMin` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.chains.confirmations` | `asset-get[":symbol"].chains[":network"]` | `confirmations` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetGet.chains.isDefault` | `asset-get[":symbol"].chains[":network"]` | `isDefault` | `boolean` | - | none needed | - | - | 30 / min | single |
| `assets.assetProfile.symbol` | `asset-profile[":symbol"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `assets.assetProfile.name` | `asset-profile[":symbol"]` | `name` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `assets.assetProfile.description` | `asset-profile[":symbol"]` | `description` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `assets.assetProfile.supplyCirculating` | `asset-profile[":symbol"]` | `supplyCirculating` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetProfile.supplyTotal` | `asset-profile[":symbol"]` | `supplyTotal` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetProfile.supplyMax` | `asset-profile[":symbol"]` | `supplyMax` | `number` | - | none needed | - | - | 30 / min | single |
| `assets.assetProfile.urls` | `asset-profile[":symbol"]` | `urls` | `array` | `object` | count, sum, avg, min, max, at, contains | - | - | 30 / min | single |
| `assets.assetProfile.tags` | `asset-profile[":symbol"]` | `tags` | `array` | `string` | count, sum, avg, min, max, at, contains | - | - | 30 / min | single |
| `assets.assetProfile.ratings` | `asset-profile[":symbol"]` | `ratings` | `array` | `object` | count, sum, avg, min, max, at, contains | - | - | 30 / min | single |
| `assets.assetOhlc.symbol` | `asset-ohlc[":symbol"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `assets.assetOhlc.interval` | `asset-ohlc[":symbol"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `assets.assetOhlc.series` | `asset-ohlc[":symbol"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `assets.assetOhlc.summary` | `asset-ohlc[":symbol"]` | `summary` | `object` | - | path, then any operator of the projected type | `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `assets.assetIndicators.symbol` | `asset-indicators[":symbol"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.interval` | `asset-indicators[":symbol"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.tComputed` | `asset-indicators[":symbol"]` | `tComputed` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.changePct_val` | `asset-indicators[":symbol"]` | `changePct_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.changePct_periods` | `asset-indicators[":symbol"]` | `changePct_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.changePct_periodsNeeded` | `asset-indicators[":symbol"]` | `changePct_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.changePct9_val` | `asset-indicators[":symbol"]` | `changePct9_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.changePct9_periods` | `asset-indicators[":symbol"]` | `changePct9_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.changePct9_periodsNeeded` | `asset-indicators[":symbol"]` | `changePct9_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.changePct12_val` | `asset-indicators[":symbol"]` | `changePct12_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.changePct12_periods` | `asset-indicators[":symbol"]` | `changePct12_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.changePct12_periodsNeeded` | `asset-indicators[":symbol"]` | `changePct12_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.changePct25_val` | `asset-indicators[":symbol"]` | `changePct25_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.changePct25_periods` | `asset-indicators[":symbol"]` | `changePct25_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.changePct25_periodsNeeded` | `asset-indicators[":symbol"]` | `changePct25_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.sma20_val` | `asset-indicators[":symbol"]` | `sma20_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.sma20_periods` | `asset-indicators[":symbol"]` | `sma20_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.sma20_periodsNeeded` | `asset-indicators[":symbol"]` | `sma20_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.sma50_val` | `asset-indicators[":symbol"]` | `sma50_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.sma50_periods` | `asset-indicators[":symbol"]` | `sma50_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.sma50_periodsNeeded` | `asset-indicators[":symbol"]` | `sma50_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.sma200_val` | `asset-indicators[":symbol"]` | `sma200_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.sma200_periods` | `asset-indicators[":symbol"]` | `sma200_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.sma200_periodsNeeded` | `asset-indicators[":symbol"]` | `sma200_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.ema9_val` | `asset-indicators[":symbol"]` | `ema9_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.ema9_periods` | `asset-indicators[":symbol"]` | `ema9_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.ema9_periodsNeeded` | `asset-indicators[":symbol"]` | `ema9_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.ema21_val` | `asset-indicators[":symbol"]` | `ema21_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.ema21_periods` | `asset-indicators[":symbol"]` | `ema21_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.ema21_periodsNeeded` | `asset-indicators[":symbol"]` | `ema21_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.ema50_val` | `asset-indicators[":symbol"]` | `ema50_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.ema50_periods` | `asset-indicators[":symbol"]` | `ema50_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.ema50_periodsNeeded` | `asset-indicators[":symbol"]` | `ema50_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rsi9_val` | `asset-indicators[":symbol"]` | `rsi9_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rsi9_periods` | `asset-indicators[":symbol"]` | `rsi9_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rsi9_periodsNeeded` | `asset-indicators[":symbol"]` | `rsi9_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rsi14_val` | `asset-indicators[":symbol"]` | `rsi14_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rsi14_periods` | `asset-indicators[":symbol"]` | `rsi14_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rsi14_periodsNeeded` | `asset-indicators[":symbol"]` | `rsi14_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rsi21_val` | `asset-indicators[":symbol"]` | `rsi21_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rsi21_periods` | `asset-indicators[":symbol"]` | `rsi21_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rsi21_periodsNeeded` | `asset-indicators[":symbol"]` | `rsi21_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.atr7_val` | `asset-indicators[":symbol"]` | `atr7_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.atr7_periods` | `asset-indicators[":symbol"]` | `atr7_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.atr7_periodsNeeded` | `asset-indicators[":symbol"]` | `atr7_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.atr14_val` | `asset-indicators[":symbol"]` | `atr14_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.atr14_periods` | `asset-indicators[":symbol"]` | `atr14_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.atr14_periodsNeeded` | `asset-indicators[":symbol"]` | `atr14_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.atr21_val` | `asset-indicators[":symbol"]` | `atr21_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.atr21_periods` | `asset-indicators[":symbol"]` | `atr21_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.atr21_periodsNeeded` | `asset-indicators[":symbol"]` | `atr21_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.bollinger1sd_val` | `asset-indicators[":symbol"]` | `bollinger1sd_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.bollinger1sd_upper` | `asset-indicators[":symbol"]` | `bollinger1sd_upper` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.bollinger1sd_lower` | `asset-indicators[":symbol"]` | `bollinger1sd_lower` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.bollinger1sd_periods` | `asset-indicators[":symbol"]` | `bollinger1sd_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.bollinger1sd_periodsNeeded` | `asset-indicators[":symbol"]` | `bollinger1sd_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.bollinger2sd_val` | `asset-indicators[":symbol"]` | `bollinger2sd_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.bollinger2sd_upper` | `asset-indicators[":symbol"]` | `bollinger2sd_upper` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.bollinger2sd_lower` | `asset-indicators[":symbol"]` | `bollinger2sd_lower` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.bollinger2sd_periods` | `asset-indicators[":symbol"]` | `bollinger2sd_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.bollinger2sd_periodsNeeded` | `asset-indicators[":symbol"]` | `bollinger2sd_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.bollinger3sd_val` | `asset-indicators[":symbol"]` | `bollinger3sd_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.bollinger3sd_upper` | `asset-indicators[":symbol"]` | `bollinger3sd_upper` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.bollinger3sd_lower` | `asset-indicators[":symbol"]` | `bollinger3sd_lower` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.bollinger3sd_periods` | `asset-indicators[":symbol"]` | `bollinger3sd_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.bollinger3sd_periodsNeeded` | `asset-indicators[":symbol"]` | `bollinger3sd_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.macd_val` | `asset-indicators[":symbol"]` | `macd_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.macd_signal` | `asset-indicators[":symbol"]` | `macd_signal` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.macd_histogram` | `asset-indicators[":symbol"]` | `macd_histogram` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.macd_periods` | `asset-indicators[":symbol"]` | `macd_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.macd_periodsNeeded` | `asset-indicators[":symbol"]` | `macd_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.macd535_val` | `asset-indicators[":symbol"]` | `macd535_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.macd535_signal` | `asset-indicators[":symbol"]` | `macd535_signal` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.macd535_histogram` | `asset-indicators[":symbol"]` | `macd535_histogram` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.macd535_periods` | `asset-indicators[":symbol"]` | `macd535_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.macd535_periodsNeeded` | `asset-indicators[":symbol"]` | `macd535_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.relativeVolume10_val` | `asset-indicators[":symbol"]` | `relativeVolume10_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.relativeVolume10_periods` | `asset-indicators[":symbol"]` | `relativeVolume10_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.relativeVolume10_periodsNeeded` | `asset-indicators[":symbol"]` | `relativeVolume10_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.relativeVolume20_val` | `asset-indicators[":symbol"]` | `relativeVolume20_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.relativeVolume20_periods` | `asset-indicators[":symbol"]` | `relativeVolume20_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.relativeVolume20_periodsNeeded` | `asset-indicators[":symbol"]` | `relativeVolume20_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.relativeVolume50_val` | `asset-indicators[":symbol"]` | `relativeVolume50_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.relativeVolume50_periods` | `asset-indicators[":symbol"]` | `relativeVolume50_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.relativeVolume50_periodsNeeded` | `asset-indicators[":symbol"]` | `relativeVolume50_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingHigh10_val` | `asset-indicators[":symbol"]` | `rollingHigh10_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingHigh10_periods` | `asset-indicators[":symbol"]` | `rollingHigh10_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingHigh10_periodsNeeded` | `asset-indicators[":symbol"]` | `rollingHigh10_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingHigh20_val` | `asset-indicators[":symbol"]` | `rollingHigh20_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingHigh20_periods` | `asset-indicators[":symbol"]` | `rollingHigh20_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingHigh20_periodsNeeded` | `asset-indicators[":symbol"]` | `rollingHigh20_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingHigh55_val` | `asset-indicators[":symbol"]` | `rollingHigh55_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingHigh55_periods` | `asset-indicators[":symbol"]` | `rollingHigh55_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingHigh55_periodsNeeded` | `asset-indicators[":symbol"]` | `rollingHigh55_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingLow10_val` | `asset-indicators[":symbol"]` | `rollingLow10_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingLow10_periods` | `asset-indicators[":symbol"]` | `rollingLow10_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingLow10_periodsNeeded` | `asset-indicators[":symbol"]` | `rollingLow10_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingLow20_val` | `asset-indicators[":symbol"]` | `rollingLow20_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingLow20_periods` | `asset-indicators[":symbol"]` | `rollingLow20_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingLow20_periodsNeeded` | `asset-indicators[":symbol"]` | `rollingLow20_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingLow55_val` | `asset-indicators[":symbol"]` | `rollingLow55_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingLow55_periods` | `asset-indicators[":symbol"]` | `rollingLow55_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rollingLow55_periodsNeeded` | `asset-indicators[":symbol"]` | `rollingLow55_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.vwap_val` | `asset-indicators[":symbol"]` | `vwap_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.vwap_periods` | `asset-indicators[":symbol"]` | `vwap_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rankPct20_val` | `asset-indicators[":symbol"]` | `rankPct20_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rankPct20_periods` | `asset-indicators[":symbol"]` | `rankPct20_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rankPct20_periodsNeeded` | `asset-indicators[":symbol"]` | `rankPct20_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rankPct50_val` | `asset-indicators[":symbol"]` | `rankPct50_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rankPct50_periods` | `asset-indicators[":symbol"]` | `rankPct50_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `assets.assetIndicators.rankPct50_periodsNeeded` | `asset-indicators[":symbol"]` | `rankPct50_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |

## Markets (`markets`)

Help path: `/markets/help`

| Metric path | Field group | Field | Type | Item type | Projection | Author supplies | Venue pin | Rate limit | Shape |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `markets.marketList.pair` | `market-list[":pair"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / min | list |
| `markets.marketList.baseSymbol` | `market-list[":pair"]` | `baseSymbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / min | list |
| `markets.marketList.quoteSymbol` | `market-list[":pair"]` | `quoteSymbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / min | list |
| `markets.marketList.isActive` | `market-list[":pair"]` | `isActive` | `boolean` | - | none needed | - | - | 10 / min | list |
| `markets.marketList.lastPrice` | `market-list[":pair"]` | `lastPrice` | `number` | - | none needed | - | - | 10 / min | list |
| `markets.marketList.priceQuote` | `market-list[":pair"]` | `priceQuote` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / min | list |
| `markets.marketList.sourceDelaySecs` | `market-list[":pair"]` | `sourceDelaySecs` | `number` | - | none needed | - | - | 10 / min | list |
| `markets.ticker.pair` | `ticker[":pair"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | - | yes | 30 / min | list, single |
| `markets.ticker.baseSymbol` | `ticker[":pair"]` | `baseSymbol` | `string` | - | equals, oneOf, length, toNumber | - | yes | 30 / min | list, single |
| `markets.ticker.quoteSymbol` | `ticker[":pair"]` | `quoteSymbol` | `string` | - | equals, oneOf, length, toNumber | - | yes | 30 / min | list, single |
| `markets.ticker.nrOfExchanges` | `ticker[":pair"]` | `nrOfExchanges` | `number` | - | none needed | - | yes | 30 / min | list, single |
| `markets.ticker.lastPrice` | `ticker[":pair"]` | `lastPrice` | `number` | - | none needed | - | yes | 30 / min | list, single |
| `markets.ticker.change` | `ticker[":pair"]` | `change` | `number` | - | none needed | - | yes | 30 / min | list, single |
| `markets.ticker.bidPrice` | `ticker[":pair"]` | `bidPrice` | `number` | - | none needed | - | yes | 30 / min | list, single |
| `markets.ticker.askPrice` | `ticker[":pair"]` | `askPrice` | `number` | - | none needed | - | yes | 30 / min | list, single |
| `markets.ticker.volume` | `ticker[":pair"]` | `volume` | `number` | - | none needed | - | yes | 30 / min | list, single |
| `markets.ticker.spread` | `ticker[":pair"]` | `spread` | `number` | - | none needed | - | yes | 30 / min | list, single |
| `markets.ticker.hasVolumeData` | `ticker[":pair"]` | `hasVolumeData` | `boolean` | - | none needed | - | yes | 30 / min | list, single |
| `markets.ticker.hasPriceData` | `ticker[":pair"]` | `hasPriceData` | `boolean` | - | none needed | - | yes | 30 / min | list, single |
| `markets.ticker.sourceDelaySecs` | `ticker[":pair"]` | `sourceDelaySecs` | `number` | - | none needed | - | yes | 30 / min | list, single |
| `markets.listing.pair` | `listing[":pair"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `markets.listing.baseSymbol` | `listing[":pair"]` | `baseSymbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `markets.listing.quoteSymbol` | `listing[":pair"]` | `quoteSymbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `markets.listing.isListed` | `listing[":pair"]` | `isListed` | `boolean` | - | none needed | - | - | 30 / min | single |
| `markets.listing.isActive` | `listing[":pair"]` | `isActive` | `boolean` | - | none needed | - | - | 30 / min | single |
| `markets.listing.openTrading` | `listing[":pair"]` | `openTrading` | `boolean` | - | none needed | - | - | 30 / min | single |
| `markets.listing.openApiTrading` | `listing[":pair"]` | `openApiTrading` | `boolean` | - | none needed | - | - | 30 / min | single |
| `markets.listing.hasMarginTrading` | `listing[":pair"]` | `hasMarginTrading` | `boolean` | - | none needed | - | - | 30 / min | single |
| `markets.limits.pair` | `limits[":pair"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `markets.limits.basePrecision` | `limits[":pair"]` | `basePrecision` | `number` | - | none needed | - | - | 30 / min | single |
| `markets.limits.quotePrecision` | `limits[":pair"]` | `quotePrecision` | `number` | - | none needed | - | - | 30 / min | single |
| `markets.limits.priceMin` | `limits[":pair"]` | `priceMin` | `number` | - | none needed | - | - | 30 / min | single |
| `markets.limits.priceMax` | `limits[":pair"]` | `priceMax` | `number` | - | none needed | - | - | 30 / min | single |
| `markets.limits.priceTick` | `limits[":pair"]` | `priceTick` | `number` | - | none needed | - | - | 30 / min | single |
| `markets.limits.quantityMin` | `limits[":pair"]` | `quantityMin` | `number` | - | none needed | - | - | 30 / min | single |
| `markets.limits.quantityMax` | `limits[":pair"]` | `quantityMax` | `number` | - | none needed | - | - | 30 / min | single |
| `markets.limits.quantityTick` | `limits[":pair"]` | `quantityTick` | `number` | - | none needed | - | - | 30 / min | single |
| `markets.limits.totalMin` | `limits[":pair"]` | `totalMin` | `number` | - | none needed | - | - | 30 / min | single |
| `markets.limits.totalMax` | `limits[":pair"]` | `totalMax` | `number` | - | none needed | - | - | 30 / min | single |
| `markets.limits.feeMaker` | `limits[":pair"]` | `feeMaker` | `number` | - | none needed | - | - | 30 / min | single |
| `markets.limits.feeTaker` | `limits[":pair"]` | `feeTaker` | `number` | - | none needed | - | - | 30 / min | single |
| `markets.limits.feeIsTiered` | `limits[":pair"]` | `feeIsTiered` | `boolean` | - | none needed | - | - | 30 / min | single |
| `markets.limits.maxNumOrders` | `limits[":pair"]` | `maxNumOrders` | `number` | - | none needed | - | - | 30 / min | single |
| `markets.marketProfile.pair` | `market-profile[":pair"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `markets.marketProfile.baseSymbol` | `market-profile[":pair"]` | `baseSymbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `markets.marketProfile.quoteSymbol` | `market-profile[":pair"]` | `quoteSymbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | single |
| `markets.marketProfile.isListed` | `market-profile[":pair"]` | `isListed` | `boolean` | - | none needed | - | - | 30 / min | single |
| `markets.marketProfile.isActive` | `market-profile[":pair"]` | `isActive` | `boolean` | - | none needed | - | - | 30 / min | single |
| `markets.marketProfile.openTrading` | `market-profile[":pair"]` | `openTrading` | `boolean` | - | none needed | - | - | 30 / min | single |
| `markets.marketProfile.openApiTrading` | `market-profile[":pair"]` | `openApiTrading` | `boolean` | - | none needed | - | - | 30 / min | single |
| `markets.marketProfile.hasMarginTrading` | `market-profile[":pair"]` | `hasMarginTrading` | `boolean` | - | none needed | - | - | 30 / min | single |
| `markets.marketProfile.tags` | `market-profile[":pair"]` | `tags` | `array` | `string` | count, sum, avg, min, max, at, contains | - | - | 30 / min | single |
| `markets.marketOhlc.pair` | `market-ohlc[":pair"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | `field`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `markets.marketOhlc.field` | `market-ohlc[":pair"]` | `field` | `string` | - | equals, oneOf, length, toNumber | `field`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `markets.marketOhlc.interval` | `market-ohlc[":pair"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `field`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `markets.marketOhlc.series` | `market-ohlc[":pair"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `field`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `markets.marketOhlc.summary` | `market-ohlc[":pair"]` | `summary` | `object` | - | path, then any operator of the projected type | `field`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `markets.marketIndicators.pair` | `market-indicators[":pair"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.interval` | `market-indicators[":pair"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.tComputed` | `market-indicators[":pair"]` | `tComputed` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.changePct_val` | `market-indicators[":pair"]` | `changePct_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.changePct_periods` | `market-indicators[":pair"]` | `changePct_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.changePct_periodsNeeded` | `market-indicators[":pair"]` | `changePct_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.changePct9_val` | `market-indicators[":pair"]` | `changePct9_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.changePct9_periods` | `market-indicators[":pair"]` | `changePct9_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.changePct9_periodsNeeded` | `market-indicators[":pair"]` | `changePct9_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.changePct12_val` | `market-indicators[":pair"]` | `changePct12_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.changePct12_periods` | `market-indicators[":pair"]` | `changePct12_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.changePct12_periodsNeeded` | `market-indicators[":pair"]` | `changePct12_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.changePct25_val` | `market-indicators[":pair"]` | `changePct25_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.changePct25_periods` | `market-indicators[":pair"]` | `changePct25_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.changePct25_periodsNeeded` | `market-indicators[":pair"]` | `changePct25_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.sma20_val` | `market-indicators[":pair"]` | `sma20_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.sma20_periods` | `market-indicators[":pair"]` | `sma20_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.sma20_periodsNeeded` | `market-indicators[":pair"]` | `sma20_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.sma50_val` | `market-indicators[":pair"]` | `sma50_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.sma50_periods` | `market-indicators[":pair"]` | `sma50_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.sma50_periodsNeeded` | `market-indicators[":pair"]` | `sma50_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.sma200_val` | `market-indicators[":pair"]` | `sma200_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.sma200_periods` | `market-indicators[":pair"]` | `sma200_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.sma200_periodsNeeded` | `market-indicators[":pair"]` | `sma200_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.ema9_val` | `market-indicators[":pair"]` | `ema9_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.ema9_periods` | `market-indicators[":pair"]` | `ema9_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.ema9_periodsNeeded` | `market-indicators[":pair"]` | `ema9_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.ema21_val` | `market-indicators[":pair"]` | `ema21_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.ema21_periods` | `market-indicators[":pair"]` | `ema21_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.ema21_periodsNeeded` | `market-indicators[":pair"]` | `ema21_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.ema50_val` | `market-indicators[":pair"]` | `ema50_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.ema50_periods` | `market-indicators[":pair"]` | `ema50_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.ema50_periodsNeeded` | `market-indicators[":pair"]` | `ema50_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rsi9_val` | `market-indicators[":pair"]` | `rsi9_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rsi9_periods` | `market-indicators[":pair"]` | `rsi9_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rsi9_periodsNeeded` | `market-indicators[":pair"]` | `rsi9_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rsi14_val` | `market-indicators[":pair"]` | `rsi14_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rsi14_periods` | `market-indicators[":pair"]` | `rsi14_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rsi14_periodsNeeded` | `market-indicators[":pair"]` | `rsi14_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rsi21_val` | `market-indicators[":pair"]` | `rsi21_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rsi21_periods` | `market-indicators[":pair"]` | `rsi21_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rsi21_periodsNeeded` | `market-indicators[":pair"]` | `rsi21_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.atr7_val` | `market-indicators[":pair"]` | `atr7_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.atr7_periods` | `market-indicators[":pair"]` | `atr7_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.atr7_periodsNeeded` | `market-indicators[":pair"]` | `atr7_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.atr14_val` | `market-indicators[":pair"]` | `atr14_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.atr14_periods` | `market-indicators[":pair"]` | `atr14_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.atr14_periodsNeeded` | `market-indicators[":pair"]` | `atr14_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.atr21_val` | `market-indicators[":pair"]` | `atr21_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.atr21_periods` | `market-indicators[":pair"]` | `atr21_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.atr21_periodsNeeded` | `market-indicators[":pair"]` | `atr21_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.bollinger1sd_val` | `market-indicators[":pair"]` | `bollinger1sd_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.bollinger1sd_upper` | `market-indicators[":pair"]` | `bollinger1sd_upper` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.bollinger1sd_lower` | `market-indicators[":pair"]` | `bollinger1sd_lower` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.bollinger1sd_periods` | `market-indicators[":pair"]` | `bollinger1sd_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.bollinger1sd_periodsNeeded` | `market-indicators[":pair"]` | `bollinger1sd_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.bollinger2sd_val` | `market-indicators[":pair"]` | `bollinger2sd_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.bollinger2sd_upper` | `market-indicators[":pair"]` | `bollinger2sd_upper` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.bollinger2sd_lower` | `market-indicators[":pair"]` | `bollinger2sd_lower` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.bollinger2sd_periods` | `market-indicators[":pair"]` | `bollinger2sd_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.bollinger2sd_periodsNeeded` | `market-indicators[":pair"]` | `bollinger2sd_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.bollinger3sd_val` | `market-indicators[":pair"]` | `bollinger3sd_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.bollinger3sd_upper` | `market-indicators[":pair"]` | `bollinger3sd_upper` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.bollinger3sd_lower` | `market-indicators[":pair"]` | `bollinger3sd_lower` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.bollinger3sd_periods` | `market-indicators[":pair"]` | `bollinger3sd_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.bollinger3sd_periodsNeeded` | `market-indicators[":pair"]` | `bollinger3sd_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.macd_val` | `market-indicators[":pair"]` | `macd_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.macd_signal` | `market-indicators[":pair"]` | `macd_signal` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.macd_histogram` | `market-indicators[":pair"]` | `macd_histogram` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.macd_periods` | `market-indicators[":pair"]` | `macd_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.macd_periodsNeeded` | `market-indicators[":pair"]` | `macd_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.macd535_val` | `market-indicators[":pair"]` | `macd535_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.macd535_signal` | `market-indicators[":pair"]` | `macd535_signal` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.macd535_histogram` | `market-indicators[":pair"]` | `macd535_histogram` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.macd535_periods` | `market-indicators[":pair"]` | `macd535_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.macd535_periodsNeeded` | `market-indicators[":pair"]` | `macd535_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.relativeVolume10_val` | `market-indicators[":pair"]` | `relativeVolume10_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.relativeVolume10_periods` | `market-indicators[":pair"]` | `relativeVolume10_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.relativeVolume10_periodsNeeded` | `market-indicators[":pair"]` | `relativeVolume10_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.relativeVolume20_val` | `market-indicators[":pair"]` | `relativeVolume20_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.relativeVolume20_periods` | `market-indicators[":pair"]` | `relativeVolume20_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.relativeVolume20_periodsNeeded` | `market-indicators[":pair"]` | `relativeVolume20_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.relativeVolume50_val` | `market-indicators[":pair"]` | `relativeVolume50_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.relativeVolume50_periods` | `market-indicators[":pair"]` | `relativeVolume50_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.relativeVolume50_periodsNeeded` | `market-indicators[":pair"]` | `relativeVolume50_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingHigh10_val` | `market-indicators[":pair"]` | `rollingHigh10_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingHigh10_periods` | `market-indicators[":pair"]` | `rollingHigh10_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingHigh10_periodsNeeded` | `market-indicators[":pair"]` | `rollingHigh10_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingHigh20_val` | `market-indicators[":pair"]` | `rollingHigh20_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingHigh20_periods` | `market-indicators[":pair"]` | `rollingHigh20_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingHigh20_periodsNeeded` | `market-indicators[":pair"]` | `rollingHigh20_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingHigh55_val` | `market-indicators[":pair"]` | `rollingHigh55_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingHigh55_periods` | `market-indicators[":pair"]` | `rollingHigh55_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingHigh55_periodsNeeded` | `market-indicators[":pair"]` | `rollingHigh55_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingLow10_val` | `market-indicators[":pair"]` | `rollingLow10_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingLow10_periods` | `market-indicators[":pair"]` | `rollingLow10_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingLow10_periodsNeeded` | `market-indicators[":pair"]` | `rollingLow10_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingLow20_val` | `market-indicators[":pair"]` | `rollingLow20_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingLow20_periods` | `market-indicators[":pair"]` | `rollingLow20_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingLow20_periodsNeeded` | `market-indicators[":pair"]` | `rollingLow20_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingLow55_val` | `market-indicators[":pair"]` | `rollingLow55_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingLow55_periods` | `market-indicators[":pair"]` | `rollingLow55_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rollingLow55_periodsNeeded` | `market-indicators[":pair"]` | `rollingLow55_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.vwap_val` | `market-indicators[":pair"]` | `vwap_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.vwap_periods` | `market-indicators[":pair"]` | `vwap_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rankPct20_val` | `market-indicators[":pair"]` | `rankPct20_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rankPct20_periods` | `market-indicators[":pair"]` | `rankPct20_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rankPct20_periodsNeeded` | `market-indicators[":pair"]` | `rankPct20_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rankPct50_val` | `market-indicators[":pair"]` | `rankPct50_val` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rankPct50_periods` | `market-indicators[":pair"]` | `rankPct50_periods` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |
| `markets.marketIndicators.rankPct50_periodsNeeded` | `market-indicators[":pair"]` | `rankPct50_periodsNeeded` | `number` | - | none needed | `interval`, `indicatorKey` (optional) | - | 30, 60 / min | single |

## Exchanges (`exchanges`)

Help path: `/exchanges/help`

| Metric path | Field group | Field | Type | Item type | Projection | Author supplies | Venue pin | Rate limit | Shape |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `exchanges.exchange.exchangeKey` | `exchange[":exchangeKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.exchangeName` | `exchange[":exchangeKey"]` | `exchangeName` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.icon` | `exchange[":exchangeKey"]` | `icon` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.nrOfAssets` | `exchange[":exchangeKey"]` | `nrOfAssets` | `number` | - | none needed | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.nrOfMarkets` | `exchange[":exchangeKey"]` | `nrOfMarkets` | `number` | - | none needed | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.exchangeVolume24h` | `exchange[":exchangeKey"]` | `exchangeVolume24h` | `number` | - | none needed | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.trustScore` | `exchange[":exchangeKey"]` | `trustScore` | `number` | - | none needed | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.trustScoreRank` | `exchange[":exchangeKey"]` | `trustScoreRank` | `number` | - | none needed | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.exchangeRank` | `exchange[":exchangeKey"]` | `exchangeRank` | `number` | - | none needed | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.companyYear` | `exchange[":exchangeKey"]` | `companyYear` | `number` | - | none needed | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.companyCountry` | `exchange[":exchangeKey"]` | `companyCountry` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.isCentralized` | `exchange[":exchangeKey"]` | `isCentralized` | `boolean` | - | none needed | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.isActive` | `exchange[":exchangeKey"]` | `isActive` | `boolean` | - | none needed | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.hasVolumeData` | `exchange[":exchangeKey"]` | `hasVolumeData` | `boolean` | - | none needed | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.hasTrustScore` | `exchange[":exchangeKey"]` | `hasTrustScore` | `boolean` | - | none needed | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.hasApiSupport` | `exchange[":exchangeKey"]` | `hasApiSupport` | `boolean` | - | none needed | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchange.dominance` | `exchange[":exchangeKey"]` | `dominance` | `number` | - | none needed | `exchangeKey` (optional) | yes | 10, 30 / min | list, single |
| `exchanges.exchangeAsset.exchangeKey` | `exchangeAsset[":assetKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeAsset.assetKey` | `exchangeAsset[":assetKey"]` | `assetKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeAsset.symbol` | `exchangeAsset[":assetKey"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeAsset.localSymbol` | `exchangeAsset[":assetKey"]` | `localSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeAsset.localName` | `exchangeAsset[":assetKey"]` | `localName` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeAsset.isListed` | `exchangeAsset[":assetKey"]` | `isListed` | `boolean` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeAsset.depositEnabled` | `exchangeAsset[":assetKey"]` | `depositEnabled` | `boolean` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeAsset.withdrawEnabled` | `exchangeAsset[":assetKey"]` | `withdrawEnabled` | `boolean` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeAsset.tradingEnabled` | `exchangeAsset[":assetKey"]` | `tradingEnabled` | `boolean` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeAsset.precision` | `exchangeAsset[":assetKey"]` | `precision` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeAsset.withdrawFee` | `exchangeAsset[":assetKey"]` | `withdrawFee` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeAsset.withdrawMin` | `exchangeAsset[":assetKey"]` | `withdrawMin` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeAsset.withdrawMax` | `exchangeAsset[":assetKey"]` | `withdrawMax` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeAsset.depositMin` | `exchangeAsset[":assetKey"]` | `depositMin` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeAsset.depositMax` | `exchangeAsset[":assetKey"]` | `depositMax` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.exchangeKey` | `exchangeMarket[":marketKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.marketKey` | `exchangeMarket[":marketKey"]` | `marketKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.localPair` | `exchangeMarket[":marketKey"]` | `localPair` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.localBaseSymbol` | `exchangeMarket[":marketKey"]` | `localBaseSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.localQuoteSymbol` | `exchangeMarket[":marketKey"]` | `localQuoteSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.isListed` | `exchangeMarket[":marketKey"]` | `isListed` | `boolean` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.isActive` | `exchangeMarket[":marketKey"]` | `isActive` | `boolean` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.openTrading` | `exchangeMarket[":marketKey"]` | `openTrading` | `boolean` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.openApiTrading` | `exchangeMarket[":marketKey"]` | `openApiTrading` | `boolean` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.priceMin` | `exchangeMarket[":marketKey"]` | `priceMin` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.priceMax` | `exchangeMarket[":marketKey"]` | `priceMax` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.priceTick` | `exchangeMarket[":marketKey"]` | `priceTick` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.quantityMin` | `exchangeMarket[":marketKey"]` | `quantityMin` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.quantityMax` | `exchangeMarket[":marketKey"]` | `quantityMax` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.quantityTick` | `exchangeMarket[":marketKey"]` | `quantityTick` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.totalMin` | `exchangeMarket[":marketKey"]` | `totalMin` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.totalMax` | `exchangeMarket[":marketKey"]` | `totalMax` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.feeMaker` | `exchangeMarket[":marketKey"]` | `feeMaker` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.feeTaker` | `exchangeMarket[":marketKey"]` | `feeTaker` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.feeIsTiered` | `exchangeMarket[":marketKey"]` | `feeIsTiered` | `boolean` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.lastPrice` | `exchangeMarket[":marketKey"]` | `lastPrice` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.volume` | `exchangeMarket[":marketKey"]` | `volume` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.bidPrice` | `exchangeMarket[":marketKey"]` | `bidPrice` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarket.askPrice` | `exchangeMarket[":marketKey"]` | `askPrice` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeProfile.exchangeKey` | `exchange-profile[":exchangeKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeProfile.name` | `exchange-profile[":exchangeKey"]` | `name` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeProfile.description` | `exchange-profile[":exchangeKey"]` | `description` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeProfile.companyCountry` | `exchange-profile[":exchangeKey"]` | `companyCountry` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeProfile.companyYear` | `exchange-profile[":exchangeKey"]` | `companyYear` | `number` | - | none needed | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeProfile.capabilities` | `exchange-profile[":exchangeKey"]` | `capabilities` | `object` | - | path, then any operator of the projected type | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeProfile.urls` | `exchange-profile[":exchangeKey"]` | `urls` | `array` | `object` | count, sum, avg, min, max, at, contains | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeProfile.tags` | `exchange-profile[":exchangeKey"]` | `tags` | `array` | `string` | count, sum, avg, min, max, at, contains | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeProfile.ratings` | `exchange-profile[":exchangeKey"]` | `ratings` | `array` | `object` | count, sum, avg, min, max, at, contains | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeOhlc.exchangeKey` | `exchange-ohlc[":exchangeKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `field`, `interval`, `tOldest`, `tNewest` (optional) | yes | 30 / min | single |
| `exchanges.exchangeOhlc.field` | `exchange-ohlc[":exchangeKey"]` | `field` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `field`, `interval`, `tOldest`, `tNewest` (optional) | yes | 30 / min | single |
| `exchanges.exchangeOhlc.interval` | `exchange-ohlc[":exchangeKey"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `field`, `interval`, `tOldest`, `tNewest` (optional) | yes | 30 / min | single |
| `exchanges.exchangeOhlc.series` | `exchange-ohlc[":exchangeKey"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `exchangeKey`, `field`, `interval`, `tOldest`, `tNewest` (optional) | yes | 30 / min | single |
| `exchanges.exchangeOhlc.summary` | `exchange-ohlc[":exchangeKey"]` | `summary` | `object` | - | path, then any operator of the projected type | `exchangeKey`, `field`, `interval`, `tOldest`, `tNewest` (optional) | yes | 30 / min | single |
| `exchanges.exchangeAssetTicker.assetKey` | `exchange-asset-ticker[":assetKey"]` | `assetKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetTicker.globalSymbol` | `exchange-asset-ticker[":assetKey"]` | `globalSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetTicker.localSymbol` | `exchange-asset-ticker[":assetKey"]` | `localSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetTicker.lastPrice` | `exchange-asset-ticker[":assetKey"]` | `lastPrice` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetTicker.priceQuote` | `exchange-asset-ticker[":assetKey"]` | `priceQuote` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetTicker.volume24h` | `exchange-asset-ticker[":assetKey"]` | `volume24h` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetTicker.change24h` | `exchange-asset-ticker[":assetKey"]` | `change24h` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetTicker.dominance` | `exchange-asset-ticker[":assetKey"]` | `dominance` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetLimit.assetKey` | `exchange-asset-limit[":assetKey"]` | `assetKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetLimit.localSymbol` | `exchange-asset-limit[":assetKey"]` | `localSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetLimit.precision` | `exchange-asset-limit[":assetKey"]` | `precision` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetLimit.orderMin` | `exchange-asset-limit[":assetKey"]` | `orderMin` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetLimit.orderMax` | `exchange-asset-limit[":assetKey"]` | `orderMax` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetLimit.depositMin` | `exchange-asset-limit[":assetKey"]` | `depositMin` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetLimit.depositMax` | `exchange-asset-limit[":assetKey"]` | `depositMax` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetLimit.withdrawalMin` | `exchange-asset-limit[":assetKey"]` | `withdrawalMin` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetLimit.withdrawalMax` | `exchange-asset-limit[":assetKey"]` | `withdrawalMax` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetLimit.withdrawFee` | `exchange-asset-limit[":assetKey"]` | `withdrawFee` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetLimit.depositEnabled` | `exchange-asset-limit[":assetKey"]` | `depositEnabled` | `boolean` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetLimit.withdrawEnabled` | `exchange-asset-limit[":assetKey"]` | `withdrawEnabled` | `boolean` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetLimit.tradingEnabled` | `exchange-asset-limit[":assetKey"]` | `tradingEnabled` | `boolean` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeAssetProfile.assetKey` | `exchange-asset-profile[":assetKey"]` | `assetKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeAssetProfile.localSymbol` | `exchange-asset-profile[":assetKey"]` | `localSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeAssetProfile.localName` | `exchange-asset-profile[":assetKey"]` | `localName` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeAssetProfile.isListed` | `exchange-asset-profile[":assetKey"]` | `isListed` | `boolean` | - | none needed | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeAssetProfile.depositEnabled` | `exchange-asset-profile[":assetKey"]` | `depositEnabled` | `boolean` | - | none needed | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeAssetProfile.withdrawEnabled` | `exchange-asset-profile[":assetKey"]` | `withdrawEnabled` | `boolean` | - | none needed | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeAssetProfile.tradingEnabled` | `exchange-asset-profile[":assetKey"]` | `tradingEnabled` | `boolean` | - | none needed | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeAssetProfile.precision` | `exchange-asset-profile[":assetKey"]` | `precision` | `number` | - | none needed | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeAssetProfile.limitsFetchedOn` | `exchange-asset-profile[":assetKey"]` | `limitsFetchedOn` | `number` | - | none needed | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeAssetProfile.isWarning` | `exchange-asset-profile[":assetKey"]` | `isWarning` | `boolean` | - | none needed | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeAssetProfile.tags` | `exchange-asset-profile[":assetKey"]` | `tags` | `array` | `string` | count, sum, avg, min, max, at, contains | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeAssetOhlc.exchangeKey` | `exchange-asset-ohlc[":assetKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `tOldest`, `tNewest` (optional) | yes | 30 / min | single |
| `exchanges.exchangeAssetOhlc.assetKey` | `exchange-asset-ohlc[":assetKey"]` | `assetKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `tOldest`, `tNewest` (optional) | yes | 30 / min | single |
| `exchanges.exchangeAssetOhlc.interval` | `exchange-asset-ohlc[":assetKey"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `tOldest`, `tNewest` (optional) | yes | 30 / min | single |
| `exchanges.exchangeAssetOhlc.series` | `exchange-asset-ohlc[":assetKey"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `exchangeKey`, `interval`, `tOldest`, `tNewest` (optional) | yes | 30 / min | single |
| `exchanges.exchangeAssetOhlc.summary` | `exchange-asset-ohlc[":assetKey"]` | `summary` | `object` | - | path, then any operator of the projected type | `exchangeKey`, `interval`, `tOldest`, `tNewest` (optional) | yes | 30 / min | single |
| `exchanges.exchangeAssetIndicators.exchangeKey` | `exchange-asset-indicators[":assetKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.assetKey` | `exchange-asset-indicators[":assetKey"]` | `assetKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.interval` | `exchange-asset-indicators[":assetKey"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.tComputed` | `exchange-asset-indicators[":assetKey"]` | `tComputed` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.changePct_val` | `exchange-asset-indicators[":assetKey"]` | `changePct_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.changePct_periods` | `exchange-asset-indicators[":assetKey"]` | `changePct_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.changePct_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `changePct_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.changePct9_val` | `exchange-asset-indicators[":assetKey"]` | `changePct9_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.changePct9_periods` | `exchange-asset-indicators[":assetKey"]` | `changePct9_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.changePct9_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `changePct9_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.changePct12_val` | `exchange-asset-indicators[":assetKey"]` | `changePct12_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.changePct12_periods` | `exchange-asset-indicators[":assetKey"]` | `changePct12_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.changePct12_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `changePct12_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.changePct25_val` | `exchange-asset-indicators[":assetKey"]` | `changePct25_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.changePct25_periods` | `exchange-asset-indicators[":assetKey"]` | `changePct25_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.changePct25_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `changePct25_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.sma20_val` | `exchange-asset-indicators[":assetKey"]` | `sma20_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.sma20_periods` | `exchange-asset-indicators[":assetKey"]` | `sma20_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.sma20_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `sma20_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.sma50_val` | `exchange-asset-indicators[":assetKey"]` | `sma50_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.sma50_periods` | `exchange-asset-indicators[":assetKey"]` | `sma50_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.sma50_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `sma50_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.sma200_val` | `exchange-asset-indicators[":assetKey"]` | `sma200_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.sma200_periods` | `exchange-asset-indicators[":assetKey"]` | `sma200_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.sma200_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `sma200_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.ema9_val` | `exchange-asset-indicators[":assetKey"]` | `ema9_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.ema9_periods` | `exchange-asset-indicators[":assetKey"]` | `ema9_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.ema9_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `ema9_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.ema21_val` | `exchange-asset-indicators[":assetKey"]` | `ema21_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.ema21_periods` | `exchange-asset-indicators[":assetKey"]` | `ema21_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.ema21_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `ema21_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.ema50_val` | `exchange-asset-indicators[":assetKey"]` | `ema50_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.ema50_periods` | `exchange-asset-indicators[":assetKey"]` | `ema50_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.ema50_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `ema50_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rsi9_val` | `exchange-asset-indicators[":assetKey"]` | `rsi9_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rsi9_periods` | `exchange-asset-indicators[":assetKey"]` | `rsi9_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rsi9_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rsi9_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rsi14_val` | `exchange-asset-indicators[":assetKey"]` | `rsi14_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rsi14_periods` | `exchange-asset-indicators[":assetKey"]` | `rsi14_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rsi14_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rsi14_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rsi21_val` | `exchange-asset-indicators[":assetKey"]` | `rsi21_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rsi21_periods` | `exchange-asset-indicators[":assetKey"]` | `rsi21_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rsi21_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rsi21_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.atr7_val` | `exchange-asset-indicators[":assetKey"]` | `atr7_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.atr7_periods` | `exchange-asset-indicators[":assetKey"]` | `atr7_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.atr7_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `atr7_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.atr14_val` | `exchange-asset-indicators[":assetKey"]` | `atr14_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.atr14_periods` | `exchange-asset-indicators[":assetKey"]` | `atr14_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.atr14_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `atr14_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.atr21_val` | `exchange-asset-indicators[":assetKey"]` | `atr21_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.atr21_periods` | `exchange-asset-indicators[":assetKey"]` | `atr21_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.atr21_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `atr21_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.bollinger1sd_val` | `exchange-asset-indicators[":assetKey"]` | `bollinger1sd_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.bollinger1sd_upper` | `exchange-asset-indicators[":assetKey"]` | `bollinger1sd_upper` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.bollinger1sd_lower` | `exchange-asset-indicators[":assetKey"]` | `bollinger1sd_lower` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.bollinger1sd_periods` | `exchange-asset-indicators[":assetKey"]` | `bollinger1sd_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.bollinger1sd_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `bollinger1sd_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.bollinger2sd_val` | `exchange-asset-indicators[":assetKey"]` | `bollinger2sd_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.bollinger2sd_upper` | `exchange-asset-indicators[":assetKey"]` | `bollinger2sd_upper` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.bollinger2sd_lower` | `exchange-asset-indicators[":assetKey"]` | `bollinger2sd_lower` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.bollinger2sd_periods` | `exchange-asset-indicators[":assetKey"]` | `bollinger2sd_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.bollinger2sd_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `bollinger2sd_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.bollinger3sd_val` | `exchange-asset-indicators[":assetKey"]` | `bollinger3sd_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.bollinger3sd_upper` | `exchange-asset-indicators[":assetKey"]` | `bollinger3sd_upper` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.bollinger3sd_lower` | `exchange-asset-indicators[":assetKey"]` | `bollinger3sd_lower` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.bollinger3sd_periods` | `exchange-asset-indicators[":assetKey"]` | `bollinger3sd_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.bollinger3sd_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `bollinger3sd_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.macd_val` | `exchange-asset-indicators[":assetKey"]` | `macd_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.macd_signal` | `exchange-asset-indicators[":assetKey"]` | `macd_signal` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.macd_histogram` | `exchange-asset-indicators[":assetKey"]` | `macd_histogram` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.macd_periods` | `exchange-asset-indicators[":assetKey"]` | `macd_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.macd_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `macd_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.macd535_val` | `exchange-asset-indicators[":assetKey"]` | `macd535_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.macd535_signal` | `exchange-asset-indicators[":assetKey"]` | `macd535_signal` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.macd535_histogram` | `exchange-asset-indicators[":assetKey"]` | `macd535_histogram` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.macd535_periods` | `exchange-asset-indicators[":assetKey"]` | `macd535_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.macd535_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `macd535_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.relativeVolume10_val` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume10_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.relativeVolume10_periods` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume10_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.relativeVolume10_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume10_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.relativeVolume20_val` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume20_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.relativeVolume20_periods` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume20_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.relativeVolume20_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume20_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.relativeVolume50_val` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume50_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.relativeVolume50_periods` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume50_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.relativeVolume50_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume50_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingHigh10_val` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh10_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingHigh10_periods` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh10_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingHigh10_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh10_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingHigh20_val` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh20_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingHigh20_periods` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh20_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingHigh20_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh20_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingHigh55_val` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh55_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingHigh55_periods` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh55_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingHigh55_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh55_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingLow10_val` | `exchange-asset-indicators[":assetKey"]` | `rollingLow10_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingLow10_periods` | `exchange-asset-indicators[":assetKey"]` | `rollingLow10_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingLow10_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rollingLow10_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingLow20_val` | `exchange-asset-indicators[":assetKey"]` | `rollingLow20_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingLow20_periods` | `exchange-asset-indicators[":assetKey"]` | `rollingLow20_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingLow20_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rollingLow20_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingLow55_val` | `exchange-asset-indicators[":assetKey"]` | `rollingLow55_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingLow55_periods` | `exchange-asset-indicators[":assetKey"]` | `rollingLow55_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rollingLow55_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rollingLow55_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.vwap_val` | `exchange-asset-indicators[":assetKey"]` | `vwap_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.vwap_periods` | `exchange-asset-indicators[":assetKey"]` | `vwap_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rankPct20_val` | `exchange-asset-indicators[":assetKey"]` | `rankPct20_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rankPct20_periods` | `exchange-asset-indicators[":assetKey"]` | `rankPct20_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rankPct20_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rankPct20_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rankPct50_val` | `exchange-asset-indicators[":assetKey"]` | `rankPct50_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rankPct50_periods` | `exchange-asset-indicators[":assetKey"]` | `rankPct50_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeAssetIndicators.rankPct50_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rankPct50_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketTicker.marketKey` | `exchange-market-ticker[":marketKey"]` | `marketKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarketTicker.localPair` | `exchange-market-ticker[":marketKey"]` | `localPair` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarketTicker.baseSymbol` | `exchange-market-ticker[":marketKey"]` | `baseSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarketTicker.quoteSymbol` | `exchange-market-ticker[":marketKey"]` | `quoteSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarketTicker.lastPrice` | `exchange-market-ticker[":marketKey"]` | `lastPrice` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarketTicker.highPrice24h` | `exchange-market-ticker[":marketKey"]` | `highPrice24h` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarketTicker.lowPrice24h` | `exchange-market-ticker[":marketKey"]` | `lowPrice24h` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarketTicker.change` | `exchange-market-ticker[":marketKey"]` | `change` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarketTicker.volume` | `exchange-market-ticker[":marketKey"]` | `volume` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarketTicker.bidPrice` | `exchange-market-ticker[":marketKey"]` | `bidPrice` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarketTicker.askPrice` | `exchange-market-ticker[":marketKey"]` | `askPrice` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarketTicker.spread` | `exchange-market-ticker[":marketKey"]` | `spread` | `number` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarketTicker.isActive` | `exchange-market-ticker[":marketKey"]` | `isActive` | `boolean` | - | none needed | `exchangeKey` | yes | 10, 30 / min | list, single |
| `exchanges.exchangeMarketOhlcList.marketKey` | `exchange-market-ohlc-list[":marketKey"]` | `marketKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval` (optional) | yes | 10 / min | list |
| `exchanges.exchangeMarketOhlcList.localPair` | `exchange-market-ohlc-list[":marketKey"]` | `localPair` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval` (optional) | yes | 10 / min | list |
| `exchanges.exchangeMarketOhlcList.tOpen` | `exchange-market-ohlc-list[":marketKey"]` | `tOpen` | `number` | - | none needed | `exchangeKey`, `interval` (optional) | yes | 10 / min | list |
| `exchanges.exchangeMarketOhlcList.tClose` | `exchange-market-ohlc-list[":marketKey"]` | `tClose` | `number` | - | none needed | `exchangeKey`, `interval` (optional) | yes | 10 / min | list |
| `exchanges.exchangeMarketOhlcList.open` | `exchange-market-ohlc-list[":marketKey"]` | `open` | `number` | - | none needed | `exchangeKey`, `interval` (optional) | yes | 10 / min | list |
| `exchanges.exchangeMarketOhlcList.high` | `exchange-market-ohlc-list[":marketKey"]` | `high` | `number` | - | none needed | `exchangeKey`, `interval` (optional) | yes | 10 / min | list |
| `exchanges.exchangeMarketOhlcList.low` | `exchange-market-ohlc-list[":marketKey"]` | `low` | `number` | - | none needed | `exchangeKey`, `interval` (optional) | yes | 10 / min | list |
| `exchanges.exchangeMarketOhlcList.close` | `exchange-market-ohlc-list[":marketKey"]` | `close` | `number` | - | none needed | `exchangeKey`, `interval` (optional) | yes | 10 / min | list |
| `exchanges.exchangeMarketOhlcList.volume` | `exchange-market-ohlc-list[":marketKey"]` | `volume` | `number` | - | none needed | `exchangeKey`, `interval` (optional) | yes | 10 / min | list |
| `exchanges.exchangeMarketLimit.marketKey` | `exchange-market-limit[":marketKey"]` | `marketKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeMarketLimit.localPair` | `exchange-market-limit[":marketKey"]` | `localPair` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeMarketLimit.priceMin` | `exchange-market-limit[":marketKey"]` | `priceMin` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeMarketLimit.priceMax` | `exchange-market-limit[":marketKey"]` | `priceMax` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeMarketLimit.priceTick` | `exchange-market-limit[":marketKey"]` | `priceTick` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeMarketLimit.quantityMin` | `exchange-market-limit[":marketKey"]` | `quantityMin` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeMarketLimit.quantityMax` | `exchange-market-limit[":marketKey"]` | `quantityMax` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeMarketLimit.quantityTick` | `exchange-market-limit[":marketKey"]` | `quantityTick` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeMarketLimit.totalMin` | `exchange-market-limit[":marketKey"]` | `totalMin` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeMarketLimit.totalMax` | `exchange-market-limit[":marketKey"]` | `totalMax` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeMarketLimit.feeMaker` | `exchange-market-limit[":marketKey"]` | `feeMaker` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeMarketLimit.feeTaker` | `exchange-market-limit[":marketKey"]` | `feeTaker` | `number` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeMarketLimit.feeIsTiered` | `exchange-market-limit[":marketKey"]` | `feeIsTiered` | `boolean` | - | none needed | `exchangeKey` | yes | 10 / min | list |
| `exchanges.exchangeMarketProfile.marketKey` | `exchange-market-profile[":marketKey"]` | `marketKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeMarketProfile.localPair` | `exchange-market-profile[":marketKey"]` | `localPair` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeMarketProfile.baseSymbol` | `exchange-market-profile[":marketKey"]` | `baseSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeMarketProfile.quoteSymbol` | `exchange-market-profile[":marketKey"]` | `quoteSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeMarketProfile.globalPair` | `exchange-market-profile[":marketKey"]` | `globalPair` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeMarketProfile.isListed` | `exchange-market-profile[":marketKey"]` | `isListed` | `boolean` | - | none needed | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeMarketProfile.isActive` | `exchange-market-profile[":marketKey"]` | `isActive` | `boolean` | - | none needed | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeMarketProfile.openTrading` | `exchange-market-profile[":marketKey"]` | `openTrading` | `boolean` | - | none needed | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeMarketProfile.openApiTrading` | `exchange-market-profile[":marketKey"]` | `openApiTrading` | `boolean` | - | none needed | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeMarketProfile.limitsFetchedOn` | `exchange-market-profile[":marketKey"]` | `limitsFetchedOn` | `number` | - | none needed | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeMarketProfile.tags` | `exchange-market-profile[":marketKey"]` | `tags` | `array` | `string` | count, sum, avg, min, max, at, contains | `exchangeKey` | yes | 30 / min | single |
| `exchanges.exchangeMarketOhlc.exchangeKey` | `exchange-market-ohlc[":marketKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `tOldest`, `tNewest` (optional) | yes | 30 / min | single |
| `exchanges.exchangeMarketOhlc.marketKey` | `exchange-market-ohlc[":marketKey"]` | `marketKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `tOldest`, `tNewest` (optional) | yes | 30 / min | single |
| `exchanges.exchangeMarketOhlc.interval` | `exchange-market-ohlc[":marketKey"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `tOldest`, `tNewest` (optional) | yes | 30 / min | single |
| `exchanges.exchangeMarketOhlc.series` | `exchange-market-ohlc[":marketKey"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `exchangeKey`, `interval`, `tOldest`, `tNewest` (optional) | yes | 30 / min | single |
| `exchanges.exchangeMarketOhlc.summary` | `exchange-market-ohlc[":marketKey"]` | `summary` | `object` | - | path, then any operator of the projected type | `exchangeKey`, `interval`, `tOldest`, `tNewest` (optional) | yes | 30 / min | single |
| `exchanges.exchangeMarketIndicators.exchangeKey` | `exchange-market-indicators[":marketKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.marketKey` | `exchange-market-indicators[":marketKey"]` | `marketKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.interval` | `exchange-market-indicators[":marketKey"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.tComputed` | `exchange-market-indicators[":marketKey"]` | `tComputed` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.changePct_val` | `exchange-market-indicators[":marketKey"]` | `changePct_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.changePct_periods` | `exchange-market-indicators[":marketKey"]` | `changePct_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.changePct_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `changePct_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.changePct9_val` | `exchange-market-indicators[":marketKey"]` | `changePct9_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.changePct9_periods` | `exchange-market-indicators[":marketKey"]` | `changePct9_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.changePct9_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `changePct9_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.changePct12_val` | `exchange-market-indicators[":marketKey"]` | `changePct12_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.changePct12_periods` | `exchange-market-indicators[":marketKey"]` | `changePct12_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.changePct12_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `changePct12_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.changePct25_val` | `exchange-market-indicators[":marketKey"]` | `changePct25_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.changePct25_periods` | `exchange-market-indicators[":marketKey"]` | `changePct25_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.changePct25_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `changePct25_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.sma20_val` | `exchange-market-indicators[":marketKey"]` | `sma20_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.sma20_periods` | `exchange-market-indicators[":marketKey"]` | `sma20_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.sma20_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `sma20_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.sma50_val` | `exchange-market-indicators[":marketKey"]` | `sma50_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.sma50_periods` | `exchange-market-indicators[":marketKey"]` | `sma50_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.sma50_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `sma50_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.sma200_val` | `exchange-market-indicators[":marketKey"]` | `sma200_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.sma200_periods` | `exchange-market-indicators[":marketKey"]` | `sma200_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.sma200_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `sma200_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.ema9_val` | `exchange-market-indicators[":marketKey"]` | `ema9_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.ema9_periods` | `exchange-market-indicators[":marketKey"]` | `ema9_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.ema9_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `ema9_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.ema21_val` | `exchange-market-indicators[":marketKey"]` | `ema21_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.ema21_periods` | `exchange-market-indicators[":marketKey"]` | `ema21_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.ema21_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `ema21_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.ema50_val` | `exchange-market-indicators[":marketKey"]` | `ema50_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.ema50_periods` | `exchange-market-indicators[":marketKey"]` | `ema50_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.ema50_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `ema50_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rsi9_val` | `exchange-market-indicators[":marketKey"]` | `rsi9_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rsi9_periods` | `exchange-market-indicators[":marketKey"]` | `rsi9_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rsi9_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rsi9_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rsi14_val` | `exchange-market-indicators[":marketKey"]` | `rsi14_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rsi14_periods` | `exchange-market-indicators[":marketKey"]` | `rsi14_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rsi14_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rsi14_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rsi21_val` | `exchange-market-indicators[":marketKey"]` | `rsi21_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rsi21_periods` | `exchange-market-indicators[":marketKey"]` | `rsi21_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rsi21_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rsi21_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.atr7_val` | `exchange-market-indicators[":marketKey"]` | `atr7_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.atr7_periods` | `exchange-market-indicators[":marketKey"]` | `atr7_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.atr7_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `atr7_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.atr14_val` | `exchange-market-indicators[":marketKey"]` | `atr14_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.atr14_periods` | `exchange-market-indicators[":marketKey"]` | `atr14_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.atr14_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `atr14_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.atr21_val` | `exchange-market-indicators[":marketKey"]` | `atr21_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.atr21_periods` | `exchange-market-indicators[":marketKey"]` | `atr21_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.atr21_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `atr21_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.bollinger1sd_val` | `exchange-market-indicators[":marketKey"]` | `bollinger1sd_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.bollinger1sd_upper` | `exchange-market-indicators[":marketKey"]` | `bollinger1sd_upper` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.bollinger1sd_lower` | `exchange-market-indicators[":marketKey"]` | `bollinger1sd_lower` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.bollinger1sd_periods` | `exchange-market-indicators[":marketKey"]` | `bollinger1sd_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.bollinger1sd_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `bollinger1sd_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.bollinger2sd_val` | `exchange-market-indicators[":marketKey"]` | `bollinger2sd_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.bollinger2sd_upper` | `exchange-market-indicators[":marketKey"]` | `bollinger2sd_upper` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.bollinger2sd_lower` | `exchange-market-indicators[":marketKey"]` | `bollinger2sd_lower` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.bollinger2sd_periods` | `exchange-market-indicators[":marketKey"]` | `bollinger2sd_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.bollinger2sd_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `bollinger2sd_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.bollinger3sd_val` | `exchange-market-indicators[":marketKey"]` | `bollinger3sd_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.bollinger3sd_upper` | `exchange-market-indicators[":marketKey"]` | `bollinger3sd_upper` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.bollinger3sd_lower` | `exchange-market-indicators[":marketKey"]` | `bollinger3sd_lower` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.bollinger3sd_periods` | `exchange-market-indicators[":marketKey"]` | `bollinger3sd_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.bollinger3sd_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `bollinger3sd_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.macd_val` | `exchange-market-indicators[":marketKey"]` | `macd_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.macd_signal` | `exchange-market-indicators[":marketKey"]` | `macd_signal` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.macd_histogram` | `exchange-market-indicators[":marketKey"]` | `macd_histogram` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.macd_periods` | `exchange-market-indicators[":marketKey"]` | `macd_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.macd_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `macd_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.macd535_val` | `exchange-market-indicators[":marketKey"]` | `macd535_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.macd535_signal` | `exchange-market-indicators[":marketKey"]` | `macd535_signal` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.macd535_histogram` | `exchange-market-indicators[":marketKey"]` | `macd535_histogram` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.macd535_periods` | `exchange-market-indicators[":marketKey"]` | `macd535_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.macd535_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `macd535_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.relativeVolume10_val` | `exchange-market-indicators[":marketKey"]` | `relativeVolume10_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.relativeVolume10_periods` | `exchange-market-indicators[":marketKey"]` | `relativeVolume10_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.relativeVolume10_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `relativeVolume10_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.relativeVolume20_val` | `exchange-market-indicators[":marketKey"]` | `relativeVolume20_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.relativeVolume20_periods` | `exchange-market-indicators[":marketKey"]` | `relativeVolume20_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.relativeVolume20_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `relativeVolume20_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.relativeVolume50_val` | `exchange-market-indicators[":marketKey"]` | `relativeVolume50_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.relativeVolume50_periods` | `exchange-market-indicators[":marketKey"]` | `relativeVolume50_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.relativeVolume50_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `relativeVolume50_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingHigh10_val` | `exchange-market-indicators[":marketKey"]` | `rollingHigh10_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingHigh10_periods` | `exchange-market-indicators[":marketKey"]` | `rollingHigh10_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingHigh10_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rollingHigh10_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingHigh20_val` | `exchange-market-indicators[":marketKey"]` | `rollingHigh20_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingHigh20_periods` | `exchange-market-indicators[":marketKey"]` | `rollingHigh20_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingHigh20_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rollingHigh20_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingHigh55_val` | `exchange-market-indicators[":marketKey"]` | `rollingHigh55_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingHigh55_periods` | `exchange-market-indicators[":marketKey"]` | `rollingHigh55_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingHigh55_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rollingHigh55_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingLow10_val` | `exchange-market-indicators[":marketKey"]` | `rollingLow10_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingLow10_periods` | `exchange-market-indicators[":marketKey"]` | `rollingLow10_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingLow10_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rollingLow10_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingLow20_val` | `exchange-market-indicators[":marketKey"]` | `rollingLow20_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingLow20_periods` | `exchange-market-indicators[":marketKey"]` | `rollingLow20_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingLow20_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rollingLow20_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingLow55_val` | `exchange-market-indicators[":marketKey"]` | `rollingLow55_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingLow55_periods` | `exchange-market-indicators[":marketKey"]` | `rollingLow55_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rollingLow55_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rollingLow55_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.vwap_val` | `exchange-market-indicators[":marketKey"]` | `vwap_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.vwap_periods` | `exchange-market-indicators[":marketKey"]` | `vwap_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rankPct20_val` | `exchange-market-indicators[":marketKey"]` | `rankPct20_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rankPct20_periods` | `exchange-market-indicators[":marketKey"]` | `rankPct20_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rankPct20_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rankPct20_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rankPct50_val` | `exchange-market-indicators[":marketKey"]` | `rankPct50_val` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rankPct50_periods` | `exchange-market-indicators[":marketKey"]` | `rankPct50_periods` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |
| `exchanges.exchangeMarketIndicators.rankPct50_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rankPct50_periodsNeeded` | `number` | - | none needed | `exchangeKey`, `interval`, `indicatorKey` (optional) | yes | 30, 60 / min | single |

## Chains (`chains`)

Help path: `/chains/help`

| Metric path | Field group | Field | Type | Item type | Projection | Author supplies | Venue pin | Rate limit | Shape |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `chains.chain.chainKey` | `chain[":chainId"]` | `chainKey` | `string` | - | equals, oneOf, length, toNumber | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.chain.name` | `chain[":chainId"]` | `name` | `string` | - | equals, oneOf, length, toNumber | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.chain.nativeToken` | `chain[":chainId"]` | `nativeToken` | `string` | - | equals, oneOf, length, toNumber | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.chain.icon` | `chain[":chainId"]` | `icon` | `string` | - | equals, oneOf, length, toNumber | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.chain.tvl` | `chain[":chainId"]` | `tvl` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.chain.chainId` | `chain[":chainId"]` | `chainId` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.chain.vmType` | `chain[":chainId"]` | `vmType` | `string` | - | equals, oneOf, length, toNumber | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.chain.nrOfAssets` | `chain[":chainId"]` | `nrOfAssets` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.chain.nrOfMarkets` | `chain[":chainId"]` | `nrOfMarkets` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.chain.nrOfExchanges` | `chain[":chainId"]` | `nrOfExchanges` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.chain.nrOfBridges` | `chain[":chainId"]` | `nrOfBridges` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.chain.nrOfWallets` | `chain[":chainId"]` | `nrOfWallets` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.gas.chainId` | `gas[":chainId"]` | `chainId` | `string` | - | equals, oneOf, length, toNumber | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.gas.gasPrice` | `gas[":chainId"]` | `gasPrice` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.gas.gasPriceGwei` | `gas[":chainId"]` | `gasPriceGwei` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.gas.gasPriceWei` | `gas[":chainId"]` | `gasPriceWei` | `string` | - | equals, oneOf, length, toNumber | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.gas.baseFee` | `gas[":chainId"]` | `baseFee` | `string` | - | equals, oneOf, length, toNumber | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.gas.baseFeeGwei` | `gas[":chainId"]` | `baseFeeGwei` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.gas.priorityFee` | `gas[":chainId"]` | `priorityFee` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.gas.priorityFeeGwei` | `gas[":chainId"]` | `priorityFeeGwei` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.gas.safeGasPrice` | `gas[":chainId"]` | `safeGasPrice` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.gas.proposeGasPrice` | `gas[":chainId"]` | `proposeGasPrice` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.gas.fastGasPrice` | `gas[":chainId"]` | `fastGasPrice` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.gas.gasCostUsd` | `gas[":chainId"]` | `gasCostUsd` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.gas.gasQuoteRate` | `gas[":chainId"]` | `gasQuoteRate` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.gas.blockNumber` | `gas[":chainId"]` | `blockNumber` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.gas.timestamp` | `gas[":chainId"]` | `timestamp` | `number` | - | none needed | `chainId` (optional) | - | 10, 30 / min | list, single |
| `chains.token.chainId` | `token[":tokenAddress"]` | `chainId` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.token.tokenAddress` | `token[":tokenAddress"]` | `tokenAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.token.tokenSymbol` | `token[":tokenAddress"]` | `tokenSymbol` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.token.tokenName` | `token[":tokenAddress"]` | `tokenName` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.token.decimals` | `token[":tokenAddress"]` | `decimals` | `number` | - | none needed | `chainId`, `tokenAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.token.circulatingSupply` | `token[":tokenAddress"]` | `circulatingSupply` | `number` | - | none needed | `chainId`, `tokenAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.token.holderCount` | `token[":tokenAddress"]` | `holderCount` | `number` | - | none needed | `chainId`, `tokenAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.token.priceUsd` | `token[":tokenAddress"]` | `priceUsd` | `number` | - | none needed | `chainId`, `tokenAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.token.volumeUsd24h` | `token[":tokenAddress"]` | `volumeUsd24h` | `number` | - | none needed | `chainId`, `tokenAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.token.marketCapUsd` | `token[":tokenAddress"]` | `marketCapUsd` | `number` | - | none needed | `chainId`, `tokenAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.token.verified` | `token[":tokenAddress"]` | `verified` | `boolean` | - | none needed | `chainId`, `tokenAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.holder.holderAddress` | `holder[":holderAddress"]` | `holderAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress`, `holderAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.holder.balance` | `holder[":holderAddress"]` | `balance` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress`, `holderAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.holder.balanceFormatted` | `holder[":holderAddress"]` | `balanceFormatted` | `number` | - | none needed | `chainId`, `tokenAddress`, `holderAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.holder.balanceUsd` | `holder[":holderAddress"]` | `balanceUsd` | `number` | - | none needed | `chainId`, `tokenAddress`, `holderAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.holder.percentageOfSupply` | `holder[":holderAddress"]` | `percentageOfSupply` | `number` | - | none needed | `chainId`, `tokenAddress`, `holderAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.holder.rank` | `holder[":holderAddress"]` | `rank` | `number` | - | none needed | `chainId`, `tokenAddress`, `holderAddress` (optional) | - | 10, 30 / min | list, single |
| `chains.transfer.transactionHash` | `transfer[":txHash"]` | `transactionHash` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress`, `txHash` (optional) | - | 10, 30 / min | list, single |
| `chains.transfer.blockNumber` | `transfer[":txHash"]` | `blockNumber` | `number` | - | none needed | `chainId`, `tokenAddress`, `txHash` (optional) | - | 10, 30 / min | list, single |
| `chains.transfer.fromAddress` | `transfer[":txHash"]` | `fromAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress`, `txHash` (optional) | - | 10, 30 / min | list, single |
| `chains.transfer.toAddress` | `transfer[":txHash"]` | `toAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress`, `txHash` (optional) | - | 10, 30 / min | list, single |
| `chains.transfer.value` | `transfer[":txHash"]` | `value` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress`, `txHash` (optional) | - | 10, 30 / min | list, single |
| `chains.transfer.valueFormatted` | `transfer[":txHash"]` | `valueFormatted` | `number` | - | none needed | `chainId`, `tokenAddress`, `txHash` (optional) | - | 10, 30 / min | list, single |
| `chains.transfer.valueUsd` | `transfer[":txHash"]` | `valueUsd` | `number` | - | none needed | `chainId`, `tokenAddress`, `txHash` (optional) | - | 10, 30 / min | list, single |
| `chains.transfer.gasSpent` | `transfer[":txHash"]` | `gasSpent` | `number` | - | none needed | `chainId`, `tokenAddress`, `txHash` (optional) | - | 10, 30 / min | list, single |
| `chains.transfer.gasFeeUsd` | `transfer[":txHash"]` | `gasFeeUsd` | `number` | - | none needed | `chainId`, `tokenAddress`, `txHash` (optional) | - | 10, 30 / min | list, single |
| `chains.transfer.successful` | `transfer[":txHash"]` | `successful` | `boolean` | - | none needed | `chainId`, `tokenAddress`, `txHash` (optional) | - | 10, 30 / min | list, single |
| `chains.transfer.timestamp` | `transfer[":txHash"]` | `timestamp` | `number` | - | none needed | `chainId`, `tokenAddress`, `txHash` (optional) | - | 10, 30 / min | list, single |
| `chains.walletPortfolio.walletAddress` | `walletPortfolio[":walletAddress"]` | `walletAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `walletAddress` | - | 10 / min | single |
| `chains.walletPortfolio.totalBalanceUsd` | `walletPortfolio[":walletAddress"]` | `totalBalanceUsd` | `number` | - | none needed | `chainId`, `walletAddress` | - | 10 / min | single |
| `chains.walletPortfolio.totalTokenCount` | `walletPortfolio[":walletAddress"]` | `totalTokenCount` | `number` | - | none needed | `chainId`, `walletAddress` | - | 10 / min | single |
| `chains.walletPortfolio.tokens` | `walletPortfolio[":walletAddress"]` | `tokens` | `array` | `object` | count, sum, avg, min, max, at, contains | `chainId`, `walletAddress` | - | 10 / min | single |
| `chains.walletPortfolio.tokens.tokenAddress` | `walletPortfolio[":walletAddress"].tokens[0]` | `tokenAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `walletAddress` | - | 10 / min | single |
| `chains.walletPortfolio.tokens.tokenSymbol` | `walletPortfolio[":walletAddress"].tokens[0]` | `tokenSymbol` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `walletAddress` | - | 10 / min | single |
| `chains.walletPortfolio.tokens.balance` | `walletPortfolio[":walletAddress"].tokens[0]` | `balance` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `walletAddress` | - | 10 / min | single |
| `chains.walletPortfolio.tokens.balanceFormatted` | `walletPortfolio[":walletAddress"].tokens[0]` | `balanceFormatted` | `number` | - | none needed | `chainId`, `walletAddress` | - | 10 / min | single |
| `chains.walletPortfolio.tokens.balanceUsd` | `walletPortfolio[":walletAddress"].tokens[0]` | `balanceUsd` | `number` | - | none needed | `chainId`, `walletAddress` | - | 10 / min | single |
| `chains.walletPortfolio.tokens.priceUsd` | `walletPortfolio[":walletAddress"].tokens[0]` | `priceUsd` | `number` | - | none needed | `chainId`, `walletAddress` | - | 10 / min | single |
| `chains.walletPortfolio.tokens.nativeToken` | `walletPortfolio[":walletAddress"].tokens[0]` | `nativeToken` | `boolean` | - | none needed | `chainId`, `walletAddress` | - | 10 / min | single |
| `chains.walletPortfolio.tokens.isSpam` | `walletPortfolio[":walletAddress"].tokens[0]` | `isSpam` | `boolean` | - | none needed | `chainId`, `walletAddress` | - | 10 / min | single |
| `chains.walletBalance.walletAddress` | `walletBalance[":walletAddress"][":tokenAddress"]` | `walletAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / min | single |
| `chains.walletBalance.tokenAddress` | `walletBalance[":walletAddress"][":tokenAddress"]` | `tokenAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / min | single |
| `chains.walletBalance.balance` | `walletBalance[":walletAddress"][":tokenAddress"]` | `balance` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / min | single |
| `chains.walletBalance.balanceFormatted` | `walletBalance[":walletAddress"][":tokenAddress"]` | `balanceFormatted` | `number` | - | none needed | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / min | single |
| `chains.walletBalance.balanceUsd` | `walletBalance[":walletAddress"][":tokenAddress"]` | `balanceUsd` | `number` | - | none needed | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / min | single |
| `chains.walletBalance.priceUsd` | `walletBalance[":walletAddress"][":tokenAddress"]` | `priceUsd` | `number` | - | none needed | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / min | single |
| `chains.walletBalance.priceUsd24h` | `walletBalance[":walletAddress"][":tokenAddress"]` | `priceUsd24h` | `number` | - | none needed | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / min | single |
| `chains.walletBalance.nativeToken` | `walletBalance[":walletAddress"][":tokenAddress"]` | `nativeToken` | `boolean` | - | none needed | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / min | single |
| `chains.walletBalance.isSpam` | `walletBalance[":walletAddress"][":tokenAddress"]` | `isSpam` | `boolean` | - | none needed | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / min | single |
| `chains.chainProfile.chainKey` | `chain-profile[":chainId"]` | `chainKey` | `string` | - | equals, oneOf, length, toNumber | `chainId` | - | 30 / min | single |
| `chains.chainProfile.name` | `chain-profile[":chainId"]` | `name` | `string` | - | equals, oneOf, length, toNumber | `chainId` | - | 30 / min | single |
| `chains.chainProfile.description` | `chain-profile[":chainId"]` | `description` | `string` | - | equals, oneOf, length, toNumber | `chainId` | - | 30 / min | single |
| `chains.chainProfile.urls` | `chain-profile[":chainId"]` | `urls` | `array` | `object` | count, sum, avg, min, max, at, contains | `chainId` | - | 30 / min | single |
| `chains.chainProfile.tags` | `chain-profile[":chainId"]` | `tags` | `array` | `string` | count, sum, avg, min, max, at, contains | `chainId` | - | 30 / min | single |
| `chains.chainProfile.ratings` | `chain-profile[":chainId"]` | `ratings` | `array` | `object` | count, sum, avg, min, max, at, contains | `chainId` | - | 30 / min | single |
| `chains.chainGasOhlc.chainKey` | `chain-gas-ohlc[":chainId"]` | `chainKey` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `chains.chainGasOhlc.interval` | `chain-gas-ohlc[":chainId"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `chains.chainGasOhlc.series` | `chain-gas-ohlc[":chainId"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `chainId`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `chains.chainGasOhlc.summary` | `chain-gas-ohlc[":chainId"]` | `summary` | `object` | - | path, then any operator of the projected type | `chainId`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |

## Macro (`macro`)

Help path: `/macro/help`

| Metric path | Field group | Field | Type | Item type | Projection | Author supplies | Venue pin | Rate limit | Shape |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `macro.macroType.key` | `macro-type[":key"]` | `key` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | list |
| `macro.macroType.label` | `macro-type[":key"]` | `label` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | list |
| `macro.macroType.description` | `macro-type[":key"]` | `description` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | list |
| `macro.macroType.params` | `macro-type[":key"]` | `params` | `array` | `string` | count, sum, avg, min, max, at, contains | - | - | 30 / min | list |
| `macro.macroType.ohlcParams` | `macro-type[":key"]` | `ohlcParams` | `array` | `string` | count, sum, avg, min, max, at, contains | - | - | 30 / min | list |
| `macro.macroType.additionalFields` | `macro-type[":key"]` | `additionalFields` | `array` | `string` | count, sum, avg, min, max, at, contains | - | - | 30 / min | list |
| `macro.macroValue.country` | `macro-value[":country"]` | `country` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `maturity` (optional) | - | 10, 30 / min | list, single |
| `macro.macroValue.value` | `macro-value[":country"]` | `value` | `number` | - | none needed | `macroType`, `country`, `maturity` (optional) | - | 10, 30 / min | list, single |
| `macro.macroValue.date` | `macro-value[":country"]` | `date` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `maturity` (optional) | - | 10, 30 / min | list, single |
| `macro.macroValue.isLatest` | `macro-value[":country"]` | `isLatest` | `boolean` | - | none needed | `macroType`, `country`, `maturity` (optional) | - | 10, 30 / min | list, single |
| `macro.macroValue.centralBankKey` | `macro-value[":country"]` | `centralBankKey` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `maturity` (optional) | - | 10, 30 / min | list, single |
| `macro.macroValue.inflationIndex` | `macro-value[":country"]` | `inflationIndex` | `number` | - | none needed | `macroType`, `country`, `maturity` (optional) | - | 10, 30 / min | list, single |
| `macro.macroValue.currency` | `macro-value[":country"]` | `currency` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `maturity` (optional) | - | 10, 30 / min | list, single |
| `macro.macroValue.scale` | `macro-value[":country"]` | `scale` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `maturity` (optional) | - | 10, 30 / min | list, single |
| `macro.macroValue.maturity` | `macro-value[":country"]` | `maturity` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `maturity` (optional) | - | 10, 30 / min | list, single |
| `macro.macroOhlc.macroType` | `macro-ohlc[":macroType"]` | `macroType` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `macro.macroOhlc.country` | `macro-ohlc[":macroType"]` | `country` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `macro.macroOhlc.interval` | `macro-ohlc[":macroType"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `macro.macroOhlc.series` | `macro-ohlc[":macroType"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `macroType`, `country`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `macro.macroOhlc.summary` | `macro-ohlc[":macroType"]` | `summary` | `object` | - | path, then any operator of the projected type | `macroType`, `country`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `macro.macroIndexList.indexKey` | `macro-index-list[":indexKey"]` | `indexKey` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / min | list |
| `macro.macroIndexList.name` | `macro-index-list[":indexKey"]` | `name` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / min | list |
| `macro.macroIndexList.lastValue` | `macro-index-list[":indexKey"]` | `lastValue` | `number` | - | none needed | - | - | 10 / min | list |
| `macro.macroIndexList.change24h` | `macro-index-list[":indexKey"]` | `change24h` | `number` | - | none needed | - | - | 10 / min | list |
| `macro.macroIndexGet.indexKey` | `macro-index-get[":indexKey"]` | `indexKey` | `string` | - | equals, oneOf, length, toNumber | `indexKey` | - | 30 / min | single |
| `macro.macroIndexGet.name` | `macro-index-get[":indexKey"]` | `name` | `string` | - | equals, oneOf, length, toNumber | `indexKey` | - | 30 / min | single |
| `macro.macroIndexGet.description` | `macro-index-get[":indexKey"]` | `description` | `string` | - | equals, oneOf, length, toNumber | `indexKey` | - | 30 / min | single |
| `macro.macroIndexGet.methodology` | `macro-index-get[":indexKey"]` | `methodology` | `string` | - | equals, oneOf, length, toNumber | `indexKey` | - | 30 / min | single |
| `macro.macroIndexGet.source` | `macro-index-get[":indexKey"]` | `source` | `string` | - | equals, oneOf, length, toNumber | `indexKey` | - | 30 / min | single |
| `macro.macroIndexGet.lastValue` | `macro-index-get[":indexKey"]` | `lastValue` | `number` | - | none needed | `indexKey` | - | 30 / min | single |
| `macro.macroIndexGet.change24h` | `macro-index-get[":indexKey"]` | `change24h` | `number` | - | none needed | `indexKey` | - | 30 / min | single |
| `macro.macroIndexGet.nrOfConstituents` | `macro-index-get[":indexKey"]` | `nrOfConstituents` | `number` | - | none needed | `indexKey` | - | 30 / min | single |
| `macro.macroIndexGet.tComputed` | `macro-index-get[":indexKey"]` | `tComputed` | `number` | - | none needed | `indexKey` | - | 30 / min | single |
| `macro.macroIndexOhlc.indexKey` | `macro-index-ohlc[":indexKey"]` | `indexKey` | `string` | - | equals, oneOf, length, toNumber | `indexKey`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `macro.macroIndexOhlc.interval` | `macro-index-ohlc[":indexKey"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `indexKey`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `macro.macroIndexOhlc.series` | `macro-index-ohlc[":indexKey"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `indexKey`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |
| `macro.macroIndexOhlc.summary` | `macro-index-ohlc[":indexKey"]` | `summary` | `object` | - | path, then any operator of the projected type | `indexKey`, `interval`, `tOldest`, `tNewest` (optional) | - | 30 / min | single |

## Trading (`trading`)

Help path: `/trading/help`

| Metric path | Field group | Field | Type | Item type | Projection | Author supplies | Venue pin | Rate limit | Shape |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `trading.order.id` | `order[":orderId"]` | `id` | `string` | - | equals, oneOf, length, toNumber | `orderId` (optional) | - | 30, 60 / min | list, single |
| `trading.order.pair` | `order[":orderId"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | `orderId` (optional) | - | 30, 60 / min | list, single |
| `trading.order.side` | `order[":orderId"]` | `side` | `string` | - | equals, oneOf, length, toNumber | `orderId` (optional) | - | 30, 60 / min | list, single |
| `trading.order.type` | `order[":orderId"]` | `type` | `string` | - | equals, oneOf, length, toNumber | `orderId` (optional) | - | 30, 60 / min | list, single |
| `trading.order.status` | `order[":orderId"]` | `status` | `string` | - | equals, oneOf, length, toNumber | `orderId` (optional) | - | 30, 60 / min | list, single |
| `trading.order.price` | `order[":orderId"]` | `price` | `number` | - | none needed | `orderId` (optional) | - | 30, 60 / min | list, single |
| `trading.order.quantity` | `order[":orderId"]` | `quantity` | `number` | - | none needed | `orderId` (optional) | - | 30, 60 / min | list, single |
| `trading.order.filled` | `order[":orderId"]` | `filled` | `number` | - | none needed | `orderId` (optional) | - | 30, 60 / min | list, single |
| `trading.order.fee` | `order[":orderId"]` | `fee` | `number` | - | none needed | `orderId` (optional) | - | 30, 60 / min | list, single |
| `trading.order.createdOn` | `order[":orderId"]` | `createdOn` | `number` | - | none needed | `orderId` (optional) | - | 30, 60 / min | list, single |
| `trading.order.updatedOn` | `order[":orderId"]` | `updatedOn` | `number` | - | none needed | `orderId` (optional) | - | 30, 60 / min | list, single |
| `trading.order.accType` | `order[":orderId"]` | `accType` | `number` | - | none needed | `orderId` (optional) | - | 30, 60 / min | list, single |
| `trading.trade.id` | `trade[":tradeId"]` | `id` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | list |
| `trading.trade.pair` | `trade[":tradeId"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | list |
| `trading.trade.side` | `trade[":tradeId"]` | `side` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | list |
| `trading.trade.price` | `trade[":tradeId"]` | `price` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.trade.quantity` | `trade[":tradeId"]` | `quantity` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.trade.fee` | `trade[":tradeId"]` | `fee` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.trade.feeAsset` | `trade[":tradeId"]` | `feeAsset` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | list |
| `trading.trade.createdOn` | `trade[":tradeId"]` | `createdOn` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.trade.accType` | `trade[":tradeId"]` | `accType` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.balance.symbol` | `balance[":symbol"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | list |
| `trading.balance.available` | `balance[":symbol"]` | `available` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.balance.locked` | `balance[":symbol"]` | `locked` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.balance.total` | `balance[":symbol"]` | `total` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.balance.accType` | `balance[":symbol"]` | `accType` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.transaction.id` | `transaction[":transactionId"]` | `id` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | list |
| `trading.transaction.type` | `transaction[":transactionId"]` | `type` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | list |
| `trading.transaction.symbol` | `transaction[":transactionId"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | list |
| `trading.transaction.amount` | `transaction[":transactionId"]` | `amount` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.transaction.fee` | `transaction[":transactionId"]` | `fee` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.transaction.status` | `transaction[":transactionId"]` | `status` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | list |
| `trading.transaction.txHash` | `transaction[":transactionId"]` | `txHash` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | list |
| `trading.transaction.createdOn` | `transaction[":transactionId"]` | `createdOn` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.transaction.accType` | `transaction[":transactionId"]` | `accType` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.position.contractSymbol` | `position[":contractSymbol"]` | `contractSymbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / min | list |
| `trading.position.side` | `position[":contractSymbol"]` | `side` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.position.quantity` | `position[":contractSymbol"]` | `quantity` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.position.entryPrice` | `position[":contractSymbol"]` | `entryPrice` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.position.markPrice` | `position[":contractSymbol"]` | `markPrice` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.position.liquidationPrice` | `position[":contractSymbol"]` | `liquidationPrice` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.position.leverage` | `position[":contractSymbol"]` | `leverage` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.position.isIsolated` | `position[":contractSymbol"]` | `isIsolated` | `boolean` | - | none needed | - | - | 30 / min | list |
| `trading.position.marginAmount` | `position[":contractSymbol"]` | `marginAmount` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.position.unrealizedPnl` | `position[":contractSymbol"]` | `unrealizedPnl` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.position.timestampOpened` | `position[":contractSymbol"]` | `timestampOpened` | `number` | - | none needed | - | - | 30 / min | list |
| `trading.position.accType` | `position[":contractSymbol"]` | `accType` | `number` | - | none needed | - | - | 30 / min | list |

## Vaults (`vaults`)

Help path: `/vaults/help`

| Metric path | Field group | Field | Type | Item type | Projection | Author supplies | Venue pin | Rate limit | Shape |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `vaults.vaultSummary.vaultId` | `vault-summary[":vaultId"]` | `vaultId` | `string` | - | equals, oneOf, length, toNumber | `vaultId` (optional) | - | 30 / min | list, single |
| `vaults.vaultSummary.fullName` | `vault-summary[":vaultId"]` | `fullName` | `string` | - | equals, oneOf, length, toNumber | `vaultId` (optional) | - | 30 / min | list, single |
| `vaults.vaultSummary.status` | `vault-summary[":vaultId"]` | `status` | `number` | - | none needed | `vaultId` (optional) | - | 30 / min | list, single |
| `vaults.vaultSummary.targetStatus` | `vault-summary[":vaultId"]` | `targetStatus` | `number` | - | none needed | `vaultId` (optional) | - | 30 / min | list, single |
| `vaults.vaultSummary.exchangeKey` | `vault-summary[":vaultId"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `vaultId` (optional) | - | 30 / min | list, single |
| `vaults.vaultSummary.venueType` | `vault-summary[":vaultId"]` | `venueType` | `string` | - | equals, oneOf, length, toNumber | `vaultId` (optional) | - | 30 / min | list, single |
| `vaults.vaultSummary.venueKey` | `vault-summary[":vaultId"]` | `venueKey` | `string` | - | equals, oneOf, length, toNumber | `vaultId` (optional) | - | 30 / min | list, single |
| `vaults.vaultSummary.attachedStrategyId` | `vault-summary[":vaultId"]` | `attachedStrategyId` | `string` | - | equals, oneOf, length, toNumber | `vaultId` (optional) | - | 30 / min | list, single |
| `vaults.vaultSummary.reportedOn` | `vault-summary[":vaultId"]` | `reportedOn` | `number` | - | none needed | `vaultId` (optional) | - | 30 / min | list, single |
| `vaults.vault.id` | `vault[":vaultId"]` | `id` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / min | single |
| `vaults.vault.fullName` | `vault[":vaultId"]` | `fullName` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / min | single |
| `vaults.vault.exchangeKey` | `vault[":vaultId"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / min | single |
| `vaults.vault.venueType` | `vault[":vaultId"]` | `venueType` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / min | single |
| `vaults.vault.venueKey` | `vault[":vaultId"]` | `venueKey` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / min | single |
| `vaults.vault.status` | `vault[":vaultId"]` | `status` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / min | single |
| `vaults.vault.createdOn` | `vault[":vaultId"]` | `createdOn` | `number` | - | none needed | `vaultId` | - | 30 / min | single |
| `vaults.vault.updatedOn` | `vault[":vaultId"]` | `updatedOn` | `number` | - | none needed | `vaultId` | - | 30 / min | single |
| `vaults.vaultRuntimeProfile.vaultId` | `vault-runtime-profile[":vaultId"]` | `vaultId` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / min | single |
| `vaults.vaultRuntimeProfile.profile` | `vault-runtime-profile[":vaultId"]` | `profile` | `object` | - | path, then any operator of the projected type | `vaultId` | - | 30 / min | single |
| `vaults.vaultRuntimeProfile.hash` | `vault-runtime-profile[":vaultId"]` | `hash` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / min | single |
| `vaults.vaultRuntimeProfile.updatedOn` | `vault-runtime-profile[":vaultId"]` | `updatedOn` | `number` | - | none needed | `vaultId` | - | 30 / min | single |

## Strategies (`strategies`)

Help path: `/strategies/help`

| Metric path | Field group | Field | Type | Item type | Projection | Author supplies | Venue pin | Rate limit | Shape |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `strategies.strategySummary.strategyId` | `strategy-summary[":strategyId"]` | `strategyId` | `string` | - | equals, oneOf, length, toNumber | `strategyId` (optional) | - | 30 / min | list, single |
| `strategies.strategySummary.name` | `strategy-summary[":strategyId"]` | `name` | `string` | - | equals, oneOf, length, toNumber | `strategyId` (optional) | - | 30 / min | list, single |
| `strategies.strategySummary.status` | `strategy-summary[":strategyId"]` | `status` | `number` | - | none needed | `strategyId` (optional) | - | 30 / min | list, single |
| `strategies.strategySummary.targetStatus` | `strategy-summary[":strategyId"]` | `targetStatus` | `number` | - | none needed | `strategyId` (optional) | - | 30 / min | list, single |
| `strategies.strategySummary.reportedOn` | `strategy-summary[":strategyId"]` | `reportedOn` | `number` | - | none needed | `strategyId` (optional) | - | 30 / min | list, single |
| `strategies.strategy.id` | `strategy[":strategyId"]` | `id` | `string` | - | equals, oneOf, length, toNumber | `strategyId` | - | 30 / min | single |
| `strategies.strategy.name` | `strategy[":strategyId"]` | `name` | `string` | - | equals, oneOf, length, toNumber | `strategyId` | - | 30 / min | single |
| `strategies.strategy.type` | `strategy[":strategyId"]` | `type` | `string` | - | equals, oneOf, length, toNumber | `strategyId` | - | 30 / min | single |
| `strategies.strategy.status` | `strategy[":strategyId"]` | `status` | `string` | - | equals, oneOf, length, toNumber | `strategyId` | - | 30 / min | single |
| `strategies.strategy.createdOn` | `strategy[":strategyId"]` | `createdOn` | `number` | - | none needed | `strategyId` | - | 30 / min | single |
| `strategies.strategy.updatedOn` | `strategy[":strategyId"]` | `updatedOn` | `number` | - | none needed | `strategyId` | - | 30 / min | single |
| `strategies.strategyRuntimeProfile.strategyId` | `strategy-runtime-profile[":strategyId"]` | `strategyId` | `string` | - | equals, oneOf, length, toNumber | `strategyId` | - | 30 / min | single |
| `strategies.strategyRuntimeProfile.profile` | `strategy-runtime-profile[":strategyId"]` | `profile` | `object` | - | path, then any operator of the projected type | `strategyId` | - | 30 / min | single |
| `strategies.strategyRuntimeProfile.hash` | `strategy-runtime-profile[":strategyId"]` | `hash` | `string` | - | equals, oneOf, length, toNumber | `strategyId` | - | 30 / min | single |
| `strategies.strategyRuntimeProfile.controlDetails` | `strategy-runtime-profile[":strategyId"]` | `controlDetails` | `object` | - | path, then any operator of the projected type | `strategyId` | - | 30 / min | single |
| `strategies.strategyRuntimeProfile.tuneProfile` | `strategy-runtime-profile[":strategyId"]` | `tuneProfile` | `boolean` | - | none needed | `strategyId` | - | 30 / min | single |
| `strategies.strategyRuntimeProfile.updatedOn` | `strategy-runtime-profile[":strategyId"]` | `updatedOn` | `number` | - | none needed | `strategyId` | - | 30 / min | single |

## Pools (`pools`)

Help path: `/pool/help`

| Metric path | Field group | Field | Type | Item type | Projection | Author supplies | Venue pin | Rate limit | Shape |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `pools.directiveValue.raw` | `directive-value[":directiveKey"]` | `raw` | `object` | - | path, then any operator of the projected type | `directiveKey` (optional) | - | 60 / min | list, single |
| `pools.directiveValue.entries` | `directive-value[":directiveKey"]` | `entries` | `object` | - | path, then any operator of the projected type | `directiveKey` (optional) | - | 60 / min | list, single |
| `pools.directiveValue.number` | `directive-value[":directiveKey"]` | `number` | `number` | - | none needed | `directiveKey` (optional) | - | 60 / min | list, single |
| `pools.directiveValue.text` | `directive-value[":directiveKey"]` | `text` | `string` | - | equals, oneOf, length, toNumber | `directiveKey` (optional) | - | 60 / min | list, single |
| `pools.directiveValue.hash` | `directive-value[":directiveKey"]` | `hash` | `string` | - | equals, oneOf, length, toNumber | `directiveKey` (optional) | - | 60 / min | list, single |
| `pools.directiveValue.updatedOn` | `directive-value[":directiveKey"]` | `updatedOn` | `number` | - | none needed | `directiveKey` (optional) | - | 60 / min | list, single |
| `pools.directiveValue.updatedVia` | `directive-value[":directiveKey"]` | `updatedVia` | `number` | - | none needed | `directiveKey` (optional) | - | 60 / min | list, single |
| `pools.directiveDefinition.label` | `directive-definition[":directiveKey"]` | `label` | `string` | - | equals, oneOf, length, toNumber | `directiveKey` (optional) | - | 30 / min | list, single |
| `pools.directiveDefinition.description` | `directive-definition[":directiveKey"]` | `description` | `string` | - | equals, oneOf, length, toNumber | `directiveKey` (optional) | - | 30 / min | list, single |
| `pools.directiveDefinition.details` | `directive-definition[":directiveKey"]` | `details` | `object` | - | path, then any operator of the projected type | `directiveKey` (optional) | - | 30 / min | list, single |
| `pools.directiveDefinition.allowExternalWrite` | `directive-definition[":directiveKey"]` | `allowExternalWrite` | `boolean` | - | none needed | `directiveKey` (optional) | - | 30 / min | list, single |
| `pools.directiveDefinition.updatedOn` | `directive-definition[":directiveKey"]` | `updatedOn` | `number` | - | none needed | `directiveKey` (optional) | - | 30 / min | list, single |
| `pools.directiveRevision.revNr` | `directive-revision[":directiveKey"]` | `revNr` | `number` | - | none needed | `directiveKey` | - | 30 / min | list |
| `pools.directiveRevision.revKind` | `directive-revision[":directiveKey"]` | `revKind` | `number` | - | none needed | `directiveKey` | - | 30 / min | list |
| `pools.directiveRevision.raw` | `directive-revision[":directiveKey"]` | `raw` | `object` | - | path, then any operator of the projected type | `directiveKey` | - | 30 / min | list |
| `pools.directiveRevision.number` | `directive-revision[":directiveKey"]` | `number` | `number` | - | none needed | `directiveKey` | - | 30 / min | list |
| `pools.directiveRevision.entries` | `directive-revision[":directiveKey"]` | `entries` | `object` | - | path, then any operator of the projected type | `directiveKey` | - | 30 / min | list |
| `pools.directiveRevision.text` | `directive-revision[":directiveKey"]` | `text` | `string` | - | equals, oneOf, length, toNumber | `directiveKey` | - | 30 / min | list |
| `pools.directiveRevision.changedVia` | `directive-revision[":directiveKey"]` | `changedVia` | `number` | - | none needed | `directiveKey` | - | 30 / min | list |
| `pools.directiveRevision.changedBy` | `directive-revision[":directiveKey"]` | `changedBy` | `string` | - | equals, oneOf, length, toNumber | `directiveKey` | - | 30 / min | list |
| `pools.directiveRevision.changedOn` | `directive-revision[":directiveKey"]` | `changedOn` | `number` | - | none needed | `directiveKey` | - | 30 / min | list |
| `pools.directiveRevision.changeNote` | `directive-revision[":directiveKey"]` | `changeNote` | `string` | - | equals, oneOf, length, toNumber | `directiveKey` | - | 30 / min | list |
