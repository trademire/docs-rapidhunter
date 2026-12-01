# Emir Dağılımları

> Örnekle mi öğreniyorsunuz? [Başlangıç Rehberi](012-getting-started.md) basit bir limit dağılımını ele alır; [Momentum Scalper](015-recipes/020-momentum-scalper.md) tarifi fonksiyonel bir merdiven gösterir; [Risk Yönetimli Grid](015-recipes/040-risk-managed-grid.md) tarifi ise özel bir grid gösterir.

Emir dağılımları, kullanıcıların alış ya da satış yönünde, market ve limit emirleri cinsinden tek ya da birden fazla emir tanımlamasına olanak tanıyan yapılardır. Belirli bir kapışma aksiyonu için (sonraki bölümlerde ayrıntılandırılır) nihai emir dağılımı olarak birden fazla emir dağılımı kullanma olanağı vardır. Strateji bu nihai grid'i hesaplar ve bu istenen nihai dağılıma göre yeni emir(ler) oluşturup oluşturmayacağına ya da mevcut emir(ler)i iptal edip etmeyeceğine karar verir.

## Emir yerleştirme modları

Her limit emri dağılımı, hesaplanan fiyatının genel emir defteriyle nasıl uzlaştırılacağını denetleyen bir `mode` bildirir. Beş mod bir karar tablosu oluşturur:

| Mod | Davranış | Ne zaman kullanılır… |
| --- | --- | --- |
| **`soft`** | Diğerlerinin en yakın mevcut fiyatına otur; yeni fiyat grubu açma. Hiç yoksa yeni bir tane oluştur. | Sırayı *takip etmek*, ona öncülük etmemek istediğinizde. Sabırlı stratejiler. |
| **`softer`** | `soft` gibi, ancak uyan mevcut bir fiyat yoksa (yeni bir tane oluşturmak yerine) mevcut en kötü fiyata düş. | Sıranın arkasında beklemeyi tercih eden çok pasif biriktiriciler. |
| **`hard`** | En yakın diğer fiyatı bir tick geç (o tick'te yeni bir fiyat grubu oluştur). | Sırada ilk olmak istediğinizde. Çoğu scalper ve rekabetçi piyasa yapıcı. |
| **`harder`** | `hard` gibi, ancak uyan mevcut bir fiyat yoksa yeni bir grup oluşturmak yerine en kötü fiyat artı bir tick'te tutun. | Agresif ama kota bilincinde: gereksiz yere tırmandırma. |
| **`direct`** | Yerel olarak hesaplanan fiyatı olduğu gibi kullan, emir defterini yok say. | Fiyat formülü kendi başına anlamlı olduğunda (örn. sabit grid seviyeleri). |

Tek cümlede: `soft` diğerlerini takip eder, `hard` diğerlerini bir tick geçer, `direct` diğerlerini yok sayar. `softer`/`harder` varyantları yalnızca emir defteri normal davranamayacak kadar inceyken devreye giren yedek davranışlarıyla ayrılır.

## Basit Market Emir Dağılımları
Basit market emri dağılımları, kapışmanın her iki yönünde de kullanılabilen tek market emirleri tanımlamak için kullanılır.

```jsonc
"ordersMarketSimple": {   // Basit market emri dağılımları için ana yapı
  "oms01": {              // Keyfi olarak "oms01" adında bir dağılım tanımla 
    "budget": 400.0,      // Hedef varlığa ayrılan bütçeden 400 USDT kullan (yoksa kalan bütçe kadar)
    "side": "buy"         // Yalnızca alış yönünde kullanılabilir
  },
  "oms02": {              // Keyfi olarak "oms02" adında bir dağılım tanımla 
    "budget": "50%",      // Hedef varlığa ayrılan bütçenin %50'sini kullan (yoksa kalan bütçe kadar)
    "side": "both"        // Her iki yönde de kullanılabilir
  }
},
```
## Basit Limit Emir Dağılımları
Basit limit emri dağılımları, kapışmanın her iki yönünde de kullanılabilen tek limit emirleri tanımlamak için kullanılır.

```jsonc
"ordersLimitSimple": {      // Basit limit emri dağılımları için ana yapı
  "ols01": {                // Keyfi olarak "ols01" adında bir dağılım tanımla
    "mode": "hard",         // Emirleri "hard" modunda yerleştir (diğer seçenekler: "soft", "softer", "hard", "harder", "direct"). Yukarıdaki mod tablosuna bakın.
    "limits": {             // Limitleri belirt
      "inherit": true,      // Bu emir dağılımını kullanan aksiyonun sahip olduğu limitleri hesaba kat
      "innerExtra": [       // Bu dağılıma ek iç limitler belirt
        // Boş               
      ],
      "outerExtra": [       // Bu dağılıma ek dış limitler belirt
        // Boş
      ],
      "skippable": [        // Hesaplamada hangi limitlerin atlanabileceğini tanımlar (değeri yoksa ya da sayı değilse), aksi hâlde strateji duraklardı
        // Boş
      ]
    },
    "price": "2.0%",        // İç limitlerin nihai/en kötüsünden %2 daha kötü bir fiyat koy, ancak dış limitlerin nihai/en kötüsünü aşmadan.
    "budget": 4.4,          // Hedef varlığa ayrılan bütçeden 4.4 USDT kullan. "10%" gibi yüzde değerleri de kullanılabilir.
    "side": "both"          // Kapışmanın her iki yönünde de kullanılabilir
  }
},
```

Yukarıdaki yapıda `ols01` dağılımı, iç limitlerin nihai/en kötüsünden `%2` daha kötü, ancak dış limitlerin nihai/en kötüsünü aşmayan bir fiyat üretir. Örneğin alış yönünde nihai iç limit `200` ve nihai dış limit `50` ise, fiyat önce `200 - 200*0.02 = 196` USDT olarak hesaplanır, ardından belirtilen moda göre yaklaştırılır.

Uygulama arayüzü kısıtları nedeniyle çoğu borsanın emir defterinin tamamını sunmadığını unutmayın; `softer`/`harder` varyantlarının var olma sebebi budur - Rapid Hunter'ın temiz bir yaklaştırma yapacak kadarını göremediği durumu ele alırlar.

## Fonksiyonel Limit Emir Dağılımları
Fonksiyonel limit emri dağılımları, fiyat aralığı üretme ve bütçe dağıtma fonksiyonlarına göre tek ya da birden fazla limit emri tanımlamak için kullanılır.

> Çalışılmış örnekler: [Momentum Scalper](015-recipes/020-momentum-scalper.md) (düzgün merdiven) ve [Bütçe Ölçeklendirmeli DCA](015-recipes/030-dca-with-budget-scaling.md) (karesel ağırlıklı merdiven).

```jsonc
"ordersLimitFunctional": {  // Fonksiyonel limit emri dağılımları için ana yapı
  "olf01": {                // Keyfi olarak "ofs01" adında bir dağılım tanımla
    "mode": "soft",         // Emirler için "soft" modunu kullan. Yukarıdaki mod tablosuna bakın.
    "counts": 5,            // Mümkünse en fazla 5 emir üret
    "side": "both",         // Kapışmanın her iki yönünde de kullanılabilir (alış/satış)
    "mergeBelowMinimum": true,  // İsteğe bağlı, yazılmazsa true. Piyasanın en küçük emrinin altında kalan parçalar kendinden önceki parçaya katılır
    "budget": "100%",       // Hedef varlığa ayrılan bütçenin %100'ünü bu dağılıma ayır
    "limits": {             // Limitleri belirt
      "inherit": true,      // Bu dağılımı çağıran kapışma aksiyonunun (sonraki bölümlerde açıklanır) mevcut limitlerini kullan
      "innerExtra": [       // Bu dağılıma ek iç limitler belirt
                            // ...               
      ],
      "outerExtra": [       // Bu dağılıma ek limitler belirt
                            // ...
      ],
      "skippable": [        // Hesaplamada hangi limitlerin atlanabileceğini tanımlar (değeri yoksa ya da sayı değilse), aksi hâlde strateji duraklardı
        // Boş
      ]
    },
    "variable": "x",              // Fiyat ve bütçe üretme fonksiyonları için "x" değişkenini kullan (örn. x = 1, 2, 3, 4, 5). Bir metrik adı olmadığı ve ayrılmış olan "_X" ifadesini içermediği sürece her ad çalışır
    "price": {                    // Emirler arasındaki fiyat aralığı davranışını tanımla
      "gapFunction": "1.0 * x",   // Nihai iç limitten başlayarak emirleri şu aralık fonksiyonuyla yerleştir. Her yinelemede (ilk emir için x = 1, ikinci emir için x = 2, ...) fiyatı bir önceki emrin fiyatından ölçerek kötüleştirir (alış yönünde düşürür, satış yönünde yükseltir); böylece aralıklar birikir
      "unit": "%"                 // Aralıklar bir önceki emrin fiyatının yüzdesi olarak (yani "%") belirtilir; aksi hâlde (yani "val") portföy varlığı USDT cinsinden mutlak değerler dikkate alınır. Özellikle borsadaki tüm varlıklarda kapışırken mutlak değerden kaçınılmalıdır, çünkü USDT beklenmedik fiyat tekliflerine yol açabilir. Sabit varlıklar için ise yararlı olabilir.
    },
    "budgetDistribution": {       // Emirler arasındaki bütçe dağılımı davranışını tanımla
      "enabled": false,           // Etkin değil (false), dolayısıyla bütçe emirlere eşit dağıtılır. Aksi hâlde bütçeyi buradaki tanımlara göre özelleştir.
      "normalize":	true,         // true ise, aşağıdaki "distFunction" tarafından üretilen tüm değerlerin toplamını bütçenin %100'üne normalize eder ve her birinin gerçek bütçesini buna göre hesaplar.
      "distFunction": "1.0 * x",  // Bütçe dağılım fonksiyonunu tanımlar; her yinelemede (ilk emir için x = 1, ikinci emir için x = 2, ...) emrin bütçesini hesaplar 
      "unit": "%"                 // "%", "val" ya da "asset". Dağılım fonksiyonunun ürettiği değerin birimini tanımlar: yüzde (yani "%"), portföy varlığının mutlak değeri (yani "val") ya da kapışılan varlık miktarı cinsinden mutlak değer (yani "asset") kullanılabilir. Genelleme yapılamadığı için, birden fazla varlıkta kapışırken "asset" dikkatle değerlendirilmelidir.
    }
  }
},
```
**Piyasa için fazla küçük parçalar birleştirilir.** Bütçeyi `counts` sayısına paylaştırmak bir parçayı piyasanın en küçük emrinin - ücretler ve yuvarlama sonrası en küçük toplamının ya da en küçük miktarının - altında bırakacaksa, o parça kendinden önceki parçaya katılır; böylece küçük bir bütçe hiç emir vermemek yerine daha az ama daha büyük emirler verir. Konsol kaç parçanın kaç emre dönüştüğünü söyler. Birleştirme, bütçe eşit ya da normalize edilerek paylaştırıldığında uygulanır; bazıları verilemese bile her parçayı tanımlandığı gibi tutmak için `"mergeBelowMinimum": false` yazın. Aşağıdaki özel limit emir dağılımları da aynı şekilde davranır.

**Yetmeyen para tüm merdivene paylaştırılır.** Kalan para parçaların istediğinden azsa, her parça önce birlikte bu paraya ölçeklenir; böylece sığ parçalar parayı tümüyle alıp derin parçaları boş bırakmaz, birleştirme de ölçeklenmiş parçalar üzerinde çalışır. Birleşmiş tek bir emir bile en küçük emrin altında kalıyorsa konsol kalan paranın piyasanın en küçük emrinin altında olduğunu söyler ve platform stratejinin sorunlarında "Cash below market minimum" uyarısını tutar. Fonksiyonel dağılım ayrıca her parçanın emrine yalnızca miktarı piyasanın lot adımına aşağı yuvarlandıktan sonraki tutarı harcar ve kalanı bir sonraki parçaya ekler.

## Özel Limit Emir Dağılımları
Özel limit emri dağılımları, elle tanımlanmış fiyat aralıklarına ve elle tanımlanmış bütçelere göre tek ya da birden fazla limit emri tanımlamak için kullanılır.

> Çalışılmış örnek: [Risk Yönetimli Grid](015-recipes/040-risk-managed-grid.md), elle ayarlanmış aralıklar ve bütçe ağırlıklarıyla 4 seviyeli özel bir grid kullanır.

```jsonc
"ordersLimitCustom": {  // Özel limit emri dağılımları için ana yapı
  "olc01": {            // Keyfi olarak "olc01" adında bir dağılım tanımla
    "mode": "soft",     // Emirler için "soft" modunu kullan. Yukarıdaki mod tablosuna bakın.
    "counts": 5,        // Mümkünse en fazla 5 emir üret
    "side": "both",     // Kapışmanın her iki yönünde de kullanılabilir (alış/satış)
    "mergeBelowMinimum": true,  // İsteğe bağlı, yazılmazsa true. Piyasanın en küçük emrinin altında kalan parçalar kendinden önceki parçaya katılır
    "budget": "100%",   // Hedef varlığa ayrılan bütçenin %100'ünü bu dağılıma ayır
    "limits": {         // Limitleri belirt
      "inherit": true,  // Bu dağılımı çağıran kapışma aksiyonunun (sonraki bölümlerde açıklanır) mevcut limitlerini kullan
      "innerExtra": [   // Bu dağılıma ek iç limitler belirt
                        // ...
      ],
      "outerExtra": [   // Bu dağılıma ek dış limitler belirt
                        // ...
      ],
      "skippable": [    // Hesaplamada hangi limitlerin atlanabileceğini tanımlar (değeri yoksa ya da sayı değilse), aksi hâlde strateji duraklardı
        // Boş
      ]
    },
    "price": {          // Emirler arasındaki fiyat aralığı davranışını tanımla
      "gaps": [         // Yüzde cinsinden özel aralık değerlerini tanımlar. İlk aralık nihai iç limitten, sonraki her biri bir önceki emrin fiyatından alınır; böylece aralıklar birikir. Birden fazla emir ama tek aralık tanımı olduğunda, bu aralık tüm emir fiyatlarına uygulanır.
        10.0            // Her emir hesaplandığında %10 kötüleştir
      ],
      "unit": "%"       // Aralıklar bir önceki emrin fiyatının yüzdesi olarak (yani "%") belirtilir; aksi hâlde (yani "val") portföy varlığı USDT cinsinden mutlak değerler dikkate alınır. Özellikle borsadaki tüm varlıklarda kapışırken mutlak değerden kaçınılmalıdır, çünkü USDT beklenmedik fiyat tekliflerine yol açabilir. Sabit varlıklar için ise yararlı olabilir.
    },
    "budgetDistribution": {  // Emirler arasındaki bütçe dağılımı davranışını tanımla
      "enabled": false,     // Etkin değil (false), dolayısıyla bütçe emirlere eşit dağıtılır. Aksi hâlde bütçeyi buradaki tanımlara göre özelleştir.
      "normalize":	true,   // true ise, "vals" içinde belirtilen tüm değerleri bütçenin %100'üne normalize eder ve gerçek bütçelerini buna göre hesaplar.
      "vals": [             // Bütçe değerlerini tanımlar (normalize edilsin ya da edilmesin, farklı birimlerde). 5 yerine tek bir değer belirtilirse, o değer tüm emirler için varsayılır.
        2, 7, 3, 4, 6       // Beş emrin bütçe dağılımına 2, 7, 3, 4, 6 ata.
      ],
      "unit": "%"         // "%", "val" ya da "asset". Dağılım fonksiyonunun ürettiği değerin birimini tanımlar: yüzde (yani "%"), portföy varlığının mutlak değeri (yani "val") ya da kapışılan varlık miktarı cinsinden mutlak değer (yani "asset") kullanılabilir. Genelleme yapılamadığı için, birden fazla varlıkta kapışırken "asset" dikkatle değerlendirilmelidir. 
    }
  }
},
```

> **Daha ileriye.** Bir emir dağılımı `route` ile spot olmayan bir hesap türüne yönlendirilebilir (örn. bir marjin veya vadeli kovası) ve vadeli emirler `reduceOnly` ayarlayabilir. Yine de vadeli için genellikle bir **pozisyon hedefi** tanımlar ve emirleri stratejinin göndermesine izin verirsiniz - bkz. [Vadeli İşlemler ve Perpetualler](200-beyond-spot/040-futures-and-perpetuals.md) ve [Spot Ötesi genel bakış](200-beyond-spot/README.md).

## Farklı yönlendirilen dağılımlar

Bir piyasanın bir yönünde verilen emirler, oraya ulaşan ilk dağılımın rotasını korur. Bu yüzden bir rekabet aksiyonunun aynı piyasayı hedefleyen ama farklı yönlendirilen (başka bir hesap türü ya da vault, ya da biri `reduceOnly` diğeri değil) iki dağılımı, aynı yönü adlandırdıklarında yüklemede reddedilir; çünkü biri yok sayılırdı.

Zıt yönlerdeki iki böyle dağılım, örneğin bir vadeli pozisyonu açan bir alış ızgarası ile onu kapatan reduce-only bir satış ızgarası, aksiyona yalnızca kontrat kapsamının `long`, `short` ve `flat` durumlarından ulaşıldığında yüklenir; bu durumlar her dağılımı `side` değerinin adlandırdığı yöne yerleştirir. Varlık kapsamı her dağılımı iki yöne de yerleştirdiğinden, aksiyona bir varlık kapsamı başlangıç durumu (alış, satış, yasaklı ya da bir etiketinki) ulaştığında reddedilirler. Bkz. [Vadeli İşlemler ve Perpetualler](200-beyond-spot/040-futures-and-perpetuals.md#manuel-emir-denetimi-isteğe-bağlı).
