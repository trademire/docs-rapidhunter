# Earn, Staking ve Lending

> **Ön koşul:** [Vault'lar ve Hesap Türleri](010-vaults-and-account-types.md). Earn hedefleri borsa vault'larında yaşar ve varlık kapsamı ya da `accountType` kapsamı tarafından yürünür. Lending ve staking hedefleri zincir vault'larında yaşar; üzerine kuruldukları `chainState` bloğu için bkz. [Blok Zinciri Cüzdanları](050-blockchain-wallets.md).

Borsaların çoğu **earn** sunar: yılda bir oran ödeyen bir ürüne ayrılan para. **Flexible** (esnek) bir ürün her an geri alınabilir; **committed** (kilitli) bir ürün belirli sayıda gün kilitlidir. Bir profil, bir varlığın ne kadarının hangi earn ürününde tutulacağını adlandırabilir ve bir earn aksiyonu onu, diğer her [hedef](../140-glossary.md#hedef-yakınsama) gibi, tur tur oraya getirir.

Zincirlerde lending ve staking de aynı şekilde çalışır. Bir `lent` bloğu, bir adresin bir token'ın ne kadarını bir lending düzenlemesine (Aave v3, Spark) yatırılmış ya da ondan borç alınmış tuttuğunu, bir `staked` bloğu ise ne kadarını stake edilmiş tuttuğunu (Lido, Rocket Pool) adlandırır; `actionsLending` ve `actionsStaking` onları tur tur oraya getirir ve bir borç, sağlık faktörü düştüğünde kendiliğinden geri ödenebilir. Bkz. [Zincirlerde lending ve staking](#zincirlerde-lending-ve-staking).

## Earn'ün çalıştığı yerler

Para earn'e vault üzerinden **Binance, Bitfinex, Bitget, Bybit, Crypto.com, Gate.io, Kraken, KuCoin, OKX ve WhiteBit**'te girer ve oradan çıkar. Gemini'nin earn bakiyeleri okunabilir, ancak para vault üzerinden içeri ya da dışarı taşınamaz; dolayısıyla oradaki bir earn aksiyonu reddedilir. Bitfinex ve WhiteBit bir bakiyeyi yalnızca bütün olarak geri verir; diğerleri bir kısmını da geri verebilir. Bitfinex'te teklifteki para ve borç verilmiş ama henüz kullanılmamış para, borç verilmiş ve kullanımdaki paranın yanında tutulan sayılır; böylece bir earn aksiyonu aynı parayı iki kez teklif etmez. Parayı geri almak bir teklifi iptal eder ya da bir borcu kapatır.

Bunu vault alias'ında `capEarn` ile şart koşun:

```jsonc
"vaults": {
  "aliases": {
    "main": {
      "default": true,
      "include": ["binance"],
      "exclude": [],
      "matchAuto": true,
      "matchManual": false,
      "tolerancePercentage": 1.0,
      "requires": { "capSpot": true, "capEarn": true }
    }
  }
}
```

## Parayı earn'de tutmak: `earned` bloğu

Para tutmak istediğiniz her varlık ve ürün için bir girdi tanımlayın:

```jsonc
"earned": {
  "usdtFlex": {
    "vault":   "main",                                  // isteğe bağlı; yazılmazsa varsayılan vault
    "product": { "asset": "USDT", "kind": "flexible" },
    "target":  { "amountStrategy": "fixedQuantity", "amountValue": 500, "maxAmount": 1000 },
    "tolerance": "2%"
  },
  "usdtBest": {
    "product":   { "asset": "USDT", "kind": "best", "maxCommittedDays": 30 },
    "target":    { "amountStrategy": "fixedQuantity", "amountValue": "40%" },
    "tolerance": 5,
    "switchGap": "1%",                                  // yalnızca yılda en az %1 fazlası için taşı
    "switchAfterDays": 7,                               // ve 7 gün içinde yeniden taşıma
    "redeemCommittedEarly": false                       // kilitli bir bakiyeyi vadesi dolana kadar içeride bırak
  }
}
```

| Alan | Anlamı |
| --- | --- |
| `vault` | [`vaults` bloğundan](010-vaults-and-account-types.md#vaultları-tanımlama--vaults-bloğu) bir vault alias'ı. Yazılmazsa, `vaults` bloğu olmayan bir profilde de, varsayılan vault. |
| `product.asset` | **Zorunlu.** Earn'e konan varlık, vault'un adlandırdığı gibi. |
| `product.kind` | Paranın hangi ürüne gireceği. `flexible`: her an geri alınabilen en iyi ödeyen ürün. `committed`: tam `committedDays` gün kilitli en iyi ödeyen ürün. `best`: esnek ya da en fazla `maxCommittedDays` gün kilitli en iyi ödeyen ürün (o yazılmazsa yalnızca esnek). |
| `product.productId` | `kind` yerine, platformun kendi kimliğiyle tek bir ürün. İkisini birden yazmak reddedilir. |
| `product.committedDays` | `committed` ile zorunludur ve yalnızca orada okunur. 1 ya da daha büyük bir tam sayı; hiç gün olmayan bir kilit esnek bir üründür. |
| `product.maxCommittedDays` | Yalnızca `best` ile okunur. 0 ya da daha büyük tam sayı olarak gün. |
| `target.amountStrategy` / `amountValue` | Earn'de ne kadar tutulacağı. `fixedQuantity`: varlıktan bir miktar ya da varlığın vault'ta tuttuğu toplamın bir yüzdesi. `fixedNotional`: vault'un portföy varlığında bir değer ya da varlığın vault'taki değerinin bir yüzdesi; varlığın portföy varlığına karşı son fiyatını ister. `fromMetric` / `fromExpression`: hesaplanmış, aşağıya bakın. |
| `target.maxAmount` | İsteğe bağlı tavan; bir sayı ya da varlığın vault'ta tuttuğu toplamın bir yüzdesi. Hedefe üstün gelir. |
| `tolerance` | **Zorunlu.** Bir sayı ya da hedefin bir yüzdesi. İçinde hiçbir şey içeri konmaz ya da dışarı alınmaz. |
| `switchGap` | Yalnızca `best` ile okunur. Paranın başka bir ürüne taşınmadan önce o ürünün yılda ne kadar fazla ödemesi gerektiği; oranlar gibi bir kesir (`0.01`) ya da `"1%"`. Varsayılanı 0. |
| `switchAfterDays` | Yalnızca `best` ile okunur. Bir taşımadan sonra bir sonrakine kadar beklenecek gün. Varsayılanı 0. |
| `redeemCommittedEarly` | İsteğe bağlı, yazılmazsa `false`. Kilitli bir bakiye, platform onu erken çıkarmaya izin verse de vadesi dolana kadar içeride bırakılır; platformun vadesini belirtmediği bir bakiyenin vadesi henüz dolmamış sayılır. Daha düşük bir hedefin ya da daha iyi bir ürünün, platformun izin verdiği her yerde kilitli bir bakiyeyi erken çıkarabilmesi için `true` yazın; platformun bunun için alıkoyduğu her şeyden vazgeçilir. Yalnızca esnek ürün tutabilen bir girdide reddedilir: `flexible` ya da `maxCommittedDays` yazılmamış veya 0 olan `best`. |

Varlığın "vault'ta tuttuğu toplam", varlığın spot bakiyesi artı earn'de tutulandır; platformun bakiyesi earn'ü zaten içermiyorsa. Bilinmeyen anahtarlar yüklemede reddedilir, dolayısıyla yanlış yazılmış bir alan asla gözden kaçmaz.

[Hesaplanmış bir miktar](030-margin-trading.md#hesaplanmış-miktarlar) metriklerini yürünen varlık için okur. Bir varlık durumundan ulaşılan bir earn aksiyonu ona o varlığı verir. `default` durumundan ulaşıldığında yürünen bir varlık yoktur; dolayısıyla, Bölüm II'nin başka yerlerinde olduğu gibi, sabitleri, sabitlenmiş okumaları (`route.earned` taşıyan bir okuma gibi) ve varlığa hiç bakmayan okumaları okuyabilir.

## Oraya getirmek: `actionsEarn`

```jsonc
"actionsEarn": {
  "keepUsdtFlex": { "earned": "usdtFlex" }   // tek bir girdi, bir liste ["usdtFlex", "usdtBest"], ya da hepsi için yazmayın
}
```

`earned`, aksiyonun tuttuğu girdileri adlandırır. `earned` bloğunun her girdisini tutmak için yazmayın. Bloğun tanımlamadığı bir ad yüklemede reddedilir; `earned` bloğu olmayan bir profildeki `actionsEarn` de öyle.

Aksiyon her çalıştığında girdi başına en fazla bir hamle yapar:

| Durum | Ne yapar |
| --- | --- |
| Hedefin altında, toleransın ötesinde | Girdinin seçtiği açık ürünler arasında en iyi ödeyene subscribe olur; ürünün aldığından ve cüzdanda serbest olandan fazlasını değil, ürünün adımına aşağı yuvarlanmış olarak. Ürünün minimumunun altında daha fazlası olana kadar bekler. Seçilecek açık bir ürün yoksa girdi, bunu söyleyen bir mesajla başarısız olur. |
| Hedefin üstünde, toleransın ötesinde | Girdinin seçtiği, parayı geri verebilen en kötü ödeyen bakiyeden redeem eder, kilitli bir bakiyeden yalnızca vadesi dolduktan sonra, girdi `redeemCommittedEarly` yazmadıkça; fazlalık bakiyeden geriye kalanın tamamı ya da daha fazlası olduğunda onu bütün olarak alır. Bakiyeleri yalnızca bütün olarak geri veren bir platformda, fazlalık artı toleranstan büyük bir bakiyeye dokunulmaz ve seçilen bakiye her zaman bütün olarak istenir. |
| Tolerans içinde, yalnızca `best` | Açık bir ürün bir bakiyeden yılda en az `switchGap` fazla ödediğinde ve son taşımadan bu yana `switchAfterDays` geçtiğinde, bu türden en kötü ödeyen bakiyeyi bütün olarak çıkarır; kilitli bir bakiyeyi yalnızca yukarıdaki koşullarla. Para cüzdanda görününce sonraki bir tur onu daha iyi ürüne koyar. |

Bir hamleden sonra girdi, yeniden tartılmadan önce iki dakika bekler ve bakiyelerini yeniden okur; böylece yeni bir bakiyeyi göstermekte yavaş kalan bir platforma iki kez para yatırılmaz. Platformun reddettiği ya da yanıtı kaybolan bir hamle de, platforma yine de ulaşmış olabileceği için aynı şekilde bekler; bakiyeler ve cüzdan yeniden okunur. Bakiyeler en fazla dakikada bir okunur: varlık başına ya da her bakiyeyi bir kerede listeleyen bir platformda hepsi için bir kez; ürünler beş dakikada bir ve bir subscribe'dan hemen önce yeniden okunur. Kilitli bir bakiye vadesi dolana kadar içeride kalır, platformun henüz geri veremediği bir bakiye de öyle; dolayısıyla daha düşük bir hedefe o zamana kadar ulaşılamayabilir. Platformun kendi miktarının zaten geri vermekte olduğunu hâlâ saydığı yerde (Kraken'de bir bakiye unbonding'deyken ya da çıkış sırasındayken, KuCoin'de bir redeem işlenirken, OKX'te zincir üstü earn emri tamamen ya da kısmen redeem edilirken ve Bybit'te sabit vadeli bir bakiye erken çıkarılırken), girdi her bakiyeyi o kısım düşülmüş olarak sayar; böylece aynı fazlalığı yeniden istemez ve bir redeem'i kalan üzerinden boyutlandırır. Varlığın vault'ta tuttuğu toplam, o kısım ulaşana kadar onu saymayı sürdürür. [Sahte modda](../140-glossary.md#sahte-mod-fake-mode) iki hamle de tutulur: aksiyon denetimlerini yapar, başarılı döner ve hiçbir şey göndermez.

### Nerede çalışır

- **Bir varlık durumundan** ulaşıldığında aksiyon, varlığı yürünen varlık olan girdileri, her birinin adlandırdığı vault'ta tutar.
- **`default` durumundan** ulaşıldığında `accountType` [kapsamı](010-vaults-and-account-types.md#kapsamlar-ve-tarama-birimleri) tarafından, girdisi olan vault başına bir birim olarak yürünür ve her birim kendi vault'unun girdilerini tutar. `earned` bloğu ve bir earn aksiyonu olan bir profil, `accountTypes` bloğu olmasa da bu kapsamı yürür. Hedefin yönü yoktur, dolayısıyla taraf başına değil, birim başına bir kez tutulur. Bu kapsamdan ulaşılan bir transfer aksiyonu yalnızca kendi vault'unun biriminde ve, önceden olduğu gibi, yalnızca `accountTypes` bloğu olan bir profilde çalışır.

```jsonc
"states": {
  "default": {
    "check":     "earnOffers.bestRatePerYear > 0.03",   // yalnızca bir USDT ürünü yılda %3'ten fazla öderken
    "onTrue":    "keepUsdtFlex",
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
}
```

## Okumalar: `earned` ve `earnOffers`

İki [basit metrik](../040-metrics/020-simple-metrics.md) grubu bakiyeleri ve ürünleri okur:

```jsonc
"metricsSimple": {
  "earned": {
    "subscribed":  { "route": { "earned": "usdtFlex" } },   // girdinin tuttuğu
    "ratePerYear": { "route": { "earned": "usdtFlex" } }
  },
  "earnOffers": {
    "bestRatePerYear": { "targetAsset": "USDT", "maxCommittedDays": 30 }
  }
}
```

| Okuma | Değer |
| --- | --- |
| `earned.subscribed` | Varlığın earn'de tutulan miktarı. |
| `earned.redeemable` | Bunun platformun şu an çıkarmaya izin verdiği kısmı; platformun erken çıkarmaya izin verdiği kilitli bir bakiye dahil. |
| `earned.ratePerYear` | Bakiyelerin yılda ödediği, bir kesir olarak (`0.05` %5'tir), miktara göre ağırlıklı. Hiçbir şey tutulmuyorsa kullanılamaz. |
| `earned.committedDays` | Bakiyeler arasındaki en uzun kilit; hepsi esnekse 0. Hiçbir şey tutulmuyorsa kullanılamaz. |
| `earned.maturesInSecs` | İlk kilitli bakiyenin serbest kalmasına kalan saniye; vadesi gelince 0. Kilitli bakiye yoksa kullanılamaz. |
| `earned.canSubscribe` | Paranın şu an gireceği ürün açıksa `1`, değilse `0`. `route.earned` olmadan, varlıkta herhangi bir ürün açıksa `1`. |
| `earned.minimumAmount` | Paranın şu an gireceği ürünün aldığı en küçük miktar. `route.earned` olmadan, en iyi ödeyen açık ürününki. |
| `earnOffers.bestRatePerYear` | Varlığın açık ürünleri arasındaki en iyi yıllık oran, bir kesir olarak. |
| `earnOffers.bestCommittedDays` | O en iyi ürünün kilidi; esnekse 0. |

Bakiye okumaları (`subscribed`, `redeemable`, `ratePerYear`, `committedDays`, `maturesInSecs`), platformu earn bakiyelerini okuma imkânı sunmayan bir vault'ta 0 değil, kullanılamaz okunur; ürün okumaları da platformu ürün listelemeyen bir vault'ta öyle.

Bir okumanın neyle ilgili olduğu:

- **`route.earned`** bir okumayı `earned` bloğunun bir girdisine sabitler: onun vault'una, varlığına ve seçtiği ürünlere. Sabitlenmiş bir okuma her kapsamda yanıt verir. `route.vault` ya da `targetVault` ile girdininkinden başka bir vault adlandırmak strateji başlarken reddedilir; bloğun tanımlamadığı bir ad da öyle.
- **Olmadan**, bir okuma okumanın vault'unda tek bir varlığın tüm bakiyelerini ya da ürünlerini kapsar: varlık kapsamında yürünen varlığın ya da `targetAsset` ile adlandırılanın. Varlık kapsamı dışında ikisi de olmayan bir okuma kullanılamaz.
- **`maxCommittedDays`**, yalnızca `earnOffers` okumalarında, yalnızca esnek ya da en fazla o kadar gün kilitli ürünleri sayar. `earned` okumalarında ve `route.earned` ile birlikte reddedilir, çünkü girdi hangi ürünlerin sayılacağını zaten söyler.

Okumalar aksiyonla aynı okuma döngüsünü kullanır, dolayısıyla okuyup sonra hamle yapan bir tur platforma bir kez sorar.

## Çıkmakta olan para

Platform bir bakiyenin bir kısmını zaten geri vermekteyse, vault'un platformdaki earn bakiyeleri o kısmı miktarın yanında bir **Redeeming** sütununda gösterir: bakiye listesinde ve redeem formunun bakiye seçicisinde. Binance'in kilitli ürünleri, OKX'in zincir üstü earn'ü, Bybit'in sabit vadeli ürünleri, KuCoin, Gate.io ve Kraken onu doldurur; başka yerlerde, platform böyle bir rakam belirtmediği için 0 okunur.

Hâlâ yerleşmekte olan bir stake ya da abonelik, genişletilmiş görünümün **Settling** sütununda gösterilir: miktarın, platformun henüz geri alınmasına izin vermediği kısmı. Crypto.com onu bekleyen stake'inden doldurur. Bir redeem serbest olandan fazlasını istemez: miktar eksi yerleşmekte olan kısım, platform hâlâ sayıyorsa geri verilmekte olan kısım da düşülerek.

Kraken, KuCoin, OKX ve Bybit'te olduğu gibi platformun miktarının o kısmı hâlâ saydığı yerde, platformdan başlatılan ve bir bakiyeden o kısım düşüldükten sonra kalandan fazlasını isteyen bir redeem, zaten çıkmakta olan miktarı adlandıran bir nedenle reddedilir. Bakiyenin tamamını istemek eskisi gibi çalışır.

## Vault'un işlemlerindeki ödemeler

Earn bakiyelerinin ödediği faiz ve ödüller, vault'un işlemlerinde earn hesabında **Earn Reward** işlemleri olarak tutulur; her biri ödendiği ürünle, borsanın ödemeye verdiği adla, borsanın verdiği yerde oranıyla ve portföy varlığındaki değeriyle. Düğüm bunları borsanın kendi ödeme geçmişinden okur:

| Borsa | Ne okunur |
| --- | --- |
| Binance | Her türden flexible ödüller ve kilitli ödüller |
| Bitfinex | Funding cüzdanına ödenen faiz |
| Bitget | Flexible ve sabit savings ürünlerinde ödenen faiz |
| Bybit | Sonuçlandığında flexible getiri |
| Crypto.com | Staking ödülleri |
| Gate.io | Lending temettüleri |
| Gemini | Staking faizi |
| Kraken | Earn ödülleri ve eski staking ödülleri |
| OKX | Savings faizi |
| WhiteBit | Sabit planlardaki faiz |

KuCoin earn faizinin geçmişini tutmaz, dolayısıyla ödemeleri kaydedilmez. OKX'in committed ürünleri ve Bybit'in sabit vadeli ürünleri, redeem ile birlikte öder ve kendilerine ait ödeme listesi vermez.

Ödemeler, bir strateji vault'u yönetsin ya da yönetmesin, yalnızca vault earn'de bir şey tuttuğu sürece ve tuttuğu dönem okunana kadar okunur; hiçbir şey tutmayan bir vault ödeme istemez. En fazla saatte bir, borsanın hepsini yayımlamış olması için iki saat öncesine kadar okunurlar. İlk okuma tek bir isteğin kapsadığı kadar geriye bakar: OKX, Kraken ve Crypto.com'da bir gün, diğerlerinde bir hafta. Uzun bir boşluk saatte bir pencere olmak üzere doldurulur. Her ödeme, kaç kez okunursa okunsun bir kez kaydedilir. Borsanın reddettiği bir okuma bir saat, sonra her seferinde iki katı, en fazla altı saat bekler ve bir çalışmadaki ilk kalıcı ret platforma bir uyarı olarak bildirilir. API anahtarına earn izni verilmemiş bir vault hiç ödeme istemez.

## Zincirlerde lending ve staking

### Nerede çalışır

| Aile | Düzenleme | Zincirler |
| --- | --- | --- |
| Lending | `aave-v3` | Ethereum, Arbitrum, Avalanche, Base, BNB Chain, Celo, Gnosis, Linea, Optimism, Polygon, Scroll, Sonic |
| Lending | `sparklend` | Ethereum, Gnosis |
| Staking | `lido`, `rocketpool` | Ethereum |

Bir vault bu düzenlemeleri yalnızca kendisine `capLending` ya da `capStaking` verildiğinde sunar; bunlara sahip olmayan bir vault'un profili başlangıçta durdurması için onları alias üzerinde şart koşun. Her girdi, [`vaults` bloğunda](010-vaults-and-account-types.md#vaultları-tanımlama--vaults-bloğu) tanımlanmış ve kendine ait bir [`chainState`](050-blockchain-wallets.md) bloğu olan bir vault'u (yazılmadığında `default` olarak işaretlenmiş alias) ve o bloktan bir adresi adlandırır. Her hamle adresin imzaladığı bir işlem olduğundan vault'un adresin imzalama anahtarını tutması gerekir.

### Parayı lending'de tutmak: `lent` bloğu

```jsonc
"chainState": {
  "eth": {
    "addresses":     { "main": { "address": "0xabc…", "isPrimary": true } },
    "trackedTokens": {
      "usdc": { "assetId": "0xA0b8…", "label": "USDC" },
      "weth": { "assetId": "0xC02a…", "label": "Wrapped Ether" }
    }
  }
},

"lent": {
  "usdcSupply": {
    "vault":       "eth",                     // isteğe bağlı; yazılmadığında varsayılan vault
    "address":     "main",                    // isteğe bağlı; vault'un birincil adresi ya da tek adresi
    "arrangement": "aave-v3",
    "token":       "usdc",                    // aynı vault'un izlenen bir token'ı
    "supplied":    { "amountStrategy": "fixedQuantity", "amountValue": "80%", "maxAmount": 20000 },
    "tolerance":   "2%"
  },
  "wethLoan": {
    "vault":       "eth",
    "arrangement": "aave-v3",
    "token":       "weth",
    "borrowed":    { "amountStrategy": "fixedQuantity", "amountValue": 1.5 },
    "tolerance":   0.05,
    "minHealthFactor":    1.5,                // bunun altında önce geri öde
    "targetHealthFactor": 1.8                 // buna kadar geri öde, borç alma ya da çekme bunun ötesine geçmesin
  }
}
```

| Alan | Anlamı |
| --- | --- |
| `vault` / `address` | Paranın tutulduğu yer. Yazılmadığında: varsayılan vault ve onun `isPrimary` olarak işaretlenmiş ya da tek adresi. Birden çok adres varsa ve hiçbiri birincil değilse adı yazın. |
| `arrangement` | **Zorunlu.** Vault'un zincirinin sunduğu şekliyle `aave-v3` ya da `sparklend`. Düzenlemesini zincirin sunmadığı bir girdiyi tutan bir lending aksiyonu, sunduklarını adlandırarak strateji başlarken reddedilir. |
| `token` | **Zorunlu.** Aynı vault'un `trackedTokens` bloğundan bir token alias'ı. Zincirin kendi parası wrapped token'ı üzerinden lending'e verilir, dolayısıyla `assetId` değeri `native` olan bir token reddedilir. |
| `supplied` | Token'ın ne kadarının yatırılmış tutulacağı; diğer her [miktar](030-margin-trading.md#hesaplanmış-miktarlar) gibi yazılır ve onu geçersiz kılan isteğe bağlı bir `maxAmount` üst sınırı alabilir. Miktarda ya da üst sınırda bir yüzde, adresin o token'dan cüzdanda ve yatırılmış olarak sahip olduğu toplamın yüzdesidir. |
| `borrowed` | Token'ın ne kadarının borç alınmış tutulacağı; aynı şekilde yazılır. Yüzdesi alınacak bir tabanı yoktur, dolayısıyla yüzde olarak bir miktar ya da üst sınır reddedilir. |
| `tolerance` | `supplied` ya da `borrowed` ile zorunludur, onlar olmadan reddedilir. Bir sayı ya da hedefin bir yüzdesi. İçinde hiçbir şey hareket etmez. |
| `minHealthFactor` / `targetHealthFactor` | İsteğe bağlıdır ve yalnızca birlikte yazılır. Her biri 1'in üzerinde bir sayıdır, hedef minimumun üzerindedir. Bkz. [Sağlık faktörleri](#sağlık-faktörleri). |

Bir girdinin tuttuğu bir şey olmalıdır: `supplied`, `borrowed` ya da iki sağlık faktörü. Aynı adreste ve düzenlemede aynı token'ı tutan iki girdi birbirini bozacağından ikincisi yüklemede reddedilir; bilinmeyen anahtarlar ve vault'un zincir bloğunun tanımlamadığı bir adres ya da token da öyle.

### Sağlık faktörleri

Bir düzenlemenin **sağlık faktörü**, adresin düzenlemenin likidasyon eşiğiyle küçültülmüş teminatının borcuna bölümüdür. 1 ya da altında borç likide edilebilir. `minHealthFactor` ve `targetHealthFactor` tanımlayan bir girdi onu korur:

- **Minimumun altında aksiyon geri öder.** Adresteki diğer her hamleden önce, girdinin token'ını hedefe doğru geri öder ve geri ödemeyi pozisyonun kendi rakamlarından boyutlandırır: `h` sağlık faktöründe token'ın `D` kadarlık borcu `D * (1 - h / hedef)` kadar geri ödenir. Cüzdanın tuttuğundan fazlası geri ödenmez. Token borcun yalnızca bir parçası olduğunda bu hedefin gerisinde kalır ve sonraki tur yeniden geri öder, hedefi asla aşmadan. Cüzdanda token'dan hiç yoksa tur, sağlık faktörünü ve geri ödenecek bir şey olmadığını bildirir.
- **Bir borç alma ya da çekme hedefte durur.** Bir şey borç alınmışken `borrowed` yönünde bir borç alma, sağlık faktörünü hedefte tutandan fazlasını almaz; borcu destekleyen yatırılmış paranın çekilmesi de öyle. Yalnızca başka token'larda borcu olan bir adres bu token'ın ilk borcunu hedefe göre boyutlandıramaz, dolayısıyla o borç alma bunu söyleyen bir mesajla başarısız olur. Henüz hiç borcu olmayan bir adres ilk borcunu bu sınır olmadan alır.

Faktörleri adresin borç aldığı token'ın girdisine yazın: bir girdi yalnızca kendi token'ının borcunu geri öder. Geri ödeme, girdiyi tutan bir lending aksiyonu çalıştığında olur; dolayısıyla borcun önemli olduğu her turda bir durumu ona yönlendirin.

### Parayı stake edilmiş tutmak: `staked` bloğu

```jsonc
"staked": {
  "ethStake": {
    "vault":        "eth",                    // isteğe bağlı, "lent" için olduğu gibi
    "address":      "main",                   // isteğe bağlı, "lent" için olduğu gibi
    "arrangement":  "lido",                   // lido | rocketpool
    "target":       { "amountStrategy": "fixedQuantity", "amountValue": 2 },
    "tolerance":    0.05,
    "keepInWallet": 0.02                      // ücretler için cüzdanda bırakılan; yazılmadığında 0.01
  }
}
```

Miktar zincirin kendi parası (ETH) cinsindendir ve bir yüzde, adresin cüzdanda ve stake edilmiş olarak sahip olduğu toplamın yüzdesidir. Değer olarak yazılmış bir miktar (`fixedNotional`), vault'un `assetId` değeri `native` olan bir token'ı üzerinden fiyatlanır; dolayısıyla bir tane tanımlayın: hedefi değer olarak yazılmış bir girdi, vault'un zincir bloğunda böyle bir token yoksa yüklemede reddedilir. `target` isteğe bağlıdır: o olmadan girdi yalnızca düzenlemenin sonuçlandırdığını claim eder. `tolerance`, `target` ile zorunludur ve o olmadan reddedilir; `keepInWallet` sıfır ya da daha fazladır. Aynı adreste aynı stake'i tutan iki girdi reddedilir.

### Oraya getirmek: `actionsLending` ve `actionsStaking`

```jsonc
"actionsLending": { "keepLent":   { "lent":   ["usdcSupply", "wethLoan"] } },   // ya da tek bir ad, ya da hepsi için yazmayın
"actionsStaking": { "keepStaked": { "staked": "ethStake" } }
```

Bir aksiyon adlandırdığı girdileri, hiçbirini adlandırmadığında ise bloğunun her girdisini tutar. Bloğun tanımlamadığı bir ad yüklemede reddedilir; blok olmayan bir profildeki aksiyon da öyle. Bir `limits` bloğu dahil başka her anahtar reddedilir.

Bir aksiyon her çalıştığında adres başına en fazla bir hamle yapar:

| Aksiyon | Bu sırayla ne yapar |
| --- | --- |
| Lending | Minimum sağlık faktörünün altındaki girdiyi geri öder. Aksi hâlde, tolerans ötesinde `supplied` hedefinin gerisindeyse cüzdanın tuttuğunu açığa kadar yatırır; üzerindeyse fazlayı çeker. Sonra `borrowed` hedefinin gerisindeyse açığı borç alır; üzerindeyse cüzdandan geri öder. Tümünü çekme ve tümünü geri ödeme düzenlemenin kendi "tümü" sözcüğünü kullanır, böylece o âna kadar biriken faiz de gider; her şeyin geri ödenmesi bunu yalnızca cüzdan borcu ve binde bir fazlasını tuttuğunda yapar. |
| Staking | Düzenlemenin sonuçlandırdığı bir talebi claim eder. Aksi hâlde, hedefin gerisindeyse `keepInWallet` kadarını ayırarak açığı stake eder; stake edilemeyecek kadar az miktar bekler. Üzerindeyse, düzenleme talep kabul ettiğinde fazlayı geri ister; hedef 0 olduğunda tümünü okunduğu gibi ister. Lido bir talepte en fazla 1.000 stETH alır; dolayısıyla daha büyük bir miktar tek bir talimatta en fazla 100 talep olarak gider, bundan fazlası sınır adlandırılarak reddedilir. Her talep, Lido onu sonuçlandırdığında sırayla claim edilir. |

Her hamle adresin imzaladığı bir işlemdir. Bir izin verilmeden önce okunur ve yalnızca eksikse verilir (token bunu şart koştuğunda önce 0'a ayarlanır); zincirin tahmininin başarısız olacağını söylediği bir hamle, hiçbir ücret harcanmadan reddedilir; vault her işlemin kaydını tutar ve onu makbuzundan sonuçlandırır. Bir hamleden sonra adres, sonraki hamlesinden önce makbuzu ve ardından 30 saniye daha bekler. Yanıtı yolda, bir zaman aşımına ya da okunamayan bir yanıta kaybolan bir hamle zincire yine de ulaşmış olabilir; bu yüzden kendi arkasından yeniden gönderilmek yerine aynı şekilde, kendi işlem hash'iyle izlenir. Zincirin reddettiği ya da inşa edilemeyen veya imzalanamayan bir hamle iki dakika bekler ve pozisyon yeniden okunur. 30 dakika içinde onaylanmayan bir hamleden vazgeçilir ve tur bunu söyler. Pozisyonlar adres ve düzenleme başına en fazla dakikada bir ve her hamle sonuçlandıktan sonra yeniden okunur. [Sahte modda](../140-glossary.md#sahte-mod-fake-mode) her hamle tutulur.

Bir aksiyonun nerede çalıştığı, hangi girdileri tuttuğunu belirler:

- **Bir varlık durumundan**, token'ı ya da düzenlemenin adlandırdığı şekliyle stake edilen varlığı, yürünen varlık olan girdiler.
- **`default` durumundan**: `address` [kapsamı](010-vaults-and-account-types.md#kapsamlar-ve-tarama-birimleri) (bir `chainState` bloğundaki her adres için bir birim) tarafından yüründüğünde o adresteki girdiler; `holding` kapsamı tarafından, onun adresindekiler (lending için ayrıca onun token'ındakiler); `accountType` kapsamı tarafından, onun vault'undakiler. Hedeflerin yönü yoktur, dolayısıyla birim başına bir kez tutulurlar.

Burada bir [hesaplanmış miktar](030-margin-trading.md#hesaplanmış-miktarlar), aksiyon nerede çalışırsa çalışsın yürünen bir varlık olmadan hesaplanır; dolayısıyla sabitleri, sabitlenmiş okumaları ve hiçbir varlığa bakmayan okumaları okur.

### Okumalar: `lent` ve `staked`

```jsonc
"metricsSimple": {
  "lent": {
    "healthFactor": { "route": { "lent": "wethLoan" } },
    "borrowed":     { "route": { "lent": "wethLoan" } }
  },
  "staked": {
    "amount":       { "route": { "staked": "ethStake" } }
  }
}
```

| Okuma | Değer |
| --- | --- |
| `lent.healthFactor` | Girdinin düzenlemesi altında adresin sağlık faktörü. Hiçbir şey borç alınmamışken kullanılamaz. |
| `lent.supplied` | Girdinin token'ından ne kadarının yatırılmış olduğu, hiç yoksa 0. |
| `lent.borrowed` | Girdinin token'ından ne kadarının borç alınmış olduğu, hiç yoksa 0. |
| `lent.supplyRatePerYear` | Token'ı yatırmanın yılda ne kazandırdığı, kesir olarak. Adresin orada o token'dan hiçbir şeyi yokken kullanılamaz. |
| `lent.borrowRatePerYear` | Token'ı borç almanın yılda neye mal olduğu, kesir olarak. |
| `staked.amount` | Stake'in şu anki değeri, zincirin kendi parası cinsinden. |
| `staked.pendingRequests` | Geri istenmiş ve hâlâ sırada bekleyen. |
| `staked.claimable` | Düzenlemenin sonuçlandırdığı ve claim edilmeyi bekleyen. |

Bir lending pozisyonu ya bütün olarak okunur ya da hiç okunmaz: adresin para birimlerinden herhangi biri okunamadığında `lent` okumaları 0 okumak yerine başarısızlığı bildirir; token'ını düzenlemenin listelemediği bir girdinin okumaları da öyle.

Her okuma, rotasının `route.lent` ya da `route.staked` ile adlandırdığı girdiyi izler ve her kapsamda yanıt verir. Rotayı yazmamak, bloğun tanımlamadığı bir girdiyi adlandırmak ya da girdininkinden başka bir vault adlandırmak strateji başlarken reddedilir. Okumalar aksiyonlarla aynı okuma döngüsünü kullanır.

### Strateji dışındaki görevler ve uyarılar

Aynı hamleler, **platformda bir vault üzerinde görevler** olarak elle de başlatılabilir: Lido ve Rocket Pool'da stake, unstake talebi ve claim; Aave v3 ve Spark'ta supply, withdraw, borrow ve repay. Bu görevler harekete geçmeden önce zincirin ne yapacağını okur: duraklatılmış ya da dolu bir Lido stake'i sınırı adlandırılarak reddedilir, zaten verilmiş bir izin yeniden verilmez, tümünü çekme ve tümünü geri ödeme kullanılabilir.

Düğüm ayrıca her adresin lending pozisyonunu, sağlık faktörü dahil, beş dakikada bir okur ve bir borç likidasyona yaklaştığında platforma bildirir: sağlık faktörü ilk kez 1,25'in altına düştüğünde bir uyarı, ilk kez 1,1'in altına düştüğünde bir hata; adresi, düzenlemeyi ve faktörü adlandırarak. Her seviye aşağı inerken bir kez bildirilir; 1,35'in üzerine toparlanan bir borç için yeniden uyarı verilebilir. Borcu olmayan bir pozisyon ya da okunamayan bir faktör uyarı vermez. Uyarıların kendisi hiçbir şeyi geri ödemez; bir borç kendiliğinden yalnızca `lent` girdisi sağlık faktörlerini tanımlayan bir strateji tarafından, [yukarıda](#sağlık-faktörleri) anlatıldığı gibi geri ödenir.

## Nelere dikkat etmeli

- Oranlar kesirdir: `0.05` yılda %5'tir; `0.05`'lik bir `switchGap` de öyle. İsterseniz `"5%"` yazın.
- Kilitli bir bakiye vadesi dolana kadar içeride kalır, dolayısıyla daha düşük bir hedef onu bekler; girdi `redeemCommittedEarly` yazar ve platform bakiyeyi erken çıkarmaya izin verirse bu geçerli değildir.
- Bir earn aksiyonu başarısız olan ilk girdide durur, dolayısıyla ondan sonraki girdiler bir sonraki çalışmayı bekler.
- Kabul edilsin ya da edilmesin, bir hamleden sonraki iki dakikalık bekleme girdi başınadır; aynı varlıktaki birkaç girdinin her biri geçiş başına bir kez hamle yapar.
- Sahte mod subscribe ve redeem'leri tutar, dolayısıyla sanal bir çalıştırma kararları gösterir, faizi asla. Lending ve staking hamlelerini de aynı şekilde tutar.
- Bir sağlık faktörü yalnızca girdiyi tutan bir lending aksiyonu çalışırken korunur. Her turda bir durumu ona yönlendirin ve `targetHealthFactor` değerini `minHealthFactor` değerinden epey uzak tutun; çünkü her geri ödeme bir işlemdir ve sonraki onun makbuzunu bekler.
- Bir Lido unstake talebi claim edilebilmeden önce Lido'nun sırasında bekler; `staked.pendingRequests` hâlâ bekleyeni gösterir. Rocket Pool hemen geri öder, ama yalnızca stake'i karşılayacak kadar tuttuğunda; o zamana kadar fazla stake edilmiş kalır.

## Sonraki

- [Metrik ve Limit Referansı](080-metrics-and-limits-reference.md): `earned`, `earnOffers`, `lent` ve `staked` dahil yeni metrik gruplarının tam kataloğu.
