# Platform Metrikleri Referansı

Platform API yardım haritalarından üretilmiştir.

Her satır, platform metriği olarak tanımlayabileceğiniz bir değerdir. İlk sütundaki metrik yolu, tanımın içine yazdığınız şeydir. Yanındaki alan grubu, platformun değeri altında sakladığı addır; bir satırın platformun kendi yardım sayfalarıyla eşleştirilebilmesi için gösterilir. İndirgeme sütunu, değeri sayıya çeviren operatörleri listeler; çünkü bir stratejideki her metrik değeri bir sayıdır.

Yazarın vereceği sütunu, o değer için tanımınızın belirtmesi gerekenlerdir. Yalnızca sizden başka kimsenin yapamayacağı seçimleri listeler - taranan varlık ya da çift turdan doldurulur, sayfalama ve sıralama da sizin yerinize seçilir; dolayısıyla hiçbiri elle yazılmaz. Borsa yalnızca sütunun evet dediği yerde sabitlenebilir; bu da değerin borsa başına yayımlandığı ya da hem birleşik hem borsa borsa yayımlandığı yerdir. Borsanın zorunlu bir seçici olduğu yerde borsayı sabitlemek onu vermenin yoludur; dolayısıyla borsa anahtarını iki kez yazmaya gerek kalmaz.

## Türe göre indirgeme operatörleri

| Tür | Operatörler | Sonuç |
| --- | --- | --- |
| `number` | gerekmez | değerin kendisi |
| `boolean` | gerekmez | sıfır ya da bir |
| `string` | `equals`, `oneOf`, `length`, `toNumber` | sıfır ya da bir, ya da okunan sayı |
| `array` | `count`, `sum`, `avg`, `min`, `max`, `at`, `contains` | bir sayı |
| `object` | önce `path`, sonra dönüşen türün operatörlerinden biri | bir sayı |

## Kategoriler

| Kategori | Yardım yolu |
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

## Varlıklar (`assets`)

Yardım yolu: `/assets/help`

| Metrik yolu | Alan grubu | Alan | Tür | Girdi türü | İndirgeme | Yazarın vereceği | Borsa sabitleme | Hız sınırı | Biçim |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `assets.assetList.symbol` | `asset-list[":symbol"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / dk | liste |
| `assets.assetList.name` | `asset-list[":symbol"]` | `name` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / dk | liste |
| `assets.assetList.logo` | `asset-list[":symbol"]` | `logo` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / dk | liste |
| `assets.assetList.assetType` | `asset-list[":symbol"]` | `assetType` | `number` | - | gerekmez | - | - | 10 / dk | liste |
| `assets.assetList.isListed` | `asset-list[":symbol"]` | `isListed` | `boolean` | - | gerekmez | - | - | 10 / dk | liste |
| `assets.assetList.lastPrice` | `asset-list[":symbol"]` | `lastPrice` | `number` | - | gerekmez | - | - | 10 / dk | liste |
| `assets.assetList.priceQuote` | `asset-list[":symbol"]` | `priceQuote` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / dk | liste |
| `assets.assetList.sourceDelaySecs` | `asset-list[":symbol"]` | `sourceDelaySecs` | `number` | - | gerekmez | - | - | 10 / dk | liste |
| `assets.assetGet.symbol` | `asset-get[":symbol"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `assets.assetGet.name` | `asset-get[":symbol"]` | `name` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `assets.assetGet.logo` | `asset-get[":symbol"]` | `logo` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `assets.assetGet.assetType` | `asset-get[":symbol"]` | `assetType` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.isListed` | `asset-get[":symbol"]` | `isListed` | `boolean` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.lastPrice` | `asset-get[":symbol"]` | `lastPrice` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.priceQuote` | `asset-get[":symbol"]` | `priceQuote` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `assets.assetGet.volume24h` | `asset-get[":symbol"]` | `volume24h` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.change24h` | `asset-get[":symbol"]` | `change24h` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.dominance` | `asset-get[":symbol"]` | `dominance` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.nrOfExchanges` | `asset-get[":symbol"]` | `nrOfExchanges` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.sourceDelaySecs` | `asset-get[":symbol"]` | `sourceDelaySecs` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.limits` | `asset-get[":symbol"]` | `limits` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | - | - | 30 / dk | tekil |
| `assets.assetGet.chains` | `asset-get[":symbol"]` | `chains` | `array` | `object` | count, sum, avg, min, max, at, contains | - | - | 30 / dk | tekil |
| `assets.assetGet.limits.precision` | `asset-get[":symbol"].limits` | `precision` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.limits.orderMin` | `asset-get[":symbol"].limits` | `orderMin` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.limits.orderMax` | `asset-get[":symbol"].limits` | `orderMax` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.limits.depositMin` | `asset-get[":symbol"].limits` | `depositMin` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.limits.depositMax` | `asset-get[":symbol"].limits` | `depositMax` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.limits.withdrawalMin` | `asset-get[":symbol"].limits` | `withdrawalMin` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.limits.withdrawalMax` | `asset-get[":symbol"].limits` | `withdrawalMax` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.chains.network` | `asset-get[":symbol"].chains[":network"]` | `network` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `assets.assetGet.chains.contractAddress` | `asset-get[":symbol"].chains[":network"]` | `contractAddress` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `assets.assetGet.chains.depositEnabled` | `asset-get[":symbol"].chains[":network"]` | `depositEnabled` | `boolean` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.chains.withdrawEnabled` | `asset-get[":symbol"].chains[":network"]` | `withdrawEnabled` | `boolean` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.chains.withdrawFee` | `asset-get[":symbol"].chains[":network"]` | `withdrawFee` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.chains.withdrawMin` | `asset-get[":symbol"].chains[":network"]` | `withdrawMin` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.chains.withdrawMax` | `asset-get[":symbol"].chains[":network"]` | `withdrawMax` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.chains.depositMin` | `asset-get[":symbol"].chains[":network"]` | `depositMin` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.chains.confirmations` | `asset-get[":symbol"].chains[":network"]` | `confirmations` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetGet.chains.isDefault` | `asset-get[":symbol"].chains[":network"]` | `isDefault` | `boolean` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetProfile.symbol` | `asset-profile[":symbol"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `assets.assetProfile.name` | `asset-profile[":symbol"]` | `name` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `assets.assetProfile.description` | `asset-profile[":symbol"]` | `description` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `assets.assetProfile.supplyCirculating` | `asset-profile[":symbol"]` | `supplyCirculating` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetProfile.supplyTotal` | `asset-profile[":symbol"]` | `supplyTotal` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetProfile.supplyMax` | `asset-profile[":symbol"]` | `supplyMax` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `assets.assetProfile.urls` | `asset-profile[":symbol"]` | `urls` | `array` | `object` | count, sum, avg, min, max, at, contains | - | - | 30 / dk | tekil |
| `assets.assetProfile.tags` | `asset-profile[":symbol"]` | `tags` | `array` | `string` | count, sum, avg, min, max, at, contains | - | - | 30 / dk | tekil |
| `assets.assetProfile.ratings` | `asset-profile[":symbol"]` | `ratings` | `array` | `object` | count, sum, avg, min, max, at, contains | - | - | 30 / dk | tekil |
| `assets.assetOhlc.symbol` | `asset-ohlc[":symbol"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `assets.assetOhlc.interval` | `asset-ohlc[":symbol"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `assets.assetOhlc.series` | `asset-ohlc[":symbol"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `assets.assetOhlc.summary` | `asset-ohlc[":symbol"]` | `summary` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `assets.assetIndicators.symbol` | `asset-indicators[":symbol"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.interval` | `asset-indicators[":symbol"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.tComputed` | `asset-indicators[":symbol"]` | `tComputed` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.changePct_val` | `asset-indicators[":symbol"]` | `changePct_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.changePct_periods` | `asset-indicators[":symbol"]` | `changePct_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.changePct_periodsNeeded` | `asset-indicators[":symbol"]` | `changePct_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.changePct9_val` | `asset-indicators[":symbol"]` | `changePct9_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.changePct9_periods` | `asset-indicators[":symbol"]` | `changePct9_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.changePct9_periodsNeeded` | `asset-indicators[":symbol"]` | `changePct9_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.changePct12_val` | `asset-indicators[":symbol"]` | `changePct12_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.changePct12_periods` | `asset-indicators[":symbol"]` | `changePct12_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.changePct12_periodsNeeded` | `asset-indicators[":symbol"]` | `changePct12_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.changePct25_val` | `asset-indicators[":symbol"]` | `changePct25_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.changePct25_periods` | `asset-indicators[":symbol"]` | `changePct25_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.changePct25_periodsNeeded` | `asset-indicators[":symbol"]` | `changePct25_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.sma20_val` | `asset-indicators[":symbol"]` | `sma20_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.sma20_periods` | `asset-indicators[":symbol"]` | `sma20_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.sma20_periodsNeeded` | `asset-indicators[":symbol"]` | `sma20_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.sma50_val` | `asset-indicators[":symbol"]` | `sma50_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.sma50_periods` | `asset-indicators[":symbol"]` | `sma50_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.sma50_periodsNeeded` | `asset-indicators[":symbol"]` | `sma50_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.sma200_val` | `asset-indicators[":symbol"]` | `sma200_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.sma200_periods` | `asset-indicators[":symbol"]` | `sma200_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.sma200_periodsNeeded` | `asset-indicators[":symbol"]` | `sma200_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.ema9_val` | `asset-indicators[":symbol"]` | `ema9_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.ema9_periods` | `asset-indicators[":symbol"]` | `ema9_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.ema9_periodsNeeded` | `asset-indicators[":symbol"]` | `ema9_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.ema21_val` | `asset-indicators[":symbol"]` | `ema21_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.ema21_periods` | `asset-indicators[":symbol"]` | `ema21_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.ema21_periodsNeeded` | `asset-indicators[":symbol"]` | `ema21_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.ema50_val` | `asset-indicators[":symbol"]` | `ema50_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.ema50_periods` | `asset-indicators[":symbol"]` | `ema50_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.ema50_periodsNeeded` | `asset-indicators[":symbol"]` | `ema50_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rsi9_val` | `asset-indicators[":symbol"]` | `rsi9_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rsi9_periods` | `asset-indicators[":symbol"]` | `rsi9_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rsi9_periodsNeeded` | `asset-indicators[":symbol"]` | `rsi9_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rsi14_val` | `asset-indicators[":symbol"]` | `rsi14_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rsi14_periods` | `asset-indicators[":symbol"]` | `rsi14_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rsi14_periodsNeeded` | `asset-indicators[":symbol"]` | `rsi14_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rsi21_val` | `asset-indicators[":symbol"]` | `rsi21_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rsi21_periods` | `asset-indicators[":symbol"]` | `rsi21_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rsi21_periodsNeeded` | `asset-indicators[":symbol"]` | `rsi21_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.atr7_val` | `asset-indicators[":symbol"]` | `atr7_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.atr7_periods` | `asset-indicators[":symbol"]` | `atr7_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.atr7_periodsNeeded` | `asset-indicators[":symbol"]` | `atr7_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.atr14_val` | `asset-indicators[":symbol"]` | `atr14_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.atr14_periods` | `asset-indicators[":symbol"]` | `atr14_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.atr14_periodsNeeded` | `asset-indicators[":symbol"]` | `atr14_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.atr21_val` | `asset-indicators[":symbol"]` | `atr21_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.atr21_periods` | `asset-indicators[":symbol"]` | `atr21_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.atr21_periodsNeeded` | `asset-indicators[":symbol"]` | `atr21_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.bollinger1sd_val` | `asset-indicators[":symbol"]` | `bollinger1sd_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.bollinger1sd_upper` | `asset-indicators[":symbol"]` | `bollinger1sd_upper` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.bollinger1sd_lower` | `asset-indicators[":symbol"]` | `bollinger1sd_lower` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.bollinger1sd_periods` | `asset-indicators[":symbol"]` | `bollinger1sd_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.bollinger1sd_periodsNeeded` | `asset-indicators[":symbol"]` | `bollinger1sd_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.bollinger2sd_val` | `asset-indicators[":symbol"]` | `bollinger2sd_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.bollinger2sd_upper` | `asset-indicators[":symbol"]` | `bollinger2sd_upper` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.bollinger2sd_lower` | `asset-indicators[":symbol"]` | `bollinger2sd_lower` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.bollinger2sd_periods` | `asset-indicators[":symbol"]` | `bollinger2sd_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.bollinger2sd_periodsNeeded` | `asset-indicators[":symbol"]` | `bollinger2sd_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.bollinger3sd_val` | `asset-indicators[":symbol"]` | `bollinger3sd_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.bollinger3sd_upper` | `asset-indicators[":symbol"]` | `bollinger3sd_upper` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.bollinger3sd_lower` | `asset-indicators[":symbol"]` | `bollinger3sd_lower` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.bollinger3sd_periods` | `asset-indicators[":symbol"]` | `bollinger3sd_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.bollinger3sd_periodsNeeded` | `asset-indicators[":symbol"]` | `bollinger3sd_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.macd_val` | `asset-indicators[":symbol"]` | `macd_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.macd_signal` | `asset-indicators[":symbol"]` | `macd_signal` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.macd_histogram` | `asset-indicators[":symbol"]` | `macd_histogram` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.macd_periods` | `asset-indicators[":symbol"]` | `macd_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.macd_periodsNeeded` | `asset-indicators[":symbol"]` | `macd_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.macd535_val` | `asset-indicators[":symbol"]` | `macd535_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.macd535_signal` | `asset-indicators[":symbol"]` | `macd535_signal` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.macd535_histogram` | `asset-indicators[":symbol"]` | `macd535_histogram` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.macd535_periods` | `asset-indicators[":symbol"]` | `macd535_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.macd535_periodsNeeded` | `asset-indicators[":symbol"]` | `macd535_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.relativeVolume10_val` | `asset-indicators[":symbol"]` | `relativeVolume10_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.relativeVolume10_periods` | `asset-indicators[":symbol"]` | `relativeVolume10_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.relativeVolume10_periodsNeeded` | `asset-indicators[":symbol"]` | `relativeVolume10_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.relativeVolume20_val` | `asset-indicators[":symbol"]` | `relativeVolume20_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.relativeVolume20_periods` | `asset-indicators[":symbol"]` | `relativeVolume20_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.relativeVolume20_periodsNeeded` | `asset-indicators[":symbol"]` | `relativeVolume20_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.relativeVolume50_val` | `asset-indicators[":symbol"]` | `relativeVolume50_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.relativeVolume50_periods` | `asset-indicators[":symbol"]` | `relativeVolume50_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.relativeVolume50_periodsNeeded` | `asset-indicators[":symbol"]` | `relativeVolume50_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingHigh10_val` | `asset-indicators[":symbol"]` | `rollingHigh10_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingHigh10_periods` | `asset-indicators[":symbol"]` | `rollingHigh10_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingHigh10_periodsNeeded` | `asset-indicators[":symbol"]` | `rollingHigh10_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingHigh20_val` | `asset-indicators[":symbol"]` | `rollingHigh20_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingHigh20_periods` | `asset-indicators[":symbol"]` | `rollingHigh20_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingHigh20_periodsNeeded` | `asset-indicators[":symbol"]` | `rollingHigh20_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingHigh55_val` | `asset-indicators[":symbol"]` | `rollingHigh55_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingHigh55_periods` | `asset-indicators[":symbol"]` | `rollingHigh55_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingHigh55_periodsNeeded` | `asset-indicators[":symbol"]` | `rollingHigh55_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingLow10_val` | `asset-indicators[":symbol"]` | `rollingLow10_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingLow10_periods` | `asset-indicators[":symbol"]` | `rollingLow10_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingLow10_periodsNeeded` | `asset-indicators[":symbol"]` | `rollingLow10_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingLow20_val` | `asset-indicators[":symbol"]` | `rollingLow20_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingLow20_periods` | `asset-indicators[":symbol"]` | `rollingLow20_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingLow20_periodsNeeded` | `asset-indicators[":symbol"]` | `rollingLow20_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingLow55_val` | `asset-indicators[":symbol"]` | `rollingLow55_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingLow55_periods` | `asset-indicators[":symbol"]` | `rollingLow55_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rollingLow55_periodsNeeded` | `asset-indicators[":symbol"]` | `rollingLow55_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.vwap_val` | `asset-indicators[":symbol"]` | `vwap_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.vwap_periods` | `asset-indicators[":symbol"]` | `vwap_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rankPct20_val` | `asset-indicators[":symbol"]` | `rankPct20_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rankPct20_periods` | `asset-indicators[":symbol"]` | `rankPct20_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rankPct20_periodsNeeded` | `asset-indicators[":symbol"]` | `rankPct20_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rankPct50_val` | `asset-indicators[":symbol"]` | `rankPct50_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rankPct50_periods` | `asset-indicators[":symbol"]` | `rankPct50_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `assets.assetIndicators.rankPct50_periodsNeeded` | `asset-indicators[":symbol"]` | `rankPct50_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |

## Marketler (`markets`)

Yardım yolu: `/markets/help`

| Metrik yolu | Alan grubu | Alan | Tür | Girdi türü | İndirgeme | Yazarın vereceği | Borsa sabitleme | Hız sınırı | Biçim |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `markets.marketList.pair` | `market-list[":pair"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / dk | liste |
| `markets.marketList.baseSymbol` | `market-list[":pair"]` | `baseSymbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / dk | liste |
| `markets.marketList.quoteSymbol` | `market-list[":pair"]` | `quoteSymbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / dk | liste |
| `markets.marketList.isActive` | `market-list[":pair"]` | `isActive` | `boolean` | - | gerekmez | - | - | 10 / dk | liste |
| `markets.marketList.lastPrice` | `market-list[":pair"]` | `lastPrice` | `number` | - | gerekmez | - | - | 10 / dk | liste |
| `markets.marketList.priceQuote` | `market-list[":pair"]` | `priceQuote` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / dk | liste |
| `markets.marketList.sourceDelaySecs` | `market-list[":pair"]` | `sourceDelaySecs` | `number` | - | gerekmez | - | - | 10 / dk | liste |
| `markets.ticker.pair` | `ticker[":pair"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | - | evet | 30 / dk | liste, tekil |
| `markets.ticker.baseSymbol` | `ticker[":pair"]` | `baseSymbol` | `string` | - | equals, oneOf, length, toNumber | - | evet | 30 / dk | liste, tekil |
| `markets.ticker.quoteSymbol` | `ticker[":pair"]` | `quoteSymbol` | `string` | - | equals, oneOf, length, toNumber | - | evet | 30 / dk | liste, tekil |
| `markets.ticker.nrOfExchanges` | `ticker[":pair"]` | `nrOfExchanges` | `number` | - | gerekmez | - | evet | 30 / dk | liste, tekil |
| `markets.ticker.lastPrice` | `ticker[":pair"]` | `lastPrice` | `number` | - | gerekmez | - | evet | 30 / dk | liste, tekil |
| `markets.ticker.change` | `ticker[":pair"]` | `change` | `number` | - | gerekmez | - | evet | 30 / dk | liste, tekil |
| `markets.ticker.bidPrice` | `ticker[":pair"]` | `bidPrice` | `number` | - | gerekmez | - | evet | 30 / dk | liste, tekil |
| `markets.ticker.askPrice` | `ticker[":pair"]` | `askPrice` | `number` | - | gerekmez | - | evet | 30 / dk | liste, tekil |
| `markets.ticker.volume` | `ticker[":pair"]` | `volume` | `number` | - | gerekmez | - | evet | 30 / dk | liste, tekil |
| `markets.ticker.spread` | `ticker[":pair"]` | `spread` | `number` | - | gerekmez | - | evet | 30 / dk | liste, tekil |
| `markets.ticker.hasVolumeData` | `ticker[":pair"]` | `hasVolumeData` | `boolean` | - | gerekmez | - | evet | 30 / dk | liste, tekil |
| `markets.ticker.hasPriceData` | `ticker[":pair"]` | `hasPriceData` | `boolean` | - | gerekmez | - | evet | 30 / dk | liste, tekil |
| `markets.ticker.sourceDelaySecs` | `ticker[":pair"]` | `sourceDelaySecs` | `number` | - | gerekmez | - | evet | 30 / dk | liste, tekil |
| `markets.listing.pair` | `listing[":pair"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `markets.listing.baseSymbol` | `listing[":pair"]` | `baseSymbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `markets.listing.quoteSymbol` | `listing[":pair"]` | `quoteSymbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `markets.listing.isListed` | `listing[":pair"]` | `isListed` | `boolean` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.listing.isActive` | `listing[":pair"]` | `isActive` | `boolean` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.listing.openTrading` | `listing[":pair"]` | `openTrading` | `boolean` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.listing.openApiTrading` | `listing[":pair"]` | `openApiTrading` | `boolean` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.listing.hasMarginTrading` | `listing[":pair"]` | `hasMarginTrading` | `boolean` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.limits.pair` | `limits[":pair"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `markets.limits.basePrecision` | `limits[":pair"]` | `basePrecision` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.limits.quotePrecision` | `limits[":pair"]` | `quotePrecision` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.limits.priceMin` | `limits[":pair"]` | `priceMin` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.limits.priceMax` | `limits[":pair"]` | `priceMax` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.limits.priceTick` | `limits[":pair"]` | `priceTick` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.limits.quantityMin` | `limits[":pair"]` | `quantityMin` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.limits.quantityMax` | `limits[":pair"]` | `quantityMax` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.limits.quantityTick` | `limits[":pair"]` | `quantityTick` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.limits.totalMin` | `limits[":pair"]` | `totalMin` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.limits.totalMax` | `limits[":pair"]` | `totalMax` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.limits.feeMaker` | `limits[":pair"]` | `feeMaker` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.limits.feeTaker` | `limits[":pair"]` | `feeTaker` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.limits.feeIsTiered` | `limits[":pair"]` | `feeIsTiered` | `boolean` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.limits.maxNumOrders` | `limits[":pair"]` | `maxNumOrders` | `number` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.marketProfile.pair` | `market-profile[":pair"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `markets.marketProfile.baseSymbol` | `market-profile[":pair"]` | `baseSymbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `markets.marketProfile.quoteSymbol` | `market-profile[":pair"]` | `quoteSymbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | tekil |
| `markets.marketProfile.isListed` | `market-profile[":pair"]` | `isListed` | `boolean` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.marketProfile.isActive` | `market-profile[":pair"]` | `isActive` | `boolean` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.marketProfile.openTrading` | `market-profile[":pair"]` | `openTrading` | `boolean` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.marketProfile.openApiTrading` | `market-profile[":pair"]` | `openApiTrading` | `boolean` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.marketProfile.hasMarginTrading` | `market-profile[":pair"]` | `hasMarginTrading` | `boolean` | - | gerekmez | - | - | 30 / dk | tekil |
| `markets.marketProfile.tags` | `market-profile[":pair"]` | `tags` | `array` | `string` | count, sum, avg, min, max, at, contains | - | - | 30 / dk | tekil |
| `markets.marketOhlc.pair` | `market-ohlc[":pair"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | `field`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `markets.marketOhlc.field` | `market-ohlc[":pair"]` | `field` | `string` | - | equals, oneOf, length, toNumber | `field`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `markets.marketOhlc.interval` | `market-ohlc[":pair"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `field`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `markets.marketOhlc.series` | `market-ohlc[":pair"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `field`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `markets.marketOhlc.summary` | `market-ohlc[":pair"]` | `summary` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `field`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `markets.marketIndicators.pair` | `market-indicators[":pair"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.interval` | `market-indicators[":pair"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.tComputed` | `market-indicators[":pair"]` | `tComputed` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.changePct_val` | `market-indicators[":pair"]` | `changePct_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.changePct_periods` | `market-indicators[":pair"]` | `changePct_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.changePct_periodsNeeded` | `market-indicators[":pair"]` | `changePct_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.changePct9_val` | `market-indicators[":pair"]` | `changePct9_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.changePct9_periods` | `market-indicators[":pair"]` | `changePct9_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.changePct9_periodsNeeded` | `market-indicators[":pair"]` | `changePct9_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.changePct12_val` | `market-indicators[":pair"]` | `changePct12_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.changePct12_periods` | `market-indicators[":pair"]` | `changePct12_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.changePct12_periodsNeeded` | `market-indicators[":pair"]` | `changePct12_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.changePct25_val` | `market-indicators[":pair"]` | `changePct25_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.changePct25_periods` | `market-indicators[":pair"]` | `changePct25_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.changePct25_periodsNeeded` | `market-indicators[":pair"]` | `changePct25_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.sma20_val` | `market-indicators[":pair"]` | `sma20_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.sma20_periods` | `market-indicators[":pair"]` | `sma20_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.sma20_periodsNeeded` | `market-indicators[":pair"]` | `sma20_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.sma50_val` | `market-indicators[":pair"]` | `sma50_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.sma50_periods` | `market-indicators[":pair"]` | `sma50_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.sma50_periodsNeeded` | `market-indicators[":pair"]` | `sma50_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.sma200_val` | `market-indicators[":pair"]` | `sma200_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.sma200_periods` | `market-indicators[":pair"]` | `sma200_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.sma200_periodsNeeded` | `market-indicators[":pair"]` | `sma200_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.ema9_val` | `market-indicators[":pair"]` | `ema9_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.ema9_periods` | `market-indicators[":pair"]` | `ema9_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.ema9_periodsNeeded` | `market-indicators[":pair"]` | `ema9_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.ema21_val` | `market-indicators[":pair"]` | `ema21_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.ema21_periods` | `market-indicators[":pair"]` | `ema21_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.ema21_periodsNeeded` | `market-indicators[":pair"]` | `ema21_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.ema50_val` | `market-indicators[":pair"]` | `ema50_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.ema50_periods` | `market-indicators[":pair"]` | `ema50_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.ema50_periodsNeeded` | `market-indicators[":pair"]` | `ema50_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rsi9_val` | `market-indicators[":pair"]` | `rsi9_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rsi9_periods` | `market-indicators[":pair"]` | `rsi9_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rsi9_periodsNeeded` | `market-indicators[":pair"]` | `rsi9_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rsi14_val` | `market-indicators[":pair"]` | `rsi14_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rsi14_periods` | `market-indicators[":pair"]` | `rsi14_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rsi14_periodsNeeded` | `market-indicators[":pair"]` | `rsi14_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rsi21_val` | `market-indicators[":pair"]` | `rsi21_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rsi21_periods` | `market-indicators[":pair"]` | `rsi21_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rsi21_periodsNeeded` | `market-indicators[":pair"]` | `rsi21_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.atr7_val` | `market-indicators[":pair"]` | `atr7_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.atr7_periods` | `market-indicators[":pair"]` | `atr7_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.atr7_periodsNeeded` | `market-indicators[":pair"]` | `atr7_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.atr14_val` | `market-indicators[":pair"]` | `atr14_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.atr14_periods` | `market-indicators[":pair"]` | `atr14_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.atr14_periodsNeeded` | `market-indicators[":pair"]` | `atr14_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.atr21_val` | `market-indicators[":pair"]` | `atr21_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.atr21_periods` | `market-indicators[":pair"]` | `atr21_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.atr21_periodsNeeded` | `market-indicators[":pair"]` | `atr21_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.bollinger1sd_val` | `market-indicators[":pair"]` | `bollinger1sd_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.bollinger1sd_upper` | `market-indicators[":pair"]` | `bollinger1sd_upper` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.bollinger1sd_lower` | `market-indicators[":pair"]` | `bollinger1sd_lower` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.bollinger1sd_periods` | `market-indicators[":pair"]` | `bollinger1sd_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.bollinger1sd_periodsNeeded` | `market-indicators[":pair"]` | `bollinger1sd_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.bollinger2sd_val` | `market-indicators[":pair"]` | `bollinger2sd_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.bollinger2sd_upper` | `market-indicators[":pair"]` | `bollinger2sd_upper` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.bollinger2sd_lower` | `market-indicators[":pair"]` | `bollinger2sd_lower` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.bollinger2sd_periods` | `market-indicators[":pair"]` | `bollinger2sd_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.bollinger2sd_periodsNeeded` | `market-indicators[":pair"]` | `bollinger2sd_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.bollinger3sd_val` | `market-indicators[":pair"]` | `bollinger3sd_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.bollinger3sd_upper` | `market-indicators[":pair"]` | `bollinger3sd_upper` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.bollinger3sd_lower` | `market-indicators[":pair"]` | `bollinger3sd_lower` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.bollinger3sd_periods` | `market-indicators[":pair"]` | `bollinger3sd_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.bollinger3sd_periodsNeeded` | `market-indicators[":pair"]` | `bollinger3sd_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.macd_val` | `market-indicators[":pair"]` | `macd_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.macd_signal` | `market-indicators[":pair"]` | `macd_signal` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.macd_histogram` | `market-indicators[":pair"]` | `macd_histogram` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.macd_periods` | `market-indicators[":pair"]` | `macd_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.macd_periodsNeeded` | `market-indicators[":pair"]` | `macd_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.macd535_val` | `market-indicators[":pair"]` | `macd535_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.macd535_signal` | `market-indicators[":pair"]` | `macd535_signal` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.macd535_histogram` | `market-indicators[":pair"]` | `macd535_histogram` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.macd535_periods` | `market-indicators[":pair"]` | `macd535_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.macd535_periodsNeeded` | `market-indicators[":pair"]` | `macd535_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.relativeVolume10_val` | `market-indicators[":pair"]` | `relativeVolume10_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.relativeVolume10_periods` | `market-indicators[":pair"]` | `relativeVolume10_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.relativeVolume10_periodsNeeded` | `market-indicators[":pair"]` | `relativeVolume10_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.relativeVolume20_val` | `market-indicators[":pair"]` | `relativeVolume20_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.relativeVolume20_periods` | `market-indicators[":pair"]` | `relativeVolume20_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.relativeVolume20_periodsNeeded` | `market-indicators[":pair"]` | `relativeVolume20_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.relativeVolume50_val` | `market-indicators[":pair"]` | `relativeVolume50_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.relativeVolume50_periods` | `market-indicators[":pair"]` | `relativeVolume50_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.relativeVolume50_periodsNeeded` | `market-indicators[":pair"]` | `relativeVolume50_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingHigh10_val` | `market-indicators[":pair"]` | `rollingHigh10_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingHigh10_periods` | `market-indicators[":pair"]` | `rollingHigh10_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingHigh10_periodsNeeded` | `market-indicators[":pair"]` | `rollingHigh10_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingHigh20_val` | `market-indicators[":pair"]` | `rollingHigh20_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingHigh20_periods` | `market-indicators[":pair"]` | `rollingHigh20_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingHigh20_periodsNeeded` | `market-indicators[":pair"]` | `rollingHigh20_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingHigh55_val` | `market-indicators[":pair"]` | `rollingHigh55_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingHigh55_periods` | `market-indicators[":pair"]` | `rollingHigh55_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingHigh55_periodsNeeded` | `market-indicators[":pair"]` | `rollingHigh55_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingLow10_val` | `market-indicators[":pair"]` | `rollingLow10_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingLow10_periods` | `market-indicators[":pair"]` | `rollingLow10_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingLow10_periodsNeeded` | `market-indicators[":pair"]` | `rollingLow10_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingLow20_val` | `market-indicators[":pair"]` | `rollingLow20_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingLow20_periods` | `market-indicators[":pair"]` | `rollingLow20_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingLow20_periodsNeeded` | `market-indicators[":pair"]` | `rollingLow20_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingLow55_val` | `market-indicators[":pair"]` | `rollingLow55_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingLow55_periods` | `market-indicators[":pair"]` | `rollingLow55_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rollingLow55_periodsNeeded` | `market-indicators[":pair"]` | `rollingLow55_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.vwap_val` | `market-indicators[":pair"]` | `vwap_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.vwap_periods` | `market-indicators[":pair"]` | `vwap_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rankPct20_val` | `market-indicators[":pair"]` | `rankPct20_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rankPct20_periods` | `market-indicators[":pair"]` | `rankPct20_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rankPct20_periodsNeeded` | `market-indicators[":pair"]` | `rankPct20_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rankPct50_val` | `market-indicators[":pair"]` | `rankPct50_val` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rankPct50_periods` | `market-indicators[":pair"]` | `rankPct50_periods` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |
| `markets.marketIndicators.rankPct50_periodsNeeded` | `market-indicators[":pair"]` | `rankPct50_periodsNeeded` | `number` | - | gerekmez | `interval`, `indicatorKey` (isteğe bağlı) | - | 30, 60 / dk | tekil |

## Borsalar (`exchanges`)

Yardım yolu: `/exchanges/help`

| Metrik yolu | Alan grubu | Alan | Tür | Girdi türü | İndirgeme | Yazarın vereceği | Borsa sabitleme | Hız sınırı | Biçim |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `exchanges.exchange.exchangeKey` | `exchange[":exchangeKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.exchangeName` | `exchange[":exchangeKey"]` | `exchangeName` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.icon` | `exchange[":exchangeKey"]` | `icon` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.nrOfAssets` | `exchange[":exchangeKey"]` | `nrOfAssets` | `number` | - | gerekmez | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.nrOfMarkets` | `exchange[":exchangeKey"]` | `nrOfMarkets` | `number` | - | gerekmez | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.exchangeVolume24h` | `exchange[":exchangeKey"]` | `exchangeVolume24h` | `number` | - | gerekmez | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.trustScore` | `exchange[":exchangeKey"]` | `trustScore` | `number` | - | gerekmez | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.trustScoreRank` | `exchange[":exchangeKey"]` | `trustScoreRank` | `number` | - | gerekmez | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.exchangeRank` | `exchange[":exchangeKey"]` | `exchangeRank` | `number` | - | gerekmez | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.companyYear` | `exchange[":exchangeKey"]` | `companyYear` | `number` | - | gerekmez | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.companyCountry` | `exchange[":exchangeKey"]` | `companyCountry` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.isCentralized` | `exchange[":exchangeKey"]` | `isCentralized` | `boolean` | - | gerekmez | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.isActive` | `exchange[":exchangeKey"]` | `isActive` | `boolean` | - | gerekmez | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.hasVolumeData` | `exchange[":exchangeKey"]` | `hasVolumeData` | `boolean` | - | gerekmez | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.hasTrustScore` | `exchange[":exchangeKey"]` | `hasTrustScore` | `boolean` | - | gerekmez | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.hasApiSupport` | `exchange[":exchangeKey"]` | `hasApiSupport` | `boolean` | - | gerekmez | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchange.dominance` | `exchange[":exchangeKey"]` | `dominance` | `number` | - | gerekmez | `exchangeKey` (isteğe bağlı) | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeAsset.exchangeKey` | `exchangeAsset[":assetKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeAsset.assetKey` | `exchangeAsset[":assetKey"]` | `assetKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeAsset.symbol` | `exchangeAsset[":assetKey"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeAsset.localSymbol` | `exchangeAsset[":assetKey"]` | `localSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeAsset.localName` | `exchangeAsset[":assetKey"]` | `localName` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeAsset.isListed` | `exchangeAsset[":assetKey"]` | `isListed` | `boolean` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeAsset.depositEnabled` | `exchangeAsset[":assetKey"]` | `depositEnabled` | `boolean` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeAsset.withdrawEnabled` | `exchangeAsset[":assetKey"]` | `withdrawEnabled` | `boolean` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeAsset.tradingEnabled` | `exchangeAsset[":assetKey"]` | `tradingEnabled` | `boolean` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeAsset.precision` | `exchangeAsset[":assetKey"]` | `precision` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeAsset.withdrawFee` | `exchangeAsset[":assetKey"]` | `withdrawFee` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeAsset.withdrawMin` | `exchangeAsset[":assetKey"]` | `withdrawMin` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeAsset.withdrawMax` | `exchangeAsset[":assetKey"]` | `withdrawMax` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeAsset.depositMin` | `exchangeAsset[":assetKey"]` | `depositMin` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeAsset.depositMax` | `exchangeAsset[":assetKey"]` | `depositMax` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.exchangeKey` | `exchangeMarket[":marketKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.marketKey` | `exchangeMarket[":marketKey"]` | `marketKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.localPair` | `exchangeMarket[":marketKey"]` | `localPair` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.localBaseSymbol` | `exchangeMarket[":marketKey"]` | `localBaseSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.localQuoteSymbol` | `exchangeMarket[":marketKey"]` | `localQuoteSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.isListed` | `exchangeMarket[":marketKey"]` | `isListed` | `boolean` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.isActive` | `exchangeMarket[":marketKey"]` | `isActive` | `boolean` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.openTrading` | `exchangeMarket[":marketKey"]` | `openTrading` | `boolean` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.openApiTrading` | `exchangeMarket[":marketKey"]` | `openApiTrading` | `boolean` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.priceMin` | `exchangeMarket[":marketKey"]` | `priceMin` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.priceMax` | `exchangeMarket[":marketKey"]` | `priceMax` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.priceTick` | `exchangeMarket[":marketKey"]` | `priceTick` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.quantityMin` | `exchangeMarket[":marketKey"]` | `quantityMin` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.quantityMax` | `exchangeMarket[":marketKey"]` | `quantityMax` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.quantityTick` | `exchangeMarket[":marketKey"]` | `quantityTick` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.totalMin` | `exchangeMarket[":marketKey"]` | `totalMin` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.totalMax` | `exchangeMarket[":marketKey"]` | `totalMax` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.feeMaker` | `exchangeMarket[":marketKey"]` | `feeMaker` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.feeTaker` | `exchangeMarket[":marketKey"]` | `feeTaker` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.feeIsTiered` | `exchangeMarket[":marketKey"]` | `feeIsTiered` | `boolean` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.lastPrice` | `exchangeMarket[":marketKey"]` | `lastPrice` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.volume` | `exchangeMarket[":marketKey"]` | `volume` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.bidPrice` | `exchangeMarket[":marketKey"]` | `bidPrice` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarket.askPrice` | `exchangeMarket[":marketKey"]` | `askPrice` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeProfile.exchangeKey` | `exchange-profile[":exchangeKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeProfile.name` | `exchange-profile[":exchangeKey"]` | `name` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeProfile.description` | `exchange-profile[":exchangeKey"]` | `description` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeProfile.companyCountry` | `exchange-profile[":exchangeKey"]` | `companyCountry` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeProfile.companyYear` | `exchange-profile[":exchangeKey"]` | `companyYear` | `number` | - | gerekmez | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeProfile.capabilities` | `exchange-profile[":exchangeKey"]` | `capabilities` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeProfile.urls` | `exchange-profile[":exchangeKey"]` | `urls` | `array` | `object` | count, sum, avg, min, max, at, contains | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeProfile.tags` | `exchange-profile[":exchangeKey"]` | `tags` | `array` | `string` | count, sum, avg, min, max, at, contains | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeProfile.ratings` | `exchange-profile[":exchangeKey"]` | `ratings` | `array` | `object` | count, sum, avg, min, max, at, contains | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeOhlc.exchangeKey` | `exchange-ohlc[":exchangeKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `field`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | evet | 30 / dk | tekil |
| `exchanges.exchangeOhlc.field` | `exchange-ohlc[":exchangeKey"]` | `field` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `field`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | evet | 30 / dk | tekil |
| `exchanges.exchangeOhlc.interval` | `exchange-ohlc[":exchangeKey"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `field`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | evet | 30 / dk | tekil |
| `exchanges.exchangeOhlc.series` | `exchange-ohlc[":exchangeKey"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `exchangeKey`, `field`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | evet | 30 / dk | tekil |
| `exchanges.exchangeOhlc.summary` | `exchange-ohlc[":exchangeKey"]` | `summary` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `exchangeKey`, `field`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetTicker.assetKey` | `exchange-asset-ticker[":assetKey"]` | `assetKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetTicker.globalSymbol` | `exchange-asset-ticker[":assetKey"]` | `globalSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetTicker.localSymbol` | `exchange-asset-ticker[":assetKey"]` | `localSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetTicker.lastPrice` | `exchange-asset-ticker[":assetKey"]` | `lastPrice` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetTicker.priceQuote` | `exchange-asset-ticker[":assetKey"]` | `priceQuote` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetTicker.volume24h` | `exchange-asset-ticker[":assetKey"]` | `volume24h` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetTicker.change24h` | `exchange-asset-ticker[":assetKey"]` | `change24h` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetTicker.dominance` | `exchange-asset-ticker[":assetKey"]` | `dominance` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetLimit.assetKey` | `exchange-asset-limit[":assetKey"]` | `assetKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetLimit.localSymbol` | `exchange-asset-limit[":assetKey"]` | `localSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetLimit.precision` | `exchange-asset-limit[":assetKey"]` | `precision` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetLimit.orderMin` | `exchange-asset-limit[":assetKey"]` | `orderMin` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetLimit.orderMax` | `exchange-asset-limit[":assetKey"]` | `orderMax` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetLimit.depositMin` | `exchange-asset-limit[":assetKey"]` | `depositMin` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetLimit.depositMax` | `exchange-asset-limit[":assetKey"]` | `depositMax` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetLimit.withdrawalMin` | `exchange-asset-limit[":assetKey"]` | `withdrawalMin` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetLimit.withdrawalMax` | `exchange-asset-limit[":assetKey"]` | `withdrawalMax` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetLimit.withdrawFee` | `exchange-asset-limit[":assetKey"]` | `withdrawFee` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetLimit.depositEnabled` | `exchange-asset-limit[":assetKey"]` | `depositEnabled` | `boolean` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetLimit.withdrawEnabled` | `exchange-asset-limit[":assetKey"]` | `withdrawEnabled` | `boolean` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetLimit.tradingEnabled` | `exchange-asset-limit[":assetKey"]` | `tradingEnabled` | `boolean` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeAssetProfile.assetKey` | `exchange-asset-profile[":assetKey"]` | `assetKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetProfile.localSymbol` | `exchange-asset-profile[":assetKey"]` | `localSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetProfile.localName` | `exchange-asset-profile[":assetKey"]` | `localName` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetProfile.isListed` | `exchange-asset-profile[":assetKey"]` | `isListed` | `boolean` | - | gerekmez | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetProfile.depositEnabled` | `exchange-asset-profile[":assetKey"]` | `depositEnabled` | `boolean` | - | gerekmez | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetProfile.withdrawEnabled` | `exchange-asset-profile[":assetKey"]` | `withdrawEnabled` | `boolean` | - | gerekmez | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetProfile.tradingEnabled` | `exchange-asset-profile[":assetKey"]` | `tradingEnabled` | `boolean` | - | gerekmez | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetProfile.precision` | `exchange-asset-profile[":assetKey"]` | `precision` | `number` | - | gerekmez | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetProfile.limitsFetchedOn` | `exchange-asset-profile[":assetKey"]` | `limitsFetchedOn` | `number` | - | gerekmez | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetProfile.isWarning` | `exchange-asset-profile[":assetKey"]` | `isWarning` | `boolean` | - | gerekmez | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetProfile.tags` | `exchange-asset-profile[":assetKey"]` | `tags` | `array` | `string` | count, sum, avg, min, max, at, contains | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetOhlc.exchangeKey` | `exchange-asset-ohlc[":assetKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetOhlc.assetKey` | `exchange-asset-ohlc[":assetKey"]` | `assetKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetOhlc.interval` | `exchange-asset-ohlc[":assetKey"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetOhlc.series` | `exchange-asset-ohlc[":assetKey"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `exchangeKey`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetOhlc.summary` | `exchange-asset-ohlc[":assetKey"]` | `summary` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `exchangeKey`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | evet | 30 / dk | tekil |
| `exchanges.exchangeAssetIndicators.exchangeKey` | `exchange-asset-indicators[":assetKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.assetKey` | `exchange-asset-indicators[":assetKey"]` | `assetKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.interval` | `exchange-asset-indicators[":assetKey"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.tComputed` | `exchange-asset-indicators[":assetKey"]` | `tComputed` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.changePct_val` | `exchange-asset-indicators[":assetKey"]` | `changePct_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.changePct_periods` | `exchange-asset-indicators[":assetKey"]` | `changePct_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.changePct_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `changePct_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.changePct9_val` | `exchange-asset-indicators[":assetKey"]` | `changePct9_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.changePct9_periods` | `exchange-asset-indicators[":assetKey"]` | `changePct9_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.changePct9_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `changePct9_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.changePct12_val` | `exchange-asset-indicators[":assetKey"]` | `changePct12_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.changePct12_periods` | `exchange-asset-indicators[":assetKey"]` | `changePct12_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.changePct12_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `changePct12_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.changePct25_val` | `exchange-asset-indicators[":assetKey"]` | `changePct25_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.changePct25_periods` | `exchange-asset-indicators[":assetKey"]` | `changePct25_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.changePct25_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `changePct25_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.sma20_val` | `exchange-asset-indicators[":assetKey"]` | `sma20_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.sma20_periods` | `exchange-asset-indicators[":assetKey"]` | `sma20_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.sma20_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `sma20_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.sma50_val` | `exchange-asset-indicators[":assetKey"]` | `sma50_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.sma50_periods` | `exchange-asset-indicators[":assetKey"]` | `sma50_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.sma50_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `sma50_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.sma200_val` | `exchange-asset-indicators[":assetKey"]` | `sma200_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.sma200_periods` | `exchange-asset-indicators[":assetKey"]` | `sma200_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.sma200_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `sma200_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.ema9_val` | `exchange-asset-indicators[":assetKey"]` | `ema9_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.ema9_periods` | `exchange-asset-indicators[":assetKey"]` | `ema9_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.ema9_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `ema9_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.ema21_val` | `exchange-asset-indicators[":assetKey"]` | `ema21_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.ema21_periods` | `exchange-asset-indicators[":assetKey"]` | `ema21_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.ema21_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `ema21_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.ema50_val` | `exchange-asset-indicators[":assetKey"]` | `ema50_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.ema50_periods` | `exchange-asset-indicators[":assetKey"]` | `ema50_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.ema50_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `ema50_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rsi9_val` | `exchange-asset-indicators[":assetKey"]` | `rsi9_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rsi9_periods` | `exchange-asset-indicators[":assetKey"]` | `rsi9_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rsi9_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rsi9_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rsi14_val` | `exchange-asset-indicators[":assetKey"]` | `rsi14_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rsi14_periods` | `exchange-asset-indicators[":assetKey"]` | `rsi14_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rsi14_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rsi14_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rsi21_val` | `exchange-asset-indicators[":assetKey"]` | `rsi21_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rsi21_periods` | `exchange-asset-indicators[":assetKey"]` | `rsi21_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rsi21_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rsi21_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.atr7_val` | `exchange-asset-indicators[":assetKey"]` | `atr7_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.atr7_periods` | `exchange-asset-indicators[":assetKey"]` | `atr7_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.atr7_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `atr7_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.atr14_val` | `exchange-asset-indicators[":assetKey"]` | `atr14_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.atr14_periods` | `exchange-asset-indicators[":assetKey"]` | `atr14_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.atr14_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `atr14_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.atr21_val` | `exchange-asset-indicators[":assetKey"]` | `atr21_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.atr21_periods` | `exchange-asset-indicators[":assetKey"]` | `atr21_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.atr21_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `atr21_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.bollinger1sd_val` | `exchange-asset-indicators[":assetKey"]` | `bollinger1sd_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.bollinger1sd_upper` | `exchange-asset-indicators[":assetKey"]` | `bollinger1sd_upper` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.bollinger1sd_lower` | `exchange-asset-indicators[":assetKey"]` | `bollinger1sd_lower` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.bollinger1sd_periods` | `exchange-asset-indicators[":assetKey"]` | `bollinger1sd_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.bollinger1sd_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `bollinger1sd_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.bollinger2sd_val` | `exchange-asset-indicators[":assetKey"]` | `bollinger2sd_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.bollinger2sd_upper` | `exchange-asset-indicators[":assetKey"]` | `bollinger2sd_upper` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.bollinger2sd_lower` | `exchange-asset-indicators[":assetKey"]` | `bollinger2sd_lower` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.bollinger2sd_periods` | `exchange-asset-indicators[":assetKey"]` | `bollinger2sd_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.bollinger2sd_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `bollinger2sd_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.bollinger3sd_val` | `exchange-asset-indicators[":assetKey"]` | `bollinger3sd_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.bollinger3sd_upper` | `exchange-asset-indicators[":assetKey"]` | `bollinger3sd_upper` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.bollinger3sd_lower` | `exchange-asset-indicators[":assetKey"]` | `bollinger3sd_lower` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.bollinger3sd_periods` | `exchange-asset-indicators[":assetKey"]` | `bollinger3sd_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.bollinger3sd_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `bollinger3sd_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.macd_val` | `exchange-asset-indicators[":assetKey"]` | `macd_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.macd_signal` | `exchange-asset-indicators[":assetKey"]` | `macd_signal` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.macd_histogram` | `exchange-asset-indicators[":assetKey"]` | `macd_histogram` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.macd_periods` | `exchange-asset-indicators[":assetKey"]` | `macd_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.macd_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `macd_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.macd535_val` | `exchange-asset-indicators[":assetKey"]` | `macd535_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.macd535_signal` | `exchange-asset-indicators[":assetKey"]` | `macd535_signal` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.macd535_histogram` | `exchange-asset-indicators[":assetKey"]` | `macd535_histogram` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.macd535_periods` | `exchange-asset-indicators[":assetKey"]` | `macd535_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.macd535_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `macd535_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.relativeVolume10_val` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume10_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.relativeVolume10_periods` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume10_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.relativeVolume10_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume10_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.relativeVolume20_val` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume20_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.relativeVolume20_periods` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume20_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.relativeVolume20_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume20_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.relativeVolume50_val` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume50_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.relativeVolume50_periods` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume50_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.relativeVolume50_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `relativeVolume50_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingHigh10_val` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh10_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingHigh10_periods` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh10_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingHigh10_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh10_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingHigh20_val` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh20_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingHigh20_periods` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh20_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingHigh20_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh20_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingHigh55_val` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh55_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingHigh55_periods` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh55_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingHigh55_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rollingHigh55_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingLow10_val` | `exchange-asset-indicators[":assetKey"]` | `rollingLow10_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingLow10_periods` | `exchange-asset-indicators[":assetKey"]` | `rollingLow10_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingLow10_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rollingLow10_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingLow20_val` | `exchange-asset-indicators[":assetKey"]` | `rollingLow20_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingLow20_periods` | `exchange-asset-indicators[":assetKey"]` | `rollingLow20_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingLow20_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rollingLow20_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingLow55_val` | `exchange-asset-indicators[":assetKey"]` | `rollingLow55_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingLow55_periods` | `exchange-asset-indicators[":assetKey"]` | `rollingLow55_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rollingLow55_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rollingLow55_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.vwap_val` | `exchange-asset-indicators[":assetKey"]` | `vwap_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.vwap_periods` | `exchange-asset-indicators[":assetKey"]` | `vwap_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rankPct20_val` | `exchange-asset-indicators[":assetKey"]` | `rankPct20_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rankPct20_periods` | `exchange-asset-indicators[":assetKey"]` | `rankPct20_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rankPct20_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rankPct20_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rankPct50_val` | `exchange-asset-indicators[":assetKey"]` | `rankPct50_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rankPct50_periods` | `exchange-asset-indicators[":assetKey"]` | `rankPct50_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeAssetIndicators.rankPct50_periodsNeeded` | `exchange-asset-indicators[":assetKey"]` | `rankPct50_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketTicker.marketKey` | `exchange-market-ticker[":marketKey"]` | `marketKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarketTicker.localPair` | `exchange-market-ticker[":marketKey"]` | `localPair` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarketTicker.baseSymbol` | `exchange-market-ticker[":marketKey"]` | `baseSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarketTicker.quoteSymbol` | `exchange-market-ticker[":marketKey"]` | `quoteSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarketTicker.lastPrice` | `exchange-market-ticker[":marketKey"]` | `lastPrice` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarketTicker.highPrice24h` | `exchange-market-ticker[":marketKey"]` | `highPrice24h` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarketTicker.lowPrice24h` | `exchange-market-ticker[":marketKey"]` | `lowPrice24h` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarketTicker.change` | `exchange-market-ticker[":marketKey"]` | `change` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarketTicker.volume` | `exchange-market-ticker[":marketKey"]` | `volume` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarketTicker.bidPrice` | `exchange-market-ticker[":marketKey"]` | `bidPrice` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarketTicker.askPrice` | `exchange-market-ticker[":marketKey"]` | `askPrice` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarketTicker.spread` | `exchange-market-ticker[":marketKey"]` | `spread` | `number` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarketTicker.isActive` | `exchange-market-ticker[":marketKey"]` | `isActive` | `boolean` | - | gerekmez | `exchangeKey` | evet | 10, 30 / dk | liste, tekil |
| `exchanges.exchangeMarketOhlcList.marketKey` | `exchange-market-ohlc-list[":marketKey"]` | `marketKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval` (isteğe bağlı) | evet | 10 / dk | liste |
| `exchanges.exchangeMarketOhlcList.localPair` | `exchange-market-ohlc-list[":marketKey"]` | `localPair` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval` (isteğe bağlı) | evet | 10 / dk | liste |
| `exchanges.exchangeMarketOhlcList.tOpen` | `exchange-market-ohlc-list[":marketKey"]` | `tOpen` | `number` | - | gerekmez | `exchangeKey`, `interval` (isteğe bağlı) | evet | 10 / dk | liste |
| `exchanges.exchangeMarketOhlcList.tClose` | `exchange-market-ohlc-list[":marketKey"]` | `tClose` | `number` | - | gerekmez | `exchangeKey`, `interval` (isteğe bağlı) | evet | 10 / dk | liste |
| `exchanges.exchangeMarketOhlcList.open` | `exchange-market-ohlc-list[":marketKey"]` | `open` | `number` | - | gerekmez | `exchangeKey`, `interval` (isteğe bağlı) | evet | 10 / dk | liste |
| `exchanges.exchangeMarketOhlcList.high` | `exchange-market-ohlc-list[":marketKey"]` | `high` | `number` | - | gerekmez | `exchangeKey`, `interval` (isteğe bağlı) | evet | 10 / dk | liste |
| `exchanges.exchangeMarketOhlcList.low` | `exchange-market-ohlc-list[":marketKey"]` | `low` | `number` | - | gerekmez | `exchangeKey`, `interval` (isteğe bağlı) | evet | 10 / dk | liste |
| `exchanges.exchangeMarketOhlcList.close` | `exchange-market-ohlc-list[":marketKey"]` | `close` | `number` | - | gerekmez | `exchangeKey`, `interval` (isteğe bağlı) | evet | 10 / dk | liste |
| `exchanges.exchangeMarketOhlcList.volume` | `exchange-market-ohlc-list[":marketKey"]` | `volume` | `number` | - | gerekmez | `exchangeKey`, `interval` (isteğe bağlı) | evet | 10 / dk | liste |
| `exchanges.exchangeMarketLimit.marketKey` | `exchange-market-limit[":marketKey"]` | `marketKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeMarketLimit.localPair` | `exchange-market-limit[":marketKey"]` | `localPair` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeMarketLimit.priceMin` | `exchange-market-limit[":marketKey"]` | `priceMin` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeMarketLimit.priceMax` | `exchange-market-limit[":marketKey"]` | `priceMax` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeMarketLimit.priceTick` | `exchange-market-limit[":marketKey"]` | `priceTick` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeMarketLimit.quantityMin` | `exchange-market-limit[":marketKey"]` | `quantityMin` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeMarketLimit.quantityMax` | `exchange-market-limit[":marketKey"]` | `quantityMax` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeMarketLimit.quantityTick` | `exchange-market-limit[":marketKey"]` | `quantityTick` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeMarketLimit.totalMin` | `exchange-market-limit[":marketKey"]` | `totalMin` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeMarketLimit.totalMax` | `exchange-market-limit[":marketKey"]` | `totalMax` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeMarketLimit.feeMaker` | `exchange-market-limit[":marketKey"]` | `feeMaker` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeMarketLimit.feeTaker` | `exchange-market-limit[":marketKey"]` | `feeTaker` | `number` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeMarketLimit.feeIsTiered` | `exchange-market-limit[":marketKey"]` | `feeIsTiered` | `boolean` | - | gerekmez | `exchangeKey` | evet | 10 / dk | liste |
| `exchanges.exchangeMarketProfile.marketKey` | `exchange-market-profile[":marketKey"]` | `marketKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketProfile.localPair` | `exchange-market-profile[":marketKey"]` | `localPair` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketProfile.baseSymbol` | `exchange-market-profile[":marketKey"]` | `baseSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketProfile.quoteSymbol` | `exchange-market-profile[":marketKey"]` | `quoteSymbol` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketProfile.globalPair` | `exchange-market-profile[":marketKey"]` | `globalPair` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketProfile.isListed` | `exchange-market-profile[":marketKey"]` | `isListed` | `boolean` | - | gerekmez | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketProfile.isActive` | `exchange-market-profile[":marketKey"]` | `isActive` | `boolean` | - | gerekmez | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketProfile.openTrading` | `exchange-market-profile[":marketKey"]` | `openTrading` | `boolean` | - | gerekmez | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketProfile.openApiTrading` | `exchange-market-profile[":marketKey"]` | `openApiTrading` | `boolean` | - | gerekmez | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketProfile.limitsFetchedOn` | `exchange-market-profile[":marketKey"]` | `limitsFetchedOn` | `number` | - | gerekmez | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketProfile.tags` | `exchange-market-profile[":marketKey"]` | `tags` | `array` | `string` | count, sum, avg, min, max, at, contains | `exchangeKey` | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketOhlc.exchangeKey` | `exchange-market-ohlc[":marketKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketOhlc.marketKey` | `exchange-market-ohlc[":marketKey"]` | `marketKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketOhlc.interval` | `exchange-market-ohlc[":marketKey"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketOhlc.series` | `exchange-market-ohlc[":marketKey"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `exchangeKey`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketOhlc.summary` | `exchange-market-ohlc[":marketKey"]` | `summary` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `exchangeKey`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | evet | 30 / dk | tekil |
| `exchanges.exchangeMarketIndicators.exchangeKey` | `exchange-market-indicators[":marketKey"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.marketKey` | `exchange-market-indicators[":marketKey"]` | `marketKey` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.interval` | `exchange-market-indicators[":marketKey"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.tComputed` | `exchange-market-indicators[":marketKey"]` | `tComputed` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.changePct_val` | `exchange-market-indicators[":marketKey"]` | `changePct_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.changePct_periods` | `exchange-market-indicators[":marketKey"]` | `changePct_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.changePct_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `changePct_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.changePct9_val` | `exchange-market-indicators[":marketKey"]` | `changePct9_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.changePct9_periods` | `exchange-market-indicators[":marketKey"]` | `changePct9_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.changePct9_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `changePct9_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.changePct12_val` | `exchange-market-indicators[":marketKey"]` | `changePct12_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.changePct12_periods` | `exchange-market-indicators[":marketKey"]` | `changePct12_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.changePct12_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `changePct12_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.changePct25_val` | `exchange-market-indicators[":marketKey"]` | `changePct25_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.changePct25_periods` | `exchange-market-indicators[":marketKey"]` | `changePct25_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.changePct25_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `changePct25_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.sma20_val` | `exchange-market-indicators[":marketKey"]` | `sma20_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.sma20_periods` | `exchange-market-indicators[":marketKey"]` | `sma20_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.sma20_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `sma20_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.sma50_val` | `exchange-market-indicators[":marketKey"]` | `sma50_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.sma50_periods` | `exchange-market-indicators[":marketKey"]` | `sma50_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.sma50_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `sma50_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.sma200_val` | `exchange-market-indicators[":marketKey"]` | `sma200_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.sma200_periods` | `exchange-market-indicators[":marketKey"]` | `sma200_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.sma200_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `sma200_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.ema9_val` | `exchange-market-indicators[":marketKey"]` | `ema9_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.ema9_periods` | `exchange-market-indicators[":marketKey"]` | `ema9_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.ema9_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `ema9_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.ema21_val` | `exchange-market-indicators[":marketKey"]` | `ema21_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.ema21_periods` | `exchange-market-indicators[":marketKey"]` | `ema21_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.ema21_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `ema21_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.ema50_val` | `exchange-market-indicators[":marketKey"]` | `ema50_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.ema50_periods` | `exchange-market-indicators[":marketKey"]` | `ema50_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.ema50_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `ema50_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rsi9_val` | `exchange-market-indicators[":marketKey"]` | `rsi9_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rsi9_periods` | `exchange-market-indicators[":marketKey"]` | `rsi9_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rsi9_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rsi9_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rsi14_val` | `exchange-market-indicators[":marketKey"]` | `rsi14_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rsi14_periods` | `exchange-market-indicators[":marketKey"]` | `rsi14_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rsi14_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rsi14_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rsi21_val` | `exchange-market-indicators[":marketKey"]` | `rsi21_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rsi21_periods` | `exchange-market-indicators[":marketKey"]` | `rsi21_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rsi21_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rsi21_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.atr7_val` | `exchange-market-indicators[":marketKey"]` | `atr7_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.atr7_periods` | `exchange-market-indicators[":marketKey"]` | `atr7_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.atr7_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `atr7_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.atr14_val` | `exchange-market-indicators[":marketKey"]` | `atr14_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.atr14_periods` | `exchange-market-indicators[":marketKey"]` | `atr14_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.atr14_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `atr14_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.atr21_val` | `exchange-market-indicators[":marketKey"]` | `atr21_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.atr21_periods` | `exchange-market-indicators[":marketKey"]` | `atr21_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.atr21_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `atr21_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.bollinger1sd_val` | `exchange-market-indicators[":marketKey"]` | `bollinger1sd_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.bollinger1sd_upper` | `exchange-market-indicators[":marketKey"]` | `bollinger1sd_upper` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.bollinger1sd_lower` | `exchange-market-indicators[":marketKey"]` | `bollinger1sd_lower` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.bollinger1sd_periods` | `exchange-market-indicators[":marketKey"]` | `bollinger1sd_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.bollinger1sd_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `bollinger1sd_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.bollinger2sd_val` | `exchange-market-indicators[":marketKey"]` | `bollinger2sd_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.bollinger2sd_upper` | `exchange-market-indicators[":marketKey"]` | `bollinger2sd_upper` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.bollinger2sd_lower` | `exchange-market-indicators[":marketKey"]` | `bollinger2sd_lower` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.bollinger2sd_periods` | `exchange-market-indicators[":marketKey"]` | `bollinger2sd_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.bollinger2sd_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `bollinger2sd_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.bollinger3sd_val` | `exchange-market-indicators[":marketKey"]` | `bollinger3sd_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.bollinger3sd_upper` | `exchange-market-indicators[":marketKey"]` | `bollinger3sd_upper` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.bollinger3sd_lower` | `exchange-market-indicators[":marketKey"]` | `bollinger3sd_lower` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.bollinger3sd_periods` | `exchange-market-indicators[":marketKey"]` | `bollinger3sd_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.bollinger3sd_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `bollinger3sd_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.macd_val` | `exchange-market-indicators[":marketKey"]` | `macd_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.macd_signal` | `exchange-market-indicators[":marketKey"]` | `macd_signal` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.macd_histogram` | `exchange-market-indicators[":marketKey"]` | `macd_histogram` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.macd_periods` | `exchange-market-indicators[":marketKey"]` | `macd_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.macd_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `macd_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.macd535_val` | `exchange-market-indicators[":marketKey"]` | `macd535_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.macd535_signal` | `exchange-market-indicators[":marketKey"]` | `macd535_signal` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.macd535_histogram` | `exchange-market-indicators[":marketKey"]` | `macd535_histogram` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.macd535_periods` | `exchange-market-indicators[":marketKey"]` | `macd535_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.macd535_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `macd535_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.relativeVolume10_val` | `exchange-market-indicators[":marketKey"]` | `relativeVolume10_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.relativeVolume10_periods` | `exchange-market-indicators[":marketKey"]` | `relativeVolume10_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.relativeVolume10_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `relativeVolume10_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.relativeVolume20_val` | `exchange-market-indicators[":marketKey"]` | `relativeVolume20_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.relativeVolume20_periods` | `exchange-market-indicators[":marketKey"]` | `relativeVolume20_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.relativeVolume20_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `relativeVolume20_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.relativeVolume50_val` | `exchange-market-indicators[":marketKey"]` | `relativeVolume50_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.relativeVolume50_periods` | `exchange-market-indicators[":marketKey"]` | `relativeVolume50_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.relativeVolume50_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `relativeVolume50_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingHigh10_val` | `exchange-market-indicators[":marketKey"]` | `rollingHigh10_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingHigh10_periods` | `exchange-market-indicators[":marketKey"]` | `rollingHigh10_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingHigh10_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rollingHigh10_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingHigh20_val` | `exchange-market-indicators[":marketKey"]` | `rollingHigh20_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingHigh20_periods` | `exchange-market-indicators[":marketKey"]` | `rollingHigh20_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingHigh20_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rollingHigh20_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingHigh55_val` | `exchange-market-indicators[":marketKey"]` | `rollingHigh55_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingHigh55_periods` | `exchange-market-indicators[":marketKey"]` | `rollingHigh55_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingHigh55_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rollingHigh55_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingLow10_val` | `exchange-market-indicators[":marketKey"]` | `rollingLow10_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingLow10_periods` | `exchange-market-indicators[":marketKey"]` | `rollingLow10_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingLow10_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rollingLow10_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingLow20_val` | `exchange-market-indicators[":marketKey"]` | `rollingLow20_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingLow20_periods` | `exchange-market-indicators[":marketKey"]` | `rollingLow20_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingLow20_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rollingLow20_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingLow55_val` | `exchange-market-indicators[":marketKey"]` | `rollingLow55_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingLow55_periods` | `exchange-market-indicators[":marketKey"]` | `rollingLow55_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rollingLow55_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rollingLow55_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.vwap_val` | `exchange-market-indicators[":marketKey"]` | `vwap_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.vwap_periods` | `exchange-market-indicators[":marketKey"]` | `vwap_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rankPct20_val` | `exchange-market-indicators[":marketKey"]` | `rankPct20_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rankPct20_periods` | `exchange-market-indicators[":marketKey"]` | `rankPct20_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rankPct20_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rankPct20_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rankPct50_val` | `exchange-market-indicators[":marketKey"]` | `rankPct50_val` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rankPct50_periods` | `exchange-market-indicators[":marketKey"]` | `rankPct50_periods` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |
| `exchanges.exchangeMarketIndicators.rankPct50_periodsNeeded` | `exchange-market-indicators[":marketKey"]` | `rankPct50_periodsNeeded` | `number` | - | gerekmez | `exchangeKey`, `interval`, `indicatorKey` (isteğe bağlı) | evet | 30, 60 / dk | tekil |

## Zincirler (`chains`)

Yardım yolu: `/chains/help`

| Metrik yolu | Alan grubu | Alan | Tür | Girdi türü | İndirgeme | Yazarın vereceği | Borsa sabitleme | Hız sınırı | Biçim |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `chains.chain.chainKey` | `chain[":chainId"]` | `chainKey` | `string` | - | equals, oneOf, length, toNumber | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.chain.name` | `chain[":chainId"]` | `name` | `string` | - | equals, oneOf, length, toNumber | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.chain.nativeToken` | `chain[":chainId"]` | `nativeToken` | `string` | - | equals, oneOf, length, toNumber | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.chain.icon` | `chain[":chainId"]` | `icon` | `string` | - | equals, oneOf, length, toNumber | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.chain.tvl` | `chain[":chainId"]` | `tvl` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.chain.chainId` | `chain[":chainId"]` | `chainId` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.chain.vmType` | `chain[":chainId"]` | `vmType` | `string` | - | equals, oneOf, length, toNumber | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.chain.nrOfAssets` | `chain[":chainId"]` | `nrOfAssets` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.chain.nrOfMarkets` | `chain[":chainId"]` | `nrOfMarkets` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.chain.nrOfExchanges` | `chain[":chainId"]` | `nrOfExchanges` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.chain.nrOfBridges` | `chain[":chainId"]` | `nrOfBridges` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.chain.nrOfWallets` | `chain[":chainId"]` | `nrOfWallets` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.gas.chainId` | `gas[":chainId"]` | `chainId` | `string` | - | equals, oneOf, length, toNumber | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.gas.gasPrice` | `gas[":chainId"]` | `gasPrice` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.gas.gasPriceGwei` | `gas[":chainId"]` | `gasPriceGwei` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.gas.gasPriceWei` | `gas[":chainId"]` | `gasPriceWei` | `string` | - | equals, oneOf, length, toNumber | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.gas.baseFee` | `gas[":chainId"]` | `baseFee` | `string` | - | equals, oneOf, length, toNumber | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.gas.baseFeeGwei` | `gas[":chainId"]` | `baseFeeGwei` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.gas.priorityFee` | `gas[":chainId"]` | `priorityFee` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.gas.priorityFeeGwei` | `gas[":chainId"]` | `priorityFeeGwei` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.gas.safeGasPrice` | `gas[":chainId"]` | `safeGasPrice` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.gas.proposeGasPrice` | `gas[":chainId"]` | `proposeGasPrice` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.gas.fastGasPrice` | `gas[":chainId"]` | `fastGasPrice` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.gas.gasCostUsd` | `gas[":chainId"]` | `gasCostUsd` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.gas.gasQuoteRate` | `gas[":chainId"]` | `gasQuoteRate` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.gas.blockNumber` | `gas[":chainId"]` | `blockNumber` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.gas.timestamp` | `gas[":chainId"]` | `timestamp` | `number` | - | gerekmez | `chainId` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.token.chainId` | `token[":tokenAddress"]` | `chainId` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.token.tokenAddress` | `token[":tokenAddress"]` | `tokenAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.token.tokenSymbol` | `token[":tokenAddress"]` | `tokenSymbol` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.token.tokenName` | `token[":tokenAddress"]` | `tokenName` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.token.decimals` | `token[":tokenAddress"]` | `decimals` | `number` | - | gerekmez | `chainId`, `tokenAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.token.circulatingSupply` | `token[":tokenAddress"]` | `circulatingSupply` | `number` | - | gerekmez | `chainId`, `tokenAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.token.holderCount` | `token[":tokenAddress"]` | `holderCount` | `number` | - | gerekmez | `chainId`, `tokenAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.token.priceUsd` | `token[":tokenAddress"]` | `priceUsd` | `number` | - | gerekmez | `chainId`, `tokenAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.token.volumeUsd24h` | `token[":tokenAddress"]` | `volumeUsd24h` | `number` | - | gerekmez | `chainId`, `tokenAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.token.marketCapUsd` | `token[":tokenAddress"]` | `marketCapUsd` | `number` | - | gerekmez | `chainId`, `tokenAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.token.verified` | `token[":tokenAddress"]` | `verified` | `boolean` | - | gerekmez | `chainId`, `tokenAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.holder.holderAddress` | `holder[":holderAddress"]` | `holderAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress`, `holderAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.holder.balance` | `holder[":holderAddress"]` | `balance` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress`, `holderAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.holder.balanceFormatted` | `holder[":holderAddress"]` | `balanceFormatted` | `number` | - | gerekmez | `chainId`, `tokenAddress`, `holderAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.holder.balanceUsd` | `holder[":holderAddress"]` | `balanceUsd` | `number` | - | gerekmez | `chainId`, `tokenAddress`, `holderAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.holder.percentageOfSupply` | `holder[":holderAddress"]` | `percentageOfSupply` | `number` | - | gerekmez | `chainId`, `tokenAddress`, `holderAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.holder.rank` | `holder[":holderAddress"]` | `rank` | `number` | - | gerekmez | `chainId`, `tokenAddress`, `holderAddress` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.transfer.transactionHash` | `transfer[":txHash"]` | `transactionHash` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress`, `txHash` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.transfer.blockNumber` | `transfer[":txHash"]` | `blockNumber` | `number` | - | gerekmez | `chainId`, `tokenAddress`, `txHash` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.transfer.fromAddress` | `transfer[":txHash"]` | `fromAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress`, `txHash` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.transfer.toAddress` | `transfer[":txHash"]` | `toAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress`, `txHash` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.transfer.value` | `transfer[":txHash"]` | `value` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `tokenAddress`, `txHash` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.transfer.valueFormatted` | `transfer[":txHash"]` | `valueFormatted` | `number` | - | gerekmez | `chainId`, `tokenAddress`, `txHash` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.transfer.valueUsd` | `transfer[":txHash"]` | `valueUsd` | `number` | - | gerekmez | `chainId`, `tokenAddress`, `txHash` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.transfer.gasSpent` | `transfer[":txHash"]` | `gasSpent` | `number` | - | gerekmez | `chainId`, `tokenAddress`, `txHash` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.transfer.gasFeeUsd` | `transfer[":txHash"]` | `gasFeeUsd` | `number` | - | gerekmez | `chainId`, `tokenAddress`, `txHash` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.transfer.successful` | `transfer[":txHash"]` | `successful` | `boolean` | - | gerekmez | `chainId`, `tokenAddress`, `txHash` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.transfer.timestamp` | `transfer[":txHash"]` | `timestamp` | `number` | - | gerekmez | `chainId`, `tokenAddress`, `txHash` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `chains.walletPortfolio.walletAddress` | `walletPortfolio[":walletAddress"]` | `walletAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `walletAddress` | - | 10 / dk | tekil |
| `chains.walletPortfolio.totalBalanceUsd` | `walletPortfolio[":walletAddress"]` | `totalBalanceUsd` | `number` | - | gerekmez | `chainId`, `walletAddress` | - | 10 / dk | tekil |
| `chains.walletPortfolio.totalTokenCount` | `walletPortfolio[":walletAddress"]` | `totalTokenCount` | `number` | - | gerekmez | `chainId`, `walletAddress` | - | 10 / dk | tekil |
| `chains.walletPortfolio.tokens` | `walletPortfolio[":walletAddress"]` | `tokens` | `array` | `object` | count, sum, avg, min, max, at, contains | `chainId`, `walletAddress` | - | 10 / dk | tekil |
| `chains.walletPortfolio.tokens.tokenAddress` | `walletPortfolio[":walletAddress"].tokens[0]` | `tokenAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `walletAddress` | - | 10 / dk | tekil |
| `chains.walletPortfolio.tokens.tokenSymbol` | `walletPortfolio[":walletAddress"].tokens[0]` | `tokenSymbol` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `walletAddress` | - | 10 / dk | tekil |
| `chains.walletPortfolio.tokens.balance` | `walletPortfolio[":walletAddress"].tokens[0]` | `balance` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `walletAddress` | - | 10 / dk | tekil |
| `chains.walletPortfolio.tokens.balanceFormatted` | `walletPortfolio[":walletAddress"].tokens[0]` | `balanceFormatted` | `number` | - | gerekmez | `chainId`, `walletAddress` | - | 10 / dk | tekil |
| `chains.walletPortfolio.tokens.balanceUsd` | `walletPortfolio[":walletAddress"].tokens[0]` | `balanceUsd` | `number` | - | gerekmez | `chainId`, `walletAddress` | - | 10 / dk | tekil |
| `chains.walletPortfolio.tokens.priceUsd` | `walletPortfolio[":walletAddress"].tokens[0]` | `priceUsd` | `number` | - | gerekmez | `chainId`, `walletAddress` | - | 10 / dk | tekil |
| `chains.walletPortfolio.tokens.nativeToken` | `walletPortfolio[":walletAddress"].tokens[0]` | `nativeToken` | `boolean` | - | gerekmez | `chainId`, `walletAddress` | - | 10 / dk | tekil |
| `chains.walletPortfolio.tokens.isSpam` | `walletPortfolio[":walletAddress"].tokens[0]` | `isSpam` | `boolean` | - | gerekmez | `chainId`, `walletAddress` | - | 10 / dk | tekil |
| `chains.walletBalance.walletAddress` | `walletBalance[":walletAddress"][":tokenAddress"]` | `walletAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / dk | tekil |
| `chains.walletBalance.tokenAddress` | `walletBalance[":walletAddress"][":tokenAddress"]` | `tokenAddress` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / dk | tekil |
| `chains.walletBalance.balance` | `walletBalance[":walletAddress"][":tokenAddress"]` | `balance` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / dk | tekil |
| `chains.walletBalance.balanceFormatted` | `walletBalance[":walletAddress"][":tokenAddress"]` | `balanceFormatted` | `number` | - | gerekmez | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / dk | tekil |
| `chains.walletBalance.balanceUsd` | `walletBalance[":walletAddress"][":tokenAddress"]` | `balanceUsd` | `number` | - | gerekmez | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / dk | tekil |
| `chains.walletBalance.priceUsd` | `walletBalance[":walletAddress"][":tokenAddress"]` | `priceUsd` | `number` | - | gerekmez | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / dk | tekil |
| `chains.walletBalance.priceUsd24h` | `walletBalance[":walletAddress"][":tokenAddress"]` | `priceUsd24h` | `number` | - | gerekmez | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / dk | tekil |
| `chains.walletBalance.nativeToken` | `walletBalance[":walletAddress"][":tokenAddress"]` | `nativeToken` | `boolean` | - | gerekmez | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / dk | tekil |
| `chains.walletBalance.isSpam` | `walletBalance[":walletAddress"][":tokenAddress"]` | `isSpam` | `boolean` | - | gerekmez | `chainId`, `walletAddress`, `tokenAddress` | - | 30 / dk | tekil |
| `chains.chainProfile.chainKey` | `chain-profile[":chainId"]` | `chainKey` | `string` | - | equals, oneOf, length, toNumber | `chainId` | - | 30 / dk | tekil |
| `chains.chainProfile.name` | `chain-profile[":chainId"]` | `name` | `string` | - | equals, oneOf, length, toNumber | `chainId` | - | 30 / dk | tekil |
| `chains.chainProfile.description` | `chain-profile[":chainId"]` | `description` | `string` | - | equals, oneOf, length, toNumber | `chainId` | - | 30 / dk | tekil |
| `chains.chainProfile.urls` | `chain-profile[":chainId"]` | `urls` | `array` | `object` | count, sum, avg, min, max, at, contains | `chainId` | - | 30 / dk | tekil |
| `chains.chainProfile.tags` | `chain-profile[":chainId"]` | `tags` | `array` | `string` | count, sum, avg, min, max, at, contains | `chainId` | - | 30 / dk | tekil |
| `chains.chainProfile.ratings` | `chain-profile[":chainId"]` | `ratings` | `array` | `object` | count, sum, avg, min, max, at, contains | `chainId` | - | 30 / dk | tekil |
| `chains.chainGasOhlc.chainKey` | `chain-gas-ohlc[":chainId"]` | `chainKey` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `chains.chainGasOhlc.interval` | `chain-gas-ohlc[":chainId"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `chainId`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `chains.chainGasOhlc.series` | `chain-gas-ohlc[":chainId"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `chainId`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `chains.chainGasOhlc.summary` | `chain-gas-ohlc[":chainId"]` | `summary` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `chainId`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |

## Makro (`macro`)

Yardım yolu: `/macro/help`

| Metrik yolu | Alan grubu | Alan | Tür | Girdi türü | İndirgeme | Yazarın vereceği | Borsa sabitleme | Hız sınırı | Biçim |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `macro.macroType.key` | `macro-type[":key"]` | `key` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | liste |
| `macro.macroType.label` | `macro-type[":key"]` | `label` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | liste |
| `macro.macroType.description` | `macro-type[":key"]` | `description` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | liste |
| `macro.macroType.params` | `macro-type[":key"]` | `params` | `array` | `string` | count, sum, avg, min, max, at, contains | - | - | 30 / dk | liste |
| `macro.macroType.ohlcParams` | `macro-type[":key"]` | `ohlcParams` | `array` | `string` | count, sum, avg, min, max, at, contains | - | - | 30 / dk | liste |
| `macro.macroType.additionalFields` | `macro-type[":key"]` | `additionalFields` | `array` | `string` | count, sum, avg, min, max, at, contains | - | - | 30 / dk | liste |
| `macro.macroValue.country` | `macro-value[":country"]` | `country` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `maturity` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `macro.macroValue.value` | `macro-value[":country"]` | `value` | `number` | - | gerekmez | `macroType`, `country`, `maturity` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `macro.macroValue.date` | `macro-value[":country"]` | `date` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `maturity` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `macro.macroValue.isLatest` | `macro-value[":country"]` | `isLatest` | `boolean` | - | gerekmez | `macroType`, `country`, `maturity` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `macro.macroValue.centralBankKey` | `macro-value[":country"]` | `centralBankKey` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `maturity` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `macro.macroValue.inflationIndex` | `macro-value[":country"]` | `inflationIndex` | `number` | - | gerekmez | `macroType`, `country`, `maturity` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `macro.macroValue.currency` | `macro-value[":country"]` | `currency` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `maturity` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `macro.macroValue.scale` | `macro-value[":country"]` | `scale` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `maturity` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `macro.macroValue.maturity` | `macro-value[":country"]` | `maturity` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `maturity` (isteğe bağlı) | - | 10, 30 / dk | liste, tekil |
| `macro.macroOhlc.macroType` | `macro-ohlc[":macroType"]` | `macroType` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `macro.macroOhlc.country` | `macro-ohlc[":macroType"]` | `country` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `macro.macroOhlc.interval` | `macro-ohlc[":macroType"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `macroType`, `country`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `macro.macroOhlc.series` | `macro-ohlc[":macroType"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `macroType`, `country`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `macro.macroOhlc.summary` | `macro-ohlc[":macroType"]` | `summary` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `macroType`, `country`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `macro.macroIndexList.indexKey` | `macro-index-list[":indexKey"]` | `indexKey` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / dk | liste |
| `macro.macroIndexList.name` | `macro-index-list[":indexKey"]` | `name` | `string` | - | equals, oneOf, length, toNumber | - | - | 10 / dk | liste |
| `macro.macroIndexList.lastValue` | `macro-index-list[":indexKey"]` | `lastValue` | `number` | - | gerekmez | - | - | 10 / dk | liste |
| `macro.macroIndexList.change24h` | `macro-index-list[":indexKey"]` | `change24h` | `number` | - | gerekmez | - | - | 10 / dk | liste |
| `macro.macroIndexGet.indexKey` | `macro-index-get[":indexKey"]` | `indexKey` | `string` | - | equals, oneOf, length, toNumber | `indexKey` | - | 30 / dk | tekil |
| `macro.macroIndexGet.name` | `macro-index-get[":indexKey"]` | `name` | `string` | - | equals, oneOf, length, toNumber | `indexKey` | - | 30 / dk | tekil |
| `macro.macroIndexGet.description` | `macro-index-get[":indexKey"]` | `description` | `string` | - | equals, oneOf, length, toNumber | `indexKey` | - | 30 / dk | tekil |
| `macro.macroIndexGet.methodology` | `macro-index-get[":indexKey"]` | `methodology` | `string` | - | equals, oneOf, length, toNumber | `indexKey` | - | 30 / dk | tekil |
| `macro.macroIndexGet.source` | `macro-index-get[":indexKey"]` | `source` | `string` | - | equals, oneOf, length, toNumber | `indexKey` | - | 30 / dk | tekil |
| `macro.macroIndexGet.lastValue` | `macro-index-get[":indexKey"]` | `lastValue` | `number` | - | gerekmez | `indexKey` | - | 30 / dk | tekil |
| `macro.macroIndexGet.change24h` | `macro-index-get[":indexKey"]` | `change24h` | `number` | - | gerekmez | `indexKey` | - | 30 / dk | tekil |
| `macro.macroIndexGet.nrOfConstituents` | `macro-index-get[":indexKey"]` | `nrOfConstituents` | `number` | - | gerekmez | `indexKey` | - | 30 / dk | tekil |
| `macro.macroIndexGet.tComputed` | `macro-index-get[":indexKey"]` | `tComputed` | `number` | - | gerekmez | `indexKey` | - | 30 / dk | tekil |
| `macro.macroIndexOhlc.indexKey` | `macro-index-ohlc[":indexKey"]` | `indexKey` | `string` | - | equals, oneOf, length, toNumber | `indexKey`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `macro.macroIndexOhlc.interval` | `macro-index-ohlc[":indexKey"]` | `interval` | `string` | - | equals, oneOf, length, toNumber | `indexKey`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `macro.macroIndexOhlc.series` | `macro-index-ohlc[":indexKey"]` | `series` | `array` | `object` | count, sum, avg, min, max, at, contains | `indexKey`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |
| `macro.macroIndexOhlc.summary` | `macro-index-ohlc[":indexKey"]` | `summary` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `indexKey`, `interval`, `tOldest`, `tNewest` (isteğe bağlı) | - | 30 / dk | tekil |

## İşlemler (`trading`)

Yardım yolu: `/trading/help`

| Metrik yolu | Alan grubu | Alan | Tür | Girdi türü | İndirgeme | Yazarın vereceği | Borsa sabitleme | Hız sınırı | Biçim |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `trading.order.id` | `order[":orderId"]` | `id` | `string` | - | equals, oneOf, length, toNumber | `orderId` (isteğe bağlı) | - | 30, 60 / dk | liste, tekil |
| `trading.order.pair` | `order[":orderId"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | `orderId` (isteğe bağlı) | - | 30, 60 / dk | liste, tekil |
| `trading.order.side` | `order[":orderId"]` | `side` | `string` | - | equals, oneOf, length, toNumber | `orderId` (isteğe bağlı) | - | 30, 60 / dk | liste, tekil |
| `trading.order.type` | `order[":orderId"]` | `type` | `string` | - | equals, oneOf, length, toNumber | `orderId` (isteğe bağlı) | - | 30, 60 / dk | liste, tekil |
| `trading.order.status` | `order[":orderId"]` | `status` | `string` | - | equals, oneOf, length, toNumber | `orderId` (isteğe bağlı) | - | 30, 60 / dk | liste, tekil |
| `trading.order.price` | `order[":orderId"]` | `price` | `number` | - | gerekmez | `orderId` (isteğe bağlı) | - | 30, 60 / dk | liste, tekil |
| `trading.order.quantity` | `order[":orderId"]` | `quantity` | `number` | - | gerekmez | `orderId` (isteğe bağlı) | - | 30, 60 / dk | liste, tekil |
| `trading.order.filled` | `order[":orderId"]` | `filled` | `number` | - | gerekmez | `orderId` (isteğe bağlı) | - | 30, 60 / dk | liste, tekil |
| `trading.order.fee` | `order[":orderId"]` | `fee` | `number` | - | gerekmez | `orderId` (isteğe bağlı) | - | 30, 60 / dk | liste, tekil |
| `trading.order.createdOn` | `order[":orderId"]` | `createdOn` | `number` | - | gerekmez | `orderId` (isteğe bağlı) | - | 30, 60 / dk | liste, tekil |
| `trading.order.updatedOn` | `order[":orderId"]` | `updatedOn` | `number` | - | gerekmez | `orderId` (isteğe bağlı) | - | 30, 60 / dk | liste, tekil |
| `trading.order.accType` | `order[":orderId"]` | `accType` | `number` | - | gerekmez | `orderId` (isteğe bağlı) | - | 30, 60 / dk | liste, tekil |
| `trading.trade.id` | `trade[":tradeId"]` | `id` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | liste |
| `trading.trade.pair` | `trade[":tradeId"]` | `pair` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | liste |
| `trading.trade.side` | `trade[":tradeId"]` | `side` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | liste |
| `trading.trade.price` | `trade[":tradeId"]` | `price` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.trade.quantity` | `trade[":tradeId"]` | `quantity` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.trade.fee` | `trade[":tradeId"]` | `fee` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.trade.feeAsset` | `trade[":tradeId"]` | `feeAsset` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | liste |
| `trading.trade.createdOn` | `trade[":tradeId"]` | `createdOn` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.trade.accType` | `trade[":tradeId"]` | `accType` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.balance.symbol` | `balance[":symbol"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | liste |
| `trading.balance.available` | `balance[":symbol"]` | `available` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.balance.locked` | `balance[":symbol"]` | `locked` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.balance.total` | `balance[":symbol"]` | `total` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.balance.accType` | `balance[":symbol"]` | `accType` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.transaction.id` | `transaction[":transactionId"]` | `id` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | liste |
| `trading.transaction.type` | `transaction[":transactionId"]` | `type` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | liste |
| `trading.transaction.symbol` | `transaction[":transactionId"]` | `symbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | liste |
| `trading.transaction.amount` | `transaction[":transactionId"]` | `amount` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.transaction.fee` | `transaction[":transactionId"]` | `fee` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.transaction.status` | `transaction[":transactionId"]` | `status` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | liste |
| `trading.transaction.txHash` | `transaction[":transactionId"]` | `txHash` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | liste |
| `trading.transaction.createdOn` | `transaction[":transactionId"]` | `createdOn` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.transaction.accType` | `transaction[":transactionId"]` | `accType` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.position.contractSymbol` | `position[":contractSymbol"]` | `contractSymbol` | `string` | - | equals, oneOf, length, toNumber | - | - | 30 / dk | liste |
| `trading.position.side` | `position[":contractSymbol"]` | `side` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.position.quantity` | `position[":contractSymbol"]` | `quantity` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.position.entryPrice` | `position[":contractSymbol"]` | `entryPrice` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.position.markPrice` | `position[":contractSymbol"]` | `markPrice` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.position.liquidationPrice` | `position[":contractSymbol"]` | `liquidationPrice` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.position.leverage` | `position[":contractSymbol"]` | `leverage` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.position.isIsolated` | `position[":contractSymbol"]` | `isIsolated` | `boolean` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.position.marginAmount` | `position[":contractSymbol"]` | `marginAmount` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.position.unrealizedPnl` | `position[":contractSymbol"]` | `unrealizedPnl` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.position.timestampOpened` | `position[":contractSymbol"]` | `timestampOpened` | `number` | - | gerekmez | - | - | 30 / dk | liste |
| `trading.position.accType` | `position[":contractSymbol"]` | `accType` | `number` | - | gerekmez | - | - | 30 / dk | liste |

## Vault'lar (`vaults`)

Yardım yolu: `/vaults/help`

| Metrik yolu | Alan grubu | Alan | Tür | Girdi türü | İndirgeme | Yazarın vereceği | Borsa sabitleme | Hız sınırı | Biçim |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `vaults.vaultSummary.vaultId` | `vault-summary[":vaultId"]` | `vaultId` | `string` | - | equals, oneOf, length, toNumber | `vaultId` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `vaults.vaultSummary.fullName` | `vault-summary[":vaultId"]` | `fullName` | `string` | - | equals, oneOf, length, toNumber | `vaultId` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `vaults.vaultSummary.status` | `vault-summary[":vaultId"]` | `status` | `number` | - | gerekmez | `vaultId` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `vaults.vaultSummary.targetStatus` | `vault-summary[":vaultId"]` | `targetStatus` | `number` | - | gerekmez | `vaultId` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `vaults.vaultSummary.exchangeKey` | `vault-summary[":vaultId"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `vaultId` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `vaults.vaultSummary.venueType` | `vault-summary[":vaultId"]` | `venueType` | `string` | - | equals, oneOf, length, toNumber | `vaultId` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `vaults.vaultSummary.venueKey` | `vault-summary[":vaultId"]` | `venueKey` | `string` | - | equals, oneOf, length, toNumber | `vaultId` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `vaults.vaultSummary.attachedStrategyId` | `vault-summary[":vaultId"]` | `attachedStrategyId` | `string` | - | equals, oneOf, length, toNumber | `vaultId` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `vaults.vaultSummary.reportedOn` | `vault-summary[":vaultId"]` | `reportedOn` | `number` | - | gerekmez | `vaultId` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `vaults.vault.id` | `vault[":vaultId"]` | `id` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / dk | tekil |
| `vaults.vault.fullName` | `vault[":vaultId"]` | `fullName` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / dk | tekil |
| `vaults.vault.exchangeKey` | `vault[":vaultId"]` | `exchangeKey` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / dk | tekil |
| `vaults.vault.venueType` | `vault[":vaultId"]` | `venueType` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / dk | tekil |
| `vaults.vault.venueKey` | `vault[":vaultId"]` | `venueKey` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / dk | tekil |
| `vaults.vault.status` | `vault[":vaultId"]` | `status` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / dk | tekil |
| `vaults.vault.createdOn` | `vault[":vaultId"]` | `createdOn` | `number` | - | gerekmez | `vaultId` | - | 30 / dk | tekil |
| `vaults.vault.updatedOn` | `vault[":vaultId"]` | `updatedOn` | `number` | - | gerekmez | `vaultId` | - | 30 / dk | tekil |
| `vaults.vaultRuntimeProfile.vaultId` | `vault-runtime-profile[":vaultId"]` | `vaultId` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / dk | tekil |
| `vaults.vaultRuntimeProfile.profile` | `vault-runtime-profile[":vaultId"]` | `profile` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `vaultId` | - | 30 / dk | tekil |
| `vaults.vaultRuntimeProfile.hash` | `vault-runtime-profile[":vaultId"]` | `hash` | `string` | - | equals, oneOf, length, toNumber | `vaultId` | - | 30 / dk | tekil |
| `vaults.vaultRuntimeProfile.updatedOn` | `vault-runtime-profile[":vaultId"]` | `updatedOn` | `number` | - | gerekmez | `vaultId` | - | 30 / dk | tekil |

## Stratejiler (`strategies`)

Yardım yolu: `/strategies/help`

| Metrik yolu | Alan grubu | Alan | Tür | Girdi türü | İndirgeme | Yazarın vereceği | Borsa sabitleme | Hız sınırı | Biçim |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `strategies.strategySummary.strategyId` | `strategy-summary[":strategyId"]` | `strategyId` | `string` | - | equals, oneOf, length, toNumber | `strategyId` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `strategies.strategySummary.name` | `strategy-summary[":strategyId"]` | `name` | `string` | - | equals, oneOf, length, toNumber | `strategyId` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `strategies.strategySummary.status` | `strategy-summary[":strategyId"]` | `status` | `number` | - | gerekmez | `strategyId` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `strategies.strategySummary.targetStatus` | `strategy-summary[":strategyId"]` | `targetStatus` | `number` | - | gerekmez | `strategyId` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `strategies.strategySummary.reportedOn` | `strategy-summary[":strategyId"]` | `reportedOn` | `number` | - | gerekmez | `strategyId` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `strategies.strategy.id` | `strategy[":strategyId"]` | `id` | `string` | - | equals, oneOf, length, toNumber | `strategyId` | - | 30 / dk | tekil |
| `strategies.strategy.name` | `strategy[":strategyId"]` | `name` | `string` | - | equals, oneOf, length, toNumber | `strategyId` | - | 30 / dk | tekil |
| `strategies.strategy.type` | `strategy[":strategyId"]` | `type` | `string` | - | equals, oneOf, length, toNumber | `strategyId` | - | 30 / dk | tekil |
| `strategies.strategy.status` | `strategy[":strategyId"]` | `status` | `string` | - | equals, oneOf, length, toNumber | `strategyId` | - | 30 / dk | tekil |
| `strategies.strategy.createdOn` | `strategy[":strategyId"]` | `createdOn` | `number` | - | gerekmez | `strategyId` | - | 30 / dk | tekil |
| `strategies.strategy.updatedOn` | `strategy[":strategyId"]` | `updatedOn` | `number` | - | gerekmez | `strategyId` | - | 30 / dk | tekil |
| `strategies.strategyRuntimeProfile.strategyId` | `strategy-runtime-profile[":strategyId"]` | `strategyId` | `string` | - | equals, oneOf, length, toNumber | `strategyId` | - | 30 / dk | tekil |
| `strategies.strategyRuntimeProfile.profile` | `strategy-runtime-profile[":strategyId"]` | `profile` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `strategyId` | - | 30 / dk | tekil |
| `strategies.strategyRuntimeProfile.hash` | `strategy-runtime-profile[":strategyId"]` | `hash` | `string` | - | equals, oneOf, length, toNumber | `strategyId` | - | 30 / dk | tekil |
| `strategies.strategyRuntimeProfile.controlDetails` | `strategy-runtime-profile[":strategyId"]` | `controlDetails` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `strategyId` | - | 30 / dk | tekil |
| `strategies.strategyRuntimeProfile.tuneProfile` | `strategy-runtime-profile[":strategyId"]` | `tuneProfile` | `boolean` | - | gerekmez | `strategyId` | - | 30 / dk | tekil |
| `strategies.strategyRuntimeProfile.updatedOn` | `strategy-runtime-profile[":strategyId"]` | `updatedOn` | `number` | - | gerekmez | `strategyId` | - | 30 / dk | tekil |

## Havuzlar (`pools`)

Yardım yolu: `/pool/help`

| Metrik yolu | Alan grubu | Alan | Tür | Girdi türü | İndirgeme | Yazarın vereceği | Borsa sabitleme | Hız sınırı | Biçim |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `pools.directiveValue.raw` | `directive-value[":directiveKey"]` | `raw` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `directiveKey` (isteğe bağlı) | - | 60 / dk | liste, tekil |
| `pools.directiveValue.entries` | `directive-value[":directiveKey"]` | `entries` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `directiveKey` (isteğe bağlı) | - | 60 / dk | liste, tekil |
| `pools.directiveValue.number` | `directive-value[":directiveKey"]` | `number` | `number` | - | gerekmez | `directiveKey` (isteğe bağlı) | - | 60 / dk | liste, tekil |
| `pools.directiveValue.text` | `directive-value[":directiveKey"]` | `text` | `string` | - | equals, oneOf, length, toNumber | `directiveKey` (isteğe bağlı) | - | 60 / dk | liste, tekil |
| `pools.directiveValue.hash` | `directive-value[":directiveKey"]` | `hash` | `string` | - | equals, oneOf, length, toNumber | `directiveKey` (isteğe bağlı) | - | 60 / dk | liste, tekil |
| `pools.directiveValue.updatedOn` | `directive-value[":directiveKey"]` | `updatedOn` | `number` | - | gerekmez | `directiveKey` (isteğe bağlı) | - | 60 / dk | liste, tekil |
| `pools.directiveValue.updatedVia` | `directive-value[":directiveKey"]` | `updatedVia` | `number` | - | gerekmez | `directiveKey` (isteğe bağlı) | - | 60 / dk | liste, tekil |
| `pools.directiveDefinition.label` | `directive-definition[":directiveKey"]` | `label` | `string` | - | equals, oneOf, length, toNumber | `directiveKey` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `pools.directiveDefinition.description` | `directive-definition[":directiveKey"]` | `description` | `string` | - | equals, oneOf, length, toNumber | `directiveKey` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `pools.directiveDefinition.details` | `directive-definition[":directiveKey"]` | `details` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `directiveKey` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `pools.directiveDefinition.allowExternalWrite` | `directive-definition[":directiveKey"]` | `allowExternalWrite` | `boolean` | - | gerekmez | `directiveKey` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `pools.directiveDefinition.updatedOn` | `directive-definition[":directiveKey"]` | `updatedOn` | `number` | - | gerekmez | `directiveKey` (isteğe bağlı) | - | 30 / dk | liste, tekil |
| `pools.directiveRevision.revNr` | `directive-revision[":directiveKey"]` | `revNr` | `number` | - | gerekmez | `directiveKey` | - | 30 / dk | liste |
| `pools.directiveRevision.revKind` | `directive-revision[":directiveKey"]` | `revKind` | `number` | - | gerekmez | `directiveKey` | - | 30 / dk | liste |
| `pools.directiveRevision.raw` | `directive-revision[":directiveKey"]` | `raw` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `directiveKey` | - | 30 / dk | liste |
| `pools.directiveRevision.number` | `directive-revision[":directiveKey"]` | `number` | `number` | - | gerekmez | `directiveKey` | - | 30 / dk | liste |
| `pools.directiveRevision.entries` | `directive-revision[":directiveKey"]` | `entries` | `object` | - | önce path, sonra dönüşen türün operatörlerinden biri | `directiveKey` | - | 30 / dk | liste |
| `pools.directiveRevision.text` | `directive-revision[":directiveKey"]` | `text` | `string` | - | equals, oneOf, length, toNumber | `directiveKey` | - | 30 / dk | liste |
| `pools.directiveRevision.changedVia` | `directive-revision[":directiveKey"]` | `changedVia` | `number` | - | gerekmez | `directiveKey` | - | 30 / dk | liste |
| `pools.directiveRevision.changedBy` | `directive-revision[":directiveKey"]` | `changedBy` | `string` | - | equals, oneOf, length, toNumber | `directiveKey` | - | 30 / dk | liste |
| `pools.directiveRevision.changedOn` | `directive-revision[":directiveKey"]` | `changedOn` | `number` | - | gerekmez | `directiveKey` | - | 30 / dk | liste |
| `pools.directiveRevision.changeNote` | `directive-revision[":directiveKey"]` | `changeNote` | `string` | - | equals, oneOf, length, toNumber | `directiveKey` | - | 30 / dk | liste |
