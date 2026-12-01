# Tahmin Piyasaları: Eşik Ortalamaya Dönüş

Uzun vadeli bir "BTC $X üzerinde" tahmin piyasasındaki aşırı tepkileri söndürün: keskin bir olasılık düşüşünün ardından alışın altına pasif alış emirleri serin, toparlanmaya satın ve sert bir takvim son tarihinde geri çekilin; böylece sonuçlanma sizi elinizde pozisyonla yakalamasın.

Bu tarif, [Tahmin Piyasaları](../075-prediction-markets.md) bölümündeki tahmin piyasası kurulumunun üzerine kurulur (önce onu okuyun) ve [sabit metrikler](../../040-metrics/010-constant-metrics.md) aracılığıyla tarih tabanlı geri çekilmeleri ve short olmadan "short'lamayı" mümkün kılan Yes/No çift taraflı denkliğini tanıtır.

## Gerekçe

Uzun vadeli eşik piyasaları - Polymarket tarzıyla "30 Ocak'ta BTC $105.000 üzerinde" - yavaş ve iddialı araçlardır. Olasılıkları günlerce nazikçe sürüklenir, sonra bir manşet ya da keskin bir spot hareket onu bir saat içinde birkaç puan çeker. Araç bir fiyat değil bir olasılık olduğundan, bu çekişler çoğu zaman aşırı tepkidir: %4'lük bir spot düşüş, üç aylık bir eşiğin olasılığını 10 puan değiştirmez, ama ince defterler ve momentum işlemcileri sıkça tam olarak bunu basar.

Ortalamaya dönüş burada spottakinden daha kesin bir anlam taşır. Bir spot çiftin çıpası yoktur - "aşırı satım" bir hikâyedir. Bir eşik piyasasının iki çıpası vardır: olasılık [0, 1] aralığında kalmak zorundadır ve haber olmadıkça, dayanağın *eşiğe olan uzaklığı* ne kadar hızlı değişiyorsa kabaca o kadar hızlı hareket etmelidir. Basılan olasılık, spotun haklı çıkardığından çok daha hızlı aşağı boşluk yaptığında, panik seviyesinin altındaki sabırlı alışlar genellikle ödüllendirilir. İşlem şudur: keskin bir pencere düşüşü bekleyin, düşüş sonrası alışın altına pasifçe alış emri koyun (asla kovalamayın), mütevazı bir toparlanmada çıkın, tekrarlayın.

Aşağıdaki her şeyi iki uyarı biçimlendirir. Birincisi, bazen düşüşün *kendisi* haberdir - sonuçlanma riski, olasılığın 0'a yürüyüp orada kalabileceği anlamına gelir; dolayısıyla pozisyon boyutlandırması ve bir olasılık bandı önemlidir. İkincisi, bu defterler incedir: 0,42/0,46 kote eden bir piyasanın tepesine yakın yalnızca birkaç yüz dolar bulunabilir. Pasif `soft` modundaki emirler burada bir üslup tercihi değildir; hasat etmeye çalıştığınız makası ödememenin tek yoludur.

## Profil

Çalıştırılabilir: [`recipe-prediction-threshold-mean-reversion.jsonc`](../../examples/recipe-prediction-threshold-mean-reversion.jsonc). Bir Polymarket eşik piyasasını hedefler ve [sahte modda](../../140-glossary.md#sahte-mod-fake-mode) çalışır.

Platform mağazasından bir **Polymarket** vault'una ihtiyacınız vardır: Wallet Private Key (zorunlu; işlem kimlik bilgileri ondan otomatik olarak türetilir) ve isteğe bağlı olarak fonlarınızı tutan vekil cüzdan, Funder Address. Seçilecek bir hesap türü yoktur: düğüm onu Funder Address'ten çıkarır. Varlık, platformun tahmin listesinden kopyalanan **Yes sonuç token kimliğidir**; çift `<outcomeTokenId>/USDC` biçimindedir ve her Yes/No sonucunun kendi kimliği vardır. Kalshi ve Limitless karşılıkları için [Çiftler ve birimler](../075-prediction-markets.md#çiftler-ve-birimler) bölümüne bakın.

### Öne çıkanlar

Eşikler, bant ve son tarih hep sabitlerde yaşar - Rapid Hunter'ın `now.totalSecs` metriğiyle karşılaştırılabilmesi için Unix saniyesine çevirdiği bir ISO-8601 tarihi dahil:

```jsonc
"metricsConstant": {
  "dipPct": -8,             // aşırı tepki sayılan pencere düşüşü
  "reboundPct": 4,          // ortalama girişe göre çıkış kazanç hedefi
  "probFloor": 0.15,        // bu olasılığın altında işlem yok
  "probCeil": 0.85,         // bu olasılığın üstünde işlem yok
  "exitBySecs": "2026-11-30T22:30:00"        // 30 Kasım 22:30 UTC'de kalıcı olarak geri çekil - aşağıdaki nota bakın
},

"metricsSimple": {
  "now": { "totalSecs": true }
},

"metricsTemporal": {
  "probWindow": {
    "use": "marketSummary.lastPrice",
    "binSecs": 300,
    "counts": 24,           // 24 x 5 dakika = 2 saatlik bağlam
    "minimumBins": 6,
    "calculate": { "change": "change" }
  }
}
```

Giriş, alışın *altından başlayan* küçük ve pasif bir merdivendir - iç alış limitinin kendisi %1 ofset taşır, dolayısıyla ilk basamak bile makasa hiç değmez:

```jsonc
"limitsSimple": {
  "innerBuy": { "refMetric": "marketSummary.bestBid", "percentageOffset": 1, "side": "buy" },
  "outerBuy": { "refMetric": "marketSummary.bestBid", "percentageOffset": 6, "side": "buy" }
},

"ordersLimitFunctional": {
  "reversionLadder": {
    "mode":   "soft",
    "counts": 3,
    "side":   "buy",
    "budget": "100%",
    "limits": { "inherit": true, "innerExtra": [], "outerExtra": [], "skippable": [] },
    "variable": "x",
    "price":    { "gapFunction": "1.5 * x", "unit": "%" },
    "budgetDistribution": {
      "enabled":      true,
      "normalize":    true,
      "distFunction": "x",        // daha derin basamaklar daha çok bütçe alır
      "unit":         "%"
    }
  }
}
```

## Ayrıntılı inceleme

**Son tarih kapısı her iki tarafta da önce gelir.** `buyDeadline`, `now.totalSecs < exitBySecs` koşulunu denetler. Doğru olduğu sürece makine ilerler; kesim noktası geçildiğinde alış tarafı `ordersSideCurrent.cancel_all`'a yönlenir (bekleyen her alışı çeker) ve satış tarafındaki `sellDeadline` doğrudan `exitRebound` aksiyonuna yönlenir (kârlı ya da değil, deftere boşalt). Kontratlar sona erer - "bu piyasayla işimiz bitti" diyemeyen bir profil er ya da geç bir ikiliyi sonuçlanmaya kadar tutar.

> **Bu kapı ne yapar.** Bir tarih sabiti Unix saniyesine çevrilir ve `now.totalSecs` turun Unix zamanıdır; dolayısıyla yukarıdaki çift **tek seferlik** bir takvim son tarihidir: 30 Kasım 22:30 UTC geçtiğinde strateji kalıcı olarak geri çekilir, sonuçlanan bir kontratın ihtiyaç duyduğu da budur. Bunun yerine günlük bir işlem saatleri sınırı için `now.hours` ve `now.minutes` ile karşılaştırın.

**Bant sizi son oyunun dışında tutar.** `buyBand`, `bestBid >= probFloor && bestAsk <= probCeil` şartını koyar. 0,15'in altında ya da 0,85'in üstünde piyasa artık belirsizliği fiyatlamaz; sonuçlanmayı fiyatlar ve "ortalama" bir anlam ifade etmeyi bırakır. 0,12'den 0,06'ya bir düşüş, söndürülecek bir aşırı tepki değildir - sonucun gelişidir. Bant ayrıca uç fiyatlardaki tick inceliği bozulmasının en kötüsünden de kaçınır.

**Tetikleyici bir seviye değil, bir pencere düşüşüdür.** `buyDip`, `probWindow.change <= dipPct` olduğunda tetiklenir - olasılık iki saatlik pencere boyunca (göreli olarak) %8'den fazla düştü. [Düşüşte Al](../../015-recipes/010-buy-the-dip.md) tarifiyle aynı mekanizma, yeniden ayarlanmış hâli: iki saat üzerindeki beş dakikalık bin'ler, baskı başına gürültüyü yok sayarken manşet biçimli boşluğu yakalar ve `minimumBins: 6`, başlatmadan sonraki ilk yarım saati `onUnknown` içinde tutar (bu da `misc.skip`'e yönlenir, asla `misc.pause`'a değil).

**Pasif giriş, derine doğru ölçeklenmiş.** 3 basamaklı `soft` merdiven, düşüş sonrası alışın kendisi %1 altında olan bir iç limitin yaklaşık %1,5, %3 ve %4,5 altında oturur; `distFunction: "x"` bütçeyi daha derin basamaklara ağırlıklandırır. Panik merdiven boyunca sürerse ortalama giriş iyileşir; toparlanma hemen başlarsa yalnızca en küçük basamak dolmuştur ve çıkış hızlıdır. `orderStepPercentage: 0.3`, alış bir tick oynadığında merdivenin çalkalanmasını engeller.

**Çıkış sabırlıdır.** `sellRebound`, gerçek ortalama girişinize karşı tanıdık `100 * (bestBid / avgBuyPrice) - 100 >= reboundPct` testini kullanır ve `exitRebound` defterin tepesine yakın tek bir `soft` satış emri koyar. Olasılıklarda ortalamaya dönüş küçük ve sık artışlarla öder - 0,40'tan girip 0,42'den çıkmak %5'lik bir gidiş-dönüştür ki bu defterlerde döngü başına iyi bir günlük iştir.

### Yapısı gereği çift taraflı: Yes/No denkliği

Bir ikili piyasa, hiçbir açığa satış mekanizması olmadan hareketleri *her iki* yönde söndürmenin temiz bir yolunu verir. Bir piyasanın Yes ve No token'ları `price(Yes) + price(No) = 1` bağıntısını sağlar (makas hariç); dolayısıyla **p olasılığından No almak, tam olarak 1 - p'den Yes short'lamak işlemidir**. Kalshi'de bu açıktır - `KXBTCD-26JAN3017-T105000-YES/USD` ve `...-NO/USD` tek bir defterin listelenmiş iki tarafıdır ve NO üzerinde 0,38'lik bir alış emri, YES üzerinde 0,62'lik bir satış emriyle ekonomik olarak aynıdır. Polymarket ve Limitless'ta her sonuç kendi token kimliğidir; dolayısıyla `assetsSpecific` içine basitçe No token'ını yazarsınız.

Bu tarif için pratik sonuç: yukarı yönlü aşırı tepkileri söndürmek için (olasılık çok hızlı *yukarı* boşluk yaptığında) satış tarafına short'lama mantığı eklemezsiniz - aynı profili, fiyatı *aşağı* boşluk yapmış olan karşı sonuç token'ına karşı çalıştırırsınız. Tek bir zihinsel model, tek bir kod yolu, iki yön. Aynı piyasanın her iki token'ını eşzamanlı çalıştırırsanız, bunların mükemmel şekilde ters korelasyonlu olduğunu unutmayın: birleşik bütçeyi iki pozisyon değil, tek bir pozisyonmuş gibi sınırlayın.

## Ayar düğmeleri

- **`dipPct`** - aşırı tepki çıtası. 0,45'lik bir piyasada `-8` değeri, iki saatte ~3,5 puanlık bir düşüş gerektirir. Yalnızca manşet kaynaklı girişler için `-12`'ye sıkılaştırın; `-5`'in altına gevşetirseniz sıradan sürüklenmeyi satın alıyorsunuz demektir.
- **`reboundPct`** - sabır ile devir hızı arasındaki denge. Mütevazı değerler (3-5) ince defterlerin gerçekte ne kadar sıçradığıyla örtüşür; iki haneli hedefler siz beklerken düzenli olarak zarara geri çürür.
- **`probFloor` / `probCeil`** - işlem yapılmayan bant. Yalnızca derin piyasalarda [0,10, 0,90] aralığına genişletin; kuyrukların saf sonuçlanma bahsi olduğu düşük ihtimalli piyasalarda [0,25, 0,75] aralığına sıkılaştırın.
- **`exitBySecs`** - stratejinin kalıcı olarak geri çekildiği an, UTC cinsinden. Kontratın sonuçlanmasından önceye ayarlayın.
- **Merdiven biçimi** (`counts`, `gapFunction`, `distFunction`) - daha derin ve daha dik olan daha büyük panikleri atlatır ama bütçeyi bağlar; aynı ödünleşimi [Bütçe Ölçeklendirmeli DCA](../../015-recipes/030-dca-with-budget-scaling.md) tarifinde görün.

## Hata modları

- **Düşüş bilgiydi.** Olasılık aşağı boşluk yapar, merdiveniniz dolar ve piyasa hiç geri gelmez - çünkü hareket haklıydı. Bant, küçük `compete` ve son tarih hasarı sınırlar, ama hiçbir parametre bu riski ortadan kaldırmaz; paniğin ortalamaya dönüş satıcısı olmanın bedeli budur. Bir piyasa tam merdiveninizi bıçak gibi kesmeye devam ediyorsa onu söndürmeyi bırakın.
- **Sonuçlanma ve son tarih.** Sonuçlanmaya yakın zorunlu bir çıkış, piyasanın ömrünün en tek taraflı defterine satar; dolayısıyla günler öncesinden çıkmış olmak istersiniz: `exitBySecs`'i kapanıştan epey önceye ayarlayın ya da `outcome.secondsToClose` ile piyasanın kendi kapanışına bağlayın (örneğin üç gün için `outcome.secondsToClose > 259200`). Sonuçlanmadan sonra sonuç yüklü kalır ve okumaları yanıt verir (`outcome.isOpen` 0, `outcome.payout` 1 ya da 0), ama artık işlem görmez: profili yeniden yöneltene kadar atlamalar ve soğurulmuş mekân hataları bekleyin. O sırada hâlâ tutulan paylar ödedikleri değerle değerlenir; kazanan Polymarket payları talep edilene kadar her biri 1 sayılır: vault'un Claim Winnings işlemiyle, ayarlandıysa vault'un kendisi tarafından ya da Polymarket'in sitesinde. Strateji talep etmez; bkz. [Kazançları talep etmek](../075-prediction-markets.md#kazançları-talep-etmek-ve-alım-satıma-izin-vermek).
- **Platformun listesi dışında bir sonuç.** Polymarket örneklenmiş piyasalarının beş sayfasını toplu olarak listeler. `fixed.assetsSpecific` içinde adlandırılan bir sonuç token kimliğiyle ayrı okunur, dolayısıyla bunların arasında olmasa da işlem görür; Limitless varyantı ayrıca piyasanın adını `fixed.marketNames` içinde ister. Bkz. [Sonuç seçmek](../075-prediction-markets.md#sonuç-seçmek-fixedassetsspecific-ve-fixedmarketnames).
- **Tick boyutuna karşı merdiven.** Polymarket tick boyutları piyasadan piyasaya değişir (0,1 / 0,01 / 0,001 / 0,0001). Kaba tick'li bir piyasada, 0,40 fiyatta %1,5 aralıklı basamaklar *aynı* sente yuvarlanabilir - merdiven `orderCountPerPrice: 1` ile tek bir seviyeye çöker. Piyasanın tick'ini tahmin listesinden denetleyin ve hesaplanan basamak fiyatlarını sahte modda doğrulayın.
- **Minimum emir boyutları.** Polymarket'te ~5 pay minimumla, 50 USDC'lik bir merdivenin en sığ basamağı orta fiyatlarda sorunsuzdur ama `probCeil` yakınında mekân minimumunun altına düşebilir. Konsol en küçük basamakların reddedildiğini gösteriyorsa `compete`'i yükseltin ya da `counts`'u azaltın.
- **Kalshi varyantında ücretler.** Kalshi'nin taker ücreti `price * (1 - price)` ile ölçeklenir ve 0,50'de zirve yapar - eşik piyasalarının ömrünün çoğunu geçirdiği yer tam olarak orasıdır. Artık `market.feeTakerPercentage` içinde görünür ve maker'lar çoğu Kalshi piyasasında ücret ödemez. Bu tarifin `soft` emirleri defterde bekler, dolayısıyla genellikle maker'dır; defteri alan bir emir ücreti öder ve %4'lük bir toparlanma hedefi aralığın ortasına yakın ona kayda değer bir dilim kaptırabilir. Toparlanma denetimine `market.feeTakerPercentage` ekleyin ya da orada `reboundPct`'i genişletin. Polymarket'te bir taker gerçekleşmesi platformun ücretini taşırken ücret okumaları 0 kalır. Bkz. [Ücretler](../075-prediction-markets.md#ücretler).
- **İnce defter yanılsamaları.** `lastPrice`'tan hesaplanan iki saatlik bir `change`, tek başına 50 paylık bir baskı olabilir. Sahte moddaki girişler fazla tetikte görünüyorsa `binSecs`'i uzatın ya da derinlik şartı koyun: giriş denetimine bir [`depthSideCurrent`](../../040-metrics/020-simple-metrics.md) metriği ekleyin, böylece yalnızca ardında gerçek alışlar bırakmış düşüşleri söndürürsünüz.

## Sonraki adımlar

- [Saatlik Yukarı-Aşağı Momentumu](060-prediction-hourly-updown-momentum.md) tarifini bununla birlikte çalıştırın: sona eren saatliklerde momentum ve uzun vadeli eşiklerde ortalamaya dönüş, tek bir vault'u paylaşan tamamlayıcı mizaçlardır.
- Sabit token'ı, `priceMin: 0.15` / `priceMax: 0.85` ve bir hacim tabanıyla sınırlanmış [dinamik seçimle](../../030-assets-and-budget.md#dinamik-varlıklar) değiştirin ve stratejinin, niteliklere uyan listelenmiş her eşik piyasasında aşırı tepkileri söndürmesine izin verin. Dinamik seçim yalnızca platformun toplu listesindeki piyasaları görür.
- Bir `probWindow.avg` hesaplayıcısı ekleyin ve düşüş sonrası fiyatın pencere ortalamasının altında oturmasını şart koşun - ucuz bir "gerçekten ortalamanın altında mıyız?" sağlama kapısı. Bkz. [Zamansal Metrikler](../../040-metrics/050-temporal-metrics.md).
