# Platform Metrikleri

Şimdiye kadar anlatılan her metrik, stratejinin bağlı olduğu tek borsa bağlantısı üzerinden yine stratejinin kendisi tarafından ölçülür. Platform metrikleri tam tersi yönde çalışır: değer **TradeMire platformundan çekilir** ve stratejiye kullanıma hazır biçimde verilir.

Bu, tek bir borsa bağlantısının üretemeyeceği altı tür sayının kapısını açar:

- **Borsalar arası birleşik değerler.** Bir varlığın fiyatı, yalnızca sizin borsanızdaki değil, platformun izlediği tüm borsalar üzerinden tek bir değer olarak. Bir profilin "şu an benim borsam ucuz mu?" diye sormasını sağlayan şey budur.
- **Derlenmiş varlık verisi.** Platformun bir varlık hakkındaki kendi tanımı: hangi zincirlerde yaşadığı, nasıl sınıflandırıldığı, hâlâ serbestçe işlem görüp görmediği.
- **Teknik göstergeler.** Alışılmış göstergeler, platformun kendi fiyat geçmişi üzerinde önceden hesaplanmış olarak gelir; böylece mumları kendiniz takip etmek yerine bitmiş bir sayı okursunuz. Bkz. [Teknik göstergeler](#teknik-göstergeler).
- **Makro seriler ve endeksler.** Politika faizi, enflasyon, para arzı ve gösterge tahvil getirileri gibi ekonomi geneli ölçümler, ayrıca bir varlık sepetinden oluşturulan bileşik endeksler. Bunların hiçbiri bir alım-satım çiftine, dolayısıyla hiçbir borsaya ait değildir.
- **Geçmiş ve toplamlar.** Her [turda](../140-glossary.md#tur) bir borsadan yeniden kurulması yüzlerce istek ya da dakikalarca hesaplama gerektirecek rakamlar.
- **[Havuz direktifleri](#havuz-direktifleri).** Kendi havuzunuzun merkezî olarak tuttuğu kontroller - bir kill switch, bir kaydırıcı, varlık başına talimat tablosu - böylece çalışan bir strateji yeniden yayına alınmadan yönlendirilebilir. Hiç de bir piyasa ölçümü değildir, ama aynı şekilde okunur.

Bunların hiçbiri için bağlantı, anahtar veya gizli bilgi yapılandırmazsınız. Platform metriği tanımlayan bir strateji yayına alındığında, platform bağlantısı sizin adınıza arka planda kurulur. Altta yatan arayüz [platform API](../140-glossary.md#platform-api)'dir; platformun kendi araçlarının okuduğu veri yüzeyinin aynısı.

> **Gerçekte hangi adları yazabileceğinizin listesini mi arıyorsunuz?** Bu sayfada örnek olarak kullanılan yollar açıklayıcı amaçlıdır. Şu an mevcut kategorilerin, alan gruplarının ve alanların tam listesi, her birinin hangi parametreleri beklediği ve ne tür bir değer döndürdüğü için **[Platform Metrikleri Referansı](026-platform-metrics-reference.md)**'na bakın - güncel kataloğu izleyen, üretilmiş bir ek.

## Açık bir katalog

`metricsSimple` **sabit** bir katalogdur: adları strateji seçer, siz yalnızca açıp kaparsınız. `metricsPlatform` ise `metricsDerived` ile aynı ruhta, **açık** bir katalogdur: adı **siz** seçersiniz ve uzun platform yolu tam olarak bir kez, tanımın içinde yazılır. Başka her yerde kendi kısa adınızı yazarsınız ve metrik diğerleri gibi davranır.

```jsonc
"metricsPlatform": {
  "aggLast": {                                      // Bir platform metriğini istediğiniz gibi "aggLast" olarak adlandırın
    "use": "markets.ticker.lastPrice"               // Son fiyatı platformdan oku. Borsa verilmediği için bu, borsalar arası birleşik değerdir.
  },
  "binLast": {                                      // Tam da aynı alanı okuyan ikinci bir metriği "binLast" olarak adlandırın
    "use": "markets.ticker.lastPrice",              // Yukarıdakiyle aynı alan
    "override": {                                   // Varlık dışındaki parametreler burada sabitlenir
      "venue": "binance"                            // Bu strateji hangi borsada çalışırsa çalışsın, hep Binance ölçümü
    }
  },
  "curLast": {                                      // Yine aynı alanı okuyan üçüncü bir metriği "curLast" olarak adlandırın
    "use": "markets.ticker.lastPrice",              // Yukarıdakiyle aynı alan
    "override": {
      "venue": "current"                            // O an değerlendirilen borsa için platformun ölçümü
    }
  },
  "usTenYear": {                                    // Piyasa geneli bir seri için bir metriği "usTenYear" olarak adlandırın
    "use": "macro.macroValue.value",                // Makro seri kataloğundan tek bir gözlem oku
    "override": {                                   // Bu alan bir varlıkla ilgili değil, bu yüzden ihtiyaç duyduğu her seçici burada sabitlenir
      "macroType": "bond_yield",                    // Hangi seri ailesi okunacak
      "country": "USA",                             // Serinin hangi ülkeye ait olduğu
      "maturity": "10Y"                             // Vadesi olan seriler için hangi vade
    }
  }
}
```

İlk üç tanım bir ve aynı platform alanını gösterir, yine de size üç bağımsız metrik verir; çünkü her biri farklı bir borsa sabitler. Borsalar arası bir karşılaştırma yazmanın olağan yolu budur.

## Bir tanımın dört parçası

| Alan | Zorunlu | Ne yapar |
| --- | --- | --- |
| `use` | evet | Platform yolu; `"<kategori>.<alanGrubu>.<alan>"` biçiminde yazılır. Profil yüklenirken platformun kendi kataloğunda aranır. |
| `override` | bazı yollar için | Yalnızca sizin verebileceğiniz seçimleri sabitler: `venue` ve değerin kendi ihtiyaç duyduğu seçiciler (`country` gibi). Bkz. [Kim neyi verir](#kim-neyi-verir). |
| `project` | yalnızca metin, liste ve gruplu değerler için | Sayısal olmayan bir alanı tek bir sayıya indirger. Aşağıda bkz. [Sayıya indirgeme](#sayıya-indirgeme). |

### Yolu okumak

Bir yolun her zaman aynı sırada üç parçası vardır.

- **Kategori** - platform verisinin geniş alanı. Bunlardan dokuzu ölçüm taşır: `assets`, `markets`, `exchanges`, `chains`, `macro`, `trading`, `vaults`, `strategies`, `pools`.
- **Alan grubu** - o kategorinin içindeki, birbiriyle ilişkili alanlardan oluşan adlandırılmış bir demet; `ticker`, `listing` veya `assetProfile` gibi. Profildeki diğer her ad gibi tek kelime olarak yazılır. Bkz. [alan grubu](../140-glossary.md#alan-grubu).
- **Alan** - istediğiniz tek değer; `lastPrice` gibi.

İlk beş kategori piyasanın genelini tanımlar ve herkese açıktır. Son dört kategori **sizin kendi** kurulumunuzu ve etkinliğinizi tanımlar: vault'larınız, stratejileriniz, alım-satım geçmişiniz ve havuzunuzun merkezî olarak tuttuğu [direktifler](#havuz-direktifleri). Bunlar stratejinin sahibi olan havuz adına okunur; dolayısıyla hiçbir strateji, ikisi aynı makinede çalışıyor olsa bile başka bir havuzun özel sayılarını göremez.

> **Platform API'nin sunduğu her şey bir metrik değildir.** Kategorilerinden üçü yukarıdaki listede yer almaz ve bunlardan birinin adını yazmak, profil yüklenirken reddedilir.
>
> - **Blok zinciri düğüm erişimi** bir çağrıyı doğrudan zincire iletir ve zincirin verdiği yanıtı döndürür. Bu bir aksiyondur, bir ölçüm değil.
> - **Düğümler** ve **sunucular** işi çalıştıran makineleri tanımlar. Stratejinizin nerede çalışacağını siz seçmezsiniz ve yeri değişebilir; dolayısıyla orada ölçülecek bir şey yoktur.
>
> Üçü de platformun kendi yardım sayfalarında eksiksiz belgelenmiş ve çağrılabilir durumda kalır. Yalnızca metrik kaynağı değildirler.

Birkaç tekil değer de aynı şekilde dışarıda bırakılır; çünkü bir şeyi ölçmekten çok tanımlarlar: bir vault'un ya da stratejinin hangi havuza ait olduğu ve onu hangi makinenin barındırdığı. Bunlar platformun yardım sayfalarında görünmeye devam eder, ama metrik olarak adlandırılamaz ve [referans](026-platform-metrics-reference.md) yalnızca adlandırılabilenleri listeler.

## Kim neyi verir

Her platform değerinin arkasında, platformun yanıt verebilmesi için ihtiyaç duyduğu birtakım **parametreler** vardır. Yazarların en sık yanıldığı yer burasıdır, bu yüzden net olmakta fayda var: üç tür parametre vardır ve **yalnızca biri sizin yazacağınızdır**.

| Tür | Kim verir | Örnekler | Nereye yazılır |
| --- | --- | --- | --- |
| **Taranan öğe** | Strateji, turdan | `symbol`, `pair`, `assetKey`, `marketKey` | Normalde hiçbir yere. Birini yazmak metriği [sabit referansa](#varlık-asla-yolda-yer-almaz) çevirir. |
| **Seçici** | **Siz**, tanımın içinde | `exchangeKey`, `chainId`, `macroType`, `country`, `interval`, `nodeId`, `vaultId` | `override` |
| **Çekme ayrıntısı** | Strateji | sayfalama, sıralama, arama terimleri | Hiçbir yere. Asla yazmayın. |

Birinci tür yukarıda anlatılan kuraldır: turun taradığı varlık ya da çift hangisiyse, değer onun için okunur; dolayısıyla bunu kendiniz yazmak yalnızca tura karşı çalışmak olur. Üçüncü tür, hangi değer olduğundan çok değerin nasıl çekildiğiyle ilgilidir ve stratejinin tek bir toplu istek ile çok sayıda küçük istek arasında seçim yapmasının bir parçasıdır.

Geriye **seçiciler** kalır: sizden başka kimsenin yapamayacağı seçimler. Bir zincir gaz ölçümünün *hangi zincir* olduğunu bilmesi gerekir. Bir borsa profilinin *hangi borsa* olduğunu bilmesi gerekir. Bir makro gözlemin *hangi seri* ve *hangi ülke* olduğunu bilmesi gerekir. Bunların hiçbirinin makul bir varsayılanı yoktur, bu yüzden strateji uydurmaya kalkmaz.

### Bir değerin hangi seçicileri istediğini bulmak

[Platform Metrikleri Referansı](026-platform-metrics-reference.md)'nın **Yazarın vereceği** sütunu bunları değer değer listeler; varsayılanı olmayanlar önce, kalanlar `(optional)` işaretiyle. Bir tire, değerin yolun kendisi dışında sizden bir şey istemediği anlamına gelir. Strateji düzenleyicisindeki katalog gezgini aynı listeyi gösterir ve tanımı sizin için yazar.

O sütunun iki örnek okunuşu:

- `markets.ticker.lastPrice` için `-` yazar. Tanımlarsınız ve iş biter; varlık turdan gelir.
- `macro.macroValue.value` için `` `macroType`, `country`, `maturity` (optional) `` yazar. Yani `macroType` ve `country` sabitlenmeli, `maturity` sabitlenebilir.

### Seçiciyi atlamak yükleme hatasıdır

Sabitlemediğiniz zorunlu bir seçici, profil yüklenirken metriğin ve seçicinin adıyla birlikte bildirilir. Bunu hiç değer üretmeyen bir metrikle baş başa kalmak yerine hemen öğrenirsiniz.

```jsonc
"metricsPlatform": {
  "usCpi": {                                        // Seri ailesi eksik, bu yüzden yüklemede reddedilir
    "use": "macro.macroValue.value",
    "override": {
      "country": "USA"                              // "macroType" da zorunlu ve burada yok
    }
  }
}
```

Mesaj şöyle okunur: `metricsPlatform->usCpi->override->macroType: "macro.macroValue.value" needs this selector, and it cannot come from the item being scanned, so it has to be pinned here`.

Tersi de reddedilir: platformun o değer için tanımadığı bir `override` anahtarı da yükleme hatasıdır; böylece yanlış yazılmış bir seçici adı, strateji çalışmadan yakalanır.

## Borsayı sabitlemek

`override.venue`, bir piyasa alanının hangi borsa için okunacağına karar verir ve üç biçimi vardır.

| Yazdığınız | Aldığınız |
| --- | --- |
| hiçbir şey | **Borsalar arası birleşik değer**: platformun o varlık için izlediği tüm borsalar üzerinden birleştirilmiş rakamı. |
| `"venue": "current"` | Bu turda **değerlendirilen borsa** için platformun rakamı. Strateji nerede çalışırsa oraya uyar. |
| `"venue": "binance"` | **Adı verilen o tek borsa** için platformun rakamı; stratejinin kendisi hangi borsada çalışıyor olursa olsun. |

Akılda tutmaya değer iki sonuç. Birincisi, hiçbir şey sabitlemeyen bir profil taşınabilirdir: başka bir borsaya taşıyın, birleşik değer değişmez. İkincisi, bir `"current"` metriğini sabitlenmemiş bir metrikle karşılaştırmak tam olarak bir kopukluk testinin şeklidir; adı verilen iki borsayı birbiriyle karşılaştırmak ise bir arbitraj taramasının şeklidir. [Borsalar Arası Kopukluk](../015-recipes/050-cross-exchange-dislocation.md) tarifi bunlardan ilkini baştan sona yapar.

Borsalar **metriği tanımlarken** sabitlenir, yalnızca orada. Zaten tanımlanmış bir platform metriğini bir limitin ya da durumun içinden başka bir borsaya yöneltmenin yolu yoktur; onun yerine ikinci bir metrik tanımlayın. Yukarıdaki örnekte `aggLast`, `binLast` ve `curLast` tam olarak budur.

### Borsanın nerede sabitlenebileceği

`venue` her yerde kabul edilmez; nerede kabul edildiğini [Platform Metrikleri Referansı](026-platform-metrics-reference.md)'nın **Borsa sabitleme** sütunu söyler. Oradaki bir `yes`, iki şeyden birinin doğru olduğu anlamına gelir:

- Değer **hem birleşik hem borsa borsa** yayımlanır, dolayısıyla sabitleme ikisi arasında seçim yapar. `markets` içinde bu, ticker grubudur, `markets.ticker.*`; yukarıdaki üçlü tabloyu mümkün kılan şey de budur. Bkz. [Sabitlenmiş bir ticker nasıl okunur](#sabitlenmiş-bir-ticker-nasıl-okunur).
- Değer **yalnızca borsa başına** yayımlanır ve borsanın adını vermek işin bütünüdür. Bu, borsanın zorunlu bir seçici olduğu ve `venue`'nun bunu vermenin yolu olduğu `exchanges.*` kategorisinin tamamıdır.

Bu ikinci durumda `"venue"` ve `"exchangeKey"` aynı işi yapar; birini ya da diğerini yazarsınız, ikisini birden değil:

```jsonc
"metricsPlatform": {
  "hereListed": {                                   // Strateji nerede çalışırsa çalışsın, o borsanın varlığa kendi bakışı
    "use": "exchanges.exchangeAsset.tradingEnabled",
    "override": {
      "venue": "current"                            // Stratejiyi izler, böylece profil taşınabilir kalır
    }
  },
  "binListed": {                                    // Herhangi bir borsadan, Binance'in varlığa bakışı
    "use": "exchanges.exchangeAsset.tradingEnabled",
    "override": {
      "exchangeKey": "binance"                      // Aynı seçici, doğrudan adıyla
    }
  }
}
```

"Üzerinde çalıştığım borsa" demek istediğiniz her yerde, sabit kodlanmış bir borsa yerine `"venue": "current"` tercih edin. Başka bir yere taşındığında ayakta kalan tek biçim odur.

Borsa sabitleme sütunundaki bir `-`, değerin borsa başına hiçbir ölçümü olmadığı anlamına gelir: bir makro seri, bir varlık profili, bir zincir gaz fiyatı. Bunlardan birine borsa sabitlemek sessizce hiçbir şey yapmayan bir satır olmak yerine **yükleme hatasıdır**; böylece sabitlemenin neden hiçbir fark yaratmadığını merak etmek yerine yükleme anında öğrenirsiniz.

### Sabitlenmiş bir ticker nasıl okunur

Sabitlenmemiş bir ticker ölçümü, çiftin birleşik ticker'ından yanıtlanır. Sabitlenmiş olanı ise çiftin **her borsadaki** ticker'ından, çifti işleyen bütün borsalar için tek bir istekle okunur ve sabitlediği borsanın rakamlarını alır; `"current"`, stratejinin çalıştığı borsanınkini alır. Bundan üç şey çıkar:

- **10 dakikadır bildirimde bulunmamış bir borsanın rakamı yoktur.** Birleşik ticker'ın bir borsayı saymayı bıraktığı yaş da budur; böylece eski bir fiyat hiçbir zaman güncelmiş gibi sunulmaz. Borsa yeniden bildirimde bulunana kadar, ona bir fiyat ya da hacim alanında sabitlenmiş bir metriğin değeri yoktur ve kontrol `onUnknown` dalını izler; `hasPriceData` ve `hasVolumeData` ise 0 okur, sessiz bir borsayı ayırt etmenin yolu da budur.
- **Çifti işlemeyen bir borsaya** sabitlenmiş bir metriğin o çift için değeri yoktur.
- **Sabitlenmiş bir ölçüm o borsanın kendi rakamlarını verir**: `pair`, `baseSymbol`, `quoteSymbol`, `lastPrice`, `change`, `bidPrice`, `askPrice`, `volume`, `spread`, `hasVolumeData`, `hasPriceData` ve fiyatın geride kaldığı yerde `sourceDelaySecs`. `nrOfExchanges` birleşik ticker'ın arkasındaki borsaları sayar, dolayısıyla tek bir borsa için değeri yoktur: onu borsa sabitlemeden okuyun.

## Varlık asla yolda yer almaz

Somut olarak görmeye değer, çünkü bu alışkanlık `override` içinde bozuluyor. `use` içinde hiçbir şeyin bir varlığı ya da alım-satım çiftini adlandırmasına gerek yoktur. `"aggLast"` bir kez tanımlandığında, `BTC`, sonra `ETH`, sonra `SOL` tarayan bir tur önce `BTC`'nin, sonra `ETH`'nin, sonra `SOL`'un birleşik son fiyatını okur. Bu sembollerin hiçbirini hiçbir yere yazmazsınız. `marketSummary.bestBid` zaten tam olarak böyle davranır.

Varsayılan budur ve neredeyse her zaman istediğiniz şey de budur. Tek bir istisna vardır: öğenin kendi kimliğini `override` içinde sabitlerseniz, ölçüm turu izlemeyi bırakır ve bunun yerine **sabit referans** hâline gelir; kaç öğe taranırsa taransın tur için bir kez çekilir.

```jsonc
"metricsPlatform": {
  "aggLast": {                                      // Turu izler: taranan öğe
    "use": "markets.ticker.lastPrice"
  },
  "btcRefLast": {                                   // Sabit: tur ne tarıyor olursa olsun hep Bitcoin
    "use": "markets.ticker.lastPrice",
    "override": {
      "pair": "BTC/USDT"                            // Öğenin kendi kimliğini sabitlemek, onu sabitleyen şeydir
    }
  }
}
```

Taranan varlığı karşısında ölçebileceğiniz piyasa geneli bir referansı böyle elde edersiniz - örneğin bir fonksiyonel metrikte `aggLast / btcRefLast`. Bunu bilerek kullanın; bir öğeyi yanlışlıkla sabitlemek, her varlık için aynı sayıyı bildiren ve bozuk görünen bir metrikle sonuçlanmanın tek yoludur.

Sabitlenen bir çift, profilin başka her yerinde çiftlerin yazıldığı gibi eğik çizgiyle yazılır. Strateji, çıkışta bunu platformun adreslerinin ihtiyaç duyduğu biçime uyarlar; dolayısıyla burada akılda tutulacak özel bir şey yoktur.

## Sayıya indirgeme

Çoğu yazarı şaşırtan kısım burası. **Rapid Hunter'da her metrik değeri bir sayıdır.** Limitler sayı karşılaştırır, durum kontrolleri sayı karşılaştırır, zamansal pencereler sayı ortalar, skorlama sayıya göre sıralar. Bu zincirin hiçbir yerinde metin ya da liste yoktur.

Oysa ilginç platform alanlarının çoğu sayı değildir. Bir varlığın kategori etiketleri bir listedir. Alım-satım durumu bir kelimedir. Kote para birimine göre ayrıştırılmış bir fiyat, bir değerler grubudur. Bunlardan birini kullanmak için **nasıl sayıya dönüşeceğini** söylemelisiniz ve bunu bir kez, tanımın içinde, `project` ile söylersiniz.

| Operatör | Neyle çalışır | Yazdığınız | Aldığınız |
| --- | --- | --- | --- |
| yok | bir sayı | *`project` yazmayın* | Değerin kendisi. |
| yok | evet/hayır alanı | *`project` yazmayın* | Evet için `1`, hayır için `0`. |
| `equals` | metin | `{ "equals": "trading" }` | Metin tam olarak buysa `1`, değilse `0`. |
| `oneOf` | metin | `{ "oneOf": ["trading", "auction"] }` | Metin listenizdeki herhangi bir girdiyle eşleşiyorsa `1`, değilse `0`. |
| `length` | metin | `{ "length": true }` | Metnin kaç karakter olduğu. |
| `toNumber` | metin | `{ "toNumber": true }` | Sayı olarak okunan metin. Sayı olarak okunamıyorsa hiç değer yok. |
| `count` | liste | `{ "count": true }` | Listenin kaç girdisi olduğu. |
| `sum` | sayı listesi | `{ "sum": true }` | Girdilerin toplamı. |
| `avg` | sayı listesi | `{ "avg": true }` | Girdilerin ortalaması. |
| `min` | sayı listesi | `{ "min": true }` | En küçük girdi. |
| `max` | sayı listesi | `{ "max": true }` | En büyük girdi. |
| `at` | sayı listesi | `{ "at": 1 }` | O konumdaki girdi. `1` ilk girdidir. Sondan saymak için negatif sayı kullanın; `-1` son girdidir. |
| `contains` | liste | `{ "contains": "bluechip" }` | Liste o girdiyi içeriyorsa `1`, içermiyorsa `0`. |
| `path` | gruplu değer | `{ "path": "usd", "toNumber": true }` | Önce gruplu bir alandan bir değer seçer (`"usd"` ya da daha derine inmek için `"quote.usd"`), sonra bulduğu şeye yukarıdaki operatörlerden birini uygular. |

Yazarların genelde ihtiyaç duyma sırasına göre örnekler:

```jsonc
"metricsPlatform": {
  "exchangeCount": {                            // Zaten bir sayı, indirgemeye gerek yok
    "use": "assets.assetGet.nrOfExchanges"      // Bu varlığı, hangi para birimiyle kote edilirse edilsin listeleyen borsa sayısı
  },
  "isTradeable": {                              // Zaten evet/hayır alanı, yine indirgemeye gerek yok
    "use": "markets.listing.openApiTrading"     // Varlık serbestçe işlem görebiliyorsa 1, göremiyorsa 0 olarak okunur
  },
  "tagIsBluechip": {                            // Bir liste, üyelik testine indirgenmiş
    "use": "assets.assetProfile.tags",          // Platformun bu varlık için kategori etiketleri, yani bir kelime listesi
    "project": {
      "contains": "bluechip"                    // Etiketlerden biri "bluechip" ise 1, değilse 0
    }
  },
  "quoteIsDollar": {                            // Bir kelime, eşleşmeye indirgenmiş
    "use": "assets.assetGet.priceQuote",        // Platformun bu varlığı kote ettiği para birimi, yani bir kelime
    "project": {
      "oneOf": ["USD", "USDT"]                  // Kote bunlardan biriyse 1, başka her şey için 0
    }
  },
  "chainCount": {                               // Bir liste, boyutuna indirgenmiş
    "use": "assets.assetGet.chains",            // Platformun bu varlığı bildiği zincirler, yani bir liste
    "project": {
      "count": true                             // Bunun kaç zincir ettiği
    }
  }
}
```

Başka her şey onları gördüğünde artık düz birer sayı olduklarından, bir kontrolde doğal biçimde okunurlar:

```jsonc
"states": {
  "gate": {
    "check": "tagIsBluechip == 1 && quoteIsDollar == 1 && exchangeCount >= 5",
    "onTrue":    "scoopBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
}
```

`project` hakkında iki kural:

- **Alana uymalıdır.** Bir metin parçasında `avg` ya da bir listede `equals` istemek, profil yüklenirken reddedilir ve mesaj metriğin adını verir. Platform, her alanın ne tür bir değer taşıdığını stratejiye söyler; bu yüzden bu, strateji hiç çalışmadan yakalanır.
- **Sayı olmayanlar için isteğe bağlı değildir.** `project` olmadan tanımlanan bir metin ya da liste alanı da yükleme hatasıdır. Varsayılan yoktur; çünkü bir liste birkaç farklı yolla sayıya çevrilebilir ve hangisini kastettiğinizi yalnızca siz bilirsiniz.

## Teknik göstergeler

Platform, alışılmış teknik göstergeleri kendi fiyat geçmişi üzerinde sizin için hesaplar ve her birini **doğrudan okuduğunuz düz bir sayı** olarak yayımlar. Bir gösterge hakkında isteyebileceğiniz dört şeye karşılık gelen dört grup vardır:

| Grup | Neyin göstergeleri |
| --- | --- |
| `markets.marketIndicators` | taranan alım-satım çifti, tüm borsalar üzerinden |
| `assets.assetIndicators` | taranan varlık, tüm borsalar üzerinden |
| `exchanges.exchangeMarketIndicators` | adı verilen tek bir borsanın çifte kendi bakışı |
| `exchanges.exchangeAssetIndicators` | adı verilen tek bir borsanın varlığa kendi bakışı |

Her biri hesaplanmış olarak gelir; dolayısıyla tutulacak fiyat geçmişi ve turlar arasında sizin tarafınızda yeniden hesaplanacak bir şey yoktur. Her gösterge kendi başına bir sayı olduğu için de **hiçbir indirgeme söz konusu değildir** - değerin adını yazarsınız ve iş biter.

### Hangi göstergeler mevcut

**Bir göstergeyi parametreyle değil, adıyla seçersiniz.** Yaygın geriye bakış süreleri, grafik araçlarının sunduğu gibi ayrı ölçümler olarak yayımlanır; dolayısıyla hızı seçmek, alanı seçmektir: `ema9_val` ve `ema50_val` bir ayarı olan tek bir değer değil, iki farklı değerdir. Çıplak bir `ema_val` yoktur ve böyle bir ad yazmak yükleme hatasıdır.

Her ölçüm `<ad>_val` biçimindedir; arkasındaki mum sayısı ise `<ad>_periods` olarak gelir. Geçmiş geriye bakışın tamamını tutana kadar yalnızca `<ad>_periods` ve `<ad>_periodsNeeded` gelir: o ana kadarki mumlar ve ölçümün doldurmayı beklediği geriye bakış süresi. Alımları böyle bir ölçümü bekleyen strateji bunu ilk turunda, eksik mumların kapanmış olması gereken tarihle birlikte söyler; platform da bunu stratejinin sorunları arasında tutar. **Mum uzunlukları** sütunu, o ölçümün hangi `interval` değerlerinde yanıtlandığını gösterir. Bu yedi uzunluk şunlardır: `1m`, `5m`, `15m`, `1h`, `4h`, `1d` ve `1w` - her birinin ne anlama geldiği için bkz. [Mum uzunluğunu seçmek](#mum-uzunluğunu-seçmek).

| Şöyle okunur | Ne ölçer | Mum | Mum uzunlukları |
| --- | --- | --- | --- |
| `changePct_val` | Pencerenin tamamı boyunca yüzde değişim | tüm pencere | yedisi de |
| `changePct9_val`, `changePct12_val`, `changePct25_val` | Aynı değişim, sabit bir geriye bakışla | 9, 12, 25 | yedisi de |
| `sma20_val` | Kapanış fiyatının basit hareketli ortalaması | 20 | yedisi de |
| `sma50_val` | Aynı ortalama, daha uzun bir geriye bakışla | 50 | `1w` dışında hepsi |
| `sma200_val` | Çoğu masanın andığı uzun trend çizgisi | 200 | `1m`, `5m`, `15m`, `4h`, `1d` |
| `ema9_val`, `ema21_val` | Ağırlıklı ortalama; yakın mumlar daha çok sayar | 9, 21 | yedisi de |
| `ema50_val` | Aynı ağırlıklı ortalama, daha yavaş | 50 | `1w` dışında hepsi |
| `rsi9_val`, `rsi14_val`, `rsi21_val` | Göreli güç, 0 ile 100 arasında | 9, 14, 21 | yedisi de |
| `atr7_val`, `atr14_val`, `atr21_val` | Ortalama gerçek aralık, fiyatın ne kadar geniş salındığı | 7, 14, 21 | yedisi de |
| `bollinger1sd_val`, `bollinger2sd_val`, `bollinger3sd_val` | Orta bant, her birinin yanında `_upper` ve `_lower` ile | 20 | yedisi de |
| `rollingHigh10_val`, `rollingHigh20_val` | Geriye bakışta görülen en yüksek fiyat | 10, 20 | yedisi de |
| `rollingHigh55_val` | Aynı yüksek, salınım boyu bir geriye bakışla | 55 | `1w` dışında hepsi |
| `rollingLow10_val`, `rollingLow20_val` | Geriye bakışta görülen en düşük fiyat | 10, 20 | yedisi de |
| `rollingLow55_val` | Aynı düşük, salınım boyu bir geriye bakışla | 55 | `1w` dışında hepsi |
| `rankPct20_val` | Son kapanışın kendi yakın aralığında nerede durduğu, yüzde olarak - 100'e yakınsa geriye bakıştaki neredeyse her şeyi geçmiş demektir | 20 | yedisi de |
| `rankPct50_val` | Aynı sıralama, daha uzun bir geriye bakışla | 50 | `1w` dışında hepsi |
| `macd_val`, `macd535_val` | Yakınsama çizgisi, her birinin yanında `_signal` ve `_histogram` ile | 26, 35 | `1w` dışında hepsi |
| `vwap_val` | Hacim ağırlıklı ortalama fiyat, tam günler üzerinden katlanmış | tam günler | `5m`, `15m`, `1h`, `4h`, `1d` |
| `relativeVolume10_val`, `relativeVolume20_val` | Hacmin kendi yakın ölçümlerine oranı; `1.0` olağan demektir | 10, 20 | `1d`, `1w` |
| `relativeVolume50_val` | Aynı tempo, daha uzun bir geriye bakışla | 50 | `1d` |

Üç Bollinger genişliği tek bir uzunluğu paylaşır ve yalnızca bantların ortadan ne kadar uzakta durduğuyla ayrılır - bir, iki ya da üç standart sapma. Ağırlıklı ortalamalar elli mumda durur: iki yüz mumluk bir ağırlıklı ortalama, bir mum uzunluğunun tuttuğu geçmişin içine hiçbir zaman oturmaz.

**Bir ölçümün neden bazı mum uzunluklarında bulunmadığı.** Her uzunluk sınırlı miktarda geçmiş tutar; dolayısıyla sığmayacak bir geriye bakış, yetersiz geçmişten yanıtlanmak yerine hiç sunulmaz. Haftalık mumlardan yalnızca otuz dört kadarı tutulur; elli ve üzeri her geriye bakışın `1w`'den önce durmasının nedeni budur. Saatlik mumlardan yaklaşık altmış tanesi tutulur; iki yüz mumluk ortalamanın `1h`'i de atlamasının nedeni budur. İki ölçüm ikinci bir nedenle kısıtlıdır: ağırlıklı fiyat tam günleri katlar, bu yüzden yalnızca mum uzunluğunun bir günü tam bölüp geçmişin birden fazla gün tuttuğu yerlerde sunulur; hacim temposu ise bir günün hacmini önceki günlerle karşılaştırır, bu yüzden yalnızca ardışık ölçümlerin gününün çoğunu paylaşmadığı günlük ve haftalık uzunluklarda sunulur.

Bir ölçümü yanıtlanmadığı bir uzunlukta isterseniz metriğin o tur için değeri olmaz; tıpkı yeterli geçmişi olmayan bir göstergenin değeri olmadığı gibi. Profil yine de yüklenir ve kontrol `onUnknown` dalını izler.

Bildirecek birden fazla sayısı olan bir gösterge, her biri kendi adı altında olmak üzere birden fazla alan yayımlar:

```jsonc
"bandUpper": {                                          // Yönlendirilecek bir şey yok, indirgenecek bir şey yok
  "use": "markets.marketIndicators.bollinger2sd_upper",
  "override": { "interval": "1h" }
}
```

**Tablodaki her ölçüm gerçekten hesaplanır ve hesaplanamadığında hiçbir şey bildirmez.** Geçmişi çok az olan bir varlık, o gösterge için uydurma bir değer değil, hiç değer üretmez; dolayısıyla metriğin o tur için değeri olmaz ve ona dokunan her kontrol `onUnknown` dalını izler. İstediğiniz davranış budur: az işlem gören bir varlık, stratejiye gerçek görünen bir sayı beslemek yerine onu kenara çeker.

**Bir ölçüm yalnızca tamamlanmış mumlardan kurulur.** Hâlâ oluşmakta olan mum hesaba katılmaz; dolayısıyla bir değer mumun geri kalanı boyunca kayıp sonra üzerine işlem yaptığınız şeyi geri almaz - bir mum kapandığında değişir ve arada sabit durur. Burada yapılandırılacak bir şey yoktur ve aksi şekilde davranan bir varyant da yoktur.

### Her göstergenin anlamı

Platform her göstergenin alanlarının yanında, neyi ölçtüğünü ve genellikle nasıl okunduğunu da yayınlar: kısa bir ad, tek satırlık bir açıklama, değerinin nasıl okunacağı, birimi, tek bir eşiğin her varlıkta aynı anlama gelip gelmediği, olağan aralığı, ilk eşik ve hangi mum uzunluklarında yanıtlandığı. Bunlar yardım kataloğunda `indicators` altında, tek başına `GET /v1/help/indicators` ile ve platform API SDK'sında `platformApiV1IndicatorDetails` olarak gelir. Ayar sayfası koşul seçicisini bunlardan kurar; böylece platformun eklediği bir gösterge oraya açıklamasıyla birlikte gelir.

`sig_` ile başlayan adlar ayar sayfasında kurulan koşullara aittir (bkz. [Ayar sayfasından koşullar](../080-states-and-start.md#ayar-sayfasından-koşullar)). Her kayıt bunları silip yeniden yazar; bu yüzden bu önekle elle yazılmış bir metrik kaybolur.

### Mum uzunluğunu seçmek

Bir ölçümü, adlandırılmış bir periyotla değil, **tek bir mumun uzunluğuyla** istersiniz. Bunu `interval` belirler ve mum uzunluğu hesaplamanın ne kadar geriye baktığını belirler; çünkü her uzunluk kendine ait bir geçmiş tutar.

| `interval` | Her mum | Tutulan mum | Yaklaşık olarak geriye |
| --- | --- | ---: | --- |
| `1m` | 1 dakika | 480 | 8 saat |
| `5m` | 5 dakika | 720 | 2,5 gün |
| `15m` | 15 dakika | 240 | 2,5 gün |
| `1h` | 1 saat | 60 | 2,5 gün |
| `4h` | 4 saat | 504 | 12 hafta |
| `1d` | 1 gün | 240 | 8 ay |
| `1w` | 1 hafta | 34 | 8 ay |

Yedi uzunluk vardır ve `interval` yazmadığınızda kullanılan `5m`'dir. Bu listenin dışındaki bir uzunluk, sessizce yakın bir uzunlukla değiştirilmek yerine reddedilir; böylece bir yazım hatası yanıtlanmaz, yakalanır.

Bazı uzunluklar tam olarak aynı kadar geriye uzanır: `5m`, `15m` ve `1h` aynı 2,5 günü, `1d` ile `1w` ise aynı sekiz ayı kapsar. Son sütundaki bu tekrar bir hata değildir. Aynı erişime sahip uzunluklar, tek ve aynı saklanan geçmişten daha büyük ya da daha küçük mumlara bölünerek oluşturulur; dolayısıyla o geçmişi farklı ayrıntı düzeylerinde kapsarlar. Aralarında seçim yapmak, ne kadar geriye gidileceğini değil, resmin ne kadar ince olacağını seçmektir.

Kısa mumlar daha erken tepki verir ve daha gürültülüdür; uzun olanlar daha durağandır ve daha yavaş döner. Bir gösterge oluşabilmek için kendi mum sayısına ihtiyaç duyar; derin geriye bakışların her uzunlukta sunulmamasının nedeni budur - yukarıdaki tablonun **Mum uzunlukları** sütununa bakın - ve az işlem gören bir varlıkta kısa bir mumun, sunulduğu yerde bile sıklıkla hiçbir şey bildirmemesinin nedeni de budur.

Yukarıdaki sayıların kaç mumun *tutulduğu* olduğunu, kaç mumun halihazırda var olduğunu göstermediğini unutmayın. Yeni listelenmiş bir varlığın geçmişi ancak işlem gördüğü süre kadardır; dolayısıyla iki yüz mum isteyen bir ölçüm, iki yüz mum kapanana kadar boş kalır.

### Bir gösterge tanımlamak

`use` içinde gösterge alanının adını yazın, istediğiniz mum uzunluğunu sabitleyin; tanımın tamamı budur:

```jsonc
"metricsPlatform": {
  "dayMove": {                                          // Ölçümü istediğiniz gibi adlandırın
    "use": "markets.marketIndicators.changePct25_val",   // Hesaplanmış değişim, zaten bir sayı
    "override": { "interval": "1h" }                     // Yirmi beş saatlik mum, yani yaklaşık bir gün
  },
  "emaSlow": {                                           // Daha yavaş bir ölçüm, yani ikinci bir tanım
    "use": "markets.marketIndicators.ema21_val",
    "override": { "interval": "4h" }                     // Yirmi bir adet dört saatlik mum, yani yaklaşık üç gün
  }
}
```

Sizin belirteceğiniz iki seçici vardır ve ikisi de isteğe bağlıdır:

- **`interval`** - yukarıdaki tablodaki gibi tek bir mumun uzunluğu. Yazılmazsa ölçüm `5m` mumlar üzerinde alınır.
- **`indicatorKey`** - tek bir rakamı kendi başına isteyen bir çağıran için tek bir göstergenin adını verir. Bir stratejinin buna ihtiyacı yoktur ve yazmaması daha iyidir: hesaplanan her gösterge tek bir yanıtta gelir ve o yanıtı paylaşmak, tek bir mum uzunluğuna ait birkaç tanımın tek bir isteğe mal olmasını sağlayan şeydir.

Bunların tamamını kullanan, çalıştırılabilir eksiksiz bir profil [`docs/examples/example-platform-indicators.jsonc`](../examples/example-platform-indicators.jsonc) adresindedir.

Bilinmesi gereken birkaç şey:

- **Mum uzunluğu tanıma aittir, ada değil.** Aynı göstergenin iki uzunluğu, aynı fiyatın iki borsası gibi iki ayrı tanımdır - yukarıdaki `dayMove` ile `emaSlow`'un ayrı ölçümler olmasının nedeni budur.
- **Tek bir mum uzunluğunun birkaç göstergesi tek bir isteğe mal olur.** Hepsi aynı yanıttan gelir; dolayısıyla aynı uzunlukta değişimi, ortalamayı ve aralığı tanımlamak üç soru değil, tek bir sorudur. İki uzunluk iki sorudur.
- **Adlar bütün olarak eşleşir.** Bir ifade bir metriği bütün adıyla bulur, nokta da adın parçası sayılır; bu yüzden `dayMove` ile `dayMoveSlow` yan yana durabilir, bir endeks ile kapsamı da.
- **Yanlış yazılmış bir alan sessiz bir hiçlik değil, yükleme hatasıdır.** `markets.marketIndicators.ema_val` profil yüklenirken reddedilir; çünkü geriye bakış süresi adın içine aittir ve platform `ema9_val`, `ema21_val` ve `ema50_val` yayımlar. Adı [referanstan](026-platform-metrics-reference.md) kopyalayın.

## Makro endeksler

Tekil makro serilerin yanı sıra platform **endeksler** de yayımlar - her biri kendi ağırlıklandırma yöntemine sahip, bir varlık sepetinden oluşturulmuş bileşik ölçümler. Üç grup: tek bir endeks, endekslerin listesi ve bir endeksin mum geçmişi.

```jsonc
"metricsPlatform": {
  "cryptoIndex": {
    "use": "macro.macroIndexGet.lastValue",         // Endeksin en son hesaplanan değeri
    "override": { "indexKey": "crypto20" }    // Hangi endeks, sizin tarafınızdan sabitlenir
  },
  "cryptoIndexMove": {
    "use": "macro.macroIndexGet.change24h",         // Bir günde ne kadar hareket ettiği
    "override": { "indexKey": "crypto20" }
  },
  "cryptoIndexBreadth": {
    "use": "macro.macroIndexGet.nrOfConstituents",  // Kaç varlıktan oluştuğu
    "override": { "indexKey": "crypto20" }
  }
}
```

`lastValue`, `change24h` ve `nrOfConstituents` zaten birer sayıdır, dolayısıyla indirgemeye ihtiyaç duymazlar. Bir endeks, taranan varlıkla değil piyasanın geneliyle ilgilidir; bu yüzden - herhangi bir makro ölçüm gibi - bir turdaki her varlık için aynıdır ve tüm tur için bir kez çekilir.

Yukarıda bağlantısı verilen çalıştırılabilir profil, harekete geçmeden önce bir makro endekse bakar; dolayısıyla ikisini bir arada gösterir.

**Bileşik her rakamda olduğu gibi, kapsama bakın.** Bir avuç varlıktan kurulmuş bir endeks fazla bir şey söylemiyordur ve `nrOfConstituents`, ona yaslanmadan önce bunu kontrol etme yolunuzdur. Yalnızca iki borsadan kurulmuş bir borsalar arası birleşik değer için de aynısı geçerlidir.

**Bazı endeksler başkası tarafından yayımlanır ve bunu söyler.** Fear and Greed endeksi platform tarafından oluşturulmak yerine yayımcısından kaydedilir ve `macro.macroIndexGet.source` bunun kim olduğunu belirtir. Arkasında kaynak olmayan bir endeks, platformun kendi oluşturduğu endekstir. Her iki durumda da değer aynı okunur, ama bir endeks bir girişi yönlendiriyorsa hangisine yaslandığınızı bilmek bir anlık düşünmeye değer.

## Havuz direktifleri

Şimdiye kadarki kategoriler piyasayı ya da kendi işlemlerinizi tanımlıyordu. `pools` farklı bir şeyi tanımlar: **havuzunuzun merkezî olarak tuttuğu, profilin dışında ayarladığınız kontroller.** Bir direktif; bir kill switch, bir kaydırıcı, bir eşik, listeden bir seçim ya da varlık başına talimat tablosudur - havuzda bir kez yazılır, adını yazan her strateji tarafından okunur. Çalışan bir stratejiyi yeniden yayına almadan yönlendirme biçiminiz budur.

Her direktifin havuzunuzun verdiği kısa bir adı vardır ve o adı `override` içinde sabitlersiniz:

```jsonc
"metricsPlatform": {
  "tradingEnabled": {
    "use": "pools.directiveValue.number",           // Değer, düz bir sayı olarak
    "override": { "directiveKey": "trading-on" }    // Hangi direktif, sizin tarafınızdan sabitlenir
  }
}
```

### Her tür nasıl okunur

Bir direktif altı türden biridir ve tür, kullanılabilir değeri hangi alanın taşıdığını belirler. Türün kendisini okumazsınız - tür bir ölçüm olmaktan çok değerin nasıl okunacağını söyler - bu yüzden hangi türü adlandırdığınızı bilmeniz gerekir.

| Tür | `number` | `text` | `entries` |
| --- | --- | --- | --- |
| Switch - açık ya da kapalı | `1` ya da `0` | açık/kapalı etiketi | - |
| Slider - sınırlı, adımlı bir sayı | sayı | sayı ve birimi | - |
| Number - serbestçe girilen sınırlı bir sayı | sayı | sayı ve birimi | - |
| Text - kısa bir metin satırı | *hiçbir şey* | metin | - |
| Select - bildirilen seçeneklerden biri | *hiçbir şey* | seçimin **etiketi** | - |
| Map - adlandırılmış girdiler kümesi | *hiçbir şey* | yalnızca kısa bir özet | girdiler |

Dolayısıyla bir switch, üzerine kapı koymanın en ucuz yoludur; çünkü zaten bir sayıdır:

```jsonc
"states": {
  "gate": {
    "check": "tradingEnabled == 1",
    "onTrue":    "scoopBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"          // Havuzun henüz ayarlamadığı bir direktif bilinmeyene düşer
  }
}
```

Bir seçim metindir, dolayısıyla indirgeme ister; adlandırılmış girdilerden oluşan bir tablo ise birini seçmek için `path` ister:

```jsonc
"metricsPlatform": {
  "riskIsHigh": {                                    // Bir seçim, kapıya indirgenmiş
    "use": "pools.directiveValue.text",
    "override": { "directiveKey": "risk-appetite" },
    "project": { "equals": "Aggressive" }            // O seçim kullanımdaysa 1, değilse 0
  },
  "perAssetCap": {                                   // Bir tablodan tek bir girdi
    "use": "pools.directiveValue.entries",
    "override": { "directiveKey": "asset-caps" },
    "project": { "path": "BTC", "toNumber": true }   // BTC adlı girdi, sayı olarak okunmuş
  }
}
```

### Üç tuzak

- **Bir seçim, anahtarıyla değil etiketiyle eşleşir.** `text`, seçeneğin okunabilir adını taşır; yani havuz onu tanımlarken yazdığı adı, altındaki kısa anahtarı değil. `{ "equals": "Aggressive" }` yazın ve birisi etiketi değiştirirse metriğin eşleşmeyi bırakmasını bekleyin.
- **Bir tablonun `text`'i değer değil, özettir.** Map için `text`, ilk birkaç girdi ve kalanların sayısıdır; kırpılmıştır. Bir listelemenin bir şey gösterebilmesi için oradadır. Ondan asla indirgeme yapmayın - `path` ile birlikte `entries` kullanın.
- **Yol girdi başına sabittir.** `{ "path": "BTC" }` profil yüklenirken tek bir girdiyi adlandırır; dolayısıyla varlık başına talimat tablosu, turun o an ne taradığını izleyemez. Bir metrik bir girdi okur.

`updatedOn`, değerin yanında yayımlanır; böylece bir strateji uzun süredir kimsenin dokunmadığı bir direktife göre hareket etmeyi reddedebilir. Bir direktifi okumak havuzun kendi kotasından harcar ve bu sayfadaki her şeyle aynı koşullarda tazelenir.

## Tazelik ve maliyet

Platform metrikleri, bir ifade onlardan her söz ettiğinde platformdan taze okunmaz. Bu çok fazla istek olurdu. Bunun yerine:

- **Değerler bir programa göre tazelenir.** Tanımlanan her metriğin kendi tazeleme saati vardır. Tazelemeler arasında, her durum kontrolündeki her okuma son tazelemedeki değeri döndürür; maliyetsiz ve beklemesiz. Bir durum kontrolünün bir platform metriğinde asla takılmamasının nedeni budur.
- **Aynı sorular bir kez sorulur.** Aynı makinedeki iki strateji `BTC`'nin birleşik son fiyatını istiyorsa bu tek bir istektir ve ikisi de sonucu okur. Genel veri makinedeki her strateji arasında böyle paylaşılır; dolayısıyla ne kadar çok strateji çalıştırırsanız her biri o kadar ucuza gelir.
- **Toplu istek tek tek olandan otomatik olarak üstündür.** Bir metrik çok sayıda varlık için gerektiğinde strateji, hepsini kapsayan tek bir liste isteğinin maliyetiyle varlık başına birer isteğin maliyetini karşılaştırır ve hangisi ucuzsa onu seçer. Siz seçmezsiniz; profil yüklenirken karar verilir ve varlık listeniz kayda değer biçimde değiştiğinde yeniden gözden geçirilir. Ayrıca bir liste isteği, henüz hiçbir metriğin sormadığı varlıkları da ısıtır; bu yüzden genelde o kazanır.
- **Yalnızca stratejinin üzerinde işlem yapabileceği varlıklar sorulur.** Varlık başına okunan bir değer; profilin adını verdiği varlıklar, dinamik filtrelerinizin geçirdiği varlıklar ve elde tutulan ya da açık emri olan her şey için sorulur - borsanın listelediği her varlık için değil. Bu, bir geçişte sorulabilecekten fazla varlık ediyorsa sonraki geçiş öncekinin kaldığı yerden devam eder ve varlıklar tek seferde sorulmak yerine değerin kendi temposuna yayılır.

**Tazeleme aralığını siz ayarlamazsınız ve ayarlanacak bir şey de yoktur.** Strateji her değer için kendi temposunu belirler ve çalışırken bunu sürekli günceller.

Platformun her değer hakkında söylediğinden yola çıkar. Katalogdaki her değer, gerçekte ne sıklıkla değiştiği bilgisiyle birlikte gelir; dolayısıyla borsalar arası bir fiyat birkaç saniyelik bir döngüyle başlarken bir makro seri saatlik bir döngüyle başlar - siz ikisini de yazmadan.

Oradan gördüğüne göre uyum sağlar:

- **Bir yanıt değişmeden gelmeye devam ettiğinde** aralık adım adım uzar. Sessiz bir varlık, hareketli bir varlığın maliyetine mal olmayı bırakır.
- **Bir yanıt değiştiği anda** aralık başladığı yere geri sıçrar; böylece yeniden canlanan bir değer kademeli olarak değil, hemen yakalanır.
- **Aralık bandının dışına asla çıkmaz.** İstek kotasının izin verdiğinden hızlı gitmez ve başladığı yerin sınırlı bir katından öteye uzamaz. Bir süre sessiz kaldı diye bir değer saatlerce bayat kalmaya kayamaz.

Bilmeye değer iki sonuç:

- **Her platform değerinin kendi istek kotası vardır ve onu okuyan tüm metrikler bunu paylaşır.** Aynı değeri okuyan birkaç metrik tek bir kotadan çeker; dolayısıyla aralıkları o kotanın içine sığacak şekilde birlikte belirlenir. *Aynı şeyi* - aynı değeri ve aynı seçicileri - isteyen metrikler tek bir istektir ve bir kez sayılır. Platform tüm borsaları borsa başına tek bir listede yanıtlıyorsa, o listenin dört farklı borsasına sabitlenmiş metrikler aynı şeyi ister ve tek bir isteğe mal olur; her biri yine kendi borsasının satırını okur. Adres borsayı bir seçici olarak alıyorsa her borsa ayrı bir istektir.
- **Zamanlama asla bir söz değildir.** Mantığınız bir değerin belirli bir saniye sayısından daha eski olmamasına bağlıysa bunu varsaymayın. Bunun yerine stratejinin kendi ölçtüğü bir değerle karşılaştırın.
- **Bir değerin ne kadar taze olduğu ile ne kadar geride olduğu ayrı sorulardır.** Tazeleme, platformun en son ne zaman sorduğunu söyler; cevabın geldiğinde ne kadar eski olduğu hakkında bir şey söylemez. Ücretsiz verilen bir hisse fiyatı çoğunlukla gerçek piyasanın çeyrek saat gerisindedir, yani yeni çekilmiş olabilir ama çoktan değişmiş bir piyasayı anlatır. Bunun geçerli olduğu yerde değerin yanında `sourceDelaySecs` bulunur ve kaç saniye geride olduğunu söyler. Fiyat anlık olduğunda bu alan hiç gönderilmez, yani yokluğu bilinmiyor değil, canlı demektir. Varlık fiyatları canlıdır ve bu alanı taşımaz; gecikmeli bir kaynaktan gelen hisse fiyatları kendi gecikmesini taşır. Mantığınız eski bir fiyatta kenarda durmalıysa varsaymak yerine bu değeri okuyup kontrol edin.

## Platformun yayımlamadığı bir ad reddedilir

Platformun yayımlamadığı bir `use` yolu yazarsanız - bir yazım hatası ya da o zamandan beri kaldırılmış bir alan - **profil yüklenmez**. Mesaj tanımın ve yolun adını verir ve strateji başlamaz.

Platformun yayımlamadığı bir ad hiçbir zaman değer üretemez. Yüklenmesine izin verilseydi ona dokunan her kontrol sonsuza dek `onUnknown` dalını izlerdi ve o dal genelde bir atlamaya yönlendiği için strateji hiç harekete geçmezken sağlıklı görünürdü. Yükleme hatası bunun yerine düzeltilecek tanımın adını verir.

Aynısı, platformun okunabilecekler listesine hiç ulaşılamadığında da geçerlidir: profil, kimsenin doğrulayamadığı adlarla başlatılmak yerine reddedilir.

Pratikteki sonuç: **platform bir alanı kaldırdıktan ya da yeniden adlandırdıktan sonra onu kullanan bir profil, bir sonraki yayına alışında yüklenmeyi durdurur.** Güncel ad için [Platform Metrikleri Referansı](026-platform-metrics-reference.md)'na bakın ve tanımı güncelleyin.

## Değer olmadığında

Her ad doğru olsa bile bir platform metriğinin **belirli bir tur için** yine de değeri olmayabilir ve bu bir arıza değil, olağan bir durumdur. Bu iki şekilde olur:

1. **Değer henüz gelmemiştir.** Bir başlangıçtan sonraki ilk turlar, ilk tazeleme tamamlanmadan önce.
2. **Platformun bu öğe için ölçümü yoktur.** Birleşik değeri olmayan, az listelenmiş bir varlık; boşluğu olan bir makro seri; bu varlık için geçerli olmayan bir alan. Bunun *öğeyle* ilgili olduğunu, metrikle değil, unutmayın: ölçüm vardır, yalnızca bu varlığın altında bir şey yoktur ve profili düzenlemek bunu değiştirmez.

Her iki durumda da metriğin o tur için değeri olmaz, ona dokunan her kontrol **bilinmeyen** olarak değerlendirilir ve durum makinesi `onUnknown` dalını izler. O dal, "söyleyemedim"in stratejiniz için ne anlama gelmesi gerektiğine karar verdiğiniz yerdir. Üç dalın nasıl yönlendirildiği için bkz. [Durumlar ve Başlangıç](../080-states-and-start.md) ve atlamak yerine yerel olarak hesaplanan bir yedeğe sahip bir [alternatif metriğin](060-alternative-metrics.md) daha iyi bir yanıt olup olmadığını değerlendirin.

İyi bir alışkanlık: bir platform metriğine dokunan her duruma, daha ilk turda görmekten memnun olacağınız bir `onUnknown` verin.

## Platform metriklerini başka yerlerde kullanmak

Platform metrikleri bağımlılık zincirinde basit ve türetilmiş metriklerin arasında yer alır:

```
sabit → basit → platform → türetilmiş → fonksiyonel → zamansal → alternatif → final
```

Dolayısıyla sağdaki her şey onları kullanabilir:

```jsonc
"metricsFunctional": {
  "dislocationPct": "100.0 * (marketSummary.lastPrice / aggLast) - 100.0"   // Borsamın borsalar arası birleşik değerin ne kadar altında durduğu, yüzde olarak
},

"metricsTemporal": {
  "domWindow": {                       // Bir platform metriğini diğer metrikler gibi hareketli pencerede takip et
    "use":         "usTenYear",
    "binSecs":     300,
    "counts":      12,
    "minimumBins": 3,
    "calculate": { "change": "change" }
  }
}
```

[Limitlerde](../050-limits.md), [özel skorlamada](../090-custom-scoring.md), [raporlamada](../130-reporting.md) ve bir parametresi değiştirilmiş ikinci bir kopya istediğinizde bir [türetilmiş metriğin](030-derived-metrics.md) `use` hedefi olarak da geçerlidirler.

## Nelere dikkat etmeli

- **Adlar profilin tamamında benzersiz olmalıdır.** Başka bir metriğin halihazırda aldığı bir platform metrik adı, profil yüklenirken reddedilir. Yalnızca başka bir adın *içinde geçen* bir ad sorun değildir — ifadeler tam adları bağlar — ama kısa ve ayırt edici olan yine de kısa ve genel olandan iyidir. Kuralların tamamı için bkz. [Bir metriği adlandırmak](README.md#bir-metriği-adlandırmak).
- **Tazeleme zamanlaması sizin ayarınız değildir ve bir söz de değildir.** Strateji, platformun her değer için yayımladığı tempodan başlar ve bunu değerin gerçekte ne sıklıkla değiştiğine göre uyarlar. Zamanlama stratejiniz için önemliyse belirli bir tazelik varsaymayın.
- **Yanlış ya da kaldırılmış bir ad profili durdurur; tek bir varlık için eksik bir ölçüm durdurmaz.** Platformun yayımlamadığı bir yol yüklemede reddedilir; çünkü hiçbir zaman değer üretemez. Basitçe ölçümü olmayan bir varlık farklıdır - metrik sorunsuzdur, o öğede bir şey yoktur ve kontrol bilinmeyen dalını izler. Geri çekilmiş bir platform bağlantısı üçüncü bir durumdur: strateji durur ve sizden yeniden yayına almanızı ister.
- **Birleşik değer, ancak kapsamı kadar iyidir.** İki borsadan kurulmuş bir "birleşik değer" pek de birleşik sayılmaz. Mantığınız buna yaslanıyorsa önce bir kapsam alanına bakın: `markets.ticker.nrOfExchanges` tam bu çifti fiyatlayan borsaları, `assets.assetGet.nrOfExchanges` ise varlığı herhangi bir piyasada listeleyen borsaları sayar. XRP/TRY gibi yerel bir para birimiyle kote edilen bir çift, varlığın kendisi neredeyse her yerde listelense bile az borsada bulunur; bu yüzden varlığın ne kadar yaygın listelendiğine bakan bir kapı varlığı okur.
- **Özel kategoriler makinenin değil, stratejinin havuzunu izler.** Bunu genişletemezsiniz ve yapılandırmanıza da gerek yoktur.
- **Yanlış bir `override` yükleme hatasıdır, içindeki yanlış bir *değer* değildir.** Atlanan bir seçici, platformun tanımadığı bir seçici ve borsa başına ölçümü olmayan bir yere sabitlenmiş bir borsa, hepsi profil yüklenirken yakalanır. Doğru yazılmış ama var olmayan bir şeyi gösteren bir seçici - zincir olmayan bir zincir kimliği, platformun listelemediği bir çift - ancak sorularak öğrenilebilir; dolayısıyla değeri olmayan bir metrik olarak ortaya çıkar. Yeni bir platform metriği kalıcı olarak bilinmeyense önce sabitlenen değerleri kontrol edin.

## Sonraki adım

- [Platform Metrikleri Referansı](026-platform-metrics-reference.md) - her kategorinin, alan grubunun ve alanın üretilmiş listesi; her birinin döndürdüğü değer türüyle birlikte.
- [Türetilmiş Metrikler](030-derived-metrics.md) - bir platform metriği üzerinde de olmak üzere parametreleri değiştirmek.
- [Borsalar Arası Kopukluk](../015-recipes/050-cross-exchange-dislocation.md) - platform verisi olmadan yazılamayacak eksiksiz bir tarif.
