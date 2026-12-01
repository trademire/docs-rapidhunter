# Aksiyonlar

> Örnekle öğrenmek mi? [Başlangıç Rehberi](012-getting-started.md), tek bir kapışma aksiyonu tanımlayan tam bir profil üzerinden yürütür.

Aksiyonlar, [durum makinesinin](080-states-and-start.md) yapraklarıdır: koşullarınız bir varlığı belirli bir sonuca yönlendirdiğinde, *yapılan* şey bir aksiyondur. İki tür vardır — **basit aksiyonlar** (emir iptal et, varlığı bu tur için atla, stratejiyi duraklat) ve **kapışma aksiyonları** (limitlere ve bütçeye tabi olarak bir emir kümesi yerleştir veya ayarla).

## Basit Aksiyonlar

Basit aksiyonlar durum mantığında (sonraki bölümlerde açıklanan) kullanılabilir ve belirli bir hedef küme üzerinde gerçekleştirilebilir. Yeni basit aksiyon türleri kullanıcılar tarafından oluşturulamaz, ancak mevcut olanlar mantık için kullanılabilir.

```jsonc
"actionsSimple": {          // Basit aksiyonların yapısı
  "ordersSideCurrent": {    // Mevcut yöndeki emirlerle ilgili aksiyon grubu (alış yönündeyken alış emirleri, satış yönündeyken satış emirleri)
    "cancel_all": true      // Hedef varlığın mevcut yöndeki tüm açık emirlerini iptal et
  },
  "ordersSideCross": {     // Karşı yöndeki emirlerle ilgili aksiyon grubu (alış yönündeyken satış emirleri, satış yönündeyken alış emirleri)
    "cancel_all": true     // Hedef varlığın karşı yöndeki tüm açık emirlerini iptal et
  },
  "misc": {               // Çeşitli basit aksiyonlar
    "skip": true,         // Hedef varlığın mevcut yönünün işlenmesini atla
    "pause": true         // Stratejiyi duraklat
  }
},
```

> **Bir iptal tek bir hesap türüne daraltılamaz.** Bir iptal grubunun içine `accType` yazmak yüklemede reddedilir. İptal henüz hesaba göre kapsamlanmadığı için bu anahtar bir kısıtlama gibi görünürken iptal, varlığın emri bulunan her yüzeye ulaşmaya devam ederdi - bağlı görünen ama hiç devreye girmeyen bir koruma. Devreye girebilene kadar onu kaldırın.

## Kapışma Aksiyonları

Kapışma aksiyonları, kullanıcıların belirli bir hedef üzerinde çeşitli kısıtlar (bütçe, hız/oran, iç ve dış limitler) ile birden fazla emir dağılımı belirtmesine olanak tanır. Kullanıcılar, durumlarda kullanmak üzere birden fazla kapışma aksiyonu tanımlayabilir. Strateji, aksiyon tanımı ve kısıtlamaları tarafından dikte edilen hedef bir emir dağılımı elde etmeye çalışır ve gerekirse değişim karmaşıklığını ve yükünü en aza indirirken borsaya aksiyona uygun emir aksiyonları gönderir.

```jsonc
"actionsCompetition": {       // Kapışma aksiyonlarının ana yapısı
  "competeWild": {            // Keyfi olarak "competeWild" adında bu kapışma aksiyonunu adlandır
    "budgetFactor":  1.2,     // Hedef varlığa atanan bütçeyi 1.2 çarpanı ile çarparak nihai bütçeyi elde et (bütçe, ana "budget" yapısında daha önce dikte edilen tolerans değerlerine tabi olarak artırılabilir veya azaltılabilir)
    "rateFactor":   2.0,      // Hedef varlıkta kapışma hızı verildiğinde, mevcut oranları 2.0 ile çarpıp nihai hız sınırlandırmalarını elde et
    "limitsInner": [          // Aşağıdaki iç limitleri kullan. Birden fazla limitten nihai iç limit, en kötü değer (alış yönünde tüm limitlerin minimumu, satış yönünde maksimumu) dikkate alınarak elde edilir. Limit verilmemişse varsayılan olarak ilgili marketteki en iyi fiyat limit sayılır.
      "limit1Bids",
      "limit1Asks",
      "limitLuckyShot"
    ],
    "limitsOuter": [          // Aşağıdaki dış limitleri kullan. Birden fazla limitten nihai dış limit, en kötü değer (alış yönünde tüm limitlerin maksimumu, satış yönünde minimumu) dikkate alınarak elde edilir
        // Boş
    ],
    "limitsSkippable": [      // Hangi limitlerin hesaplama için atlanabileceğini (değeri yoksa veya sayı olmadığında) tanımlar; aksi halde strateji duraklar
      // Boş
    ],
    "orderStepPercentage": 0.1,   // Hesaplanan veya mevcut emir arasında fiyatta %0.1'den fazla fark yoksa mevcut olanı iptal edip yeni emir oluşturmaya gerek yoktur. Bu parametre, borsaya gönderilen istek ve emir değişikliklerinin sayısını en aza indirmeyi amaçlar; böylece kapışmayı hızlandırır ve yükü azaltır.
    "orderCountPerPrice": 10,     // Belirli bir fiyat grubu için emir dağılımları tarafından 10 adede kadar emir üretilebilir (aksi takdirde gerekli emirler aynı fiyat grubunda daha büyük bir emirde birleştirilir)
    "orderDistribution": [        // Bu aksiyon için aşağıdaki emir dağılımlarını kullan. Bu aksiyon çalıştırıldığında, bu dağılımların hepsini borsada zorunlu olarak yeniden oluşturmaz; bunun yerine hesaplanan hedef emir grid'i ile borsadaki mevcut emirler arasındaki farkı göz önüne alarak gerekli değişiklikleri yapar.
      "ordersLimitFunctional",
      "ordersLimitCustom"
    ]
  }
},
```

**Kontrat kapsamından.** Bir vadeli profilin `long`, `short` ya da `flat` durumundan ulaşılan bir rekabet aksiyonu ya da basit bir emir aksiyonu kontratın baz varlığı için çalışır ve verdiği emirler kontratın rotasını alır. Bkz. [Kapsam başına durum makinesi girişi](200-beyond-spot/010-vaults-and-account-types.md#kapsam-başına-durum-makinesi-girişi); aynı piyasayı farklı rotalarla hedefleyen iki dağılım için de [Emir Dağılımları](060-order-distributions.md#farklı-yönlendirilen-dağılımlar).

**Değişim adımı emirleri nasıl korur.** Bekleyen bir emir, hedefi kendisinden bir değişim adımından daha az uzakta kaldığı sürece, yukarıda ya da aşağıda, yerinde kalır; her hedef en fazla bir bekleyen emri korur ve en yakın çiftler önce eşleşir. Konsol korunan her emri ve hedefini adıyla söyler, örneğin `Keeping the BUY ORDER at 101.2 for the target 101.25 (change step: 0.1012)`.

> **Daha ileriye.** Bunlar iki spot aksiyon türüdür. Spot ötesinde Rapid Hunter, emir-dışı kaynakları bildirilen hedeflere doğru yakınsayan sekiz aksiyon ailesi daha ekler: `actionsTransfer`, `actionsBorrow`, `actionsPosition`, `actionsChain` (ham `contractCallRaw` kaçış kapısı dahil), `actionsDex`, `actionsEarn`, `actionsLending` ve `actionsStaking`. Bkz. [Bölüm II - Spot Ötesi](200-beyond-spot/README.md).
