# Basit Metrikler
Basit metrikler, kullanıcıların borsadan ve diğer kaynaklardan herkese açık ve özel veri toplamasını sağlar; belgeleme amacıyla burada (ve profilde) listelenmişlerdir. Parametreleri değiştirilebilir ancak kullanıcılar yeni metrikler ekleyemez. Basit metrikler; türetilmiş, fonksiyonel, zamansal, alternatif ve final metrikler adı verilen daha karmaşık metrikleri kurmak için temeldir (hepsi sonraki bölümlerde açıklanmıştır).

> `metricsSimple` **sabit** bir katalogdur - aşağıdaki gruplar ve alanlar onun tamamıdır ve siz yalnızca bunları açarsınız. Bunun dışındaki ölçümler için [Platform Metrikleri](025-platform-metrics.md), TradeMire platformunun yayımladığı değerlerden oluşan ve her girdiyi kendinizin adlandırdığı bir [açık katalogdur](025-platform-metrics.md#açık-bir-katalog).

```jsonc
"metricsSimple": {
  "marketSummary": {                // Taranan varlığın ilgili marketinin özet bilgilerini (yani market summary) içeren basit metrikler
    "volume": true,                 // 24 saatlik hacim
    "lastPrice": {                  // Son fiyat
      "approximate": true           // Son fiyat mevcut olmadığı takdirde "bidPrice" ve "askPrice" ile kabaca hesaplamaya izin ver
    },
    "bestBid": true,                // En iyi alım (bid) emri fiyatı 
    "bestAsk": true,                // En iyi satış (ask) emri fiyatı
    "bestPriceSideCurrent": true,   // Mevcut taraftaki en iyi fiyat (alımda ise "bestBid" satışta ise "bestAsk")
    "bestPriceSideCross": true,     // Karşı taraftaki en iyi fiyat (alımda ise "bestAsk" satışta ise "bestBid")
    "spreadSimple": true,           // Yüzdelik cinsinden basit makas: (100 * bestBid/bestAsk) - 100
    "lowPrice24H": true,            // Son 24 saat içinde en düşük fiyat (bazı borsalar sağlamayabilir)
    "highPrice24H": true,           // Son 24 saat içinde en yüksek fiyat (bazı borsalar sağlamayabilir)
    "change": true,                 // Son 24 saat içindeki fiyat değişim yüzdeliği (son fiyatın açılış fiyatına göre)
    "partitionPrice": true,         // İlgili markete atanan fiyat parça numarası
    "partitionVolume": true,        // İlgili markete atanan hacim parça numarası
    "partitionSpread": true         // İlgili markete atanan basit makas parça numarası
  },
  "market": {                   // Taranan varlığın ilgili marketinin kısıtlamalarını içeren basit metrikler, örneğin EJD/USDT
    "minPrice": true,           // Minimum izin verilen fiyat, örneğin 0.00000001 USDT
    "minQuantity": true,        // Minimum izin verilen miktar, örneğin 0.1 EJD
    "minTotal": true,           // Minimum izin verilen toplam (fiyat * miktar), örneğin 0.2 USDT
    "tickPrice": true,          // En küçük fiyat adımı, örneğin 0.00000001 USDT
    "tickQuantity": true,       // En küçük miktar adımı, örneğin 0.1 EJD
    "tickTotal": true,          // En küçük toplam adımı, örneğin 0.45 USDT
    "digitsPrice": true,        // En küçük fiyat adımının virgülden sonraki basamak sayısı, örneğin 8 basamak
    "digitsQuantity": true,     // En küçük miktar adımı virgülden sonraki basamak sayısı, örneğin 1 basamak
    "digitsTotal": true,        // En küçük toplam (fiyat * miktar) adımının virgülden sonraki basamak sayısı, örneğin 2 basamak
    "maxPrice": true,           // Maksimum izin verilen fiyat, örneğin 100.00000000 USDT
    "maxQuantity": true,        // Maksimum izin verilen miktar, örneğin 5000.00 EJD
    "maxTotal": true,           // Maksimum izin verilen toplam (fiyat * miktar), örneğin 1000000.0 USDT
    "feeMakerPercentage": true, // Piyasa yapıcı masrafı (yüzdelik olarak), borsa tarafından bildirilen aksi hâlde varsayılan
    "feeTakerPercentage": true, // Piyasa alıcı masrafı (yüzdelik olarak), borsa tarafından bildirilen aksi hâlde varsayılan
  },
  "vaultPortfolio": {               // Portföyün genel balans durumu ile ilgili basit metrikleri içerir
    "available": true,              // Portföy varlığın işlem yapmaya müsait (emir veya başka işlemlerde kilitlenmeyen) miktarı
    "held": true,                   // Portföy varlığın emir veya diğer işlemler vesilesiyle bloke olan miktarı
    "others": true,                 // Diğer eldeki varlıkların portföy varlığı cinsinden değeri
    "total": true                   // Hesaptaki tüm varlıkların portföy varlığı cinsinden değeri
  },
  "vaultOrders": {                  // Portföyün genel emir durumu ile ilgili basit metrikleri içerir
    "nrOfBoths": true,              // Alım ve satıştaki toplam emir sayısı
    "nrOfBuys": true,               // Alımdaki toplam emir sayısı
    "nrOfSells": true               // Satıştaki toplam emir sayısı
  },
  "vaultBudget": {                  // Portföyün ilgili vault'unda genel bütçe ile ilgili basit metrikleri içerir
    "current": true,                // İlgili vaultta stratejinin tüm varlıklarındaki toplam şu anki kullanılan bütçeyi belirtir
    "target": true                  // İlgili vaultta stratejinin tüm varlıklarındaki toplam hedef bütçeyi belirtir
  },
  "balance": {                      // Taranan ya da kapışılan varlığın balans/bakiye durumu ile ilgili basit metrikleri
    "available": true,              // İlgili varlığın işlem yapmaya müsait (emir veya başka işlemlerde kilitlenmeyen) miktarı
    "held": true,                   // İlgili varlığın emir veya diğer işlemler vesilesiyle bloke olan miktarı
    "total": true,                  // İlgili varlığın eldeki toplam miktarı
    "converted_available": true,    // İlgili varlığın işlem yapmaya müsait miktarının portföy varlığı cinsinden değeri (var olan tüm marketleri geometrik olarak ortalayarak)
    "converted_held": true,         // İlgili varlığın emir veya diğer işlemler vesilesiyle bloke olan miktarının portföy varlığı cinsinden değeri (var olan tüm marketleri geometrik olarak ortalayarak)
    "converted_total": true,        // İlgili varlığın eldeki toplam miktarının portföy varlığı cinsinden değeri (var olan tüm marketleri geometrik olarak ortalayarak)
    "avgBuyPrice": true             // İlgili varlığın işlem geçmişine göre ortalama alış fiyatını verir. Hedef varlık EJD ise bu değeri hesaplamak için EJD/USDT işlem geçmişi taranır; değer portföy birimi cinsindendir.
  },  
  "budget": {                       // Taranan ya da kapışılan varlığın bütçe durumu ile ilgili basit metrikleri
    "buyCurrent": true,             // Alım emirleri için kullanılan bütçe
    "buyTarget": true,              // Alım emirleri için hedef bütçe
    "sellCurrent": true,            // Satış emirleri için kullanılan bütçe
    "sellTarget": true,             // Satış emirleri için hedef bütçe
    "keepCurrent": true,            // Emirde durmayıp bekletilen mevcut bütçe
    "keepTarget": true,             // Emirde durmayıp bekletilmesi gereken hedef bütçe
    "sumCurrent": true,             // Alım emirleri ve eldeki varlığın (satışta bekletilen ya da duran) toplam mevcut bütçesi
    "sumTarget": true,              // Alım emirleri ve eldeki varlığın (satışta bekletilen ya da duran) olması gereken hedef bütçesi
    "dust": true                    // Hesaplanan toz bütçe (zira market/pazar limitlerinden dolayı profilde ayarlanandan daha yüksek olabilir)
  },
  "ordersSideCurrent": {            // Taranan mevcut taraf açık emirleri ile ilgili basit metrikleri içerir, örneğin alıma bakıyorsak alım emirleri, satışı tarıyorsak satış emirleri
    "best_price": true,             // Fiyat olarak en iyi emrin (ya da o fiyattaki emirlerin) fiyatı
    "best_quantity": true,          // Fiyat olarak en iyi emrin (ya da o fiyattaki emirlerin) miktarı
    "best_total": true,             // Fiyat olarak en iyi emrin (ya da o fiyattaki emirlerin) toplam değeri (fiyat * miktar)
    "best_rank": true,              // Fiyat olarak en iyi emrin (ya da o fiyattaki emirlerin) emir defterindeki sırası
    "avg_price": {                  // Emirler içinde fiyat olarak belli bir sıralamadaki emirlerin ortalama fiyatını verir 
      "rankStart": 1,               // Kapsanan ilk fiyat seviyesi, en iyi fiyatta 1'den başlayarak sayılır (1 ile 1000 arası)
      "rankEnd": "+"                // Kapsanan son fiyat seviyesi (1 ile 1000 arası) ya da her seviye için "+"
    }, 
    "sum_quantity": {               // Emirler içinde fiyat olarak belli bir sıralamadaki emirlerin toplam miktarını verir
      "rankStart": 1,               // Kapsanan ilk fiyat seviyesi, en iyi fiyatta 1'den başlayarak sayılır (1 ile 1000 arası)
      "rankEnd": "+"                // Kapsanan son fiyat seviyesi (1 ile 1000 arası) ya da her seviye için "+"
    },
    "sum_total": {                  // Emirler içinde fiyat olarak belli bir sıralamadaki emirlerin toplam değerini (fiyat * miktar) verir
      "rankStart": 1,               // Kapsanan ilk fiyat seviyesi, en iyi fiyatta 1'den başlayarak sayılır (1 ile 1000 arası)
      "rankEnd": "+"                // Kapsanan son fiyat seviyesi (1 ile 1000 arası) ya da her seviye için "+"
    },
    "worst_price": true,            // Fiyat olarak en kötü emrin (ya da o fiyattaki emirlerin) fiyatı
    "worst_quantity": true,         // Fiyat olarak en kötü emrin (ya da o fiyattaki emirlerin) miktarı
    "worst_total": true,            // Fiyat olarak en kötü emrin (ya da o fiyattaki emirlerin) toplam değeri (fiyat * miktar)
    "worst_rank": true,             // Fiyat olarak en kötü emrin (ya da o fiyattaki emirlerin) emir defterindeki sırası
    "nrOfOrders": true,             // Toplam kaç adet emir olduğunu verir (bir fiyatta birden fazla emir olabilir ya da olmayabilir)
    "nrOfGroups": true,             // Toplam kaç adet fiyat grubunda emir olduğunu verir
    "newest_durationHours": true,    // En yeni oluşturulan emirden beri geçen süre, saat cinsinden reel sayı olarak
    "oldest_durationHours": true,    // En eski oluşturulan emirden beri geçen süre, saat cinsinden reel sayı olarak
  },
  "ordersSideCross": {              // Taranan mevcut tarafın Karşı tarafının açık emirleri ile ilgili basit metrikleri içerir, örneğin alıma bakıyorsak satış emirleri, satışı tarıyorsak alım emirleri
    "best_price": true,             // Fiyat olarak en iyi emrin (ya da o fiyattaki emirlerin) fiyatı
    "best_quantity": true,          // Fiyat olarak en iyi emrin (ya da o fiyattaki emirlerin) miktarı
    "best_total": true,             // Fiyat olarak en iyi emrin (ya da o fiyattaki emirlerin) toplam değeri (fiyat * miktar)
    "best_rank": true,              // Fiyat olarak en iyi emrin (ya da o fiyattaki emirlerin) emir defterindeki sırası
    "avg_price": {                  // Emirler içinde fiyat olarak belli bir sıralamadaki emirlerin ortalama fiyatını verir 
      "rankStart": 1,               // Kapsanan ilk fiyat seviyesi, en iyi fiyatta 1'den başlayarak sayılır (1 ile 1000 arası)
      "rankEnd": "+"                // Kapsanan son fiyat seviyesi (1 ile 1000 arası) ya da her seviye için "+"
    }, 
    "sum_quantity": {               // Emirler içinde fiyat olarak belli bir sıralamadaki emirlerin toplam miktarını verir
      "rankStart": 1,               // Kapsanan ilk fiyat seviyesi, en iyi fiyatta 1'den başlayarak sayılır (1 ile 1000 arası)
      "rankEnd": "+"                // Kapsanan son fiyat seviyesi (1 ile 1000 arası) ya da her seviye için "+"
    },
    "sum_total": {                  // Emirler içinde fiyat olarak belli bir sıralamadaki emirlerin toplam değerini (fiyat * miktar) verir
      "rankStart": 1,               // Kapsanan ilk fiyat seviyesi, en iyi fiyatta 1'den başlayarak sayılır (1 ile 1000 arası)
      "rankEnd": "+"                // Kapsanan son fiyat seviyesi (1 ile 1000 arası) ya da her seviye için "+"
    },
    "worst_price": true,            // Fiyat olarak en kötü emrin (ya da o fiyattaki emirlerin) fiyatı
    "worst_quantity": true,         // Fiyat olarak en kötü emrin (ya da o fiyattaki emirlerin) miktarı
    "worst_total": true,            // Fiyat olarak en kötü emrin (ya da o fiyattaki emirlerin) toplam değeri (fiyat * miktar)
    "worst_rank": true,             // Fiyat olarak en kötü emrin (ya da o fiyattaki emirlerin) emir defterindeki sırası
    "nrOfOrders": true,             // Toplam kaç adet emir olduğunu verir (bir fiyatta birden fazla emir olabilir ya da olmayabilir)
    "nrOfGroups": true,              // Toplam kaç adet fiyat grubunda emir olduğunu verir,
    "newest_durationHours": true,    // En yeni oluşturulan emirden beri geçen süre, saat cinsinden reel sayı olarak
    "oldest_durationHours": true,    // En eski oluşturulan emirden beri geçen süre, saat cinsinden reel sayı olarak
  },
  "ordersSideBuy": {
    // ...
    // "ordersSideCurrent" metrik grubundakine benzer metrikler ama daima alım tarafında hesaplama
    // ...
  },
  "ordersSideSell": {
    // ...
    // "ordersSideCurrent" metrik grubundakine benzer metrikler ama daima satış tarafında hesaplama
    // ...
  },
  "depthSideCurrent": {             // Taranan mevcut taraf emir defteri ile ilgili basit metrikleri içerir, örneğin alıma bakıyorsak alım (bids) emirleri, satışı tarıyorsak satış (asks) emirleri
    "avg_price": {                  // Emir defterinde belli bir sıralama aralığı ve filtreye göre ortalama fiyatı verir
      "rankStart": 1,               // Kapsanan ilk fiyat seviyesi, en iyi fiyatta 1'den başlayarak sayılır; negatif bir sıra en kötü seviyeden geriye sayar (-1 en kötü seviyedir)
      "rankEnd": "+",               // Kapsanan son fiyat seviyesi, aynı biçimde sayılır, ya da her seviye için "+"
      "count": 1,                   // [İsteğe bağlı] İlk seviyeden itibaren en fazla bu kadar seviye (1 ile 1000 arası); rankEnd daha önce gelirse orada durur. Burada 1 yalnızca en iyi seviyeyi okur
      "my": true,                   // Benim emirlerimi (varsa) dikkate alsın
      "others": true                // Diğerlerinin emirlerini dikkate alsın
    },
    "sum_quantity": {               // Emir defterinde belli bir sıralama aralığı ve filtreye göre toplam miktarı verir
      "rankStart": 1,               // Kapsanan ilk fiyat seviyesi, en iyi fiyatta 1'den başlayarak sayılır; negatif bir sıra en kötü seviyeden geriye sayar (-1 en kötü seviyedir)
      "rankEnd": "+",               // Kapsanan son fiyat seviyesi, aynı biçimde sayılır, ya da her seviye için "+"
      "count": 1,                   // [İsteğe bağlı] İlk seviyeden itibaren en fazla bu kadar seviye (1 ile 1000 arası); rankEnd daha önce gelirse orada durur. Burada 1 yalnızca en iyi seviyeyi okur
      "my": true,                   // Benim emirlerimi (varsa) dikkate alsın
      "others": true                // Diğerlerinin emirlerini dikkate alsın
    },
    "sum_total": {                  // Emir defterinde belli bir sıralama aralığı ve filtreye göre toplam değeri (fiyat * miktar) verir
      "rankStart": 1,               // Kapsanan ilk fiyat seviyesi, en iyi fiyatta 1'den başlayarak sayılır; negatif bir sıra en kötü seviyeden geriye sayar (-1 en kötü seviyedir)
      "rankEnd": "+",               // Kapsanan son fiyat seviyesi, aynı biçimde sayılır, ya da her seviye için "+"
      "count": 1,                   // [İsteğe bağlı] İlk seviyeden itibaren en fazla bu kadar seviye (1 ile 1000 arası); rankEnd daha önce gelirse orada durur. Burada 1 yalnızca en iyi seviyeyi okur
      "my": true,                   // Benim emirlerimi (varsa) dikkate alsın
      "others": true                // Diğerlerinin emirlerini dikkate alsın
    },
    "estimatedPrice": {             // Belli bir bütçe (ana varlık üstte USDT ise örneğin USDT cinsinden) tüketilmesi halinde emir defterindeki fiyatın ne olacağını tahmin eder
      "budget": "100%",             // İlgili varlığa atanmış bütçenin göreceli olarak hepsini (yani "100%") kullanmış say. Alternatif olarak mutlak bir bütçe değeri de verilebilir örneğin 1000 USDT
      "othersOnly": true            // Sadece diğerlerinin emirlerini kaideye al (true), aksi hâlde (false) tüm emir defteri yani diğerleri ve bizim emirler tüketilir  
    },
    "estimatedQuantity": {          // Yüzdelik olarak belli bir fiyat sallantısı için o varlıktan ne kadar bir miktar gerektiğini tahmin eder, emir defterine bakarak
      "priceShakePercentage": 2.0,  // Hedeflenen fiyat sallantı yüzdeliği
      "othersOnly": true            // Sadece diğerlerinin emirlerini kaideye al (true), aksi hâlde (false) tüm emir defteri yani diğerleri ve bizim emirler tüketilir
    },
    "estimatedTotal": {             // Yüzdelik olarak belli bir fiyat sallantısı için o varlıktan ne kadar bir bütçe (fiyat * miktar) gerektiğini tahmin eder, emir defterine bakarak
      "priceShakePercentage": 2.0,  // Hedeflenen fiyat sallantı yüzdeliği
      "othersOnly": true            // Sadece diğerlerinin emirlerini kaideye al (true), aksi hâlde (false) tüm emir defteri yani diğerleri ve bizim emirler tüketilir
    },
    "rankMax": true                 // Emir defterinde ilgili tarafta toplam kaç adet fiyat grubu (sıra ya da rank) olduğunu hesaplar (emir defteri büyük olsa da borsalar kaynak ve API sınırlamaları nedeniyle sınırlı sayıda derinlik döndürebilir)
  },
  "depthSideCross": {               // Taranan mevcut tarafın emir defterinin Karşı tarafı ile ilgili basit metrikleri içerir, örneğin alıma bakıyorsak satış (asks) emirleri, satışı tarıyorsak alım (bids) emirleri
    "avg_price": {                  // Emir defterinde belli bir sıralama aralığı ve filtreye göre ortalama fiyatı verir
      "rankStart": 1,               // Kapsanan ilk fiyat seviyesi, en iyi fiyatta 1'den başlayarak sayılır; negatif bir sıra en kötü seviyeden geriye sayar (-1 en kötü seviyedir)
      "rankEnd": "+",               // Kapsanan son fiyat seviyesi, aynı biçimde sayılır, ya da her seviye için "+"
      "count": 1,                   // [İsteğe bağlı] İlk seviyeden itibaren en fazla bu kadar seviye (1 ile 1000 arası); rankEnd daha önce gelirse orada durur. Burada 1 yalnızca en iyi seviyeyi okur
      "my": true,                   // Benim emirlerimi (varsa) dikkate alsın
      "others": true                // Diğerlerinin emirlerini dikkate alsın
    },
    "sum_quantity": {               // Emir defterinde belli bir sıralama aralığı ve filtreye göre toplam miktarı verir
      "rankStart": 1,               // Kapsanan ilk fiyat seviyesi, en iyi fiyatta 1'den başlayarak sayılır; negatif bir sıra en kötü seviyeden geriye sayar (-1 en kötü seviyedir)
      "rankEnd": "+",               // Kapsanan son fiyat seviyesi, aynı biçimde sayılır, ya da her seviye için "+"
      "count": 1,                   // [İsteğe bağlı] İlk seviyeden itibaren en fazla bu kadar seviye (1 ile 1000 arası); rankEnd daha önce gelirse orada durur. Burada 1 yalnızca en iyi seviyeyi okur
      "my": true,                   // Benim emirlerimi (varsa) dikkate alsın
      "others": true                // Diğerlerinin emirlerini dikkate alsın
    },
    "sum_total": {                  // Emir defterinde belli bir sıralama aralığı ve filtreye göre toplam değeri (fiyat * miktar) verir
      "rankStart": 1,               // Kapsanan ilk fiyat seviyesi, en iyi fiyatta 1'den başlayarak sayılır; negatif bir sıra en kötü seviyeden geriye sayar (-1 en kötü seviyedir)
      "rankEnd": "+",               // Kapsanan son fiyat seviyesi, aynı biçimde sayılır, ya da her seviye için "+"
      "count": 1,                   // [İsteğe bağlı] İlk seviyeden itibaren en fazla bu kadar seviye (1 ile 1000 arası); rankEnd daha önce gelirse orada durur. Burada 1 yalnızca en iyi seviyeyi okur
      "my": true,                   // Benim emirlerimi (varsa) dikkate alsın
      "others": true                // Diğerlerinin emirlerini dikkate alsın
    },
    "estimatedPrice": {             // Belli bir bütçe (ana varlık üstte USDT ise örneğin USDT cinsinden) tüketilmesi halinde emir defterindeki fiyatın ne olacağını tahmin eder
      "budget": "100%",             // İlgili varlığa atanmış bütçenin göreceli olarak hepsini (yani "100%") kullanmış say. Alternatif olarak mutlak bir bütçe değeri de verilebilir örneğin 1000 USDT
      "othersOnly": true            // Sadece diğerlerinin emirlerini kaideye al (true), aksi hâlde (false) tüm emir defteri yani diğerleri ve bizim emirler tüketilir  
    },
    "estimatedQuantity": {          // Yüzdelik olarak belli bir fiyat sallantısı için o varlıktan ne kadar bir miktar gerektiğini tahmin eder, emir defterine bakarak
      "priceShakePercentage": 2.0,  // Hedeflenen fiyat sallantı yüzdeliği
      "othersOnly": true            // Sadece diğerlerinin emirlerini kaideye al (true), aksi hâlde (false) tüm emir defteri yani diğerleri ve bizim emirler tüketilir
    },
    "estimatedTotal": {             // Yüzdelik olarak belli bir fiyat sallantısı için o varlıktan ne kadar bir bütçe (fiyat * miktar) gerektiğini tahmin eder, emir defterine bakarak
      "priceShakePercentage": 2.0,  // Hedeflenen fiyat sallantı yüzdeliği
      "othersOnly": true            // Sadece diğerlerinin emirlerini kaideye al (true), aksi hâlde (false) tüm emir defteri yani diğerleri ve bizim emirler tüketilir
    },
    "rankMax": true                 // Emir defterinde ilgili tarafta toplam kaç adet fiyat grubu (sıra ya da rank) olduğunu hesaplar (emir defteri büyük olsa da borsalar kaynak ve API sınırlamaları nedeniyle sınırlı sayıda derinlik döndürebilir)  
  },
  "depthSideBuy": {
    // ...
    // "depthSideCurrent" metrik grubundakine benzer metrikler ama daima alım tarafında hesaplama
    // ...
  },
  "depthSideSell": {
    // ...
    // "depthSideCurrent" metrik grubundakine benzer metrikler ama daima satış tarafında hesaplama
    // ...
  },
  "tradesSideCurrent": {          // Taranan mevcut taraf al/sat işlem geçmişi ile ilgili basit metrikleri içerir, örneğin alıma bakıyorsak geçmiş alımlar, satışı tarıyorsak geçmiş satışlar
    "last_price": true,           // En son işlemdeki fiyat
    "last_quantity": true,        // En son işlemdeki miktar
    "last_total": true,           // En son işlemdeki toplam değer
    "last_durationHours": true,   // En son işlemden beri geçen süre (saat)
    "avg_priceByAge": {           // Ortalama fiyat (zamana göre geriye dönük)
      "mins": 60                  // Son 60 dakika içinde olan işlemlerin ortalamasını al
    },
    "avg_priceByBudget": {        // Ortalama fiyat (bütçeye göre geriye dönük)
      "percentage": 100           // Bütçenin yüzde 100'u (örneğin 10 USDT) kadarki geriye dönük ilgili işlemleri dikkate alarak  ortalama fiyatı bul
    },
    "durationHoursByBudget": {    // Saat cinsinden geçen süre (bütçeye göre geriye dönük)
      "percentage": 100           // Bütçenin yüzde 100'u (örneğin 10 USDT) kadarki geriye dönük ilgili işlemlerden en eskisinden beri geçen süre
    },
    "ownThisHour": true,          // Bu strateji UTC saati başladığından beri bu tarafta işlem yaptıysa ya da bu tarafta hâlâ açık bir emir verdiyse 1, yoksa 0
    "ownToday": true,             // Aynısı, UTC günü başladığından beri
    "ownThisWeek": true,          // Aynısı, UTC haftası pazartesi başladığından beri
    "ownThisMonth": true          // Aynısı, UTC ayı başladığından beri
  },
  "tradesSideCross": {            //  Taranan mevcut tarafın al/sat işlem geçmişinin Karşı tarafı ile ilgili basit metrikleri içerir, örneğin alıma bakıyorsak geçmiş satışlar, satışı tarıyorsak geçmiş alımlar
    "last_price": true,           // En son işlemdeki fiyat
    "last_quantity": true,        // En son işlemdeki miktar
    "last_total": true,           // En son işlemdeki toplam değer
    "last_durationHours": {       // En son işlemden beri geçen süre (saat)
      "ownOnly": false            // true ise yalnızca bu stratejinin verdiği emirlerin işlemlerini sayar; elle yapılanlar ve Vault'u daha önce kullanan bir stratejinin işlemleri sayılmaz
    },
    "avg_priceByAge": {           // Ortalama fiyat (zamana göre geriye dönük)
      "mins": 60                  // Son 60 dakika içinde olan işlemlerin ortalamasını al
    },
    "avg_priceByBudget": {        // Ortalama fiyat (bütçeye göre geriye dönük)
      "percentage": 100           // Bütçenin yüzde 100'u (örneğin 10 USDT) kadarki geriye dönük ilgili işlemleri dikkate alarak  ortalama fiyatı bul
    },
    "durationHoursByBudget": {    // Saat cinsinden geçen süre (bütçeye göre geriye dönük)
      "percentage": 100           // Bütçenin yüzde 100'u (örneğin 10 USDT) kadarki geriye dönük ilgili işlemlerden en eskisinden beri geçen süre
    },
    "ownThisHour": true,          // Bu strateji UTC saati başladığından beri karşı tarafta işlem yaptıysa ya da karşı tarafta hâlâ açık bir emir verdiyse 1, yoksa 0
    "ownToday": true,             // Aynısı, UTC günü başladığından beri
    "ownThisWeek": true,          // Aynısı, UTC haftası pazartesi başladığından beri
    "ownThisMonth": true          // Aynısı, UTC ayı başladığından beri
  },
  "tradesSideBuy": {
    // ...
    // "tradesSideCurrent" metrik grubundakine benzer metrikler ama daima alım tarafında hesaplama
    // ...
  },
  "tradesSideSell": {
    // ...
    // "tradesSideCurrent" metrik grubundakine benzer metrikler ama daima satış tarafında hesaplama
    // ...
  },
  "exchange": {                       // İlgili borsanın geneli ile ilgili basit metrikler içerir
    "volumeOfFeasibleAssets": true,   // Tüm müsait varlıkların (delist olmayan ve market/pazarı olan) ana pazardaki hacimlerinin toplamı (örneğin USDT pazarında)
    "volumeOfSelectedAssets": {       // Parçalamada seçili müsait varlıkların ana pazardaki hacimlerinin toplamı (örneğin USDT pazarında)
      "fixed": true,                  // Sabit varlıkları hesaba kat
      "dynamic": true,                // Dinamik varlıkları hesaba kat
      "none": true                    // Sabit ve dinamik filtresini geçmemiş varlıkları hesaba kat
    },
    "volumeOfUnselectedAssets": {     // Parçalamada seçilmemiş müsait varlıkların ana pazardaki hacimlerinin toplamı (örneğin USDT pazarında)
      "fixed": true,                  // Sabit varlıkları hesaba kat
      "dynamic": true,                // Dinamik varlıkları hesaba kat
      "none": true                    // Sabit ve dinamik filtresini geçmemiş varlıkları hesaba kat
    },
    "volumeOfCompetingAssets": true,  // Kapışılan varlıkların (elde olan ya da emir olan varlıklar) ana pazardaki hacimlerinin toplamı (örneğin USDT pazarında)
    "nrOfListedAssets": true,         // Toplam borsadaki listelenmiş varlık sayısı (ilgili marketi olsun olmasın)
    "nrOfNoMarketAssets": true,       // Toplam borsadaki marketi olmayan varlık sayısı (örneğin EJD varlığı vardır ama EJD/USDT marketi yoksa)
    "nrOfFeasibleAssets": true,       // Toplam borsada müsait varlık sayısı (delist olmayan ve market/pazarı olan)
    "nrOfSelectedAssets": {           // Toplam parçalamada seçili müsait varlık sayısı
      "fixed": true,                  // Sabit varlıkları hesaba kat
      "dynamic": true,                // Dinamik varlıkları hesaba kat
      "none": true                    // Sabit ve dinamik filtresini geçmemiş varlıkları hesaba kat
    },
    "nrOfUnselectedAssets": {         // Toplam parçalamada seçilmemiş müsait varlık sayısı
      "fixed": true,                  // Sabit varlıkları hesaba kat
      "dynamic": true,                // Dinamik varlıkları hesaba kat
      "none": true                    // Sabit ve dinamik filtresini geçmemiş varlıkları hesaba kat
    },
    "nrOfCompetingAssets": true       // Toplam kapışılan varlık sayısı (elde olan ya da emir olan varlıklar)
  },
  "now": {                  // Tür esnasında taranan varlığın kapışmaya başladığı zamanın (yani kapışma esnasında "şu anki" vaktin) ayrıntılarını içerir
    "totalSecs": true,      // Unix zamanı saniye cinsinden (i.e., 1734903655), yani 1 Ocak 1970'den beri geçen saniyeler
    "seconds": true,        // Şu anki zamanın saniyesi (0, 1, ..., 59)
    "minutes": true,        // Şu anki zamanın dakikası (0, 1, ..., 59)
    "hours": true,   			  // Şu anki zamanın saati (0, 1, ..., 23)
    "day": true,            // Şu anki zamanın gün numarası (1, 2, .., 31)
    "dayOfWeek": true,      // Şu anki zamanın haftasının gün numarası (1, 2, .., 7),  örneğin değer 1 ise Pazartesi günü, değer 7 ise Pazardır
    "week": true,				    // Şu anki zamanın yılın bulunduğu hafta numarası (1, 2, ..., 52)
    "month": true,   			  // Şu anki zamanın ayı (1, 2, .., 12), örneğin 1 ise Ocak ve 12 ise Aralıktır
    "year": true  				  // Şu anki zamanın yılı (2022, 2023, ...
  },  
},
```

## Sıra aralıkları
Derinlik gruplarının (`depthSideCurrent`, `depthSideCross`, `depthSideBuy`, `depthSideSell`) ve emir gruplarının (`ordersSideCurrent`, `ordersSideCross`, `ordersSideBuy`, `ordersSideSell`) `avg_price`, `sum_quantity` ve `sum_total` okumaları bir fiyat seviyeleri aralığını, yani [sıraları](../140-glossary.md#sıra) kapsar. Bir derinlik okumasında seviyeler emir defterininkilerdir; bir emir okumasında ise stratejinin kendi emirlerinin fiyatlarıdır.

- Sıralar en iyi fiyatta 1'den başlayarak sayılır: 1. sıra en iyi seviye, 2. sıra bir sonraki seviyedir ve böyle devam eder. `rankStart` ve `rankEnd` ikisi de zorunludur ve `rankStart`, `rankEnd`'den büyük olamaz.
- `rankEnd: "+"` sona kadar her seviyeyi kapsar.
- **Derinlik okumaları:** bir sıra negatif de olabilir ve en kötü seviyeden geriye sayar; `-1` en kötü seviyenin kendisi, `-2` ondan önceki seviyedir. Sıralar -1000 ile 1000 arasındadır ve hiçbir zaman 0 olmaz. `rankStart`, `rankEnd`'den büyük olamayacağı için negatif bir `rankEnd` negatif bir `rankStart` gerektirir; pozitif bir sıradan sona kadar gitmek için `"+"` yazın.
- **Derinlik okumaları:** isteğe bağlı `count`, 1 ile 1000 arasında bir tam sayıdır ve ilk seviyeden itibaren kaç seviyenin kapsanacağını sınırlar. Aralık o kadar seviyeden sonra, ya da daha önce gelirse `rankEnd`'de durur. Sınır istemiyorsanız `count`'u yazmayın; bu kılavuzun önceki bir sürümünün gösterdiği `"count": "+"` reddedilir.
- **Emir okumaları:** sıralar 1 ile 1000 arasındadır (`rankEnd` için `"+"` ile). Negatif bir sıra reddedilir ve `count` okunmaz.

| Aralık | Kapsadığı |
| --- | --- |
| `"rankStart": 1, "rankEnd": 1` | Yalnızca en iyi seviye |
| `"rankStart": 1, "rankEnd": "+", "count": 1` | Yalnızca en iyi seviye (derinlik okumaları) |
| `"rankStart": 1, "rankEnd": "+", "count": 5` | En iyi beş seviye (derinlik okumaları) |
| `"rankStart": 2, "rankEnd": 3` | İkinci ve üçüncü seviyeler |
| `"rankStart": -3, "rankEnd": -1` | En kötü üç seviye (derinlik okumaları) |
| `"rankStart": 1, "rankEnd": "+"` | Her seviye |

En kötü seviye, mekânın döndürdüğü son seviyedir: borsalar derin bir defterin çoğu zaman yalnızca bir kısmını gönderir; bunu `rankMax` gösterir.

## Başka bir vault'tan okumak
Her basit metrik, stratejinin varsayılan vault'undan okur. Birini profilin başka bir vault'undan okumak için alana, onu `targetVault` ile ya da `route` içindeki `vault` ile sabitleyen bir nesne verin. İkisi aynı sabitlemedir ve [`vaults` bloğundan](../200-beyond-spot/010-vaults-and-account-types.md#vaultları-tanımlama--vaults-bloğu) bir vault alias'ı alır:

```jsonc
"marketSummary": {
  "bestBid": { "route": { "vault": "poly" } }   // { "targetVault": "poly" } ile aynı
}
```

Tek bir alanda iki farklı vault adlandırmak profil yüklenirken reddedilir; profilin hiçbir vault'uyla eşleşmeyen bir alias da öyle. Sabitlenmiş bir alan yalnızca o vault'u okur; aynı alanı iki vault'ta okumak için alanı birine bırakın, diğerini bir [türetilmiş metrik](030-derived-metrics.md#hedef-vault) olarak ekleyin. Diğer vault'un portföy varlığında marketi yoksa alan, [Hedef Vault](030-derived-metrics.md#hedef-vault) bölümünün anlattığı gibi o vault'un kendi marketinde okunur.

