# Başlangıç Rehberi

Bu sayfa, ilk Rapid Hunter profilinizi baştan sona yazma sürecinde size eşlik eder. Sonunda derlenen, [sahte mod](140-glossary.md#sahte-mod-fake-mode) altında çalışan ve iki varlık üzerinde — tek kuruş harcamadan — pasif alış emirleri açan bir profiliniz olacak.

Önce [Giriş](005-introduction.md) ve [Temel Kavramlar](008-core-concepts.md)'ı okumuş olmalısınız. [Sözlük](140-glossary.md)'ü başka bir sekmede açık tutun.

Tamamlanan profil [`examples/first-profile.jsonc`](examples/first-profile.jsonc) altında yer alır. Bütününü kopyalayabilir veya okurken bölüm bölüm oluşturabilirsiniz.

## Ne inşa ediyorsunuz

Profil şunu yapacak:

- Yalnızca [alış yönünde](140-glossary.md#alış-yönü) işlem yapacak.
- İki [sabit varlık](140-glossary.md#sabit-varlık) üzerinde çalışacak: `BTC` ve `ETH`.
- Her birine, **en iyi alışın %0.5 altına** tek bir pasif limit emri yerleştirecek.
- Piyasa %0.1'den fazla hareket ettiğinde emri iptal edip yeniden açacak.
- [Sahte modda](140-glossary.md#sahte-mod-fake-mode) çalışacak, böylece hiçbir şey borsaya ulaşmayacak.

Bu, en basit uygulanabilir stratejilerden biridir: piyasanın altında oturur, bir düşüş ümit eder, asla makası geçmez ve siz aracı öğrenirken hiçbir risk almaz.

## Ön koşullar

- Vault tarafından tutulan borsa kimlik bilgileriyle yapılandırılmış Rapid Hunter ikili dosyası veya platform entegrasyonu. (Profil sözdizimi hangi borsa olduğuna bağlı değildir, ancak varlık sembollerinin orada var olması gerekir.)
- JSONC (yorumlu JSON) düzenleyebilen bir metin editörü. VS Code bunu kutudan çıkar çıkmaz yapar.
- Borsada USDT bakiyesi. Sahte mod gerçek emir göndermeyeceği için yalnızca çok küçük bir miktar yeterlidir.

## Adım 1 — Profil iskeleti

Yeni bir `first-profile.jsonc` dosyası oluşturun ve üst seviye ayarlarla başlayın:

```jsonc
{
  "portfolioAsset": "USDT",
  "useBuySide": true,
  "useSellSide": false,
  "fakeMode": true,
  "insistBuySideIfHold": false,
  "radarHours": 0
}
```

Yaptıklarınız:

- **`portfolioAsset: "USDT"`** — Tüm muhasebe ve varsayılan alım-satım çifti son eki USDT'dir. Yani "BTC al" dediğinizde, [market](140-glossary.md#market) `BTC/USDT`'dir.
- **`useBuySide: true` / `useSellSide: false`** — Alış mantığı aktif; satış mantığı kapalı. Strateji elinizde bulunan hiçbir şeyi satmaya çalışmayacak.
- **`fakeMode: true`** — İlk çalıştırmalar için kritik. Rapid Hunter tüm işi yapar (tarama, metrik ölçümü, durum değerlendirmesi, emir *niyeti* hesaplaması) ama gerçek emir aç/iptal isteklerini ve hesabı değiştirecek diğer her aksiyonu bastırır. Vereceği limit emirler stratejinin kendi sanal defterinde tutulur; böylece sonraki turlar onları gerçek emirler gibi görür ve strateji sayfası bunları kasanın gerçek emirlerinden ayrı olarak Sanal İşlem altında listeler. Bir sanal emir, piyasa fiyatına ulaştığında kendi fiyatından gerçekleşir ve bu gerçekleşme kasanın değil, stratejinin kendi bakiye görünümünü değiştirir. Strateji her başlatıldığında ya da ayarları her kaydedildiğinde defter ve gerçekleşmeleri yeniden başlar. Sanal bir çalıştırma her başlatmadan 24 saat sonra kendiliğinden durur, böylece yanlışlıkla sonsuza kadar çalıştıramazsınız; `fakeModeHours` 1 ile 720 saat arasında başka bir süre belirler.
- **`insistBuySideIfHold: false`** — Yeni profiller için standart. "Yalnızca filtrelerimizden geçen varlıkları al; zaten bir kısmını elimizde tutuyoruz diye zorla alma" anlamına gelir.
- **`radarHours: 0`** — Filtreden çıktıktan sonra varlıkları ölçmeye devam etme. Henüz [zamansal metrik](140-glossary.md#zamansal-metrik) kullanmadığımız için bunun etkisi yok; `0`'a ayarlamak niyeti açıkça belirtir.

## Adım 2 — Varlıkları seçin

Rapid Hunter'a hangi marketlere bakacağını söyleyin. Yalnızca BTC ve ETH'den oluşan bir `fixed` varlık listesi kullanacağız:

```jsonc
"forbidden": {},
"fixed": {
  "enabled": true,
  "duplex": false,
  "assetsSpecific": ["BTC", "ETH"]
},
"dynamic": { "enabled": false }
```

- **`forbidden: {}`** — Hiçbir şey yasak değil. (Gerçek stratejilerde `BTC3L` gibi kaldıraçlı tokenları veya bilinen-sorunlu varlıkları hariç tutmak için burayı doldurursunuz.)
- **`fixed.enabled: true`** — Sabit varlık listesini açın.
- **`fixed.duplex: false`** — Bir turda asla aynı varlık üzerinde aynı anda hem alış hem satış yönünde hareket etmeyiz. Sat yönünü zaten global olarak kapattığımız için bu çoğunlukla kozmetiktir, ancak daha güvenli varsayılandır.
- **`fixed.assetsSpecific: ["BTC", "ETH"]`** — Sabit listeye dahil edilecek varlık sembollerinin dizisi.
- **`dynamic.enabled: false`** — Varlıkları dinamik olarak seçme. (Daha sonra çok daha fazla varlık üzerinde çalışmak için fiyat/hacim/makas filtreleriyle bunu etkinleştirebilirsiniz.)

Her alan için ayrıntılar için [Varlıklar ve Bütçe](030-assets-and-budget.md)'ye bakın.

## Adım 3 — Bütçe, bir sabit ve metrikler

Bütçe ayırın ve stratejinin ölçeceği değerleri tanımlayın:

```jsonc
"budget": {
  "portfolio": "100%",
  "dust": 1,
  "default": {
    "compete": 10,
    "max": 10,
    "tolerance": 0,
    "keep": 0
  }
},
"metricsConstant": {
  "passiveBidPct": 0.5
},
"metricsSimple": {
  "marketSummary": {
    "bestBid": true,
    "bestAsk": true
  }
}
```

Olanlar:

- **`budget.portfolio: "100%"`** — Hiçbir varlık USDT portföyünün %100'ünden fazlasını kullanamaz. Toplamı değil, her varlığı sınırlar.
- **`budget.dust: 1`** — Herhangi bir varlıkta tutulan 1 USDT'nin altındaki değer hiç gibi muamele görür.
- **`budget.default.compete: 10`** — Her varlık için aktif kapışmada (emirler + tutmalar) en fazla 10 USDT bulunabilir. İki varlıkla bu, toplam riski 20 USDT ile sınırlar.
- **`metricsConstant.passiveBidPct: 0.5`** — Adlandırılmış bir [sabit](140-glossary.md#sabit-metrik). Bunu durum kontrolümüzde referans alacağız. Sayıyı burada bir kez tanımlayarak, daha sonra profilin her yerinde aramak yerine tek bir yerden değiştirebilirsiniz.
- **`metricsSimple.marketSummary.bestBid` / `bestAsk: true`** — Emir defteri özetinden iki [basit metrik](140-glossary.md#basit-metrik). Rapid Hunter bunları her tur her varlık için çeker. Emrimizi nereye yerleştireceğimizi bilmek için `bestBid`'e ve mevcut makası hesaplamak için `bestAsk`'a ihtiyacımız var.

## Adım 4 — Limitler

Bir [limit](140-glossary.md#limit) bir fiyat sınırı tanımlar. Emir dağılımları bir [iç limit](140-glossary.md#iç-limit)'ten bir [dış limit](140-glossary.md#dış-limit)'e doğru yürür. Pasif alışta bir alım emri için:

- **İç limit** mevcut en iyi alıştır. Asla bunun *üzerine* teklif vermek istemeyiz (makası aşar ve etkili bir piyasa emri olur).
- **Dış limit** belirli bir mesafe aşağıdadır, diyelim ki en iyi alışın %5 altı. Asla bunun *altına* teklif vermek istemeyiz (gerçekleşmek için fazla uzak).

```jsonc
"limitsSimple": {
  "atBestBid": {
    "refMetric": "marketSummary.bestBid",
    "percentageOffset": 0,
    "side": "buy"
  },
  "fivePctBelow": {
    "refMetric": "marketSummary.bestBid",
    "percentageOffset": 5,
    "side": "buy"
  }
}
```

Alış yönünde pozitif bir `percentageOffset`, en iyi fiyattan *uzağa* (yani *aşağıya*) hareket eder. Yani `atBestBid` en iyi alışta kalır ve `fivePctBelow` %5 daha düşüktür. Referans: [Limitler](050-limits.md).

## Adım 5 — Emir dağılımı

Rapid Hunter'a iç limitten %0.5 daha kötü tek bir alım emri yerleştirmesini söyleyin:

```jsonc
"ordersLimitSimple": {
  "passiveBid": {
    "mode": "soft",
    "limits": {
      "inherit": true,
      "innerExtra": [],
      "outerExtra": [],
      "skippable": []
    },
    "price": "0.5%",
    "budget": "100%",
    "side": "buy"
  }
}
```

- **`mode: "soft"`** — Bir sonraki mevcut alıcıyla aynı fiyatta oturur (bir tick ile geçmez). `"hard"` ile karşılaştırın; o agresif olarak bir tick daha iyiye yerleştirir. Tam mod rehberi için [Emir Dağılımları](060-order-distributions.md)'na bakın.
- **`limits.inherit: true`** — Üst kapışma aksiyonunun sağladığı iç/dış limitleri kullan.
- **`price: "0.5%"`** — İç limitten başla, %0.5 daha kötüye git (yani en iyi alışın %0.5 altı).
- **`budget: "100%"`** — Bu tek emir için varlık başına bütçenin tamamını (10 USDT) kullan.
- **`side: "buy"`** — Yalnızca alış yönünde kullanılır.

## Adım 6 — Kapışma aksiyonu

Bir [kapışma aksiyonu](140-glossary.md#kapışma-aksiyonu), limitleri, emir dağılımını ve varlık başına hız/bütçe çarpanlarını durum makinenizin tetikleyebileceği tek bir adlandırılmış aksiyonda birleştirir:

```jsonc
"actionsCompetition": {
  "placePassiveBid": {
    "budgetFactor": 1.0,
    "rateFactor": 1.0,
    "limitsInner": ["atBestBid"],
    "limitsOuter": ["fivePctBelow"],
    "limitsSkippable": [],
    "orderStepPercentage": 0.1,
    "orderCountPerPrice": 1,
    "orderDistribution": ["passiveBid"]
  }
}
```

- **`budgetFactor: 1.0`** — Atanan bütçeyi ölçekleme.
- **`rateFactor: 1.0`** — Varlık başına hız sınırını ölçekleme.
- **`limitsInner: ["atBestBid"]`** — `atBestBid` limitimizi iç sınır olarak kullan.
- **`limitsOuter: ["fivePctBelow"]`** — `fivePctBelow`'u dış sınır olarak kullan.
- **`orderStepPercentage: 0.1`** — Yeni hesaplanan fiyat canlı emirden %0.1'den fazla farklıysa ancak iptal edip yeniden aç. Bu, çalkantıyı düşük tutar.
- **`orderCountPerPrice: 1`** — Tek bir fiyatta birden fazla emrimiz asla olmasın.
- **`orderDistribution: ["passiveBid"]`** — Yukarıda tanımladığımız dağılımı kullan.

## Adım 7 — İki durumlu makine

[Durum makinesi](140-glossary.md#durum) kararların yaşadığı yerdir. İki durum kullanacağız:

1. **`checkSpread`** — yalnızca piyasa makası `passiveBidPct` sabitinin altındaysa hareket et (dar bir makas, %0.5'lik ofsetimizin gerçekçi olduğu anlamına gelir).
2. **`tryPlace`** — kullanmaya çalışmadan önce emir defterinde gerçekten bir en iyi alış olduğunu doğrula.

```jsonc
"states": {
  "checkSpread": {
    "check": "100 * (marketSummary.bestAsk - marketSummary.bestBid) / marketSummary.bestBid <= passiveBidPct",
    "onTrue":    "tryPlace",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  },
  "tryPlace": {
    "check": "marketSummary.bestBid > 0",
    "onTrue":    "placePassiveBid",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
},
"stateBeginBuy": "checkSpread",
"stateBeginSell": "checkSpread"
```

Dikkat edilmesi gereken birkaç şey:

- İlk `check` yüzdesel makastır; iki basit metrikten satır içi hesaplanır ve `passiveBidPct` sabitiyle karşılaştırılır. Durum kontrollerindeki satır içi aritmetik [Fonksiyonel Metrikler](040-metrics/040-functional-metrics.md)'le aynı şekilde çalışır.
- `onUnknown`, bir metriğin henüz hazır olmadığı durumları kapsar (örneğin emir defteri çekilmeden önceki ilk tur). Stratejinin çalışmaya devam etmesi için duraklatmak yerine atlıyoruz.
- `stateBeginSell` ayarlanmış olsa da satış yönü kapalıdır. Strateji bunu hiç değerlendirmez (çünkü `useSellSide: false`), ama şema bunu zorunlu kılar.

## Adım 8 — Hız sınırları ve konsol

İki son dokunuş:

```jsonc
"rateLimitations": {
  "sec": 0.1,
  "min": "+",
  "hour": "+",
  "day": "+"
},
"console": {
  "level": "competing"
}
```

- **`rateLimitations.sec: 0.1`** — Her varlık saniyede en fazla 0.1 kez kapışır (yani 10 saniyede bir). Pasif bir teklif veren için daha hızlı çalışmanın faydası yoktur. Gerçek erişilebilir hız, Rapid Hunter adına Vault tarafından uygulanan borsanın kendi istek sınırlarıyla da sınırlıdır.
- **`console.level: "competing"`** — Bir varlıkta kapışma gerçekleştiğinde bir satır yazdır. Diğer düzeyler: `none`, `basic`, `orderChange`, `detailed`. Burada başlayın; bir şey yanlış görünüyorsa `detailed`'a geçin.

## Çalıştırın

Dosyayı kaydedin ve Rapid Hunter'ı bu profile yönlendirerek başlatın. `fakeMode: true` ile şunu görmelisiniz:

1. Profili tanımlayan bir başlangıç banner'ı.
2. BTC ve ETH için tur başına konsol satırları; bittikleri durumu ve `placePassiveBid` tetiklenip tetiklenmediğini gösterir.
3. İlk turdan 24 saat sonra strateji kendiliğinden durur çünkü sahte mod çalışma süresini sınırlar. Bir saatlik bir çalıştırma için profile `"fakeModeHours": 1` ekleyin.

Ne aramalısınız:

- **İki varlık da `placePassiveBid`'e ulaşıyor** — en azından ara sıra. Hep `misc.skip`'e gidiyorsa makas kontrolünüz çok sıkıdır. `passiveBidPct`'ı `1.0` veya `2.0`'a gevşetin ve tekrar deneyin.
- **"Limit unavailable" duraklatmaları yok** — varsa, hem `atBestBid` hem de `fivePctBelow`'un `marketSummary.bestBid`'e referans verdiğini ve basit metrikler bloğunda `bestBid`'in `true` olarak ayarlandığını iki kez kontrol edin.
- **Mantıklı fiyatlarda emir niyetleri** — konsol her sahte emir için olası fiyatı yazdırır. En iyi alışın yaklaşık %0.5 altında olmalıdır.

Konsol çıktısı sizi memnun ettiğinde, `fakeMode`'u `false` yapın ve mütevazı bütçeyle gerçek emirlerle baştan başlayın.

## Sonraki adımlar

- **Her seferinde tek bir şeyi değiştirin.** `compete`'i `10`'dan `20`'ye yükseltin. `passiveBidPct`'ı `0.5`'ten `0.25`'e sıkıştırın. `mode`'u `"soft"`'tan `"hard"`'a çevirin. Her değişiklik gerçek bir araştırma sorusudur.
- **İkinci bir varlık filtresi ekleyin.** `fixed`'i `dynamic` ile değiştirin ve varlıkları hacim sırasına göre seçin. Bkz. [Dinamik Varlıklar](030-assets-and-budget.md#dinamik-varlıklar).
- **Fiyatı zaman içinde izleyin.** 5 dakikalık bir pencere üzerinde `marketSummary.bestBid` için bir [zamansal metrik](140-glossary.md#zamansal-metrik) tanımlayın. Bkz. [Zamansal Metrikler](040-metrics/050-temporal-metrics.md).
- **Referansa göz atın.** Bu kılavuzun 020–130 bölümleri her parametre grubunu derinlemesine kapsar. Arkanızda Temel Kavramlar ve bu rehberle, bunlar tanıdık olmayan terim duvarları yerine doğal uzantılar olarak okunmalıdır.
- **Spot ötesine geçin (sonra).** Spot işlem rahat hissettirmeye başladığında, [Bölüm II — Spot Ötesi](200-beyond-spot/README.md) marjin, vadeli, fonlama transferleri ve zincir üstü/DEX işlemi ekler — hepsi de az önce öğrendiğiniz aynı profil hattı üzerine kuruludur.
