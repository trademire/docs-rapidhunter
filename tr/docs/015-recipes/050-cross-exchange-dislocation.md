# Borsalar Arası Kopukluk

Göreli değer stratejisi: bağlı olduğunuz borsada fiyat **aynı varlığın diğer tüm borsalardaki fiyatının** kayda değer biçimde altındayken alın, bu fark kapandığında satın.

Bu, yalnızca yerel veriyle yazılamayacak ilk tariftir. [Platform metriklerini](../040-metrics/025-platform-metrics.md), bir [indirgemeyi](../140-glossary.md#indirgeme) ve bir borsa sabitlemesini tanıtır.

## Motivasyon

Aynı varlık her yerde aynı fiyattan işlem görmez. Likidite incelir, büyük bir emir tek bir defteri süpürür, bir çekim kuyruğu birikir ve birkaç dakikalığına bir borsa, piyasanın geri kalanının katılmadığı bir fiyat basar. Bu farklar kapanır; çünkü arbitrajcılar onları kapatır.

Bunların hiçbirini tek bir borsa bağlantısından göremezsiniz. Her yere göre %1 ucuzken bile kendi emir defteriniz gayet normal görünür; çünkü "her yere göre ucuz" borsanızın yayımladığı bir sayı değildir. Platform bunu borsalar arası birleşik değer olarak yayımlar ve stratejinin tamamı o tek sayıdır.

Bunun **ne olmadığına** dikkat edin: bu arbitraj değildir. Bir borsada alıp aynı anda başka bir borsada satmıyorsunuz ve borsalar arasında varlık taşımıyorsunuz. Ucuz borsada alır ve o borsanın piyasanın geri kalanına yeniden katılmasını beklersiniz; bu arada pozisyonu tutarsınız.

## Profil

Eksiksiz profil: [`docs/examples/recipe-cross-exchange-dislocation.jsonc`](../examples/recipe-cross-exchange-dislocation.jsonc). Öne çıkanlar aşağıda.

```jsonc
"metricsConstant": {
  "dislocationEntry":   -0.75,   // Almadan önce birleşik değerin yüzde kaç altında olmalı
  "dislocationConfirm": -0.40,   // Platformun da görmüş olması gereken, birleşik değerin altındaki yüzde
  "reversionExit":      -0.10,   // Birleşik değere bu kadar yaklaşınca fark kapanmış sayılır
  "takeProfitPct":       0.50,   // Satmak için ortalama alış fiyatının yüzde kaç üstünde olmalı
  "minExchanges":        5       // Birleşik değerin kaç borsadan kurulmuş olması gerektiği
},

"metricsPlatform": {
  "aggLast": {                                  // Borsalar arası birleşik değer: hiçbir borsa sabitlenmemiş
    "use": "markets.ticker.lastPrice"
  },
  "curLast": {                                  // Üzerinde çalıştığımız borsa için platformun kendi ölçümü
    "use": "markets.ticker.lastPrice",
    "override": { "venue": "current" }
  },
  "exchangeCount": {                            // Birleşik değere kaç borsanın girdiği
    "use": "markets.ticker.nrOfExchanges"
  },
  "tagIsBluechip": {                            // Kategori etiketleri listesi, evet/hayıra indirgenmiş
    "use": "assets.assetProfile.tags",
    "project": { "contains": "bluechip" }
  }
},

"metricsFunctional": {
  "dislocationPct": "100.0 * (marketSummary.lastPrice / aggLast) - 100.0",     // Canlı yerel fiyata karşı birleşik değer
  "venueGapPct":    "100.0 * (curLast / aggLast) - 100.0",                     // Aynı farkın platform gözüyle görünüşü
  "profitPct":      "100.0 * (marketSummary.bestBid / balance.avgBuyPrice) - 100.0"
},

"states": {
  "gateAsset": {
    "check":     "tagIsBluechip == 1 && exchangeCount >= minExchanges",
    "onTrue":    "checkDislocation",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkDislocation": {
    "check":     "dislocationPct <= dislocationEntry && venueGapPct <= dislocationConfirm",
    "onTrue":    "dislocationBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "checkReversion": {
    "check":     "dislocationPct >= reversionExit && profitPct >= takeProfitPct",
    "onTrue":    "reversionAsk",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy":  "gateAsset",
"stateBeginSell": "checkReversion"
```

## Adım adım

**Tek alan, iki metrik, iki anlam.** `aggLast` ve `curLast` ikisi de `markets.ticker.lastPrice` okur. Tek fark, `curLast`'in `venue`'yu `"current"` olarak sabitlemesi, `aggLast`'in ise hiçbir şey sabitlememesidir; bu da onu platformun izlediği tüm borsalar üzerinden birleşik değer yapar. Tarifin ardındaki bütün hüner budur: iki anlam iki ad ister, bu yüzden iki tanım olarak yazılırlar.

**Aynı farkın iki görünüşü, bilerek.** `dislocationPct`, **canlı yerel** son fiyatınızı birleşik değerle karşılaştırır. Borsa bağlantınız kadar tazedir ve işlemi tetikleyen odur. `venueGapPct` ise borsanızın **platform** tarafından okunan hâlini aynı birleşik değerle karşılaştırır. Bir programa göre tazelendiği için biraz geriden gelir ve bu gecikme işe yarar: platformun da borsanızın düşük işlem gördüğünü gördüğü, yani bunun tek bir tuhaf yerel baskı olmadığı anlamına gelir. İkisini birden istemek, tek bir kötü tick'in sizin adınıza almasını engeller. `dislocationConfirm`'ün `dislocationEntry`'den bilinçli olarak daha gevşek olmasının nedeni tam olarak budur.

**Kapsam kapısı göründüğünden daha önemlidir.** İki borsa üzerinden bir "birleşik değer" yalnızca ikinci bir görüştür ve yarısı sizin kendi borsanız olabilir. `exchangeCount >= minExchanges`, birleşik değer anlam ifade edecek kadar borsadan kurulmadıkça işlem yapmayı reddeder. Bu kapıyı atlamak, bu fikirde para kaybetmenin en yaygın yoludur.

**Bir indirgeme, listeyi kapıya çevirir.** `assets.assetProfile.tags` bir kelime listesidir ve Rapid Hunter'da hiçbir metrik liste tutamaz. `"project": { "contains": "bluechip" }` bunu tanım anında `1` ya da `0`'a indirger; böylece `tagIsBluechip == 1` diğer her kontrol gibi okunur. Kapı, stratejiyi borsalar arası fiyatı gerçekten iyi örneklenmiş varlıklarda tutar. Bkz. [Sayıya indirgeme](../040-metrics/025-platform-metrics.md#sayıya-indirgeme).

**Çıkış, girişin tersidir.** `checkReversion`, `dislocationPct` birleşik değere `reversionExit` kadar yaklaştığında - yani fark kapandığında - **ve** `profitPct` gerçek ortalama alış fiyatınıza göre `takeProfitPct`'yi geçtiğinde tetiklenir. İki koşul birden, çünkü bir fark sizin borsanız yükselerek değil, piyasanın geri kalanı size doğru düşerek de kapanabilir ve bu bir kâr değildir.

**Yön başına farklı başlangıç durumları.** `stateBeginBuy` kapıdan girer, dolayısıyla alış yolu kapsamı ve etiketleri her zaman yeniden kontrol eder. `stateBeginSell` doğrudan `checkReversion`'a girer; böylece elinizde tuttuğunuz bir varlık, bugün kapıdan geçemeyecek olsa bile her zaman elden çıkarılabilir. Kendi çıkışınızı kapıya bağlamak, kaçınmaya değer bir tuzaktır.

**Tazeleme temposu kendi başının çaresine bakar.** Burada hiçbir sayının ne sıklıkla yeniden okunacağı yazmaz ve yazmasına gerek de yoktur. `aggLast` ve `curLast` birkaç saniyelik bir döngüyle başlar; çünkü platform bu fiyatları hızlı hareket eden olarak yayımlar. Etiket listesi saatlik bir döngüyle başlar, çünkü öyle değildir. Oradan her biri yanıtı aynı gelmeye devam ettikçe uzar ve hareket ettiği anda geri sıçrar; böylece sessiz bir varlık hareketli olanın maliyetine mal olmayı bırakır. Bkz. [Tazelik ve maliyet](../040-metrics/025-platform-metrics.md#tazelik-ve-maliyet).

## Ayarlar

- **`dislocationEntry`** - ne kadar büyük bir fark istediğiniz. Daha küçük büyüklük (örneğin `-0.30`) çok daha sık tetiklenir ve bunun çoğu gerçek kopukluk değil ölçüm gürültüsü olur. Daha büyük büyüklük nadiren ve temiz işlem yapar.
- **`dislocationConfirm`** - platformun yerel okumanızla ne kadar sıkı hemfikir olması gerektiği. Katı bir iki kaynaklı kural için `dislocationEntry` ile eşit yapın ya da daha çok canlı fiyata dayanarak işlem yapmak için `0`'a doğru gevşetin.
- **`minExchanges`** - kapsam tabanı. Az listelenmiş varlıklar için yükseltin. Beş büyük varlıktan oluşan bir listede `5` rahattır.
- **`reversionExit`** / **`takeProfitPct`** - farkın kapanmasını ne kadar sabırla beklediğiniz ve yine de talep ettiğiniz kâr. `takeProfitPct`'yi düşürmek devri hızlandırır ve komisyonlara daha çok geri verir.
- **Birleşik değerin ne sıklıkla tazelendiği** - stratejinin tamamının pratikteki hız sınırı; çünkü bir farka, birleşik değerin yeniden okunmasından daha hızlı tepki veremezsiniz. Bu sizin ayarlayacağınız bir şey değildir: platformun o değer için yayımladığı tempodan başlar ve fiyatın ne sıklıkla hareket ettiği görüldükçe kendini hızlandırır ya da yavaşlatır.
- **Varlık listesi** - neredeyse her yerde listelenen likit büyükler. İnce bir token'daki kopukluk genelde token'ın ince olduğu anlamına gelir, yanlış fiyatlandığı değil.

## Hata biçimleri

- **`misc.skip`'ten hiç çıkmıyor** - büyük olasılıkla kapsam ya da etiket kapısı. `console.level: "detailed"` ile çalıştırın ve önce `exchangeCount` ile `tagIsBluechip`'i okuyun; ikisinden birinin değeri yoksa platform verisi henüz gelmemiştir ve ilk birkaç turun atlaması beklenir.
- **Tek bir varlıkta sürekli tetikleniyor** - borsanız yapısal bir nedenle piyasanın geri kalanından farklı fiyatlanıyordur (bölgesel bir prim, arka planda farklı bir kote para birimi, bir çekim dondurması). Bu, kapanan bir fark değildir. Varlığı çıkarın.
- **Alıyor, sonra fark açılıyor** - borsanızın ucuz olmasının nedeni, birleşik değere henüz ulaşmamış gerçek bir haberdi. Bu, stratejinin dürüst riskidir. Varlık başına bütçeyle sınırlayın ve `dislocationPct`, `dislocationEntry`'nin kabaca iki katının altına düştüğünde iptal edip satan bir durdurma dalı düşünün.
- **Alıyor ama hiç satmıyor** - `takeProfitPct` ve `reversionExit` aynı anda isteniyor. Farkın aşağı yönde kapanıp kapanmadığına bakın (piyasa size geldi). `takeProfitPct`'yi gevşetin ya da `tradesSideCurrent.last_durationHours` kullanarak zamana dayalı bir çıkış ekleyin.
- **Aylarca çalıştıktan sonra profil yüklenmeyi durduruyor** - adını verdiği bir alan büyük olasılıkla platform kataloğunda kaldırılmış ya da yeniden adlandırılmıştır. Platformun artık yayımlamadığı bir ad boş bırakılmak yerine reddedilir; böylece çalışıp sessizce hiç işlem yapmayan bir strateji yerine, üzerine hareket edebileceğiniz başarısız bir yayına alma elde edersiniz. Yollarınızı [Platform Metrikleri Referansı](../040-metrics/026-platform-metrics-reference.md) ile karşılaştırın ve tanımı güncelleyin.
- **Bilinmeyeni `misc.pause`'a yönlendirme isteği** - körlemesine işlem yapmaktansa yüksek sesle uyarılmayı tercih ediyorsanız alış yolu için makuldür, ama satış yolunda yapmayın: elinizde varlık varken duraklamak kendi çıkışınızı engeller.

## Sonraki adım

- `curLast` yerine adı verilen bir borsa koyun (`"override": { "venue": "binance" }`) ve borsaya karşı piyasa yerine iki borsalı bir tarama elde edin.
- `dislocationPct`'yi bir [zamansal metriğin](../040-metrics/050-temporal-metrics.md) içine sarın ve farkın birkaç bin boyunca sürmüş olmasını isteyin; bu, iki kaynaklı kuraldan daha sıkı gürültü filtreler.
- Bir makro kapı ekleyin: Bitcoin hâkimiyeti gibi piyasa geneli bir seriyi okuyun ve tüm piyasa hareket ederken kenara çekilin; çünkü geniş bir harekette her şey aynı anda kopar.
- `dislocationPct` üzerinde [özel skorlama](../090-custom-scoring.md) katmanı ekleyin; böylece turdaki en geniş fark önce fonlanır.
