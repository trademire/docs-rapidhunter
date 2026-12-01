# Düşüşte Al

Basit bir ortalamaya dönüş stratejisi: takip edilen bir varlığın fiyatı hareketli pencerede X%'den fazla düşerse, bir alım emri yerleştir. Yukarı çıkarken kâr al.

Bu tarif, [Başlangıç Rehberi öğreticisinden](../012-getting-started.md) sonraki doğal adımdır. İlk kez [zamansal metrikleri](../140-glossary.md#zamansal-metrik) tanıtır.

## Gerekçe

Likit varlıklar sıklıkla keskin bir yükselişten sonra kısaca geri çekilir ve ardından tersine döner. Bu geri çekilmeleri güvenilir şekilde tespit edip mütevazı bir kârla çıkabilirsek, yön riski almadan toparlanmayı yakalarız.

## Profil

Eksiksiz profil: [`docs/examples/recipe-buy-the-dip.jsonc`](../examples/recipe-buy-the-dip.jsonc). Öne çıkanlar aşağıda.

```jsonc
"metricsConstant": {
  "dipThreshold":   -3.0,    // alım için gerekli % düşüş
  "takeProfitPct":   1.5,    // satış için ortalama alım fiyatının üstünde %
  "windowMins":      60      // düşüş için geriye bakış
},

"metricsSimple": {
  "marketSummary":  { "bestBid": true, "bestAsk": true, "lastPrice": { "approximate": true } },
  "balance":        { "avgBuyPrice": true, "converted_total": true }
},

"metricsTemporal": {
  "priceWindow": {
    "use":         "marketSummary.lastPrice",
    "binSecs":     60,
    "counts":      60,        // 60 bin × 60s = 60 dakika
    "minimumBins": 5,
    "calculate":   { "change": "change" }   // tüm pencere boyunca değişim
  }
},

"states": {
  "checkBuy": {
    "check":     "priceWindow.change <= dipThreshold",
    "onTrue":    "scoopBid",
    "onFalse":   "checkSell",
    "onUnknown": "misc.skip"
  },
  "checkSell": {
    "check":     "100 * (marketSummary.bestBid / balance.avgBuyPrice) - 100 >= takeProfitPct",
    "onTrue":    "scoopAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
}
```

## Ayrıntılı inceleme

**Düşüşü takip etme.** `priceWindow`, `marketSummary.lastPrice`'ı 60 dakikalık bir pencere üzerinde 60 birer dakikalık bin'e bölerek (`binSecs: 60`, `counts: 60`) izler. `change` hesaplayıcı, pencerenin başlangıcından şimdiye kadarki yüzde değişimi verir. Bu değişim `dipThreshold` (negatif bir sayı) altına düştüğünde, varlık alımımızı tetikleyecek kadar düşmüştür.

**İki durum, iki yol.** Her taramada `checkBuy` zamansal değişimi değerlendirir. Düşüştesek, alım [kapışma aksiyonunu](../140-glossary.md#kapışma-aksiyonu) (`scoopBid`) tetikle. Değilsek, `checkSell`'e geç; o, mevcut en iyi alışı `balance.avgBuyPrice`'ımızla (yani gerçek alım-satım geçmişimizdeki ortalama fiyatla) karşılaştırır. Yeterince yukarıdaysak, satış aksiyonunu tetikle.

**Neden zamansal değişim, en yüksek değeri depolamak yerine.** Rapid Hunter'da turlar arası kullanıcı yazılabilir durum yoktur — ancak zamansal metrikleri vardır; bunlar *turlar arası* durumdur. "Bir saat öncekinin fiyatını hatırla"yı ücretsiz alırız.

**Neden kâr alma için `balance.avgBuyPrice`.** En iyi alışı sabit bir fiyatla değil, gerçek alım temelinizle karşılaştırmak, stratejiyi farklı fiyatlardan birden çok dolumda dayanıklı kılar.

## Ayar düğmeleri

- **`dipThreshold`** — istediğiniz geri çekilme derinliği. Daha küçük büyüklük (örneğin `-1.5`) daha sık tetikler ama işlem başına ortalama kazanç daha küçüktür.
- **`takeProfitPct`** — ne kadar agresif çıkıyorsunuz. Daha düşük → daha hızlı devir, işlem başına daha küçük kazanç.
- **`windowMins`** (ve `priceWindow.counts`) — daha uzun pencereler daha yavaş ortalamaya dönen hareketleri yakalar; daha kısa pencereler gün içi gürültüye tepki verir.
- **Varlık listesi** — 2–5 yüksek likiditeli büyüklerle başlayın. Düşük kapitalizasyonlu tokenları eklemek stratejiyi kırılgan yapar (bir kötü haber döngüsü = sıkışmış pozisyon).

## Hata modları

- **Hep `misc.skip`'te** — `dipThreshold`'unuz pencere için çok agresif. Konsolu `level: "detailed"` ile izleyin ve `priceWindow.change`'in gerçekte ne okuduğunu kontrol edin.
- **Dipten alır, geç satar** — `takeProfitPct` çok yüksek veya `mode`'unuz `"hard"` (emir defterini geçmeye ısrarlı). Pasif çıkışlar için `"soft"` kullanın.
- **Alım doldurun, sonra varlık düşmeye devam ediyor** — ortalamaya dönüşün bilinen sınırlamasıdır. Bir stop-loss durumuyla hafifletin (makineye, düşüş `2 × dipThreshold`'u aştığında `actionsSimple.ordersSideCurrent.cancel_all` ve bir piyasa satış tetikleyen üçüncü bir durum ekleyin).
- **Zamansal hazır değil** — yeterli bin birikene kadar (`minimumBins`) ilk birkaç tur `onUnknown` döner. Bu beklenendir. Duraklatmayın; atlayın.

## Sırada ne var

- Likit varlıkları otomatik dahil etmek için [Dinamik Varlıklar](../030-assets-and-budget.md#dinamik-varlıklar)'ı kullanarak bir hacim filtresi ekleyin.
- `balance.held` ve zamansal süre metriği kullanarak "çok uzun süre tutulduğunda çıkışı sıkıştır" dalı ekleyin.
