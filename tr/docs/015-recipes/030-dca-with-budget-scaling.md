# Bütçe Ölçeklendirmeli DCA

Küçük bir "premium" varlık kümesinde, kademeli olarak daha düşük fiyatlara ve kademeli olarak **daha büyük** boyutlara sahip bir alım emri merdiveni yerleştirerek pozisyon biriktirin. Düşüş ne kadar derinse alım o kadar agresif olur.

Bu tarif, [etiketli varlıkları](../140-glossary.md#etiket), [bütçe kademesini](../008-core-concepts.md#bütçe-kademesi) (`byTags`) ve eşit olmayan `budgetDistribution`'ı tanıtır.

## Gerekçe

Dolar maliyeti ortalaması, ilk fırsatta tüm bütçenizi yatırmadığınızda en iyi şekilde çalışır. Daha düşük fiyatlı emirleri daha ağırlıklı vererek, piyasa düşmeye devam ederse verimli şekilde ortalama düşürür ve sığ bir geri çekilmede tam yatırımdan kaçınırsınız.

## Profil

Eksiksiz profil: [`docs/examples/recipe-dca-with-budget-scaling.jsonc`](../examples/recipe-dca-with-budget-scaling.jsonc).

```jsonc
"fixed": {
  "enabled": true,
  "duplex":  false,
  "assetsSpecific": ["BTC", "ETH"],
  "tags": {
    "premium": ["BTC", "ETH"]
  }
},

"budget": {
  "portfolio": "100%",
  "dust": 1,
  "default": { "compete": 0, "max": 0, "tolerance": 0, "keep": 0 },
  "byTags": {
    "premium": { "compete": 200, "max": 200, "tolerance": 0, "keep": 0 }
  }
},

"ordersLimitFunctional": {
  "dcaLadder": {
    "mode":   "soft",
    "counts": 5,
    "side":   "buy",
    "budget": "100%",
    "limits": { "inherit": true, "innerExtra": [], "outerExtra": [], "skippable": [] },
    "variable": "x",
    "price":    { "gapFunction": "x", "unit": "%" },   // %1, %2, %3, %4, %5 altı
    "budgetDistribution": {
      "enabled":      true,
      "normalize":    true,
      "distFunction": "x * x",                          // 1, 4, 9, 16, 25 → normalize edilmiş
      "unit":         "%"
    }
  }
}
```

## Ayrıntılı inceleme

**Etiketli bütçe.** `fixed.tags.premium = ["BTC", "ETH"]` iki varlığı etiketler. `budget` içinde `default`, etiketsiz varlıklar için `compete: 0` (hiçbir şey) ayarlar ve `byTags.premium` etiketli varlık başına `200` USDT ile geçersiz kılar. [Kademe](../008-core-concepts.md#bütçe-kademesi), BTC ve ETH'nin her birinin çalışmak için 200 USDT aldığı; diğer her şeyin hiçbir şey almadığı anlamına gelir.

**Artan boyutlu merdiven.** `gapFunction: "x"` ilk emri iç limitin %1 altına, sonraki her birini bir öncekinin %2, %3, %4 ve %5 altına yerleştirir, çünkü aralıklar birikir: iç limitin yaklaşık %1, %3.0, %5.9, %9.7 ve %14.2 altı. `distFunction: "x * x"` göreli ağırlıkları 1, 4, 9, 16, 25 olarak ayarlar; bunlar `normalize: true` tarafından varlık başına bütçenin yüzdelerine ölçeklenir — sırasıyla yaklaşık %1.8, %7.3, %16.4, %29.1, %45.5.

Bu ağırlıklandırma önemlidir. Fiyat %2 düşerse bütçenin 1.8 + 7.3 = %9.1'ini taahhüt edersiniz. %5 düşerse hepsini taahhüt edersiniz. Strateji %1'lik bir geri çekilmede kazara tam yatırım yapamaz.

**`mode: "soft"`.** Burada tick-by-tick agresyon yok. Sabırlıyız — bir sonraki mevcut alıcıyla aynı fiyatta otururuz.

**Satış yönü yok.** Bu, saf bir birikim profilidir. Fiyat hedeflerinin dolmasını beklerken haftalarca çalıştırırsınız. Satış yönü mantığını isterseniz, ayrı bir durum makinesi ya da aynı varlıklara yönlendirilmiş ayrı bir profil olur.

## Ayar düğmeleri

- **`compete` (etiket başına)** — premium varlık başına toplam bütçe. Küçük başlayın.
- **`gapFunction`** — merdivenin yayılımı. `x` %1/%2/%3/%4/%5 verir; `2 * x` aralığı iki katına çıkarır.
- **`distFunction`** — tarifin kalbi. `x * x` "düşük fiyatlara doğru eğim" demektir. `x` "doğrusal eğim"dir. `1.0` "düzgün DCA"dır.
- **Etiket üyeliği** — bütçe kademesine dokunmadan `premium` etiketinden varlık ekleyin veya çıkarın.

## Hata modları

- **Tepe emir dolmaya devam ediyor, alttakiler doldurmuyor** — `gapFunction`'unuz tipik volatilite için çok sıkı. `2 * x` veya `3 * x`'e genişletin.
- **Günlerce hiçbir şey dolmuyor** — `mode: "soft"` kasıtlı olarak sabırlıdır. Daha hızlı dolum isterseniz `"hard"`'a geçin veya merdiveni yaklaştırın (`gapFunction: "0.3 * x"`).
- **Çıkış olmadan tutma birikiyor** — tasarım gereği. Hazır olduğunuzda `balance.avgBuyPrice` kullanan bir satış yönü durum makinesi ekleyin (kalıp için bkz. [Düşüşte Al](010-buy-the-dip.md)).
- **Etiketsiz varlık hâlâ işlem yapıyor** — `default.compete: 0` etiketsiz varlıkların bütçe almamasını sağlar. Birinin işlem yaptığını görüyorsanız, etiketli olup olmadığını kontrol edin.

## Sırada ne var

- *İki katmanlı* DCA deneyin: çok büyük cap (BTC/ETH) için %5 boşluklu bir `core` etiketi artı daha küçük caplar için %10 boşluklu bir `satellite` etiketi.
- Uzun bir pencere (örneğin 24h) üzerinde zamansal değişim metriği kullanan bir stop-loss durumu katmanlayın. Zamansal kalıp için bkz. [Düşüşte Al](010-buy-the-dip.md).
