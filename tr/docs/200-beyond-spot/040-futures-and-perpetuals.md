# Vadeli İşlemler ve Perpetualler

> **Ön koşul:** [Vault'lar ve Hesap Türleri](010-vaults-and-account-types.md). Vadeli, `futures-*` / `perpetuals-*` hesap türlerini, `contract` kapsamını ve `route` niteleyicisini kullanır.

Bir vadeli veya perpetual **pozisyon**, hedefle-ve-yakınsa modelinin en temiz örneğidir. Pozisyon emirlerini elle vermezsiniz; **istediğiniz pozisyonu tanımlarsınız** — taraf, boyut, kaldıraç, marjin modu — ve strateji, canlı pozisyonu ona doğru taşıyan emirleri gönderir.

## Hesap türleri ve kontratlar

Bir vault paralel olarak birkaç vadeli hesap türünü barındırabilir: `futures-usdtm`, `futures-coinm`, `futures-usdcm` ve perpetual swaplar `perpetuals-usdtm` / `perpetuals-coinm`. Her biri `contract` [kapsamında](010-vaults-and-account-types.md#kapsamlar-ve-tarama-birimleri) tarar — tarama birimi `BTCUSDT` gibi bir `contractSymbol`'dür. Her borsa kontratlarını bunlardan biri altında tutar. Binance'in (`BTCUSDT` ve benzerleri, `binance-futures-usdtm` vault'unda), Bybit, OKX, KuCoin, Gate.io, Bitget, MEXC, BingX, Kraken Futures, WhiteBit, Bitfinex, HTX, HitBTC ve Crypto.com'un USDT teminatlı perpetual'ları, vadeli kontratlarının yanında `futures-usdtm` altında işlem görür; `perpetuals-usdtm` ise perpetual'ları ayrı tutan Phemex içindir. Hyperliquid, Backpack ve Coinbase International USDC teminatlı perpetual'larını `futures-usdcm` altında, Deribit her kontratını `perpetuals-coinm` altında, Bybit ise ters (inverse) kontratlarını `futures-coinm` altında işler. Eşleşen yeteneği vault alias'ında tanımlayın (`futures-usdtm` için `capFuturesUSDTM`, `perpetuals-usdtm` için `capPerpetualsUSDTM`, …). Platformun kontrat listesi her kontratı aynı şekilde dosyalar; dolayısıyla orada ya da bir stratejinin kontrat açılır listesinde seçilen bir kontrat, vault'unun onu işlediği hesap türünü taşır: USDT teminatlı bir perpetual `futures-usdtm` altında listelenir.

**Yalnızca vadeli işlem yapan vault'lar.** Binance'in `binance-futures-usdtm` vault'unun ve KuCoin, MEXC, HTX ve Kraken Futures vault'larının spot tarafı yoktur; dolayısıyla onlardan hiçbir şey spot bakiye ya da spot emir istemez. KuCoin, MEXC, HTX ve Kraken Futures vault'ları spot piyasa da listelemez: bir strateji onlarda hiç spot piyasa olmadan başlar, varlık kapsamlarının yürüyeceği bir şey yoktur ve kontrat kapsamları vadeli tarafın verdikleriyle, yani kontrat listesi, pozisyonlar, fonlama okumaları ve vadeli cüzdanla çalışır. Bir spot piyasaya ihtiyaç duyan bir okuma orada kullanılamaz okunur.

**KuCoin ve Kraken Futures'ta Bitcoin.** İki borsa da Bitcoin'i `XBTUSDTM` ve `PF_XBTUSD` gibi kontrat sembollerinde XBT olarak yazar. Vault onu, platformun kontrat listesinin yaptığı gibi BTC olarak okur: bir kontratın bazı ve uzlaşısı, vadeli cüzdan ve fonlama ödemelerinin hepsi BTC der. Kontrat sembolünü borsanın yazdığı gibi, varlığı ise `BTC` olarak yazın. `PI_XBTUSD` perpetual'ı gibi bir Kraken Futures ters (inverse) kontratı, bazında, yani Bitcoin'de uzlaşır.

## Bir kaynak olarak pozisyonlar — `positions` bloğu

Amaçlanan her pozisyon için bir girdi tanımlayın:

```jsonc
"positions": {
  "btcPerpLong": {
    "route":          { "vault": "primary", "accType": "futures-usdtm" },
    "contractSymbol": "BTCUSDT",
    "target": {
      "side":                 "long",           // long | short | flat
      "sizeStrategy":         "fixedNotional",  // fixedNotional | fixedQuantity | fromMetric | fromExpression
      "sizeValue":            "80%",            // bir değer: vadeli hesabın özkaynağının %80'i
      "leverage":             5,
      "marginMode":           "isolated",       // cross | isolated
      "marginAmountStrategy": "fixedNotional",  // yalnızca izole; cross ile reddedilir
      "marginAmountValue":    "50%",            // yalnızca izole, cross ile reddedilir: özkaynağın %50'si, para olarak
      "positionMode":         "one-way"         // one-way | hedge
    },
    "tolerance": { "size": "5%", "leverage": 0, "margin": "5%" }
  }
}
```

| Alan | Anlamı |
| --- | --- |
| `contractSymbol` | Mekânın kontrat tanımlayıcısı (örn. `BTCUSDT`, `BTC-USD-SWAP`). |
| `target.side` | `long`, `short` veya `flat`. `flat`, "bu kontrattan çık" anlamına gelir. Başka herhangi bir değer, `one-way` dahil, yüklemede reddedilir: one-way, hesabın `positionMode` ile ayarlanan pozisyon modudur. |
| `target.sizeStrategy` / `sizeValue` | Kontrat olarak sayılan istenen boyut. `fixedNotional` bir değerdir, uzlaşı para biriminde bir tutar ya da vadeli hesabın özkaynağının bir yüzdesi; bir kontratın değeriyle kontrata çevrilir: doğrusal bir kontratta fiyatı çarpı kontrat büyüklüğü, ters (inverse) bir kontratta kotedeki kontrat büyüklüğü; dolayısıyla bir coin'lik bir kontrat fiyatıyla çevrilir. Fiyat, canlı pozisyonun mark fiyatı ya da hiçbir şey açık değilken kontratın son işlem fiyatıdır; kontrat büyüklüğü vault'un kontrat listesinden gelir, dolayısıyla vault'un henüz listelemediği bir kontrat bir mesajla reddedilir. `fixedQuantity` ve hesaplanmış `fromMetric`/`fromExpression` olduğu gibi kontrattır; hesaplanmış bir boyut, her büyüklükteki kontratı saymak için `position.contractSize`'a bölünür (bkz. [Hesaplanmış bir boyutu kontrat olarak saymak](#hesaplanmış-bir-boyutu-kontrat-olarak-saymak); kontrat kapsamında neyi okuyabildiği için de [Hesaplanmış miktarlar](030-margin-trading.md#hesaplanmış-miktarlar)). |
| `target.leverage` | İstenen kaldıraç. |
| `target.marginMode` | `cross` veya `isolated`; pozisyon açılmadan hemen önce kaldıraçla birlikte gönderilir. `marginAmount*` izole ile zorunludur, cross ile reddedilir. |
| `target.marginAmountStrategy` / `marginAmountValue` | Yalnızca izole: pozisyonun tuttuğu marjin, uzlaşı para biriminde para olarak. `fixedNotional` o kadar paradır ya da vadeli hesabın özkaynağının bir yüzdesidir; hiçbir fiyata bölünmez. |
| `target.positionMode` | `one-way` veya `hedge` (bkz. [Hedge modu](#hedge-modu)). Vadeli hesap, bir çalıştırmadaki ilk açılıştan önce borsada bu moda alınır; bkz. [Pozisyon modu ve marjin modu](#pozisyon-modu-ve-marjin-modu). |
| `tolerance.size` / `leverage` / `margin` | Boyut başına ölü bantlar; içlerinde hiçbir şey gönderilmez. Her biri kendi biriminde bir sayıdır (kontrat, kat, para) ya da hedefin bir yüzdesidir: `"size": "5%"` boyutun hedef boyutun %5'i kadar sapmasına, `"margin": "5%"` hedef marjinin %5'i kadar sapmasına izin verir. `flat` bir hedefin yüzdesi alınacak bir boyutu yoktur, dolayısıyla orada yüzde olarak yazılmış bir boyut toleransı açık kalan her boyutu kapatır. |

### Hesaplanmış bir boyutu kontrat olarak saymak

`fromMetric` ya da `fromExpression` ile hesaplanan bir boyut borsaya kontrat sayısı olarak ulaşır ve bir kontrat, borsasının listelediği kadarını tutar: Binance'in `BTCUSDT`'sinde bir coin, OKX'in `BTC-USDT-SWAP`'ında 0.01 BTC, Gate.io'nun `BTC_USDT`'sinde 0.0001 BTC. `position.contractSize`'a bölün; aynı ifade her borsada aynı büyüklükte bir pozisyon ister:

| Neyden yazıldığı | Kontrat olarak boyut |
| --- | --- |
| Bir değer, doğrusal bir kontratta | `worth / (position.markPrice * position.contractSize)` |
| Bir değer, ters (inverse) bir kontratta | `worth / position.contractSize` |
| Bir coin miktarı | `amount / position.contractSize` |

`position.contractSize`, vault'un kontrat listesinin taşıdığı biçimde bir kontratın büyüklüğüdür: doğrusal bir kontratta bir kontratın tuttuğu baz miktarı, ters bir kontratta kote miktarı, borsanın hiçbir büyüklük vermediği yerde ise 1. Borsaya sorulmadan o listeden okunur; dolayısıyla hiçbir şey açık değilken de yanıt verir, vault'un henüz listelemediği bir kontrat için ise kullanılamaz okunur; `position.contractSize > 0` koşulunu da soran bir `flat` kontrolü bu durumda açmak yerine bekler. Diğer pozisyon okumaları gibi onu da `route.contractSymbol` ile sabitleyin.

Aynı çarpan kontratları yeniden coin'e çevirir: doğrusal bir pozisyon bazından `position.size * position.contractSize` kadar tutar; dolayısıyla `position.size`'dan hesaplanan bir değer ya da izole marjin bu çarpana ihtiyaç duyar, örneğin 3x bir pozisyonun marjini için `abs(position.size) * position.contractSize * position.entryPrice / 3`. Değer olarak yazılmış bir marjin zaten paradır ve kontrat büyüklüğüne ihtiyaç duymaz.

### Yakınsama — `actionsPosition`

```jsonc
"actionsPosition": {
  "reconcileBtcPerp": {
    "positions":  ["btcPerpLong"],
    "rateFactor": 1.0
  }
}
```

> **Burada `limits` bloğu yok.** `actionsPosition` üzerinde onu okuyan hiçbir şey yoktur, bu yüzden tanımlanması, hiçbir zaman devreye girmeyecek bir koruma olarak kabul edilmek yerine yüklemede reddedilir. `perpNearLiq` veya `noOverLeverage` gibi risk korumaları durum `check` ifadesine aittir — aşağıdaki [Pozisyon metrikleri ve risk korumaları](#pozisyon-metrikleri-ve-risk-korumaları) bölümüne bakın. Aynısı `actionsBorrow`, `actionsChain` ve `actionsDex` için de geçerlidir.

Her tur, başvurulan her pozisyon için strateji canlıyı hedefle karşılaştırır ve aradaki farkı kapatanı gönderir:

| Sapma | Gönderilen adım |
| --- | --- |
| Açık pozisyon yok, hedef `flat` değil | Hesabı hedefin pozisyon moduna al (çalıştırma başına bir kez), kaldıracı marjin moduyla birlikte ayarla, pozisyonu aç ve izole marjinde yalnızca hedef marjinin, borsanın pozisyon için kaldıracında ayırdığının ötesinde istediğini ekle; değerlemek için fiyat yoksa, hesaplanmış bir boyutta olduğu gibi, onu sonraki bir turun marjin adımı netleştirir. Hesaplanamayan bir boyut, örneğin bilinmeyen bir şey okuyan ya da sıfır bir fiyata bölen bir ifade, hiçbir şey açmaz ve tur bunu bir hata olarak bildirir; sıfır, sıfırın altında ya da boyut toleransı içinde kalan bir boyut ise ses çıkarmadan hiçbir şey açmaz. İkisi de ne modu ne de kaldıracı gönderir. |
| Canlı yön ≠ hedef yön | Canlı pozisyonu kapat; sonraki bir tur hedef yönü açar |
| Canlı boyut ≠ 0 iken `target.side: "flat"` | Bir pozisyon-kapatma emri (azaltma merdiveni değil) |
| Canlı boyut ≠ hedef boyut | Boyutu hedefe doğru yürüten emirler. One-way bir hesapta net boyuta karşı yönde olan ve ondan büyük olmayan bir değişiklik reduce-only gider; diğerleri, örneğin bir short'u büyütmek için satış, sıradan bir emir olarak gider ve her açılış da öyle. Bir hedge bacağı kendi tarafında büyütülür ya da küçültülür. Sıfır boyuta giden bir değişiklik pozisyonu kapatır ve o tur kaldıracına ve marjinine dokunmaz. Hesaplanamayan bir boyut hiçbir şeyi değiştirmez. |
| Canlı kaldıraç ≠ hedef | Kaldıracı, canlı pozisyonun zaten sahip olduğu marjin modunda ayarla |
| Canlı marjin ≠ hedef (izole bir pozisyonda izole hedef) | Pozisyon marjinini ayarla |

Her tolerans bandı içinde fark boştur ve hiçbir şey gönderilmez.

**Bir koşulla kapatmak.** Sıfır boyut pozisyonu bu aynı uzlaştırmayla kapattığından, bir `long` ya da `short` hedef tarafını değiştirmeden kapanabilir. Hesaplanmış boyutunu, pozisyon kalması gerekirken 1, gitmesi gerektiğinde 0 olan bir okumayla çarpın; örneğin `metricsFunctional` içinde `"kept": "1 - (position.markPrice <= stopPrice)"` ve `kept * worth / (position.markPrice * position.contractSize)` boyutu. `kept` 0'a döndüğünde uzlaştırma tüm pozisyonu piyasa fiyatından geri alır, one-way bir hesapta reduce-only olarak; flat bir kontrat da o yeniden 1 olana kadar hiçbir şey açmaz.

## Pozisyon modu ve marjin modu

Bir hedefin `positionMode` ve `marginMode` değerleri, pozisyon açılmadan önce borsaya ulaşır:

- **Pozisyon modu.** Bir çalıştırmada bir kontrattaki ilk açılıştan önce strateji, borsadan vadeli hesabı hedefin moduna almasını ister. Borsanın hesabın modunu bildirdiği yerde önce bu okunur ve zaten uyuyorsa hiçbir şey gönderilmez. Yanıt, hesap türü ve kontrat başına çalıştırmanın geri kalanı için saklanır; böylece sonraki açılışlar yeniden sormaz, stratejinin her başlatılışı ise baştan sorar. Binance (USD-M ve COIN-M), Bybit, OKX, Bitget, Gate, BingX, HTX, MEXC, KuCoin ve Phemex modu değiştirir; Binance ve KuCoin'de mod tüm vadeli hesaba, Phemex'te her kontrata aittir. Diğer vadeli borsalarda bir değiştirme yoktur; hesap bulunduğu modda kalır ve açılış devam eder.
- **Reddedilen bir değişiklik kontratı bekletir.** Aralarında Binance, Bybit ve OKX'in de bulunduğu bazı borsalar, hesap pozisyon ya da açık emir tutarken modu değiştirmeyi reddeder. Pozisyon aksiyonu bu durumda borsanın gerekçesiyle başarısız olur ve çalıştırmanın geri kalanında o kontratta hiçbir şey açılmaz, borsaya da yeniden sorulmaz; hesap modu değiştirebilir hâle gelince stratejiyi yeniden başlatın. Kopan bir bağlantı ya da meşgul bir borsa ret sayılmaz: sonraki bir tur yeniden sorar.
- **Marjin modu.** `marginMode`, pozisyon açılmadan hemen önce kaldıraçla birlikte gönderilir; onu emirden okuyan borsalarda (OKX, Bitget ve MEXC) açılış emri de onu taşır. Zaten açık bir pozisyon sahip olduğu marjin modunu korur: sonraki bir kaldıraç değişikliği, onu yeniden boyutlandıran emirler ve kapanışı o modda gönderilir, değiştirilmiş bir `marginMode` ise bir sonraki açılıştan itibaren geçerli olur. Canlı bir pozisyonu diğer marjin moduna taşımak için önce onu `flat` bir hedefle kapatın.

[Sahte modda](../140-glossary.md#sahte-mod-fake-mode) ikisi de gönderilmez.

## Hedge modu

`one-way` modunda bir kontrat tek bir net pozisyon tutar. Strateji onu tek bir pozisyon olarak bulur, sıfırın üstünde long, altında short; boyutunu hedefle bu net pozisyon olarak karşılaştırır ve onun için her emri, kapanışı ve marjin değişikliğini borsanın one-way tarafı altında gönderir. `hedge` modunda aynı anda bir long **ve** bir short bacak tutabilir — aynı `contractSymbol`, zıt `side` ve `positionMode: "hedge"` ile **iki** girdi tanımlayın. Motor, ilk bacak açılmadan önce hesabı [yukarıda](#pozisyon-modu-ve-marjin-modu) anlatıldığı gibi hedge moduna alır. Değiştirme sunmayan bir borsada hesabı hedge moduna kendiniz alın; çünkü one-way modunda borsa iki bacağı tek bir pozisyonda netleştirir:

```jsonc
"positions": {
  "btcLongLeg":  { "route": { "accType": "futures-usdtm" }, "contractSymbol": "BTCUSDT",
                   "target": { "side": "long",  "sizeStrategy": "fixedQuantity", "sizeValue": 0.3, "leverage": 3, "marginMode": "cross", "positionMode": "hedge" },
                   "tolerance": { "size": "5%", "leverage": 0 } },
  "btcShortLeg": { "route": { "accType": "futures-usdtm" }, "contractSymbol": "BTCUSDT",
                   "target": { "side": "short", "sizeStrategy": "fixedQuantity", "sizeValue": 0.2, "leverage": 3, "marginMode": "cross", "positionMode": "hedge" },
                   "tolerance": { "size": "5%", "leverage": 0 } }
}
```

Her bacak, borsasının bacakları adlandırdığı biçimde açılır ve kapatılır. HTX'te bir long bacağı satarak azaltmak, bir short bacak açmak yerine onun o kadarını kapatır; hedge modundaki bir hesapta hiçbir bacak adlandırmayan bir emir, örneğin bir emir dağılımından gelen bir emir, kendi yönünde bir bacak açar ya da reduce-only olduğunda birini kapatır. Bitget'te bir bacağın emirleri bacağı tarafıyla adlandırır ve onu açıp açmadıklarını ya da kapatıp kapatmadıklarını söyler; bir bacağın kapanışı da olduğu satış ya da alış olarak kaydedilir.

## Fonlama oranları

Perpetualler, longlar ve shortlar arasında periyodik bir **fonlama** ödemesi değiştirir. Bunu `fundingRate` grubuyla okuyun (kapsam = `contract`):

```jsonc
"metricsSimple": {
  "fundingRate": {
    "currentRate":     true,    // mevcut fonlama aralığı için oran
    "nextPredicted":   true,
    "lastPaidAmount":  true,
    "lastPaidTime":    true,
    "intervalSeconds": false     // borsanın belirttiği fonlama aralığı, saniye olarak
  }
}
```

`currentRate`, pozisyonun değerinin bir kesri olarak bir fonlama aralığının oranıdır; `intervalSeconds` ise borsanın kontrat için belirttiği o aralıktır: Binance, Bybit, OKX, Bitget, Gate.io, BingX, HTX, KuCoin, MEXC ve Kraken Futures bir aralık belirtir ve sekiz saat yalnızca bir borsanın hiç belirtmediği yerde alınır. Borsalar saatte bir, dört saatte bir ya da sekiz saatte bir fonlar; dolayısıyla iki borsanın oranlarını aynı süre üzerinden karşılaştırın, örneğin sekiz saat başına: `fundingRate.currentRate * 28800 / fundingRate.intervalSeconds`. Kraken Futures'ta oran borsanın göreli (relative) oranıdır ve aralık, ondan önce listelenen orana kadar geriye ölçülür (borsanın yalnızca bir oran listelediği yerde dört saat). Her Kraken Futures perpetual'ı, `PI_XBTUSD` gibi ters olanlar dahil, fonlama öder; son işlem tarihi olan bir kontrat ise hiç ödemez. Fonlama okumaları on saniyelik olduklarında, yani bir kontratın piyasa rakamlarının tuttuğu tempoyla, yeniden sorulur ve aynı düğümde aynı kontratı okuyan vault'lar ve stratejiler tek bir isteği paylaşır.

Fonlama farkında bir strateji, pozisyon değişikliklerini `fundingRate.currentRate`'e bağlar — örneğin, fonlama keskin biçimde aleyhine döndüğünde bir long'u kırpın ya da oran lehte olduğunda bir **fonlama-yakalama** pozisyonu işletin. İki vault ile, fonlamayı hasat etmek için bir mekândaki bir perp pozisyonunu bir başkasındaki spot'a karşı eşleştirebilirsiniz (klasik bir bazis işlemi); vault'lar arasında henüz hiçbir sembol eşleştirmesi uygulanmadığından her bacağı kendi mekânının yazdığı gibi adlandırın.

> **Kullanılabilirlik.** `fundingRate.currentRate` güvenilir alandır. `nextPredicted`, `lastPaidAmount` ve `lastPaidTime` mekân başına doldurulur ve bugün kullanılamaz olarak okunabilir — bunları olabilecek-en-iyi olarak değerlendirin. Bkz. [referans](080-metrics-and-limits-reference.md#yeni-metrik-grupları-metricssimple).

## Pozisyon metrikleri ve risk korumaları

```jsonc
"metricsSimple": {
  "position": {
    "size":             true,   // işaretli; hedge modundaki bir kontrat iki bacağı netleştirilmiş olarak okunur
    "isLong":           true,   // 0/1
    "isShort":          true,
    "isFlat":           true,
    "entryPrice":       true,
    "markPrice":        true,
    "unrealisedPnl":    true,
    "leverage":         true,
    "liquidationPrice": true,
    "marginAmount":     true,   // yalnızca izole
    "contractSize":     true,   // borsanın listelediği biçimde bir kontratın büyüklüğü, hiçbir şey açık değilken de bilinir
    "realisedPnl":      false,
    "adlRank":          false
  }
}
```

Kontratta hiçbir şey açık değilken `position.markPrice` ve `markPrice.value`, kontratın son işlem fiyatını okur; bu fiyat borsanın vadeli piyasa rakamlarından gelir ve on saniyelik olduğunda yeniden sorulur; böylece bir `flat` durumu, aşağıdaki gibi, bir fiyat bekleyebilir. Açık bir pozisyon kendi mark fiyatını okur; hedge modundaki bir kontratın iki bacağı da açıkken `position.markPrice` kullanılamaz okunur.

Her iki risk korumasını da bu okumalar üzerinde ifadeler olarak, pozisyon aksiyonuna yönlendiren durum `check`'ine yazın:

```jsonc
// Likidasyona %20 kalmışken ya da 5x kaldıracın üzerinde stratejiyi geri çeker
"check": "position.leverage <= 5 && (position.markPrice - position.liquidationPrice) / position.markPrice > 0.20"
```

Likidasyonun mark fiyatının **üzerinde** durduğu bir short için çıkarmayı tersine çevirin: `(position.liquidationPrice - position.markPrice) / position.markPrice > 0.20`.

> **Adlandırılmış limit yardımcıları reddedilir.** `liquidationDistance`, `leverageCap`, `marginHealthFloor`, `gasCeilingGwei`, `slippageCap` ve `chainBalanceFloor` ayrıştırılır ve denetlenir, ancak hiçbir şey onları hesaplamaz; dolayısıyla bu şekilde yazılmış bir koruma bağlıymış gibi görünür ve hiç tetiklenmezdi. Bunlardan birini tanımlayan bir profil yükleme sırasında reddedilir. `actionsPosition`, `actionsBorrow`, `actionsChain` veya `actionsDex` üzerindeki bir `limits` bloğu için de aynısı geçerlidir: onu okuyan hiçbir şey yoktur, dolayısıyla o da reddedilir. Korumayı yukarıdaki gibi metrikler üzerinde bir ifade olarak yazın. Varlık dışı bir `check`'in yalnızca bazı metrik ailelerini okuyabildiğini unutmayın - bkz. [varlık dışı bir durum kontrolünün okuyabildikleri](080-metrics-and-limits-reference.md#varlık-dışı-bir-durum-checki-neyi-okuyabilir).

> **Kullanılabilirlik.** `realisedPnl` ve `adlRank` varsayılan olarak kapalıdır ve mekâna özgüdür; henüz çekirdek mantığı bunların üzerine kurmayın. `size`, `leverage`, `markPrice`, `liquidationPrice`, `contractSize` ve `isLong`/`isShort`/`isFlat` bayrakları güvenilir alanlardır.

## Manuel emir denetimi (isteğe bağlı)

Bildirimsel pozisyon hedefi çoğu ihtiyacı karşılar. Elle biçimlendirilmiş vadeli emir ızgaraları istiyorsanız, bir [emir dağılımını](../060-order-distributions.md) bir vadeli hesap türüne yönlendirin; vadeli emirler ayrıca `reduceOnly` kabul eder; bu bayrak **siz yazmadıkça kapalıdır** — pozisyon açan bir emir için her borsanın kullandığı değer. Buna yalnızca pozisyon hedefinin yakınsaması yeterince ifade gücüne sahip olmadığında başvurun.

Aşağıdaki `long`, `short` ve `flat` durumlarından ulaşılan bir rekabet aksiyonu kontratın baz varlığı için çalışır ve emirleri kontratın rotasını alır; nasıl olduğunu [Kapsam başına durum makinesi girişi](010-vaults-and-account-types.md#kapsam-başına-durum-makinesi-girişi) anlatır. Orada bir dağılım yalnızca adlandırdığı yönde, reduce-only olanı ise yalnızca canlı pozisyonu kapattığı yerde emir verir; dolayısıyla tek bir aksiyon aynı kontratta açan bir alış ızgarası ile reduce-only bir satış ızgarası taşıyabilir. Emirleri kontratın kendi büyüklüğüyle sayılır, açan bir alış vadeli cüzdandan bütçelenir ve reduce-only bir emir asla pozisyonun tuttuğundan fazlasını kapatmaz. Aynı vault'ta coin'in kendi piyasasına ihtiyaç duyar; KuCoin, MEXC, HTX ve Kraken Futures vault'ları bunu listelemez; orada [yukarıdaki](#yakınsama--actionsposition) gibi pozisyon hedefi üzerinden bir koşulla kapatın, bu her borsada çalışır. Varlık kapsamı her dağılımı iki yöne de yerleştirdiğinden, aksiyona bir varlık kapsamı başlangıç durumu ulaştığında bu çift reddedilir; bkz. [farklı yönlendirilen dağılımlar](../060-order-distributions.md#farklı-yönlendirilen-dağılımlar).

## Durum makinesinden sürme

Pozisyonlar `contract` kapsamında girilir ve motor girişi **canlı pozisyon tarafına** göre seçer — dolayısıyla `long`, `short` ve `flat` adlı durumlar tanımlarsınız (`stateBegin` bloğu yok). Her `check` bir **metrik** koşuludur ve pozisyon aksiyonu kendi toleransı içinde yakınsadığından, check yalnızca bir hazır-olma geçididir; üçü de aynı uzlaştırmaya yönlenir:

```jsonc
"states": {
  // Flat: korunacak açık bir şey yok, bu yüzden açmadan önce yalnızca bir fiyat bekle
  "flat":  { "check": "position.markPrice > 0", "onTrue": "reconcileBtcPerp", "onFalse": "misc.skip", "onUnknown": "misc.skip" },

  // Açık: kaldıraç 5x'i aşmışsa ya da mark fiyatı likidasyona %20 yaklaşmışsa geri çekil
  "long":  { "check": "position.leverage <= 5 && (position.markPrice - position.liquidationPrice) / position.markPrice > 0.20", "onTrue": "reconcileBtcPerp", "onFalse": "misc.skip", "onUnknown": "misc.skip" },
  "short": { "check": "position.leverage <= 5 && (position.liquidationPrice - position.markPrice) / position.markPrice > 0.20", "onTrue": "reconcileBtcPerp", "onFalse": "misc.skip", "onUnknown": "misc.skip" }
}
```

`flat` girişi, dışarıdayken pozisyonu açar; `long` / `short` onu yönetir veya kapatır — hepsi tanımlanan hedefe doğru uzlaşır. Aksiyonun `limits` bloğu okunmadığı için risk koruması bu kontrollerde yaşar.

## Çözümlü örnek

[`example-futures-position.jsonc`](../examples/example-futures-position.jsonc) — likidasyon-mesafesi ve kaldıraç korumalarıyla, ayrıca bir fonlama-oranı okumasıyla birlikte, %80 nominal değerde 5× BTC perpetual long'u koruyun.

## Nelere dikkat etmeli

- Bir `flat` hedefi pozisyonu tek adımda kapatır (yavaş bir azaltma merdiveni değil) — "beni çıkar" için tasarlanmıştır.
- `marginAmount*`, `marginMode: "isolated"` ile zorunludur; cross ile yüklemede reddedilir.
- Hedge modu **her iki** bacakta da `positionMode: "hedge"` ve aynı kontratta iki girdi gerektirir. Motor, borsanın sunduğu yerde hesabı değiştirir; başka yerlerde hedge modunu borsada kendiniz ayarlayın.
- Modun tüm hesaba ait olduğu yerde, aynı vadeli hesabı paylaşan pozisyonlar `positionMode` üzerinde anlaşmalıdır. Borsanın reddettiği bir değişiklik, strateji yeniden başlatılana kadar o kontratın açılmasını engeller.
- Hedge modundaki bir kontratta `size` iki bacağı netleştirir, `isLong` / `isShort` / `isFlat` ise kontratın bütünü için yanıt verir. Bacak başına okumalar — `entryPrice`, `markPrice`, `leverage`, `liquidationPrice`, `marginAmount`, `unrealisedPnl`, `realisedPnl`, `adlRank`, `isIsolated` — tek bir pozisyonu adlandırır; dolayısıyla iki bacak da açıkken sizin yerinize bir bacak seçmek yerine kullanılamaz okunurlar. Bunlarla yalnızca tek bir bacak tuttuğunuz yerde kapılayın.
- Spot olmayan bir hesaptan okuyan her metrik `route.accType` gerektirir. Yazılmadığında rota spot anlamına gelir ve bu okumalar için spot hiçbir zaman bir değer üretmez; dolayısıyla onu atlayan bir profil körlemesine çalışmak yerine yüklemede reddedilir.
- Her kaldıraçlı pozisyonu, yukarıda gösterildiği gibi durum `check`'inde bir likidasyon mesafesi koşuluyla eşleştirin; perpetual likidasyon affetmez.

## Sonraki

- [Blok Zinciri Cüzdanları ve Transferler](050-blockchain-wallets.md) — zincir vault'ları, tutulan bakiyeler ve zincir üstü transferler.
