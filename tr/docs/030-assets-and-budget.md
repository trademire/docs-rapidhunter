# Varlıklar ve Bütçe

> Örnekle öğrenmek mi? [Başlangıç Rehberi](012-getting-started.md), bu alanları kullanan tam bir profil üzerinden yürütür.

Bu bölüm iki bağlı kararı kapsar: stratejinin **hangi varlıkları** dikkate aldığını ve portföyünüzün **ne kadarını** her birine bağlayabileceğini. Varlık seçimi katmanlar halinde gerçekleşir (forbidden → fixed/dynamic → partitions); bütçe daha sonra bir kademeyle (default → hacim parçaları → etiketler → özel varlıklar) tahsis edilir.

## Yasaklı Varlıklar
```jsonc
"forbidden": {
  "newListingDays": 1.2, // 1.2 günden daha yeni listelenen varlıklar yeni listelenmiş kabul edilir, dolayısıyla kapışma olmaz
  "assetsSpecific": {    // Kapışması yasak belirli varlıkların (ve ilgili marketlerin) haritası
    "BTC": "buy",        // BTC için alış yönünde kapışmayı yasakla (örneğin BTC/USDT, BTC/ETH, BTC/DOGE, vb.)
    "ETH_B": "both",     // ETH_B varlığı için her iki yönde (alış ve satış) kapışmayı yasakla
    "XRP_S": "both"      // ..
  },
  "assetsPostfix": {    // Son eki uyan varlıkların kapışmasının yasak olduğunu belirtir
    "3L": "sell",       // İsmi "3L" ile biten varlıklar satış yönünde kapışmayı yasaklanmıştır
    "3S": "both",       // İsmi "3S" ile biten varlıklar her iki yönde kapışmayı yasaklanmıştır
    "4L": "both",       // ...
    "4S": "both"        // ...
  }
},
```

## Sabit Varlıklar
```jsonc
"fixed": {
  "enabled": false,       // Sabit varlıklarda kapışmayı etkinleştirir (`true`) veya devre dışı bırakır (`false`)
  "duplex": true,         // Etkinleştirilirse (`true`) bir varlık aynı anda hem alış hem satış yönünde kapışabilir; aksi halde (`false`) aynı anda yalnızca tek yön
  "onlyPartition": false, // Yalnızca seçilen parçalardaysa sabit varlıklarda kapışmayı etkinleştir
  "onlyDynamic": false,   // Yalnızca fiyat, hacim ve makas dinamik seçim filtrelerinden geçiyorsa sabit varlıklarda kapışmayı etkinleştir
  "outsideAssets": "manage", // Bu listenin dışında tutulan varlıklara ne olacağı: "manage" (varsayılan), "ignore" veya "cancelOrders" - aşağıya bakın
  "assetsSpecific": [     // Kapışılacak sabit varlıklardan oluşan diziyi içerir
    "BTC"                 // BTC için alış ve/veya satış kapışmasına BTC/USDT marketinde izin verilir (USDT portföy varlığı olduğundan), market varsa
  ],
  "assetsPrefixInterval": [ // Hedef borsadaki mevcut varlık listesi için, sabit marketleri seçmek üzere alfabetik filtre uygulanmasına olanak tanır
    "A",                  // İlk harfi A olan varlıklarla alfabetik olarak başla (örneğin A/USDT, B/USDT, ...)
    "C"                   // İlk harfi C olan varlıklara kadar alfabetik olarak bitir (örneğin ,... B/USDT, C/USDT)
  ],
  "tags": {               // Kullanıcıların belirli bir varlık kümesine etiket atamasına olanak tanır
    "special": [          // Keyfi olarak "special" adında bir etiket tanımla
      "KCS"               // "KCS" sembollü varlık "special" olarak etiketlenir
    ]
  }  
},
```

### Varlık adları

Bir varlık adı harf, rakam, alt çizgi, tire ve nokta içerebilir. Böylece bir varlık, örneğin `KXBTCD-26JAN3017-T105000-YES` gibi bir Kalshi sonucu, mekânın yazdığı biçimde yazılabilir. Bu, profilin bir varlığı adlandırdığı her yerde geçerlidir: `fixed.assetsSpecific`, bir etiketin üyeleri, `forbidden.assetsSpecific` ve `budget.byAssetsSpecific` anahtarları ve [hata yönetiminin](110-error-handling.md) varlık listeleri. Kendi seçtiğiniz adlar, yani metrik, limit, durum, aksiyon ve etiket adları, harf, rakam ve alt çizgiyle sınırlı kalır; çünkü bir ifadede tire çıkarma demektir.

### Liste dışındaki varlıklar

Bir vault'un arkasındaki hesap, stratejiye hiç verilmemiş varlıklar tutabilir: elle alınmış varlıklar, listeden çıkarılan varlıklar, önceki bir stratejiden kalanlar. Varsayılan olarak strateji bunları kendi varlıkları gibi yönetir: satış tarafı hesaptaki her varlık üzerinde çalışır ve "cancel all" durumuna yönlenen bir durum, emri kim vermiş olursa olsun o varlıktaki açık emirleri iptal eder. `outsideAssets`, yalnızca adını verdiği varlıklarla işlem yapan bir strateji için bunu değiştirir.

| `outsideAssets` | Liste dışında tutulan bir varlık | Açık emirleri | `portfolio` tabanına sayılır mı |
| --- | --- | --- | --- |
| `"manage"` (varsayılan) | Listedeki bir varlık gibi satılabilir | Durum makinesi tarafından iptal edilebilir | Evet |
| `"ignore"` | Hiç dokunulmaz | Dokunulmaz; varlık listeden çıkarılmadan önce açılanlar da | Hayır |
| `"cancelOrders"` | İşlem görmez | Durum makinesi olmadan, doğrudan bir kez iptal edilir | Hayır |

- "Listede" demek `assetsSpecific` veya `assetsPrefixInterval` demektir. Alışı yasaklanmış listedeki bir varlık listede kalır.
- `"ignore"` veya `"cancelOrders"` altında liste dışındaki bir varlık ölçülmez, platform okuması istemez ve konsolda `outside` olarak gösterilir.
- Anahtar `dynamic.enabled: false` ister. Keşifle bulunan bir varlık alımdan sonra filtrelerden düşebilir ve yine de satılması gerekir; bu yüzden keşif açıkken anahtar `"ignore"` veya `"cancelOrders"` isterse profil reddedilir.
- Zaten tuttuğunuz bir varlığı eklemek, elinizdeki tüm miktarı hesabın ortalama alış fiyatıyla stratejiye verir.

## Dinamik Varlıklar
```jsonc
"dynamic": {
  "enabled": false,     // Dinamik olarak filtrelenen varlıklarda kapışmayı etkinleştirir (`true`) veya devre dışı bırakır (`false`)
  "duplex": true,       // Etkinleştirilirse (`true`) bir dinamik varlık aynı turda hem alış hem satış yönünde kapışabilir; aksi halde (`false`) tek seferde yalnızca tek yön
  "priceMin": 1e-8,     // Minimum fiyat kriteri: 1e-8 (yani 0.00000001), VE
  "priceMax": "+",      // Maksimum fiyat kriteri sınırsız olmalı, VE
  "volumeMin": 0,       // Minimum hacim kriteri 0.0 olmalı
  "volumeMax": "+",     // Maksimum hacim kriteri sınırsız olmalı, VE
  "spreadMin": 1e-8,    // Minimum basit makas %0.00000001 olmalı, VE
  "spreadMax": "+",     // Maksimum basit makas sınırsız olmalı.
  "maxAssets": "+"      // Aynı anda alış için kapışan en fazla bulunan varlık sayısı: pozitif bir tam sayı veya sınır yok için "+" - aşağıya bakın
},
```

**`enabled` `true` olduğunda altı sınırın tamamı zorunludur.** Keşif varlıkları fiyata, hacme ve makasa göre seçer; bu yüzden hangi aralığı istediğini söylemeden keşfi açan bir profil, başkasının seçtiği bir aralıkla çalıştırılmak yerine reddedilir. Tabandan yukarısının tamamını gerçekten istediğiniz yerde "üst sınır yok" için `"+"` kullanın. `dynamic` bloğunu hiç yazmazsanız veya `enabled` değerini `false` yaparsanız sınırlar istenmez.

### Bulunan varlıkları sınırlamak

Varlık başına bir bütçeyle, kırk varlık bulan bir keşif kırk bütçeyi birden işe koyabilir. `maxAssets`, aynı anda alış için kapışan bulunan varlık sayısını sınırlar.

- Pozitif bir tam sayı sınırdır. `"+"` ya da anahtarı hiç yazmamak sınır yok demektir.
- Bakiyesi ya da açık alış emri olan bulunan bir varlık yerini önce korur; ardından zaten yeri olan bir varlık, filtrelerden geçtiği sürece yerini korur. Boş yerler hacmi en yüksek varlıklara gider. Hacimler değiştikçe yerler el değiştirmez; böylece emirler iptal edilip yeniden verilmez.
- Sınırın dışında kalan bir varlık alış yapmaz, ama elinde tuttuğu bakiye yine satılır.
- Seçilmiş varlıklar (liste ile `fixed.enabled`) hiçbir zaman yer tutmaz ve sınırlanmaz.
- Ayar sayfasında, varlıklarını kendisi bulan bir strateji için bu sınırı planın varlık limiti belirler.

### Seçilen varlıklar, likit oldukça

`dynamic.enabled: false` ile birlikte `fixed.onlyDynamic: true`, listedeki varlıklarda yalnızca yukarıdaki altı sınırdan geçtikleri sürece işlem yapar. Sınırların dışına düşen listedeki bir varlık yeniden geçene kadar alış yapmaz, elinde tuttuğu ise yine satılır. Ayar sayfası bunu "Seçtiğim varlıklar, likit oldukça" diye adlandırır.

### Kademeli Parçalama
**Fiyata Göre**
```jsonc
"partitionByPrice": {
  "enabled": false,  // Fiyata göre varlık parçalamasını etkinleştir (`true`) veya kapat (`false`)
  "pieces": 5,       // Tüm varlıkları artan fiyat sırasında 5 eşit üyeli parçaya böl
  "select": [        // Bu parçalardan belirtilen parçaların/dilimlerin varlıklarını seç.
    3,               // 3. parça/dilim
    2                // ...
  ]
},
```

**Hacme Göre**
```jsonc
"partitionByVolume": {
  "enabled": false,    // Hacme göre varlık parçalamasını etkinleştir (`true`) veya kapat (`false`)
  "pieces": 5,         // Daha önce fiyata göre parçaladıktan sonra (yoksa tek parça halindeki tüm varlıklarla), bu verilen varlıkları artan hacim sırasında 5 eşit üyeli parçaya daha böl
  "select": [          // Bu parçalardan belirtilen parçaların/dilimlerin varlıklarını seç. 0 parçası, hacmi 0 veya bilinmeyen varlıkları temsil eden özel/ekstra bir parçadır.
    0,                  // Hacmi olmayan varlıkları seç
    2,                  // 2. parça/dilim seçildi
    3,                  // ...
  ]
},
```

**Makasa Göre**
```jsonc
"partitionBySpread": {
  "enabled": false,    // Basit makasa göre varlık parçalamasını etkinleştir (`true`) veya kapat (`false`)
  "pieces": 2,         // Daha önce fiyat ve hacme göre parçaladıktan sonra (yoksa tek parça halindeki tüm varlıklarla), bu verilen varlıkları artan basit makas sırasında 5 eşit üyeli parçaya daha böl.
  "select": [          // Bu parçalardan belirtilen parçaların/dilimlerin varlıklarını seç. Değerler 1 ile "pieces" arasındadır; hacmin aksine makasın 0 parçası yoktur.
    1,                 // 1. parça/dilim seçildi
    2                  // ...
  ]
},
```

### Hiçbir şeyi parçalamadığınızda seçim ne demektir

Seçim, alım bütçesinin üzerinde yarıştığı aday listesidir. Parçalama bu listeyi daraltır; onu oluşturmaz. **Hiç `partitionBy*` bloğu tanımlamayın ya da hepsini kapalı bırakın, işlem görebilen her varlık seçilir** — fiyata, hacme veya makasa göre süzme yapmayan bir profilden beklenen de budur. Yalnızca hiç işlem göremeyecek varlıklar dışarıda kalır: listeden kaldırılmış, piyasası olmayan, alımı yasaklanmış ya da henüz fiyatı olmayanlar.

`pieces: 1` geçerli bir ayardır, "kapalı" yazmanın bir yolu değil:

- **Fiyat** ve **makasta** tek parça, her şeyi tutan tek bir dilim demektir; `select: [1]` bu temel kontrolleri geçen her varlığı tutar.
- **Hacimde** tek parça ucuz bir ikili süzgeçtir, çünkü 0 parçası hâlâ vardır: `select: [1]` hacim bildiren varlıkları tutar, `select: [0]` yalnızca bildirmeyenleri, `select: [0, 1]` ise her ikisini. Sıralama yapılmadığı için geniş bir varlık listesinde hiçbir maliyeti yoktur.

Bir varlığın dilimi her turda yeniden hesaplanır; dolayısıyla hacmini kaybeden bir varlık 0 parçasına geçer ve 0'ı seçmediyseniz aday listesinden çıkar — daha önce bulunduğu dilimde tutulmaz.

## Bütçe

Bütçe tahsisi bir **öncelik kademesini** izler. Belirli bir varlık için Rapid Hunter katmanları en az spesifikten en spesifiğe yürür ve en spesifik eşleşme kazanır:

```
default → byVolumePartitions → byTags → byAssetsSpecific
```

- **`default`** daha spesifik bir girişle eşleşmeyen her şeye uygulanır.
- **`byVolumePartitions`** listelenen hacim parçasındaki varlıklar için geçersiz kılar.
- **`byTags`** adlandırılmış etiketi taşıyan varlıklar için geçersiz kılar.
- **`byAssetsSpecific`** bireysel varlık sembolleri için geçersiz kılar.

Yani `premium` ile etiketlenmiş *ve* hacim parçası `4`'e uyan *ve* `byAssetsSpecific`'te görünen bir varlık `byAssetsSpecific` bütçesini alır; diğer kurallar ona uygulanmaz. Her kademe seviyesi `compete`, `max`, `tolerance` ve `keep` değerlerini bağımsız olarak geçersiz kılabilir ve **yazmadığınız bir anahtar `default`'taki değeri korur** — yani tek bir rakamı değiştirmek, diğer üçünü yeniden yazmak anlamına gelmez. Görsel için bkz. [bütçe kademesi kavram diyagramı](008-core-concepts.md#bütçe-kademesi).

```jsonc
"budget": {
  "portfolio":  "100%",       // Tek bir varlığın kullanabileceği en yüksek değer; miktar (örneğin `100` USDT) veya portföyün payı (örneğin `"100%"`) olarak
  "dust": 1,                  // Toz değeri 1 USDT olarak tanımla; bu eşiğin altındaki değere sahip varlık var olmamış sayılır.
  "default": {                // Varlık başına varsayılan tüketilebilir bütçe (vault'ta yeterli bütçe varsa ve aşağıda başka bir kısıtlama belirtilmemişse)
      "compete": "5%",        // Alış ve satışta kapışırken portföyün %5'ine kadar tüket
      "max": 200,             // Kapışma miktarı yüzdelik verilmişse, bu parametre USDT cinsinden mutlak portföy değerinde üst sınırı belirler. Üst sınır olmaması için `"+"` kullanın.
      "tolerance": "1%",      // Bir varlıktaki kapışma bütçesi, durum mantığında belirli koşullara bağlı olarak burada tanımlanan tolerans değerine kadar yüzde veya USDT mutlak değer cinsinden geçersiz kılınabilir.
      "keep": 0               // Belirli bir varlığın kapışma veya emirleme olmadan ne kadarının tutulabileceğini tanımlar; mutlak değer veya yüzde formunda (örneğin "10%") olabilir.
  },
  "byVolumePartitions": {     // Hacim parçalarına göre bütçe tahsis eder
    "4": {                    // 4 numaralı parça için tanım
      "compete": 50,          // Toplam alış ve satışa 50 USDT bütçe ayır
      "max": "+",             // Üst sınır yok
      "tolerance": 0.0,       // Bütçeyi aşmak için hiç tolerans yok
      "keep":  10.0           // Varlıktan kenara 10 USDT tut, kapışmasız
    },
    "2": {                    // ..
      "compete": 5,           // ..
      "max": "+", 
      "tolerance": 0.0,
      "keep":  0.0 
    },
    "3": {
      "compete": 10,          // ..
      "max": "+", 
      "tolerance": 0.0,
      "keep":  0.0 
    }
  },
  "byTags": {                 // Etiketli varlıklara göre bütçe tahsis eder (üstteki hacimsel bütçe ayarları çakışırsa geçersiz kılınır)
    "special": {               // "special" etiketi için tahsis tanımla
      "compete": 100,          
      "max": "+",             
      "tolerance": 0.0,       
      "keep":  500.0          
    }
  }, 
  "byAssetsSpecific": {       // Belirli varlıklara göre bütçe tahsis eder (üstteki hacimsel ve etiketsel bütçe ayarları çakışırsa geçersiz kılınır)
    "XRP": {                  // "XRP" varlığı için tahsis tanımla
      "compete": 100,          
      "max": "+",             
      "tolerance": 0.0,       
      "keep":  500.0          
    }
  }
},
```

**`portfolio` toplamı değil, her varlığı sınırlar.** Her senkronizasyonda portföyün değerinden yeniden hesaplanır ve her varlığın `compete` değeri bunun altında tutulur. Varlıklar aynı serbest bakiyeden, önce gelen önce alır mantığıyla alım yapar; bu yüzden birkaç varlık birlikte `portfolio` değerinden fazlasını kullanabilir. Toplamı sınırlamak için `compete` değerini, varlık sayısı çarpı `compete` ayırmaya hazır olduğunuz tutarı aşmayacak şekilde belirleyin.
