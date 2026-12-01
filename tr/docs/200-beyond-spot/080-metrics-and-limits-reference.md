# Metrik ve Limit Referansı

> Bölüm II'nin eklediği her metrik grubunun ve fonksiyonel limit yardımcısının tek bir kataloğu. Her alan bölümü bunları bağlamında tanıtır; bu sayfa arama tablosudur. Spot metrik türleri ve spot `040-metrics/` sayfaları değişmemiştir.

## Yeni metrikler nasıl uyar

Sekiz mevcut metrik türü (`constant`, `simple`, `platform`, `derived`, `functional`, `temporal`, `alternative`, `final`) **yapısal olarak değişmemiştir**. Bölüm II yalnızca:

- kapalı `metricsSimple` kataloğuna yeni **gruplar** ekler (aşağıda) ve
- bir yeni **tür** ekler, açık katalog [`metricsContract`](060-contract-calls.md#kontrat-durumunu-okuma--metricscontract).

Türetilmiş, fonksiyonel, zamansal, alternatif ve final metrikler, yeni basit metrikleri tıpkı spot olanları tükettikleri gibi tüketebilir — yeni sözdizimi yok. Her alan bir **sayıya** çözülür; iki-durumlu bayraklar (`isLong`, `isInRange`, …) `0`/`1` olarak sunulur. Kategorik değerler (taraflar, modlar, protokoller) hedef biçimlerinde ve varlık bildirimlerinde yaşar, asla metriklerde değil.

Her grup, yönlendirilen vault'un sunması gereken bir yüzeye aittir: `position.leverage`, yönlendirilen alias'ın arkasındaki vault üzerinde `capFuturesUSDTM` (perpetual'ları ayrı tutan bir borsada `capPerpetualsUSDTM`) veya benzerini gerektirir. Bunu o alias'ın [`requires`](010-vaults-and-account-types.md#yetenekler--requires-geçidi) bloğunda tanımlayın ki vault yetersiz kaldığında profil başlangıçta dursun. Motor, kullandığınız metriklerden gereksinimi henüz kendisi çıkarmaz; bu yüzden eşleşen `requires` girdisi olmadan başvurulan bir grup kabul edilir ve bunun yerine daha sonra borsada başarısız olur.

## Yeni metrik grupları (`metricsSimple`)

`✓` = varsayılan olarak açık · `·` = mevcut ama varsayılan olarak kapalı. **Kullanılabilirlik**, canlı değerin bugün güvenilir olup olmadığını işaretler (bkz. [özet](#kullanılabilirlik-özeti)).

| Grup | Kapsam | Alanlar | Kullanılabilirlik | Bölüm |
| --- | --- | --- | --- | --- |
| `accountBalance` | accountType | `total`✓ `free`✓ `locked`✓ `borrowed`· `equityShare`· | güvenilir (`total`/`free`/`locked`) | [Fonlama](020-funding-and-transfers.md) |
| `marginHealth` | asset / tradePair | `marginLevel`✓ `marginRatio`✓ `totalEquity`✓ `freeMargin`✓ `usedMargin`✓ `warningLevel`· `liquidationLevel`· | mekâna-ertelenmiş | [Marjin](030-margin-trading.md) |
| `borrowed` | asset / tradePair | `amount`✓ `interestAccrued`✓ `currentRate`✓ `rateUpdatedAt`· `maxBorrowable`· | `amount` güvenilir; oranlar mekâna-ertelenmiş | [Marjin](030-margin-trading.md) |
| `position` | contract | `size`✓ `isLong`✓ `isShort`✓ `isFlat`✓ `entryPrice`✓ `markPrice`✓ `unrealisedPnl`✓ `leverage`✓ `isIsolated`✓ `marginAmount`✓ `liquidationPrice`✓ `contractSize`✓ `realisedPnl`· `adlRank`· | çekirdek alanlar güvenilir; `realisedPnl`/`adlRank` ertelenmiş | [Vadeli](040-futures-and-perpetuals.md) |
| `fundingRate` | contract | `currentRate`✓ `nextPredicted`✓ `lastPaidAmount`✓ `lastPaidTime`✓ `intervalSeconds`· | `currentRate` güvenilir; geri kalanı mekâna-ertelenmiş | [Vadeli](040-futures-and-perpetuals.md) |
| `markPrice` | contract | `value`✓ `timestamp`· | `value` güvenilir; `timestamp` **henüz yayımlanmıyor** | [Vadeli](040-futures-and-perpetuals.md) |
| `openInterest` | contract | `contracts`✓ `notionalUsd`· `longShortRatio`· | **henüz yayımlanmıyor** | [Vadeli](040-futures-and-perpetuals.md) |
| `indexPrice` | contract | `value`✓ `constituentCount`· | **henüz yayımlanmıyor** | [Vadeli](040-futures-and-perpetuals.md) |
| `chainHoldings` | holding | `amountHuman`✓ `valueInMain`✓ `amountInteger`· `lastSeenBlock`· `totalValueInMain`· | `amountHuman`/`valueInMain` güvenilir | [Blok Zinciri](050-blockchain-wallets.md) |
| `tokenPrice` | token | `spotInMain`✓ `fairValue`· | `spotInMain` olabilecek-en-iyi (oracle yaygınlaştırılıyor); `fairValue` **henüz yayımlanmıyor** | [Blok Zinciri](050-blockchain-wallets.md) |
| `gasPrice` | zincir geneli | `current`✓ `trendShort`· `blobBase`· | `current` güvenilir; `trendShort` / `blobBase` **henüz yayımlanmıyor** | [Blok Zinciri](050-blockchain-wallets.md) |
| `chainTx` | address | `lastNonceUsed`· `lastTimestamp`· | bilgilendirici | [Blok Zinciri](050-blockchain-wallets.md) |
| `dexPool` | pool | `priceTokenAPerB`✓ `priceTokenBPerA`✓ `reserveA`✓ `reserveB`✓ `currentPriceTick`✓ `totalLiquidity`✓ `feeBps`✓ `volume24h`· | fiyatlar güvenilir; `volume24h` bir indeks gerektirir | [DEX](070-dex-swaps-and-liquidity.md) |
| `dexLpPosition` | pool | `tokenAAmount`✓ `tokenBAmount`✓ `valueInMain`✓ `feesEarned`✓ `isInRange`✓ `lowerTick`· `upperTick`· | protokol başına çekim yaygınlaştırılıyor | [DEX](070-dex-swaps-and-liquidity.md) |
| `dexQuote` | pool | `expectedOut`✓ `priceImpactBps`✓ `routeHops`· | talep üzerine hesaplanır; olabilecek-en-iyi | [DEX](070-dex-swaps-and-liquidity.md) |
| `earned` | asset, ya da `route.earned` ile adlandırılan girdi | `subscribed`✓ `redeemable`✓ `ratePerYear`✓ `committedDays`✓ `maturesInSecs`✓ `canSubscribe`✓ `minimumAmount`✓ | platformun earn bakiyelerini ve ürünlerini bildirdiği gibi | [Earn](078-earn-staking-and-lending.md) |
| `earnOffers` | asset, ya da `route.earned` ile adlandırılan girdi | `bestRatePerYear`✓ `bestCommittedDays`✓ (isteğe bağlı `maxCommittedDays`) | platformun ürünlerini bildirdiği gibi | [Earn](078-earn-staking-and-lending.md) |
| `lent` | `route.lent` ile adlandırılan girdi, her kapsamda | `healthFactor`✓ `supplied`✓ `borrowed`✓ `supplyRatePerYear`✓ `borrowRatePerYear`✓ | zincirden, adres başına en fazla dakikada bir okunur | [Earn](078-earn-staking-and-lending.md#okumalar-lent-ve-staked) |
| `staked` | `route.staked` ile adlandırılan girdi, her kapsamda | `amount`✓ `pendingRequests`✓ `claimable`✓ | zincirden, adres başına en fazla dakikada bir okunur | [Earn](078-earn-staking-and-lending.md#okumalar-lent-ve-staked) |
| `outcome` | asset | `secondsToClose`✓ `isOpen`✓ `payout`✓ `impliedProbability`✓ | Polymarket, Kalshi ve Limitless'ta okunur | [Tahmin Piyasaları](075-prediction-markets.md) |

`metricsSimple` bir **kapalı katalog** olarak kalır: grup veya alan icat edemezsiniz. Rastgele zincir üstü okumalar için [`metricsContract`](060-contract-calls.md#kontrat-durumunu-okuma--metricscontract)'ı kullanın; böyle bir okuma bir durum `check`'inde, fonksiyonel bir metrikte ya da limitte, final bir metrikte veya bir `contractCall`'un `liveMetric`'i olarak anılabilir. Türetilmiş metrikler ondan önce okunur, dolayısıyla onu kullanamaz.

## Fonksiyonel limit yardımcıları

> **Henüz kullanılamıyor — birini tanımlayan bir profil reddedilir.** Aşağıdaki her yardımcının adı ve argümanlarının biçimi okunur ve denetlenir; iş orada biter: yardımcıyı hesaplayan hiçbir şey yoktur; dolayısıyla bu şekilde yazılan bir limit kabul edilir, sağlam olarak bildirilir ve bir kez bile okunmazdı. Bu korumalar bir pozisyonla onun likidasyonu arasında durduğundan, sessizce kabul edilmek yerine yükleme sırasında reddedilir. Bundan iki şey çıkar; Bölüm II bölümleri ikisini de çözümlü olarak gösterir:
>
> - Korumayı, yukarıda listelenen `metricsSimple` gruplarını kullanarak **durumun `check`'inde metrikler üzerinde bir ifade** olarak yazın.
> - `actionsBorrow`, `actionsPosition`, `actionsChain` veya `actionsDex` üzerindeki bir `limits` bloğu da aynı nedenle reddedilir: onu okuyan hiçbir şey yoktur. Spot aileleri (`actionsCompetition` ile `ordersLimit*` / `ordersMarket*` blokları) bundan etkilenmez ve limitleri [Limitler](../050-limits.md)'de belgelendiği gibi çalışır.
>
> [Limitler](../050-limits.md#fonksiyonel-limitler)'de belgelenen `limitsFunctional`'ın metin-ifadesi biçimi bundan etkilenmez ve fonksiyonel bir limit yazmanın yolu olmaya devam eder.

Bölüm II, `{ "fn": "<name>", "args": [ … ] }` olarak yazılan bu yardımcı biçimleri `limitsFunctional`'a ekler. Her birinin bir boolean (`0`/`1`) döndürmesi ve **bir aksiyonun `limits` bloğunun içinde adıyla** başvurulması amaçlanmıştır. Aşağıdaki tablo, hesaplanır hâle geldikleri zaman için her birinin amaçlanan imzasını kaydeder.

| Yardımcı | İmza | Şu durumda doğru | Bölüm |
| --- | --- | --- | --- |
| `liquidationDistance` | `(positionName, pct)` | pozisyon, likidasyon fiyatının `pct` kadarı içindeyse | [Vadeli](040-futures-and-perpetuals.md) |
| `leverageCap` | `(positionName, maxLev)` | pozisyonun kaldıracı `maxLev`'i aşarsa | [Vadeli](040-futures-and-perpetuals.md) |
| `marginHealthFloor` | `(vaultAlias, accType, floor)` | o hesaptaki marjin sağlığı `floor`'un altındaysa | [Marjin](030-margin-trading.md) |
| `gasCeilingGwei` | `(chainAlias, maxGwei)` | zincirin mevcut gas'ı `maxGwei`'i aşarsa | [Blok Zinciri](050-blockchain-wallets.md) |
| `slippageCap` | `(swapActionName, maxBps)` | adlandırılmış takasın simüle edilen fiyat etkisi `maxBps`'i aşarsa | [DEX](070-dex-swaps-and-liquidity.md) |
| `chainBalanceFloor` | `(chainVault, addressAlias, tokenAlias, floor)` | `(adres, token)` bakiyesi `floor`'un altındaysa | [Blok Zinciri](050-blockchain-wallets.md) |
| `positionDrifted` | `(positionName)` | `positions.<name>` hedefi toleransının dışındaysa | [Vadeli](040-futures-and-perpetuals.md) |
| `borrowedDrifted` | `(borrowedName)` | `borrowed.<name>` hedefi toleransının dışındaysa | [Marjin](030-margin-trading.md) |
| `holdingDrifted` | `(chainVault, addressAlias, tokenAlias)` | tutulan bakiye tanımlanan toleransının dışındaysa | [Blok Zinciri](050-blockchain-wallets.md) |
| `transferTargetUnmet` | `(transferActionName)` | `actionsTransfer.<name>` aksiyon düzeyindeki toleransının dışındaysa | [Fonlama](020-funding-and-transfers.md) |
| `contractCallTargetUnmet` | `(contractCallActionName)` | `actionsChain.contractCall.<name>` toleransının dışındaysa | [Kontrat Çağrıları](060-contract-calls.md) |

`*Drifted` / `*Unmet` yardımcılarının amacı, adlandırılmış bir hedefin kendi tolerans bandının dışında olup olmadığını bildirmektir; böylece bir aksiyon başka bir hedefin durumuna göre geri çekilebilir. Bugün tablonun geri kalanıyla birlikte onlar da reddedilir.

## Varlık dışı bir durum `check`'i neyi okuyabilir

Varlık dışı bir kapsamdaki durum `check`'i - `default`, `long`, `short` veya `flat` ile giren her şey - bir varlığa değil bir tarama birimine karşı değerlendirilir ve **her metrik ailesi orada yanıt veremez**.

| Varlık dışı bir `check`'te | Aileler |
| --- | --- |
| Yanıt verir | `metricsConstant`, `metricsSimple`, `metricsPlatform`, `metricsFunctional`, `metricsContract` ve sayısal sabitler |
| Sardığı şey yanıt verirse yanıt verir | `metricsDerived`, `metricsAlternative` |
| Kullanılamaz olarak okunur | `metricsTemporal` |

`metricsContract` zinciri okur, dolayısıyla her kapsamda yanıt verir. Türetilmiş bir metrik kapsamı sardığı basit metriğe aktarır, alternatif bir metrik de tercih ettiği okumayı ve ardından seçeneklerini aynı şekilde dener - yani ikisi de altlarındaki okuma nerede yanıt veriyorsa orada yanıt verir, vermediği yerde kullanılamaz okunur. Zamansal bir metrik pencereyi izlenen varlık başına ölçer; varlık kapsamının dışında okunacak bir pencere yoktur ve her zaman kullanılamazdır.

Yanıt veremeyen bir aile profili başarısız kılmaz; kullanılamaz olarak okunur ve bu, durumu tıpkı bir mekânın bildirmediği herhangi bir okuma gibi `onUnknown` rotasına gönderir. Korumalı her duruma bir `onUnknown` verin; böylece birim, kimsenin elinde olmayan bir sayıya göre davranmak yerine bekler.

```jsonc
// İkisi de çalışır: basit metrikler ve sabitler, birbirlerine veya sabit sayılara karşı karşılaştırılabilir
"check": "position.leverage <= 5 && marginHealth.marginLevel > 1.5"
"check": "position.leverage <= maxLeverage"     // maxLeverage, metricsConstant içinde tanımlı

// Burada daima onUnknown'a yönlenir: zamansal bir metriğin varlık kapsamı dışında penceresi yoktur
"check": "position.leverage <= leverage10Mins.avg"
```

> **Bir okumanın neyle ilgili olduğunu sabitleyin.** Varlık kapsamı dışında, bir varlık gerektiren ve hiçbirini adlandırmayan bir okuma, başka bir varlık için yanıt vermek yerine kullanılamaz okunur; varlık sabitlemesi yalnızca yürünen varlığa eklenecek bir sonek olan okuma da öyle. Böyle bir okumayı ayarlarında sabitleyin: bir pozisyon ya da fonlama oranı için `route.contractSymbol`, tek bir varlıkla ilgili bir okuma için `targetAsset`. Zincir ve havuz okumaları tersine çalışır: rotalarının dışarıda bıraktığı (vault, adres, token, havuz, likidite pozisyonu) yürünen birimden gelir, dolayısıyla holding kapsamındaki yalın bir `chainHoldings.amountHuman` yürünen holding'i okur - bkz. [Zincir metrikleri](050-blockchain-wallets.md#zincir-metrikleri) ve [DEX metrikleri](070-dex-swaps-and-liquidity.md#dex-metrikleri). Birini adlandıran bir rota yine kazanır. Bir okumanın vault'u, rotanın yanında `targetVault` olarak da yazılabilir; bu aynı sabitlemedir ve tek bir okumada iki farklı vault adlandırmak yüklemede reddedilir.

> **Yalnızca-zincir profiller.** Hiç market tanımlamayan bir profilin izlenen varlığı yoktur, dolayısıyla varlık gerektiren her okuma kullanılamaz ve durumu `onUnknown` rotasını alır. Varlığa hiç bakmayan okumalar her zamanki gibi yanıt verir: `now`, `exchange`, `vaultPortfolio`, `vaultBudget`, `vaultOrders`, `gasPrice`, `chainTx`, `chainHoldings`, `tokenPrice`, `dexPool` ve `dexLpPosition` grupları ile kontrat okumaları. Bir `contractCall` da canlı okumasını ve metrik argümanlarını yürünen birim için okur.

## Kullanılabilirlik özeti

- **Bugün güvenilir:** `accountBalance.total`/`free`/`locked`; `borrowed.amount`; `position.size`/`leverage`/`markPrice`/`liquidationPrice`/`contractSize`/`isLong`/`isShort`/`isFlat`; `fundingRate.currentRate`; `markPrice.value`; `chainHoldings.amountHuman`/`valueInMain`; `gasPrice.current`; `dexPool` fiyatları/rezervleri/`feeBps`.
- **Mekâna-ertelenmiş (şema mevcut; değer bazı mekânlarda kullanılamayabilir):** bir platformun kapanış ya da sonuç belirtmediği yerde `outcome.secondsToClose`/`payout`; `marginHealth` sayıları; `borrowed.currentRate`/`maxBorrowable`; `position.realisedPnl`/`adlRank`; `fundingRate.nextPredicted`/`lastPaidAmount`/`lastPaidTime`; `tokenPrice.spotInMain`; `dexLpPosition.*`; `dexQuote.*`; `dexPool.volume24h`.
- **Henüz yayımlanmıyor (ayrılmış):** tüm `openInterest` ve `indexPrice` grupları, ayrıca `markPrice.timestamp`, `tokenPrice.fairValue`, `gasPrice.trendShort` ve `gasPrice.blobBase` — bunlar ayrıştırılır, sonra her turda kullanılamaz okunur; dolayısıyla bunlardan birine dayanan bir `check` her zaman `onUnknown`'a yönlenir. Mantığınızı bunların üzerine kurmayın.

Kesin risk denetimlerini güvenilir alanlar üzerine kurun ve her duruma bir `onUnknown` rotası verin; böylece eksik bir değer stratejiyi asla mahsur bırakmaz.

## Hesabını adlandırması gereken okumalar

Çoğu grup tek bir yüzeye aittir: pozisyon bir vadeli işlem kavramı, borçlanma bir marjin kavramıdır; bu yüzden motor hangi hesabı okuyacağını söylenmeden bilir. **`accountBalance` istisnadır** - aynı beş alan spot, fonlama, marjin ve vadelide birlikte bulunur, dolayısıyla hangisini kastettiğini söylemeyen bir okuma yanıtlanamaz. Bu nedenle her `accountBalance` metriği rotasında bir hesap türü adlandırmalıdır:

```jsonc
"metricsSimple": {
  "accountBalance": {
    "total": { "targetAsset": "USDT", "route": { "accType": "spot" } }    // hangi cüzdanın ve hangi varlığın okunduğunu söyleyin
  }
}
```

Hesap türünü yazmazsanız metrik yüklemede bunu söyleyen bir mesajla reddedilir; sessizce spot cüzdanı okuyup kastetmediğiniz bir hesaptan sayı vermek yerine. Bu aynı zamanda `accountBalance.borrowed` gibi bir alanı dürüst kılar: spota yönlendirildiğinde doğru biçimde sıfır okur, çünkü spot cüzdan hiçbir şey borçlanmaz. Varlığı da `targetAsset` ile adlandırın: varlık kapsamında varlığı olmayan bir okuma yürünen varlığı okur, onun dışında ise, hiçbir varlık yürünmediği için, kullanılamaz okunur.

## Ayrıca bkz.

- `route`, kapsamlar ve yetenek geçidi için [Vault'lar ve Hesap Türleri](010-vaults-and-account-types.md).
- Bu yardımcıların genişlettiği spot limit dilbilgisi için [Limitler](../050-limits.md).
