# Momentum Scalper

En iyi alışın hemen altına ince bir alım emri merdiveni yerleştir, `hard` modda. Dinamik olarak seçilen birçok volatil varlıkta tekrarla. Çok sayıda küçük kazanç hedefle.

Bu tarif, [fonksiyonel limit emir dağılımları](../060-order-distributions.md#fonksiyonel-limit-emir-dağılımları), [dinamik varlık seçimi](../030-assets-and-budget.md#dinamik-varlıklar) ve agresif [hız sınırlandırmalarını](../140-glossary.md#hız-sınırlandırmaları) tanıtır.

## Gerekçe

Volatil, orta-cap kripto marketleri defterin tepesinin yakınında sürekli çalkantı yaşar. Bir scalper, diğer alıcılardan bir tick daha iyi (`hard` modda) birden çok ince emir yerleştirir, anlık doluşları kabul eder ve sık sıfırlanır. Hacim, işlem başına büyüklükten daha önemlidir.

## Profil

Eksiksiz profil: [`docs/examples/recipe-momentum-scalper.jsonc`](../examples/recipe-momentum-scalper.jsonc).

```jsonc
"dynamic": {
  "enabled":   true,
  "duplex":    true,
  "priceMin":  1e-6,
  "priceMax":  100,
  "volumeMin": 100000,   // USDT hacim tabanı — yalnızca likit çiftler
  "volumeMax": "+",
  "spreadMin": 0.05,     // % — en az 5 bps boşluk
  "spreadMax": 2.0,      // çılgın marketleri atla
  "maxAssets": 10        // aynı anda en fazla 10 bulunan varlık kapışır
},

"ordersLimitFunctional": {
  "ladder": {
    "mode":   "hard",
    "counts": 5,
    "side":   "buy",
    "budget": "100%",
    "limits": { "inherit": true, "innerExtra": [], "outerExtra": [], "skippable": [] },
    "variable": "x",
    "price":    { "gapFunction": "0.1 * x", "unit": "%" },
    "budgetDistribution": {
      "enabled":      true,
      "normalize":    true,
      "distFunction": "1.0 + 0.0 * x",  // eşit boyutlu - adım değişkeni hiçbir şeyi değiştirmediğinde bile yer almalıdır
      "unit": "%"
    }
  }
},

"rateLimitations": {
  "sec":  2,        // varlık başına saniyede 2 turu hedefle
  "min":  30,
  "hour": "+",
  "day":  "+"
}
```

## Ayrıntılı inceleme

**Varlık seçimi dinamiktir.** Önceden varlık isimlendirmeyiz. `dynamic.priceMin`/`priceMax` nereye bakacağımızı sınırlar; `volumeMin: 100000` likit olmayan çiftleri filtreler; `spreadMin: 0.05` en az 5 bps başlık altı gerektirir; `spreadMax: 2.0` 5 tick'in fiyatın %1'i olabileceği çılgın marketleri reddeder. `maxAssets: 10`, aynı anda en fazla on bulunan varlığın kapışmasını sağlar; böylece hareketli bir piyasa bütçeyi filtrelerden geçen her varlığa dağıtamaz.

**5 emirlik merdiven.** `ordersLimitFunctional` ile `counts: 5` ve `0.1 * x` boşluk fonksiyonu, ilk emri iç limitin %0.1 altına, sonraki her birini bir öncekinin %0.2, %0.3, %0.4 ve %0.5 altına yerleştirir, çünkü aralıklar birikir: iç limitin yaklaşık %0.1, %0.3, %0.6, %1.0 ve %1.5 altı. `budgetDistribution` etkindir ve `distFunction: "1.0 + 0.0 * x"` (sabit - adım değişkeni hiçbir şeyi değiştirmediği yerde bile ifadede yer almalıdır) kullanır, normalize edilmiştir — yani her emir varlık başına bütçenin 1/5'ini alır. (Daha düşük fiyatlarda daha büyük emirler mi istiyorsunuz? `distFunction`'ı `"x"`'e değiştirin. Tersini mi? `"1.0 / x"`.)

**`mode: "hard"` bu stratejinin ruhudur.** Hard mod, hesaplanan her fiyat seviyesinde bir sonraki en iyi diğer-alıcıdan bir tick daha iyiye yerleştirir. Agresifiz: hattı pasif beklemek yerine bir tick ile önden geçmeyi tercih ederiz.

**Agresif hız sınırları.** `sec: 2`, her varlığın kapışma döngüsünün saniyede iki kez çalışmasına izin verir. Aksiyon içindeki `orderStepPercentage: 0.05` (çok küçük yer değiştirme eşiği) ile birleştiğinde merdiven sürekli yeniden konumlanır.

> **Hız ayrıca borsa tarafından da sınırlanır.** `rateLimitations` *hedef* hızdır; ulaşılan gerçek hız (bu hedef, Vault tarafından uygulanan borsanın anahtar/IP başına istek sınırları, yerel işleme verimi) ifadesinin minimumudur. `sec`'i borsanın izin verdiğinden daha yükseğe çekmek size bir şey kazandırmaz — Vault istekleri kısar ve `errorHandling` bloğunun emmesi gereken hız sınır hataları görmeye başlarsınız.

**Tek bir durum.** Burada derin durum makinesi yok — her tur emir defteri hazırsa merdiveni yerleştir. `misc.skip` ısınmayı kapsar.

## Ayar düğmeleri

- **`counts`** — merdivenin genişliği. Daha fazla emir = daha iyi dolum kapsamı, daha fazla emir defteri gürültüsü.
- **`gapFunction`** — merdivenin şekli. `0.1 * x` düzgün aralıklı; `0.05 * x^2` yelpaze açar (tepe yakın, dip uzak).
- **`budget.default.compete`** — varlık başına toplam risk. Çok sayıda dinamik varlıkla, toplam taahhüt = `compete × eşleşen varlık`. Bunu küçük tutun.
- **Hacim tabanı** — en önemli risk düğmesi. Konsol ~10–30 eşleşen varlık gösterene kadar `volumeMin`'i yükseltin, 200 değil.

## Hata modları

- **Tüm emirler dolmadan iptal ediliyor** — yer değiştirme eşiğiniz (`orderStepPercentage`) çok sıkı veya `rateLimitations.sec` çok yüksek. `sec: 0.5` ile yavaşlatın.
- **50+ varlıkta sıkışmışsınız** — `volumeMin` çok düşük. Tabanı yükseltin; konsolun filtre reddi sayıları size tam olarak kaçının filtrelendiğini söyler.
- **Borsa bizi rate-limit ediyor** — `rateLimitations.sec`'i düşürün ve muhtemelen `errorHandling.always`'i `skipAndScheduleSecs: 30` ile etkinleştirin. Bkz. [Hata Yönetimi](../110-error-handling.md).
- **Kötü varlıklara sermaye kayması** — momentum scalperlar rastgele marketlerde toz biriktirir. `actionsSimple.ordersSideCurrent.cancel_all` yapan ve `balance.held` N tur boyunca sıfırdan farklıysa bir piyasa satışı tetikleyen günlük bir süpürme durumu ekleyin.

## Sırada ne var

- [Düşüşte Al](010-buy-the-dip.md) satış yönü durum makinesi ile birleştirin: yukarı çıkarken scalp yapın, kârda çıkın.
- En volatil varlıkların (zamansal `std`'ye göre) önce taranması için bir [özel skorlama](../090-custom-scoring.md) bölümü ekleyin.
