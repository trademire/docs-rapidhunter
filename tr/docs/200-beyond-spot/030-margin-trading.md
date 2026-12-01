# Marjin İşlemleri

> **Ön koşul:** [Vault'lar ve Hesap Türleri](010-vaults-and-account-types.md). Marjin, `margin-cross` / `margin-isolated` hesap türlerini ve `route` niteleyicisini kullanır.

Marjin işlemi, teminata karşı borçlanarak kaldıraç ekler. Rapid Hunter'da **yönetilecek iki şey** vardır ve bunlar birbirinden bağımsızdır:

1. **Bir marjin hesabındaki emirler** — spot kapışmasıyla aynı, yalnızca bir `margin-*` hesap türüne yönlendirilmiş.
2. **Borçlanılan miktar** — stratejinin borçlanarak veya geri ödeyerek yakınsadığı, bildirimsel bir *hedef*.

## Çapraz ve izole

| | `margin-cross` | `margin-isolated` |
| --- | --- | --- |
| Teminat | Tüm çiftler arasında paylaşılan tek havuz | Çift başına, ayrılmış (ring-fenced) |
| [Kapsam](010-vaults-and-account-types.md#kapsamlar-ve-tarama-birimleri) | `asset` (örn. `BTC`) | `tradePair` (örn. `BTC/USDT`) |
| Likidasyon | Hesap geneli | Yalnızca o çifti etkiler |
| `route` gereksinimi | `accType: "margin-cross"` | `accType: "margin-isolated"` + çift |

Yeteneği vault alias'ında tanımlayın: `capMarginCross` ve/veya `capMarginIsolated`.

## Marjinde işlem

Marjin emirleri tüm spot mekanizmasını yeniden kullanır — [limitler](../050-limits.md), [emir dağılımları](../060-order-distributions.md) ve [kapışma aksiyonları](../070-actions.md). Tek değişiklik, kapışma aksiyonunu (ve dağılımlarını) bir marjin hesap türüne yönlendirmektir:

```jsonc
"actionsCompetition": {
  "marginMakeBtc": {
    "route":             { "vault": "primary", "accType": "margin-cross" },
    "budgetFactor":      1.0,
    "rateFactor":        1.0,
    "limitsInner":       ["atBestBid"],
    "limitsOuter":       ["fivePctBelow"],
    "orderStepPercentage": 0.1,
    "orderCountPerPrice":  1,
    "orderDistribution": ["passiveBid"]
  }
}
```

İzole marjin için çift `tradePair` kapsamından gelir; borçlanma hedefi onu açıkça taşır (aşağıda).

## Borçlanma hedefleri — `borrowed` bloğu

Borçlandığınız miktar, tıpkı bir pozisyon gibi yakınsadığınız bir kaynaktır. Her bir `(vault, accType, asset, isolatedTradePair)` için bir girdi tanımlayın:

```jsonc
"borrowed": {
  "usdtCrossBorrow": {
    "route":             { "vault": "primary", "accType": "margin-cross" },
    "asset":             "USDT",
    "isolatedTradePair": null,                 // çapraz için null; izole için "BTC/USDT"
    "target": {
      "amountStrategy":  "fixedNotional",       // fixedNotional | fixedQuantity | fromMetric | fromExpression
      "amountValue":     "20%",                 // burada, hesabın öz sermayesinin %20'si
      "maxAmount":       "50%"                  // kesin üst sınır; asla bunun ötesinde borçlanma
    },
    "tolerance": "2%"
  }
}
```

| Alan | Anlamı |
| --- | --- |
| `route.accType` | `margin-cross`, `margin-isolated` veya `margin-portfolio`. |
| `isolatedTradePair` | `margin-isolated` için **zorunludur** (örn. `"BTC/USDT"`); aksi halde **`null` olmalıdır**. |
| `target.amountStrategy` / `amountValue` | Ne kadar borçlanılacağı. `fixedNotional` = öz sermayenin bir değeri/yüzdesi; `fixedQuantity` = ham bir miktar; `fromMetric`/`fromExpression` = hesaplanmış (bkz. [Hesaplanmış miktarlar](#hesaplanmış-miktarlar)). |
| `target.maxAmount` | Stratejiden bağımsız, kesin bir tavan. |
| `tolerance` | Ölü bant; içinde hiçbir borçlanma/geri ödeme gönderilmez. |

### Hesaplanmış miktarlar

Bölüm II'deki her miktar bir strateji ve bir değer olarak yazılır: burada `amountStrategy` ve `amountValue`, bir pozisyonda `sizeStrategy` ve `sizeValue`, izole marjin için `marginAmountStrategy` ve `marginAmountValue`, bir likidite pozisyonunda `liquidityStrategy` ve `liquidityValue`. Stratejilerden ikisi miktarı hesaplar:

- `fromMetric` değer alanında bir metriği adlandırır: `"amountStrategy": "fromMetric", "amountValue": "wantedLoan"`.
- `fromExpression` metrikler üzerinde bir ifade alır. Onu değer alanına, `"amountStrategy": "fromExpression", "amountValue": "wantedLoan * 0.5"`, ya da onun yerine eşleşen ifade alanına (`amountExpression`, `sizeExpression`, `marginAmountExpression`, `liquidityExpression`) yazın. İkisine birden yazmak ya da boş bırakmak yüklemede reddedilir; bir ifade alanı başka herhangi bir stratejiyle de reddedilir.

> **Hesaplanmış bir miktarın varlık kapsamı dışında okuyabildikleri.** Hesaplanmış bir miktar metriklerini yürünen varlık için okur. Borçlar, pozisyonlar, zincir miktarları, DEX miktarları ile lending ve staking hedefleri varlık kapsamı dışında hesaplanır; `default` durumundan ulaşılan bir earn hedefi de öyle; orada hiçbir varlık yürünmez. Orada hesaplanmış bir miktar sabitleri, neyle ilgili olduklarına sabitlenmiş okumaları (`targetAsset`, `route.contractSymbol`, `route.earned`, `route.lent`, `route.staked`) ve `now`, `vaultPortfolio`, `gasPrice`, `chainHoldings`, `dexPool`, `lent` ve `staked` grupları ile kontrat okumaları gibi varlığa hiç bakmayan okumaları okuyabilir. Yürünen varlığa ihtiyaç duyan bir okumanın orada okuyacağı bir şey yoktur; onu sabitleyin ya da kullanmayın.

### Yakınsama — `actionsBorrow`

Bir `actionsBorrow` aksiyonu bir veya daha fazla `borrowed` girdisine başvurur ve onları yakınsar. **Yön örtüktür:** canlı < hedef ise borçlanır; canlı > hedef ise geri öder.

```jsonc
"actionsBorrow": {
  "reconcileUsdtBorrow": {
    "borrowed":   ["usdtCrossBorrow"],
    "rateFactor": 1.0
  }
}
```

Borçlanma, `default` adlı bir durumdan giren **trade-pair kapsamı** tarafından yürütülür (bkz. [Kapsam başına durum makinesi girişi](010-vaults-and-account-types.md#kapsam-başına-durum-makinesi-girişi)). İzole girdiler market başına bir tarama birimi alır; çapraz girdiler tek bir birimi paylaşır, çünkü hiçbir markete ait değildirler. `stateBegin` yalnızca varlık kapsamını ayarlar, dolayısıyla oradan bir borçlanma aksiyonuna yönlendirmek hiçbir şey yapmaz.

> **Limitler burada henüz okunmuyor.** `actionsBorrow` bir `limits` bloğu kabul eder ama onu okuyan bir şey yoktur; orada yazılan bir koruma bağlı görünür ve hiç devreye girmez. Böyle bir tanım sessizce kabul edilmek yerine yüklemede reddedilir — korumayı aşağıda gösterildiği gibi durum `check`'ine koyun. Aynısı `actionsPosition`, `actionsChain` ve `actionsDex` için de geçerlidir.

## Marjin sağlığı metrikleri ve sağlık koruması

```jsonc
"metricsSimple": {
  "marginHealth": {
    "marginLevel":   true,    // yüksek olması daha sağlıklıdır (mekâna özgü)
    "marginRatio":   true,    // ters; bazı mekânlar tarafından kullanılır
    "totalEquity":   true,
    "freeMargin":    true,
    "usedMargin":    true,
    "warningLevel":  false,
    "liquidationLevel": false
  },
  "borrowed": {
    "amount":          true,
    "interestAccrued": true,
    "currentRate":     true,   // saatlik/günlük borçlanma oranı
    "rateUpdatedAt":   false,
    "maxBorrowable":   false
  }
}
```

Borçlanmayı, marjin sağlığını doğrudan durum `check`'inden okuyarak koruyun. Okuma bir metriktir, dolayısıyla bir ifadeye aittir:

```jsonc
"states": {
  "default": {
    "check":     "marginHealth.marginLevel > 1.5",   // hesap incelince geri çekil
    "onTrue":    "reconcileUsdtBorrow",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
}
```

`unknown` okuyan bir `check` `onUnknown`'a yönlenir; dolayısıyla `marginLevel`'ı bildirmeyen bir mekân, körlemesine borçlanmak yerine stratejiyi `misc.skip` üzerinde bekletir.

> **Adlandırılmış limit yardımcıları reddedilir.** `marginHealthFloor`, `liquidationDistance`, `leverageCap`, `gasCeilingGwei`, `slippageCap` ve `chainBalanceFloor` ayrıştırılır ve denetlenir, ancak hiçbir şey onları hesaplamaz; dolayısıyla bunlardan birini tanımlayan bir profil yükleme sırasında reddedilir. Korumayı yukarıdaki gibi metrikler üzerinde bir ifade olarak yazın. Varlık dışı bir `check`'in yalnızca bazı metrik ailelerini okuyabildiğini unutmayın - bkz. [varlık dışı bir durum kontrolünün okuyabildikleri](080-metrics-and-limits-reference.md#varlık-dışı-bir-durum-checki-neyi-okuyabilir).

> **Kullanılabilirlik.** `marginHealth` sayıları, `borrowed.currentRate` ve `maxBorrowable` mekân başına doldurulur ve bazı borsalarda bugün kullanılamaz olarak okunabilir. Kesin risk limitlerini mekânınızın raporladığı alanlar üzerine kurun ve eksik bir değerin stratejiyi asla mahsur bırakmaması için sağlık tabanlı limitlerde `skippable`'ı koruyun. Bkz. [referans](080-metrics-and-limits-reference.md#yeni-metrik-grupları-metricssimple).

## Durum makinesinden sürme

Çapraz marjin borçlanması `asset` kapsamında yaşar; izole ise `tradePair`'de. Bir durumun `check`'i bir **metrik** koşuludur. Borçlanma aksiyonu zaten toleransı içinde sessiz kaldığından, check hem onu yönetme izninizi hem de risk korumanızı taşır:

```jsonc
"states": {
  "manageBorrow": {
    "check":     "marketSummary.bestBid > 0 && marginHealth.marginLevel > 1.5",
    "onTrue":    "reconcileUsdtBorrow",          // actionsBorrow girdisini doğrudan adlandır
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBegin": { "asset": { "buy": "manageBorrow", "sell": "manageBorrow" } }
```

Durum `check` ifadeleri yalnızca **metrik** okur — asla limit değil. Aksiyonun `limits` bloğu okunmadığı için marjin sağlığı koruması da kontrole aittir; yukarıdaki ifade onu oraya koyar.

## Çözümlü örnek

[`example-margin-borrow.jsonc`](../examples/example-margin-borrow.jsonc) — çapraz marjinde USDT'yi öz sermayenin %20'si hedefine doğru (en fazla %50 ile sınırlı) borçlanın; hesap inceyken borçlanmayı askıya alan bir marjin sağlığı tabanıyla.

## Nelere dikkat etmeli

- `margin-isolated` için `isolatedTradePair` **zorunludur** ve `route.accType` `margin-isolated` olmalıdır; çapraz için ise `null` olmalıdır. Bir uyumsuzluk başlangıçta reddedilir.
- `maxAmount` stratejiyi geçersiz kılan bir güvenlik sınırıdır — onu temkinli tutun.
- Borçlanma likidasyon riskini artırır. `actionsBorrow`'a yönlendiren durumu her zaman yukarıda gösterildiği gibi bir marjin sağlığı koşuluyla kapılayın; burada eskiden önerilen adlandırılmış limit yardımcıları yükleme sırasında reddedilir.

## Sonraki

- [Vadeli İşlemler ve Perpetualler](040-futures-and-perpetuals.md) — bir kaynak olarak pozisyonlar, kaldıraç ve fonlama oranları.
