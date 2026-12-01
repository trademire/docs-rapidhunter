# Limitler

> Örnekle öğrenmek mi? [Başlangıç Rehberi](012-getting-started.md), bir çift basit limit tanımlayan tam bir profil üzerinden yürütür.

Limitler, emir dağılımlarına iç ve dış sınırlar sağlayan yapılardır (sonraki bölümlerde tanımlanır). Bu sayede, bir emir dağılımına göre emir(ler) oluşturulduğunda, bu limitler daima dikkate alınır. İç limitler bir emrin başlangıç noktası olarak kullanılır ve ilgili yönün en iyi fiyatına yakındır; dış limitler ise emir dağılımını sonlandırmak için kullanılır ve en iyi fiyattan uzaktır (en kötü fiyata yakındır).

## İç ve dış limit anlama

Terminoloji yönler arasında simetriktir, ancak fiyat matematiği hangi tarafta olduğunuza bağlı olarak ters döner. Aynı kelimeler alış vs. satış için farklı fiyatlar anlamına gelir:

| Yön | İç limit… | Dış limit… |
| --- | --- | --- |
| **Alış** | Daha **yüksek** bir fiyat (`bestBid`'e daha yakın). | Daha **düşük** bir fiyat (`bestBid`'in daha altında). |
| **Satış** | Daha **düşük** bir fiyat (`bestAsk`'e daha yakın). | Daha **yüksek** bir fiyat (`bestAsk`'in daha üstünde). |

Emir dağılımları iç limitten *dış limite* doğru yürür. Bir [kapışma aksiyonunda](070-actions.md#kapışma-aksiyonları) birden fazla iç limit listelerseniz, strateji bunların daha **muhafazakar** olanını alır (daha muhafazakar = o yönün fiyat ekseninde daha kötü). Aynısı dış limitler için de geçerlidir, ancak ters yönde. Genel kural: limitler, ortaya çıkan aralık tüm listelenmiş limitlerin *kesişimi* olacak şekilde birleşir.

## Basit Limitler

Basit metrikler tamamen bir referans metriğe ve yüzde cinsinden bir ofsete dayanır.

```jsonc
"limitsSimple": { 
  "limit1Bids": { // Keyfi olarak "limit1Bids" isminde bir basit limit tanımla
    "refMetric": "marketSummary.bestPriceSideCurrent", // Referans nokta olarak "marketSummary.bestPriceSideCurrent" metriğini kullan
    "percentageOffset": 4, // Satışta referans metriğin değerine %4 daha ekle (alışta ise %4 daha çıkar). Sonuç değer limit noktası olarak kullanılır.
    "side": "buy"          // Bu limit yalnızca "buy" yönünde kullanılabilir. Diğer seçenekler "sell" ve "both"tur.
  },
  "limit1Asks": {
    "refMetric": "marketSummary.bestPriceSideCurrent",
    "percentageOffset": 2,
    "side": "sell"        // Bu limit "sell" yönünde kullanılabilir
  },
  "limitConditionalStay": {
    "refMetric": "tradesSideCross.last_price",
    "percentageOffset": 3,
    "side": "both"        // Bu limit "both" yönlerinde kullanılabilir
  },
  "limitRushStay": {
    "refMetric": "tradesSideCross.last_price",
    "percentageOffset": 1,
    "side": "both"
  },
  "limitRushWild": { 
    "refMetric": "rushWildLimit",
    "percentageOffset": 0,
    "side": "both"
  }
},
```

## Fonksiyonel Limitler

Fonksiyonel limitler, her tür metriği içerebilen karmaşık denklem kümeleri ile limit tanımlamaya olanak tanır.

```jsonc
"limitsFunctional": {
  "limFun1": "100 * (balance.avgBuyPrice / marketSummary.bestBid) - 100.0", // Keyfi olarak "limFun1" isminde bir fonksiyonel limit tanımla
},
```

## Özel Limitler

Özel limitler, bir doğru üzerinde belirli x/y noktaları tanımlamaya olanak tanır; kalan noktalar lineer enterpolasyonla doldurulur. Bu x/y çiftleri daha sonra fiyat metriğine `y` değerini ekleyerek/çıkararak nihai limit değerini belirlemek için kullanılır. Bu, diğer limit türlerinin stratejide istenen davranış için çok karmaşık veya yetersiz olduğu senaryolarda yararlı olabilir.

```jsonc
"limitsCustom": {
  "limitLuckyShot": { // Keyfi olarak "limitLuckyShot" isminde bir özel limit tanımla
    "baseMetric": "tradesSideCross.durationHoursByBudget", // x ekseni için "tradesSideCross.durationHoursByBudget" metriğini (temel metrik) kullan
    "baseValues": [ // x ekseninde beklenen noktaları belirt
      0,        // x = 0 (başlangıç) noktası
      2,        // x = 2
      15,       // x = 15
      60,       // x = ...
      360,      // x = ...
      3600,     // x = ...
      6000      // x = 6000
    ],
    "priceMetric": "marketSummary.bestPriceSideCurrent", // (fiyat metriği) için "marketSummary.bestPriceSideCurrent" metriğini kullan
    "percentageOffsets": [ // Fiyat metriğinin değerine eklenecek/çıkarılacak yüzde ofset cinsinden y eksenini tanımlar
     100,    // x = 0 iken y, fiyat metriği değerinden %100 daha kötü olmalı
      50,    // x = 2 iken y, fiyat metriği değerinden %50 daha kötü olmalı
      5,     // x = 15 iken y, fiyat metriği değerinden %5 daha kötü olmalı
      1,     // x = 60 iken ...
      -2,    // x = 360 iken y, fiyat metriği değerinden %2 daha iyi olmalı
      -5,    // x = 3600 iken ...
      -20    // x = 6000 iken ...
    ],
    "side": "both" // Bu limit her iki yönde kullanılabilir
  }
},
```

> **Bir limit `route` almaz.** Hiçbir yer onu okumaz; bu yüzden yazılması sessizce yok sayılmak yerine yüklemede reddedilir. Limitin okuduğu [metriği](040-metrics/README.md) ya da sonucunu kullanan [emir dağılımını](060-order-distributions.md) yönlendirin.

Yukarıdaki `limitLuckyShot` limit örneğinde, temel metrik `tradesSideCross.durationHoursByBudget`'in `1.0` saat olarak ölçüldüğünü ve fiyat metriği `marketSummary.bestPriceSideCurrent`'ın basitlik için `100.0` USDT olarak ölçüldüğünü varsayın. Temel metriğin `0-2` saat aralığına düştüğüne dikkat edin; bu nedenle ilgili yüzde ofset aralığı `100-50`'dir. Lineer enterpolasyon ile tahmin edilen ofset yüzdesi `75`'tir. Bu senaryoda, limitin nihai değeri 1) fiyat metriği değerinden `%75`'inin metrik değerinin kendisinden çıkarılmasıyla (alış yönünde) `100 - 75 = 25` USDT olarak veya 2) fiyat metriği değerine `%75` eklenmesiyle (satış yönünde) `100 + 75 = 175` USDT olarak elde edilir.
