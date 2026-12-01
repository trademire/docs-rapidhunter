# Risk Yönetimli Grid

Aralık-bağlı varlıklarda sabit fiyat seviyelerinde bir alım ve satım emir grid'i, pozisyonlar yaşlandıkça sıkılaşan bir [özel limit](../050-limits.md#özel-limitler) ile birlikte ve borsa istikrarsızlığında duraklatan bir [hata yönetimi](../110-error-handling.md) devre kesicisi.

Bu tarif, [özel limitleri](../140-glossary.md#limit), [özel emir dağılımlarını](../060-order-distributions.md#özel-limit-emir-dağılımları) ve `errorHandling` bölümünü tanıtır.

## Gerekçe

Yatay bir piyasada, mevcut fiyatın üstüne ve altına bekleyen emirler bırakarak salınımdan kâr edebilirsiniz. Numara (a) aralık kırılırsa aşırı yatırım yapmamak ve (b) borsa kesintilerini pozisyon kaybetmeden hayatta kalmaktır. Bu tarif her ikisini de halleder.

## Profil

Eksiksiz profil: [`docs/examples/recipe-risk-managed-grid.jsonc`](../examples/recipe-risk-managed-grid.jsonc).

```jsonc
"limitsCustom": {
  "ageDefendedInner": {
    "baseMetric": "tradesSideCurrent.last_durationHours",
    "baseValues":     [   0,    1,   12,   48,  168 ],
    "priceMetric":    "marketSummary.bestBid",
    "percentageOffsets":[  0,  0.5,   1,    2,    5 ],
    "side": "buy"
  }
},

"ordersLimitCustom": {
  "buyGrid": {
    "mode":   "hard",
    "counts": 4,
    "side":   "buy",
    "budget": "100%",
    "limits": { "inherit": true, "innerExtra": [], "outerExtra": [], "skippable": [] },
    "price": { "gaps": [ 0.5, 1.0, 2.0, 4.0 ], "unit": "%" },
    "budgetDistribution": {
      "enabled":   true,
      "normalize": true,
      "vals":      [ 1, 1, 2, 4 ],
      "unit":      "%"
    }
  }
},

"errorHandling": {
  "roundPauseThreshold": "20%",
  "specific": {
    "maintenance": {
      "enabled": true,
      "assets":  "all",
      "endpointOnly": true,
      "catches": ["maintenance", "unavailable"],
      "skipAndScheduleSecs": 300
    }
  },
  "always": {
    "enabled": true,
    "assets":  "all",
    "endpointOnly": true,
    "skipAndScheduleSecs": 60
  }
}
```

## Ayrıntılı inceleme

**Yaşla sıkılaşan özel iç limit.** `ageDefendedInner` bir [özel limittir](../050-limits.md#özel-limitler). `baseMetric` `tradesSideCurrent.last_durationHours`'dur — bu varlıkta son alım-satımımızdan bu yana geçen süre. Beş çapa noktası tanımlarız: 0 saatte limit en iyi alıştadır (ofset 0); 1 saat sonra %0.5 altta; 12 saat sonra %1; 48 saat sonra %2; bir hafta sonra %5. Lineer enterpolasyon arası doldurur.

Net etki: taze varlıklar agresif alış teklifleri alır; bayatlamış varlıklar giderek daha muhafazakar olur. Strateji hareketsiz varlıklarda zarif bir şekilde "pes eder".

**`ordersLimitCustom` ile açık grid.** %0.5, %1, %2 ve %4 boşluklu dört alım emri; her boşluk bir önceki emirden alındığı için birikir: iç limitin yaklaşık %0.5, %1.5, %3.5 ve %7.3 altı. Bütçe ağırlıkları `[1, 1, 2, 4]` (normalize edilmiş) varlık başına bütçenin %12.5/%12.5/%25/%50'sini verir — daha derin emirlere daha ağır, DCA ile aynı şekil ama elle ayarlanmış aralıklarla.

**Devre kesici.** `errorHandling.roundPauseThreshold: "20%"`, bir turda kapışan varlıkların %20'sinden fazlası başarısız olursa tüm stratejiyi duraklatır (borsa çapında kesintileri hemen yakalar). `specific.maintenance` hata mesajlarında "maintenance" veya "unavailable" sözcüğünü yakalar ve yeniden denemeleri 5 dakika sonraya zamanlar. `always` diğer her şeyi yakalar ve 1 dakika sonraya yeniden dener. Strateji, operatör müdahalesi olmadan aksaklıkları atlatır.

**Etiket yönlendirmeli varlık listesi.** DCA ile aynı kalıp: bir `core` etiketi grid'lenmiş varlıkları tutar, varsayılan bütçe başka yerde 0'dır.

**Varlık başına zarar durdurma.** Her varlığın bütçesi elindekini bugünkü fiyattan sayar; bu yüzden düşen bir varlık her düşüşten sonra yeniden doldurulur. Alış başlangıç durumu `guardLoss`'tur: `openGainPct` en iyi alışı varlığın ortalama alış fiyatıyla karşılaştırır ve varlık `stopBuyLossPct`'ten fazla düştüğünde alış emirleri iptal edilir. Elde hiçbir şey yokken okuma bilinmezdir ve grid `ready` ile devam eder. Böylece bir varlığın toplam maliyeti bütçe ÷ (1 − stopBuyLossPct / 100) altında kalır: %20'de 100'lük bir bütçe için 125. Varlık satılmaz, toparlanana kadar tutulur.

**Birden fazla varlık.** Grid, etiketteki her varlıkta aynı varlık başına bütçe ve aynı zarar durdurma ile çalışır. `budget.portfolio` değerini `"100%"` tutun ki her zaman varlık başına bütçe geçerli olsun: bir varlık yükseldiğinde büyüyen bir vault'un daha düşük bir payı, her varlığın bütçesini yükseltirdi. Sabit fiyat sınırları yalnızca tek varlığa uyar; birden fazla varlıkta tabanın işini zarar durdurma yapar.

## Ayar düğmeleri

- **`ageDefendedInner.baseValues` / `percentageOffsets`** — grid'in yaşla ne kadar agresif geri çekildiği. Daha dik geri çekilme = performans göstermeyen varlıklardan daha hızlı çıkış.
- **`price.gaps`** — grid aralığı. Daha sıkı = daha fazla dolum, işlem başına daha küçük kazanç.
- **`budgetDistribution.vals`** — grid'in eğimi. `[1, 1, 1, 1]` = düzgün; `[1, 1, 2, 4]` = alta ağırlıklı; `[4, 2, 1, 1]` = üste ağırlıklı (bir alım grid'inde nadiren iyi bir fikir).
- **`roundPauseThreshold`** — global devre kesicinin hassasiyeti. Daha düşük eşik = daha temkinli duraklatma.
- **`stopBuyLossPct`** — grid bir varlığı almayı bırakmadan önce varlığın ortalama alış fiyatının ne kadar altına düşebileceği. Daha düşük = düşen bir varlığa daha az para bağlanır, daha az yeniden doldurma.

## Hata modları

- **Grid daha derin emirleri asla doldurmuyor** — varlık gerçekten yeterince düşmemiş. Ya aralığı genişletin ya da kısmi yatırımı bir özellik olarak kabul edin.
- **Strateji küçük hatalarda duraklamaya devam ediyor** — `roundPauseThreshold` çok düşük veya belirli hata kategorileri yakalanmıyor. Gerçek hata dizelerini görmek için `console.level: "detailed"`'a bakın, ardından bunları `catches`'e ekleyin.
- **Bayatlamış varlıklar birikiyor** — `ageDefendedInner` bir hafta içinde en iyi alışın %5 altına geri çekilir ama hiç *satmaz*. Yüksek-süre kontrolü + `actionsSimple.ordersSideCurrent.cancel_all` kullanan bir satış yönü durumu ekleyin.
- **Özel limit değer döndürmüyor** — varlık için son alım-satım yoksa olur (yani `last_durationHours` tanımsızdır). Kapışma aksiyonunda limiti `limitsSkippable`'a ekleyin veya [alternatif metrik](../040-metrics/060-alternative-metrics.md) ile yedek alın.

## Sırada ne var

- Grid'i satış yönünde aynalayın: en iyi satışın üzerinde simetrik bir `sellGrid`; gerçekten biriktirdiğinizi satmaya yalnızca çalışmak için `balance.held` ile beslenir.
- Bir [zamansal](../140-glossary.md#zamansal-metrik) volatilite kontrolü ekleyin (24h üzerinde `std` hesaplayıcı) — volatilite çok yüksek olduğunda grid'i devre dışı bırakın çünkü grid'ler trendli marketlerde kötü performans gösterir.
- Zaten küçük pozisyona sahip olduğunuz varlıklara öncelik vermek için [özel skorlama](../090-custom-scoring.md) katmanlayın.
