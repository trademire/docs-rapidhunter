# Durumlar ve Başlangıç

> Örnekle öğrenmek mi? [Başlangıç Rehberi](012-getting-started.md), iki durumlu bir makine ve başlangıç durumları tanımlayan tam bir profil üzerinden yürütür.

> **Yönlerden biri açıksa zorunludur.** `useBuySide` veya `useSellSide` ayarlayan bir profil `states` tanımlamalıdır; çünkü açılmış bir yönün durum makinesi olmadan başlayacağı bir yer yoktur ve aksi hâlde hiçlikten yürümeye çalışır. Her iki yön de kapalıysa `states` yazılmayabilir.

Durumlar kavramı strateji tasarımının çok temel bir parçasıdır; kullanıcıların hedef varlıklar üzerinde kendi sonlu durum makinelerini tanımlamasına olanak tanır; böylece programlama bilgisi olmadan yüksek hızda sınırsız türde strateji uygulamak mümkün olur. Strateji çalışması sırasında belirli bir turda, borsadaki ilgili tüm varlıklar taranır ve aksiyon almadan önce durumları belirlenmelidir (önce satış yönünde, sonra alış yönünde). Belirli bir varlık için belirli bir turda strateji başlangıç/giriş durumundan (aşağıda açıklanan) başlar ve koşulları kontrol eder; koşulun sonucuna (doğru, yanlış, bilinmeyen) bağlı olarak bir sonraki durum kontrol edilebilir veya bir aksiyon alınabilir. Bu mantık tamamen kullanıcı tarafından tasarlanır. Yapı şu şekildedir:

```jsonc
"states": {
  "wild": {                                       // Keyfi olarak "wild" adında bir durum tanımla
    "check": "potentialGainPercentage >= 10.0",   // Mevcut varlık için "potentialGainPercentage" değerinin 10.0'ı geçip geçmediğini (veya eşit olduğunu) kontrol et
    "onTrue": "competeWild",                      // Kontrol sonucu doğruysa "competeWild" aksiyonunu çalıştır
    "onFalse": "conditional",                     // Kontrol sonucu yanlışsa "conditional" durumuna git
    "onUnknown": "misc.pause"                     // Kontrol sonucu bilinmiyorsa "misc.pause" aksiyonunu yap (yani stratejiyi durdur)
  },
  "conditional": {                                // Keyfi olarak "conditional" adında bir durum tanımla
    "check": "potentialGainPercentage >= 1.0",    // ...
    "onTrue": "misc.pause",                       // ...
    "onFalse": "rush",                            // ...
    "onUnknown": "misc.pause"                     // ...
  },
  "rush": {                                     // Keyfi olarak "rush" adında bir durum tanımla
    "check": "orderLossValue <= orderLossTarget && tradesSideCross.last_durationHours <= 100.0",
    "onTrue": "misc.pause",                     // ...
    "onFalse": "misc.pause",                    // ...
    "onUnknown": "misc.pause"                   // ...
  }
},
```

### Küçük bir uygulamalı örnek

`potentialGainPercentage`'ın `5.0` olarak değerlendirildiği (iki eşik arasında) bir varlık düşünün. Turu izleyelim:

1. `wild`'da başla. `5.0 >= 10.0` kontrolü→ `false`. `onFalse` ile `conditional`'a yönlendir.
2. `conditional`'da `5.0 >= 1.0` kontrolü → `true`. `onTrue` ile `misc.pause`'a yönlendir.
3. Strateji bu varlık için duraklar.

Eğer `potentialGainPercentage` hiç değer almamış olsaydı (örneğin metrik henüz hazır değilken), ilk kontrol `unknown` olur ve varlık `wild` durumundan doğrudan `misc.pause`'a yönlendirilirdi — `conditional`'a hiç ulaşmazdı.

Bu "üstünden geçme" kalıbı — her durumun `onFalse`'unun daha dar bir kontrolüe zincirlenmesi — "önce en agresif durumu dene, sonra giderek daha yumuşak durumları dene" şeklinde ifade etme yoludur.

### Bir durumu dallar arasında paylaşmak

Birden fazla dal aynı duruma çıkabilir; bu dallar tek bir durumdan da çıkabilir, farklı durumlardan da. Böylece her yolun geçtiği bir adım - bir borsa sayısı, bir piyasa rejimi - her dalın altına kopyalanmak yerine bir kez yazılır ve paylaşılır. Aşağıdaki alış yönü, borsa kontrolüne üç ayrı yoldan ulaşır:

```jsonc
"states": {
  "guardLoss": {                                  // Alış yönü buradan başlar
    "check": "openGainPct <= stopLossPct",
    "onTrue": "ordersSideCurrent.cancel_all",
    "onFalse": "gateRegimeOn",                    // İki sonuç da aynı duruma gider
    "onUnknown": "gateRegimeOn"
  },
  "gateRegimeOn": {
    "check": "regimeGate >= 1",                   // Piyasa rejimi filtresi açık mı?
    "onTrue": "gateRegimeTrend",
    "onFalse": "gateVenues",                      // Kapalı: doğrudan borsa kontrolüne
    "onUnknown": "gateVenues"
  },
  "gateRegimeTrend": {
    "check": "btcSpreadPct >= 0",                 // Açık: önce piyasanın yükseliyor olması gerekir
    "onTrue": "gateVenues",                       // ...sonra aynı borsa kontrolü
    "onFalse": "ordersSideCurrent.cancel_all",
    "onUnknown": "ordersSideCurrent.cancel_all"
  },
  "gateVenues": {                                 // Üç daldan ulaşılır, bir kez yazılır
    "check": "venueCount >= minVenues",
    "onTrue": "signalBid",                        // Kapışma aksiyonuyla al
    "onFalse": "ordersSideCurrent.cancel_all",
    "onUnknown": "ordersSideCurrent.cancel_all"
  }
}
```

Bir varlık her yön ve tur için yine tek bir yol yürür; bu yüzden paylaşılan bir durum o yolda bir kez kontrol edilir. Paylaşmak bir durumu iki kez yazmaktan kurtarır, iki kez çalıştırmaz.

### Döngü yok

Bir profilin yapamayacağı şey geri dönmektir. Herhangi bir durumdan dalları izlemek bir aksiyonda bitmelidir; dolayısıyla yolu üzerindeki bir duruma geri dönen bir dal, o kısma hiçbir başlangıç durumu ulaşmasa bile profil yüklenirken reddedilir. Hata, döngüyü kapatan dalı adıyla söyler:

```text
Invalid "states->gateVenues->onFalse" parameter in profile file: it leads back to state "guardLoss", which would loop
```

O dalı bir aksiyona ya da daha ileride bir duruma yönlendirin. Bir dalında kendi adını veren bir durum da aynı şekilde, kendi mesajıyla reddedilir.

Tek bir yürüyüş en fazla 100 durumdan geçer. Bu kadar adımdan sonra hâlâ bir durumda olan bir yol aksiyonsuz biter: bir varlık o tur için başarısız olarak raporlanır, diğer kapsamlar ise hiçbir aksiyon almaz.

## Ayar sayfasından koşullar

Bir katalog stratejisi, mantığının bir kısmını sabit bir kontroldeki sayılar yerine kullanıcısının ayar sayfasında kurduğu koşullar olarak alabilir. Katalog, koşulların gittiği her yer için bir **kanca durumu** belirler; örneğin alış yönünde `checkEntry`. Ayar sayfası bu durumun `check` alanını kullanıcının kurallarından yazar. Durumun `onTrue`, `onFalse` ve `onUnknown` dalları kataloğun yazdığı gibi kalır.

- Her koşul, bir mum uzunluğundaki bir sinyalin bir sayıya göre en fazla veya en az tutulmasıdır. Bir yerin bütün koşulları `&&` ile birleşir ve hepsi sağlanmalıdır.
- Sunulan sinyaller platform API'nin yayımladığı göstergelerden gelir; yeni bir gösterge yayımlandığı anda sunulur: her varlıkta aynı eşiğin aynı anlama geldiği bir okuma olduğu gibi, bir fiyat seviyesi fiyatın ona yüzde farkı olarak, MACD gibi bir yakınsama çizgisi de histogramının fiyata yüzde oranı olarak.
- Bir sinyal, kaç koşul kullanırsa kullansın varlık ve mum uzunluğu başına bir kez okunur. Yalnızca tek bir varlık için okunan bir sinyal (Bitcoin'in trendi gibi) veya tüm piyasa için okunan bir sinyal (Korku ve Açgözlülük endeksi gibi) bütün varlıklar için bir kez okunur.
- Okumalar, değerler ve eşikler `sig_` ile başlayan adlar altında yazılır; her kayıt bunları silip yeniden yazar.
- Koşulsuz bırakılan bir yer hiçbir zaman geçmez: kontrolü `sig_off > 0` olur, `sig_off` da 0 değerinde bir sabittir.
- Bu turda değeri olmayan bir sinyal (yeterli geçmişi olmayan bir gösterge gibi) kontrolü `onUnknown` dalına gönderir. Strateji ilk turunda alımları hangi okumanın beklettiğini, mumları henüz yetmeyen bir platform okuması için de yaklaşık ne zamana kadar beklettiğini bir kez söyler. Böyle bir okuma bir varlığın alımlarını bütün bir gün beklettiğinde bunu, kontrolü ve okumayı adıyla vererek yeniden söyler. Platform ikisini de stratejinin sorunları arasında "Alımlar okumaları bekliyor" uyarısı olarak tutar.

### Tek bir varlık için kendi kuralları

Bir katalog, seçilen her varlığın kendi koşullarını ve bütçesini taşımasına da izin verebilir. Böyle her varlık için ayar sayfası şunları yazar:

- yalnızca o varlığı tutan bir etiket, `fixed.tags` içinde `sig_t_<asset>`, ve etiket başına başlangıç durumları `stateBeginTags` içinde (profil birleşik bloğu kullanıyorsa `stateBegin.asset.tags` içinde);
- etiketin alış başlangıcı olarak bir alış kapısı `sig_g_<asset>`: geçerse hazır ayarın kendi alış başlangıç durumuna devam eder, geçmezse veya bilinmezse varlığın alış emirlerini iptal eder;
- etiketin satış başlangıcı olarak bir satış çıkışı `sig_x_<asset>`: geçerse satar, aksi halde hazır ayarın kendi satış başlangıç durumu çalışır; böylece zarar durdurma yine geçerlidir;
- varlığın bütçesi `budget.byAssetsSpecific` içinde, her varlığın bütçesi gibi sınırlanır.

Varlığın okumaları kendi marketine sabitlenir (`override.pair`); böylece strateji ne kadar varlık işlem görürse görsün her biri bir kez okunur. Bunu sunan bir katalog etiketlerin, başlangıç durumlarının ve varlık başına bütçelerin sahibidir: elle yazılmış olan bir sonraki kayıtta değiştirilir.

## `check` ifadelerindeki operatörler

Yukarıdaki örnekte görüldüğü gibi, belirli bir durumdaki `"check"` yapısıyla bir dizi karşılaştırma yapıyoruz; sonuca bağlı olarak bir sonraki duruma geçiyoruz veya bir aksiyon (basit veya kapışma aksiyonu) gerçekleştiriyoruz. Daha önce belirtildiği gibi, strateji ilgili tüm varlıkları kontrol eder ve gerekli aksiyonlarla varlıkların durumlarını belirler. Kontroller için kullanılabilen karşılaştırma ve diğer desteklenen matematiksel operatörler şunlardır:

| Operatör  | Açıklama  								| Öncelik
|-----------|-----------------------------|-------------------
| `&&`	    | mantıksal VE		  						|  1
| `\|\|`	  | mantıksal VEYA  		        |  2
| `<=`	    | küçük veya eşit 		          |  4
| `>=`	    | büyük veya eşit		        |  4
| `!=`	    | eşit değil 								  |  4
| `==`	    | eşit								  	    |  4
| `>`		    | büyüktür 								|  4
| `<`		    | küçüktür 								  |  4
| `+`		    | toplama 									  |  5
| `-`		    | çıkarma 						    |  5
| `*`		    | çarpma 					    |  6
| `/`		    | bölme 								    |  6
| `^`			  | x'i y'nin kuvvetine yükselt |  7

Daha yüksek öncelik daha sıkı bağlar. Yani `a > b && c < d` `(a > b) && (c < d)` olarak ayrıştırılır ve `a + b * c` `a + (b * c)` olarak ayrıştırılır. Emin olmadığınız her şeyi parantezleyin.

Öte yandan, tüm durum mantığı yukarıdaki yapıda tanımlanmış olsa da, bir varlığı tararken hem satış hem alış yönü için başlangıç/giriş durumlarına ihtiyaç vardır.
```jsonc
"stateBeginBuy": "wild",    // Alış yönünde "wild" durumundan başla, taranan hedef varlık ilgi alanındaysa (fixed, dynamic, vb.)
"stateBeginSell": "wild",   // Satış yönünde "wild" durumundan başla, taranan hedef varlık için yeterli miktarımız varsa
"stateBeginTags": {         // Etiketlenmiş varlıklar için başlangıç durumları müdahaleler için özelleştirilebilir; böylece kullanıcılar bu tür varlıkları tamamen farklı bir mantıkta işleyebilir
  "special": {              // "special" olarak etiketlenmiş varlıklar için özelleştirilmiş başlangıç durumu kullan (KCS varlığının bu doc'ta "special" olarak etiketlendiğini hatırlayın)
    "enabled": true,        // Bu özelleştirmeyi etkinleştir
    "buy": "conditional",   // "special" olarak etiketlenmiş varlıkların alış yönünde "conditional" başlangıç durumunu kullan
    "sell": "conditional"   // "special" olarak etiketlenmiş varlıkların satış yönünde "conditional" başlangıç durumunu kullan
  }
}
```

> **Bir durum `route` almaz.** Hiçbir yer onu okumaz; bu yüzden yazılması sessizce yok sayılmak yerine yüklemede reddedilir. `check`'in okuduğu metrikleri ya da durumun sevk ettiği aksiyonu yönlendirin.

> **Daha ileriye.** Durum makineleri varlık dışı kapsamları da sürer — kontratlar, adresler, tutulan bakiyeler, havuzlar ve hesap türleri. Bu kapsamlar kurallı olarak adlandırılmış giriş durumlarından başlar (`default` veya kontratlar için `long`/`short`/`flat`), varlık kapsamı ise burada belgelendiği gibi `stateBeginBuy` / `stateBeginSell` / `stateBeginTags` kullanmaya devam eder. Bkz. [Vault'lar ve Hesap Türleri](200-beyond-spot/010-vaults-and-account-types.md#kapsam-başına-durum-makinesi-girişi).
