# Tahmin Piyasaları: Saatlik Yukarı-Aşağı Momentumu

Saatlik bir "BTC yukarı mı aşağı mı" tahmin piyasasının son bölümünde işlem yapın: önde giden tarafa olasılığı yüksek ve hâlâ tırmanıyorken katılın, bütçeyi sıkıca sınırlayın ve kontrat kapanmadan önce yeniden nakde geçin.

Bu tarif **tahmin piyasası vault'larını** (Polymarket, Kalshi, Limitless), [`now` metrik grubu](../../040-metrics/020-simple-metrics.md) ile duvar saati kapılamasını ve her saat başı sona eren bir kontrat etrafında kurulmuş zorunlu çıkışlı bir [durum makinesini](../../140-glossary.md#durum) tanıtır.

## Gerekçe

Saatlik bir yukarı-aşağı piyasası tek bir soru sorar - "BTC bu saati açılışının üzerinde kapatacak mı?" - ve altmış dakika sonra onu sonuçlandırır. Sorunun her tarafı, 0 ile 1 arasında fiyatlanan bir **sonuç token'ı** olarak işlem görür: kazanan tarafın bir payı kote varlıktan tam olarak 1 birim öder (Limitless ve Polymarket'te USDC, Kalshi'de USD), kaybeden tarafın payı 0 öder. Fiyatın kendisi *piyasanın olasılık tahminidir*.

Bu, momentumun anlamını değiştirir. Bir spot çiftte %2'lik bir hareket, fiyatın günü nerede bitireceği hakkında pek bir şey söylemez. Saatlik bir ikilide ise olasılık, saat içinde 0 ya da 1'de bitmek zorundadır - dolayısıyla son bölümde, bir dönüş için kalan süre buharlaştıkça önde giden taraf kesinliğe doğru sürüklenmeye devam etme eğilimindedir. On beş dakika kala 0,62'den önde gideni almak, "şu an önde"nin "kapanışta önde"ye %62'den daha sık dönüştüğü üzerine bir bahistir. Var olduğunda bu avantaj küçük ve mekaniktir: geç girin (tablo netleştiğinde), olasılığın hâlâ yükseliyor olmasını şart koşun (yalnızca yüksek olmasını değil) ve sonuçlanma riskini üstlenmeyi kastetmiyorsanız asla kapanışa kadar tutmayın.

Madalyonun diğer yüzü acımasızdır ve baştan söylenmeyi hak eder: kaybeden taraf "biraz düşmez", **sıfıra** gider. Bu yüzden her giriş küçük, süre kutulu ve tereddütsüz tetiklenen bir çıkış zinciriyle desteklenmiş olmalıdır. Durum makinesinin varlık sebebi tam olarak budur.

## Profil

Çalıştırılabilir: [`recipe-prediction-hourly-updown-momentum.jsonc`](../../examples/recipe-prediction-hourly-updown-momentum.jsonc). Limitless üzerindeki saatlik bir BTC piyasasını hedefler ve [sahte modda](../../140-glossary.md#sahte-mod-fake-mode) çalışır.

### Önce gereken: bir tahmin vault'u

Tahmin piyasaları, platform mağazasında eklenen Polymarket, Kalshi ya da Limitless üzerindeki bir tahmin vault'u aracılığıyla işlem görür. [Tahmin Piyasaları](../075-prediction-markets.md) kurulumu anlatır: her sağlayıcının istediği kimlik bilgileri, sonuçların çift olarak nasıl adlandırıldığı, tick'ler ve minimumlar, bir cüzdanın ihtiyaç duyduğu onaylar, bir platformun listesi dışındaki sonuçlar ve kapanış zamanı ile sonuç okumaları. Önce onu okuyun. Burada en önemli nokta şudur: varlık, platformun tahmin listesinden kopyalanan sonuç token kimliğidir (ya da Kalshi ticker'ı). Saatlik ve günlük BTC/ETH yukarı-aşağı piyasaları Limitless'ın uzmanlık alanıdır; bu tarifin varsayılan olarak oraya yönelmesinin sebebi de budur.

### Öne çıkanlar

Varlık listesi sonuç token kimliğidir ve [portföy varlığı](../../140-glossary.md#portföy-varlığı) çiftin kote tarafıdır:

```jsonc
"portfolioAsset": "USDC",

"vaults": {
  "aliases": {
    "predict": {
      "default": true,
      "include": ["limitless"],     // ya da portfolioAsset "USD" ile ["kalshi"]
      "exclude": [],
      "matchAuto": true,
      "matchManual": false,
      "tolerancePercentage": 1.0,
      "requires": { "capPrediction": true }   // spot yetkisine sahip bir tahmin mekânı
    }
  }
},

"fixed": {
  "enabled": true,
  "duplex": true,
  "assetsSpecific": [
    // yer tutucu, gerçek bir piyasa değil - kendi piyasanızın token kimliğini buraya yapıştırın
    "70000000000000000000000000000000000000000000000000000000000000000000000001"
  ]
}
```

O 77-78 haneli sayı bir biçimlendirme kazası değildir: Polymarket ve Limitless'ta her Yes/No sonucu kendi token kimliğiyle tanımlanır ve o kimliğin *kendisi* varlık sembolüdür - daha kısa bir adı yoktur. Piyasanızın tam kimliğini yazmak yerine platformun tahmin listesinden kopyalayın. (Kalshi farklıdır: sonuçları `KXBTCD-26JAN3017-T105000-YES` gibi okunabilir ticker'lar kullanır.) Alias, [`capPrediction`](../010-vaults-and-account-types.md#yetenekler--requires-geçidi) ister; bunu yalnızca spot yetkisine sahip, bir tahmin mekânındaki vault karşılar.

Tüm karar eşikleri [sabitlerde](../../140-glossary.md#sabit-metrik) yaşar ve duvar saati de yalnızca başka bir metriktir:

```jsonc
"metricsConstant": {
  "entryProb": 0.62,        // yalnızca bu olasılıkta ya da üzerinde katıl
  "stopProb": 0.55,         // momentum başarısız oldu - çık
  "takeProfitPct": 6,       // ortalama girişe göre %6 kazançta çık
  "windowStartMin": 35,     // 35. dakikadan önce giriş yok
  "standDownMin": 54        // 54. dakikadan itibaren: alışları iptal et, temizle
},

"metricsSimple": {
  "now": { "minutes": true }    // saatin dakikası, 0..59
},

"metricsTemporal": {
  "probWindow": {
    "use": "marketSummary.lastPrice",
    "binSecs": 30,
    "counts": 10,             // 5 dakikalık sürüklenme bağlamı
    "minimumBins": 4,
    "calculate": { "change": "change" }
  }
}
```

Gerçekleşmesi gereken çıkışlar kendilerini en iyi alış fiyatından fiyatlar; böylece hiç dolmayabilecek bir satış emri bekletmek yerine orada bekleyen alışları alırlar:

```jsonc
"limitsSimple": {
  "rushSellInner": { "refMetric": "marketSummary.bestBid", "percentageOffset": 0, "side": "sell" },
  "rushSellOuter": { "refMetric": "marketSummary.bestAsk", "percentageOffset": 0, "side": "sell" }
},

"ordersLimitSimple": {
  "rushExit": {
    "mode": "direct",         // hesaplanan fiyat olduğu gibi: en iyi alış
    "limits": { "inherit": true, "innerExtra": [], "outerExtra": [], "skippable": [] },
    "price": "0%",
    "budget": "100%",
    "side": "sell"
  }
}
```

## Ayrıntılı inceleme

**Alış zinciri üç kapı derinliğindedir.** `buyWindow`, `now.minutes >= windowStartMin && now.minutes < standDownMin` koşulunu denetler - strateji yalnızca 35. ile 54. dakika arasındaki bölümde, saatlik tablo büyük ölçüde oluşmuşken ama dolmaya ve çıkmaya hâlâ zaman varken avlanır. Ardından `buyThreshold`, `marketSummary.bestBid >= entryProb` şartını koyar: yazı tura değil, net bir lider isteriz. Son olarak `buyDrift`, son beş dakikada `probWindow.change > 0` olmasını ister - yüksek *ve hâlâ yükseliyor*. Ancak o zaman `joinLeader` [kapışma aksiyonu](../../140-glossary.md#kapışma-aksiyonu) defterin tepesine tek bir `hard` modunda alış emri yerleştirir.

**Geri çekilme `onFalse` içine bağlanmıştır.** `buyWindow` false okuduğunda - pencere açılmadan önce ya da `standDownMin` sonrasında - alış tarafı doğrudan `ordersSideCurrent.cancel_all` basit aksiyonuna yönlenir (`actionsSimple` içinde tanımlıdır); böylece pencerenin dışında hiçbir bekleyen alış emri hayatta kalmaz. Saatin başında bu hiçbir şeyi iptal etmez ve hiçbir maliyeti yoktur; saatin sonunda ise kontrollü bir çıkışla 58. dakikada kazara dolmak arasındaki farktır.

**Satış zinciri, öncelik sırasına göre dizilmiş bir çıkış merdivenidir.** Önce `sellForcedExit` tetiklenir: `standDownMin`'de ya da sonrasında, kâra bakmaksızın `exitAtBid` ile boşalt - bu profil sonuçlanmaya kadar tutmaz. Aksi hâlde `sellStop`, alışın `stopProb` seviyesine geri çökmüş olup olmadığını denetler (momentum tezi başarısız oldu; 0,62'den 0,50'ye kayan bir ikili, saatin yeniden oyuna girdiğini söylüyordur). Ancak ondan sonra `sellTakeProfit` hoş duruma bakar; bu, [Düşüşte Al](../../015-recipes/010-buy-the-dip.md) tarifinde kullanılan `100 * (bestBid / avgBuyPrice) - 100 >= takeProfitPct` karşılaştırmasının aynısıdır. Zorunlu çıkış da stop da en iyi alış fiyatındaki `direct` bir emir olan `exitAtBid` ile satar: bu strateji çıkmak istediğinde, son ince dakikalarda bir alıcı bekleyen satış emri çıkış değildir. Yalnızca kâr al, `exitShares` ile `hard` bir satış emri koyar, çünkü kazanç bir alıcıyı bekleyebilir.

**`change` olasılıklar üzerinde neden işe yarar.** Zamansal `change` hesaplayıcısı, pencerenin kapanışının açılışına göre yüzde değişimini bildirir. 0,60'lık bir token'da 0,63'e hareket +5 olarak okunur - "lider hâlâ kazanıyor" için gayet kullanışlıdır. Yeni bir metrik türüne gerek yoktur; 0 ile 1 arasındaki fiyatlar [zamansal metriklerden](../../040-metrics/050-temporal-metrics.md) diğer her fiyat gibi akar.

**Oturum başına tek kontrat ya da serinin tamamı.** `fixed.assetsSpecific` belirli bir saatlik kontratı sabitler. Saat döndüğünde o piyasa sonuçlanır ve yerini *yeni* bir token kimliği (ya da Kalshi ticker'ı) alır ve sabitlenmiş bir sonuç onu kovalamaz: tahmin listesinden bir sonraki kontratı seçin, `assetsSpecific` içindeki tek kimliği güncelleyin ve yeniden başlatın; profili oturum başına bir araç olarak görün. Saatleri izlemek içinse kontrat yerine seriyi adlandırın, bir [seri](../075-prediction-markets.md#bir-seriyi-izlemek-fixedseries) olarak:

```jsonc
"fixed": {
  "enabled": true,
  "duplex": true,
  "assetsSpecific": [],
  "series": {
    "market": { "series": "btc-hourly-price", "side": "yes", "price": 0.5 }   // Limitless'ın saatlik BTC serisi, Up tarafı
  }
}
```

Strateji ardından o anda açık olan kontratta işlem yapar ve o kapandığında bir sonrakini seçer. Kalshi'de `KXBTCD` gibi bir seri ticker'ını `portfolioAsset` `"USD"` ile, Polymarket'te serinin kısa adını ya da kimliğini adlandırın.

**Kalshi varyantı.** `include`'u `["kalshi"]`, `portfolioAsset`'i `"USD"` ve varlığı ticker bacağına çevirin, örn. `KXBTCD-26JAN3017-T105000-YES` (`-YES` ve `-NO` bacakları ayrı varlıklardır). Sonucu listenin adlandırdığı gibi, `/USD` olmadan yazın: [varlık adları](../../030-assets-and-budget.md#varlık-adları) tirelerini ve bir kullanım fiyatı (strike) taşıyorsa noktasını içerebilir. İki farka dikkat edin: fiyatlar tam sent adımlarla hareket eder, dolayısıyla 0,62'de bir tick fiyatın yaklaşık %1,6'sıdır - bu inceliğin altındaki yüzde ofsetleri ve `orderStepPercentage` değerleri basitçe "bir tick" gibi davranır. Ayrıca Kalshi, taker'lardan `price * (1 - price)` ile ölçeklenen ve 0,50 civarında en büyük olan bir ücret alır - bu, yazı tura bölgesindeki ince scalp'leri yer ve bu tarifin 0,51 yerine 0,62'den girmesinin bir sebebi daha budur. Ücret artık `market.feeTakerPercentage` içinde görünür; maker'lar çoğu Kalshi piyasasında ücret ödemez. Bkz. [Ücretler](../075-prediction-markets.md#ücretler).

## Ayar düğmeleri

- **`entryProb`** - kanaat çıtası. 0,70'e doğru yükseltmek daha az ama daha güvenli giriş, buna karşılık kâr için daha az alan demektir (en fazla 1,00 için 0,70 ödüyorsunuz). 0,55'e doğru düşürmek stratejiyi yazı tura kovalamaya dönüştürür; yapmayın.
- **`windowStartMin` / `standDownMin`** - oturumun biçimi. Daha geç bir başlangıç daha net bir tablo ama daha az fırsat görür; `standDownMin`'i ~57'nin ötesine itmek hızlı bir defterde dolmayan çıkışlar riskini doğurur. Kapanıştan önce en az 3-4 dakikalık bir tampon bırakın.
- **`stopProb`** - başarısızlık çizgisi. `entryProb` ile `stopProb` arasındaki fark, olasılık cinsinden işlem başına riskinizdir; saatlikler için 5-7 puan makuldür.
- **`probWindow`** (`binSecs` x `counts`) - sürüklenme belleği. Daha kısa pencereler (2-3 dakika) daha hızlı tepki verir ama tek baskılarla yanıltılır; daha uzun pencereler ise sürüklenme kapısının giriş eşiğinin gerisinde kalmasına yol açar.
- **`budget.default.compete`** - kötü bir saatte ne kadar kaybedebileceğinizi belirleyen tek düğme. Kaybeden taraf sıfır öder; boyutlandırmanızı buna göre yapın.

## Hata modları

- **Sonuçlanmaya kadar tutmak.** Strateji zarardaysa ve `standDownMin` geldiyse, `exitAtBid` en iyi alış fiyatına satar - bu çirkin olabilir, ama alternatifi 0 ya da 1'de bir ikili sonuçlanmadır. Konsolda 55. dakikayı aşan pozisyonlar görüyorsanız, ya alışlar pozisyonun tamamını alacak kadar derin değildi ya da çıkış alış fiyatından fiyatlanmıyordur: `rushSellInner`'ın `bestBid`'i 0 ofsetle referans aldığını, `rushExit`'in `direct` modunu koruduğunu ve aksiyonun `orderStepPercentage` değerinin güncellemeleri dondurmadığını denetleyin.
- **Kontrat döndü ve profil sessizleşti.** Saat kapandıktan sonra sabitlenmiş sonuç yüklü kalır ve [okumaları](../075-prediction-markets.md#okumalar-kapanış-zamanı-durum-sonuç-ve-olasılık) yanıt vermeye devam eder (`outcome.isOpen` 0, sonuçlanınca `outcome.payout` 1 ya da 0 okunur), ama artık işlem görmez; konsolda atlamalar ya da mekân hataları (bunlar `errorHandling.always` tarafından soğurulur) bekleyin. Bu, `assetsSpecific`'i bir sonraki saatlik kontrata yeniden yöneltme işaretidir, çünkü sabitlenmiş bir sonuç onu bulmaz; seri `fixed.series` içinde adlandırılmışsa strateji kendiliğinden geçer.
- **Sonuçlanmaya kadar tutuldu.** Zorunlu çıkış her şeyi satamadıysa, sonuç geldiğinde paylar hâlâ tutulur. Kalshi onları kendisi öder. Limitless ve Polymarket'te kazanan paylar cüzdanda kalır ve talep edilene kadar vault'un değerinde her biri 1 sayılır: vault'un Claim Winnings işlemiyle, **Claim winnings by itself** açıksa vault'un kendisi tarafından ya da borsanın kendi sitesinde; strateji talep etmez. Bkz. [Kazançları talep etmek](../075-prediction-markets.md#kazançları-talep-etmek-ve-alım-satıma-izin-vermek). Kaybeden payların değeri yoktur.
- **Sonuç platformun listesinde değil.** Limitless yalnızca en yüksek değerli 250 piyasasını listeler ve yeni bir saatlik piyasa bunların arasında olmayabilir. `assetsSpecific` içinde adlandırılan bir sonuç ayrı okunur, ancak Limitless onun piyasasını yalnızca adıyla bulur: konsol piyasasının bulunmadığını söylüyorsa, sonucu piyasasının adıyla birlikte `fixed.marketNames`'e ekleyin (sonucu platformun listesinden seçtiğinizde platform onu yazar). Kalshi ve Polymarket sonuçları yalnızca ticker'ları ya da kimlikleriyle yüklenir. Bkz. [Sonuç seçmek](../075-prediction-markets.md#sonuç-seçmek-fixedassetsspecific-ve-fixedmarketnames).
- **0,9 ve üzerinden girişler.** Zaman penceresini gevşetip `entryProb`'u mütevazı bırakırsanız, saat sonundaki liderler çoğu zaman zaten 0,90'ın üzerinde işlem görür; orada kalan yükseliş potansiyeli, ara sıra gelen sıfıra dönüşün bedelini ödeyemez. Konsoldaki dolumlar ~0,80'in üzerinde kümeleniyorsa `standDownMin`'i sıkılaştırın ya da `buyThreshold`'a bir üst olasılık sınırı ekleyin (örn. `&& marketSummary.bestBid <= 0.85`).
- **Tick kabalığı mantığı yer.** Kalshi'de `%0,1`'lik fiyat adımları ve %6'lık bir kâr al hedefi bir avuç sente denk gelir. Sahte modda, hesaplanan emir fiyatlarının turlar arasında gerçekten en az bir tick farklılaştığını doğrulayın; konsol aynı sentte sürekli iptal/yeniden yerleştirme çalkantısı gösteriyorsa `orderStepPercentage`'ı yükseltin.
- **Limitless'ta bütçe yok.** Limitless USDC bildirmez; dolayısıyla düğüm cüzdanın USDC'sini zincirden, vault'un Base RPC Link'i ya da o yoksa Base'in açık bağlantısı üzerinden okur. Vault hiç USDC göstermiyor ve strateji hiç alış vermiyorsa, USDC'nin vault'un anahtarını tuttuğu cüzdanda, Base üzerinde durduğunu denetleyin.
- **Minimum boyut reddedilmeleri.** Polymarket yaygın olarak emir başına ~5 pay ister; 0,62'de bu ~3,1 USDC eder, dolayısıyla girişlere bölünmüş 25'lik bir `compete` sorun değildir - ama bütçeyi küçültür ya da girişi merdivenlerseniz, en küçük basamaklarda mekân reddedilmelerine dikkat edin. Limitless minimumunu piyasa başına, pay olarak belirler ve düğüm onu emir defterinden okur.
- **Ücretler çıkış eşiklerinde yok.** Zorunlu çıkış ve zarar durdur en iyi alış fiyatından satar, dolayısıyla defteri alır ve olan yerde taker ücretini öder: Kalshi'de `market.feeTakerPercentage`, Polymarket'te ise gerçekleşmelerinin taşıdığı ücret. Kâr al bekleyen bir satış emri verir ve çoğu piyasada ücret ödemez. Ne `takeProfitPct` ne de `stopProb` ücreti sayar; Kalshi varyantını 0,50 civarında çalıştırıyorsanız kâr al denetimine `market.feeTakerPercentage` ekleyin.
- **Kendi adına imzalayan bir cüzdanda reddedilen alışlar.** Polymarket ve Limitless'ta cüzdan, platformun kontratlarının nakdini, Polymarket'te pUSD'yi ve Limitless'ta USDC'yi, almasına izin vermiş olmalıdır; bunu platformun sitesi oradaki ilk işlemde yapar, strateji yapmaz. Bir Polymarket reddi bunu söyler. Bkz. [Onaylar](../075-prediction-markets.md#onaylar).
- **Sanal çalıştırma kontrattan uzun sürer.** `fakeModeHours` aksini söylemedikçe sanal bir çalıştırma 24 saat sürer; dolayısıyla sabitlenen saatlik piyasa, çalıştırma bitmeden çok önce kapanır ve strateji onun üzerinde sessizleşir. Saatle birlikte durmak için `"fakeModeHours": 1` yazın, ya da `assetsSpecific`'i yeniden yönlendirip kaydedin; kayıt sanal defteri ve saatini yeniden başlatır. `fixed.series` ile çalıştırma, sürdüğü boyunca saatten saate geçer. Sanal emirler defter fiyatlarına ulaştığında gerçekleşir, dolayısıyla kâr al, zarar durdur ve zorunlu çıkış sanal olarak da çalışır; gerçekleşmeler tamdır ve hiç sırada beklemez, bu da ince bir saatlik defteri olduğundan iyi gösterir.

## Sonraki adımlar

- Eşlenik tarif [Eşik Ortalamaya Dönüş](070-prediction-threshold-mean-reversion.md), uzun vadeli piyasalarda olasılık aşırı tepkilerini söndürür - zıt mizaç, aynı tesisat - ve Yes/No çift taraflı denkliğini ayrıntılı olarak ele alır.
- Bir `probWindow.std` hesaplayıcısı ekleyin ve girmeden önce düşük oynaklık şartı koyun - sakin bir defterdeki sürüklenme, çalkantı içindeki sürüklenmeden daha değerlidir. Bkz. [Zamansal Metrikler](../../040-metrics/050-temporal-metrics.md).
- Stratejiyi her saat çalıştırıyorsanız, giriş/çıkış eşiklerinin hafızaya değil veriye göre ayarlanabilmesi için [Raporlama](../../130-reporting.md) aracılığıyla oturum başına notlar tutun.
- Saatin dakikası yerine piyasanın kendi kapanışına bağlayın: `outcome.secondsToClose` platformun belirttiği kapanışa doğru geri sayar, dolayısıyla aynı profil saat başında kapanmayan bir piyasaya da uyar.
