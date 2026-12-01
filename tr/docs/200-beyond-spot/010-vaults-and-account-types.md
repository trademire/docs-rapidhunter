# Vault'lar ve Hesap Türleri

> **Önce bunu okuyun.** [Bölüm II](README.md)'deki diğer her bölüm burada tanıtılan kelime dağarcığına dayanır: vault'lar, yetenekler, hesap türleri, kapsamlar ve `route` niteleyicisi. Bunların hiçbiri spot davranışını değiştirmez — tüm bu blokları atlayan bir profil, tam olarak ana kılavuzun anlattığı gibi çalışır.

Ana kılavuz [Vault](../140-glossary.md#vault)'u, borsa anahtarınızı tutan ve istekleri aracılayan tek bir TradeMire servisi olarak ele alır. Yaygın durum budur: tek vault, tek spot hesap. Bu bölüm bunu genelleştirir. Bir profil **aynı anda birden fazla vault'u** sürebilir, her vault **birden fazla hesap türünü** (spot, marjin, vadeli, …) sunabilir ve bir vault bir borsa yerine **bir blok zinciri uç noktası** bile olabilir. Bölüm II'nin geri kalanı bu çerçeve içinde işler.

## Bir vault'tan birçoğuna

Bir **vault**, platformun sizin adınıza aracılık ettiği adlandırılmış bir bağlantıdır — merkezi bir borsa (CEX) hesabı veya bir blok zinciri (zincir) uç noktası. Bir profilde vault'lara temel borsa ile değil, **alias** (sizin seçtiğiniz, `primary` veya `eth` gibi profile özgü bir ad) ile başvurursunuz. Başlangıçta strateji her alias'ı düğümünüze gerçekten bağlı vault'larla eşleştirir ve her birinin alias'ın istediğini yapabildiğini doğrular.

```mermaid
graph TD
    P[Profil] --> A1["alias: primary<br/><i>CEX — spot + marjin</i>"]
    P --> A2["alias: eth<br/><i>zincir — cüzdan + DEX</i>"]
    A1 --> V1[(Vault aracılığıyla<br/>Binance hesabı)]
    A2 --> V2[(Vault aracılığıyla<br/>Ethereum uç noktası)]
```

Hiçbir şey tanımlamazsanız profil **tek-varsayılan-vault** modunda çalışır: bağlı tek vault varsayılandır, hesap türü `spot`'tur ve tarama birimi varlıktır — yani bugünkü davranış.

## Vault'ları tanımlama — `vaults` bloğu

```jsonc
"vaults": {
  "unique": true,                 // Her alias farklı bir bağlı vault'a çözülür. Strateji böyle davranır; "false" sessizce yok sayılmak yerine reddedilir
  "aliases": {                    // isteğe bağlı; tek-varsayılan-vault modunu korumak için tümüyle çıkarın
    "primary": {                  // seçtiğiniz bir alias
      "default": true,            // tam olarak bir alias varsayılandır ("route.vault" atlandığında kullanılır)
      "include": ["binance"],     // bu alias'ın eşleşebileceği bağlı borsalar: herhangi biri için "*", ya da kısa adların listesi
      "exclude": [],              // hariç tutulacak borsalar (metin veya dizi); "include" ile örtüşmemeli
      "matchAuto": true,          // zorunlu, ama henüz uygulanmaz ("Vault'lar arasında sembol eşleştirme"ye bakın)
      "matchManual": false,       // zorunlu, ama henüz uygulanmaz
      "tolerancePercentage": 1.0, // zorunlu, 0 ile 500 arası, ama henüz uygulanmaz
      "requires": {               // isteğe bağlı yetenek geçidi (aşağıya bakın)
        "capSpot": true,
        "capMarginCross": true
      }
    },
    "eth": {
      "default": false,
      "include": ["ethereum"],    // zincir türü bir vault için bir zincir kısa adı
      "exclude": [],
      "matchAuto": true,
      "matchManual": false,
      "tolerancePercentage": 1.0,
      "requires": { "capChain": true, "capChainDexSwap": true }
    }
  }
}
```

Bir alias içinde şu alanlar **zorunludur**: `default`, `include`, `exclude`, `matchAuto`, `matchManual`, `tolerancePercentage`. Yalnızca `requires` isteğe bağlıdır. Bir bütün olarak `vaults` bloğu isteğe bağlıdır ve `aliases` alt nesnesi de öyledir — bunları atlayın ve tek-varsayılan-vault modunda kalın.

| Alan | Anlamı |
| --- | --- |
| `default` | Boolean. Tam olarak **bir** alias `true` olmalıdır. `route`'unda bir vault adlandırmayan bloklar bunu kullanır. |
| `include` | `"*"` (bağlı herhangi bir borsa/zincir) veya mekân kısa adlarından oluşan bir dizi (örn. `["binance","okx"]`). Alias bu kümeden bağlı bir vault'a eşleşir. |
| `exclude` | Hariç tutulacak bir kısa ad veya dizi. Bir girdi hem `include` hem de `exclude` içinde yer alamaz. |
| `matchAuto` / `matchManual` | Boolean'lar; aynı varlığın vault'lar arasında nasıl tanınacağını söylemeleri amaçlanır: sembolüyle ya da açık haritalarla. Profil yüklenirken okunur ve denetlenir, ama henüz uygulanmaz (sonraki bölüm). |
| `tolerancePercentage` | `0` ile `500` arası; iki mekânın emir defteri aynı varlık olarak ele alındığında izin verilen fiyat farkı olması amaçlanır. Profil yüklenirken okunur ve denetlenir, ama henüz uygulanmaz. |
| `requires` | İsteğe bağlı yetenek geçidi, başlangıçta doğrulanır (aşağıda). |

**Vault'lar alias'ları nasıl alır.** Strateji başladığında bağlı vault'ları alias'larla bire bir eşleştirilir. `include` içinde platformlarını sayan alias'lar önce eşleştirilir, ardından her platforma açık alias'lar (`"*"`); böylece açık bir alias, adlandırılmış birinin ihtiyaç duyduğu bir vault'u alamaz. Her vault tek bir alias alır ve vault'lar sabit bir sırayla, önce platforma sonra vault kimliğine göre alınır; dolayısıyla her başlatmada aynı vault'lar aynı alias'ları alır. Bağlı her vault bir alias almak zorundadır, yoksa strateji "Failed to match vault aliases in profile to actual attached vaults" ile durur.

### Vault'lar arasında sembol eşleştirme

Bir profil iki borsayı kapsadığında, "buradaki BTC" ile "oradaki BTC" aynı varlık olmalıdır. `matchAuto`'nun aynı sembolleri otomatik olarak eşleştirmesi, mekânların bir ticker üzerinde anlaşamadığı yerde (örn. `BTC` ve `XBT`) ise `matchManual: true`'nun açık bir haritayı uygulaması amaçlanır:

```jsonc
"vaults": {
  "aliases": { /* … yukarıdaki gibi … */ },
  "symbolMatchings": [
    {
      "from": "binance",          // kaynak mekân kısa adı
      "to":   "kraken",           // hedef mekân kısa adı
      "maps": { "BTC": "XBT" }    // bire bir sembol yeniden eşlemeleri (her iki yön de türetilir)
    }
  ]
}
```

`symbolMatchings` isteğe bağlı bir dizidir; her girdi bir kaynak ve bir hedef mekân adlandırır ve sembollerini bire bir eşler.

**Bunların hiçbiri henüz uygulanmaz.** Anahtarlar ve haritalar profil yüklenirken okunur ve denetlenir, sonrasında hiçbir şey onları kullanmaz: başka bir vault'taki bir okuma varlığı aynı adla okur ve kote edildiği marketi [Hedef Vault](../040-metrics/030-derived-metrics.md#hedef-vault) bölümünün anlattığı gibi seçer. Mekânlar bir varlığı farklı yazıyorsa, diğer vault'taki okumayı `targetAsset` ile o mekânın verdiği ada sabitleyin.

## Yetenekler — `requires` geçidi

Bir vault yalnızca TradeMire hesabınızın onun için etkinleştirdiklerini sunar. Bir alias üzerindeki isteğe bağlı `requires` bloğu bir **söz kontrolüdür**: başlangıçta, alias bir vault ile eşleştirildikten sonra, orada adı geçen her yetenek platformun o vault'a verdiklerine karşı denetlenir. Karşılanmayan bir gereksinim profili durdurur (veya gevşek modda bir uyarıya indirgenir). Bu, "profilim vadeli istiyor ama bu vault'ta hiç yok" durumunu, herhangi bir emir verilmeden önce yakalar.

Denetim, `include` / `exclude` listeleri alias'ın hangi vault'u alacağını seçtikten *sonra* çalışır — bu seçimi etkilemez. Yetersiz kalan bir vault'a sahip alias, farklı bir vault seçme ipucu değil, düzeltilecek bir hatadır.

İki durumda profil durdurulmaz, yalnızca uyarı verilir:

- **Bu motorun tanımadığı bir ad.** Yeni yetenekler platforma motor onları öğrenmeden önce ulaşabilir, bu yüzden tanınmayan bir ad reddedilmek yerine bildirilir ve atlanır. Bu uyarıya dikkat edin: **yanlış yazılmış** bir yetenek de tam olarak böyle görünür ve yanlış yazılmış bir gereksinim hiçbir zaman uygulanmaz.
- **Verilmiş bir yetki kaydı yok.** Platform vault için hiçbir yetenek kaydı göndermediyse, daraltılmış bir şey yoktur ve karşılaştırılacak bir kayıt da yoktur. Gereksinim karşılanmış sayılmak yerine denetlenmedi olarak bildirilir.

Yetenek adları platform tarafından tanımlanır ve **büyük/küçük harfe duyarlıdır** — `USDTM`, `USDCM`, `CoinM` yazımlarına dikkat edin. Tam liste:

| Yetenek | Neyi etkinleştirir |
| --- | --- |
| `capSpot` | Spot işlem. |
| `capFunding` | Transferlerin indiği fonlama hesabı. |
| `capMarginCross` / `capMarginIsolated` / `capMarginPortfolio` | Çapraz / izole / portföy marjini ve borçlanma-geri ödeme. |
| `capFuturesUSDTM` / `capFuturesCoinM` / `capFuturesUSDCM` | Uzlaşı para birimine göre vadeli işlemler. |
| `capPerpetualsUSDTM` / `capPerpetualsCoinM` | Perpetual swaplar. |
| `capOptions` | Opsiyonlar. |
| `capPrediction` | Bir tahmin piyasasının sonuçları. Vault'un mekânı Polymarket, Kalshi ya da Limitless gibi bir tahmin piyasasıysa ve vault `capSpot`'a sahipse karşılanır, çünkü sonuçlar mekânın spot hesabı üzerinden işlem görür. Platform bunu vault'un yetki kaydında göndermez; motor onu mekândan yanıtlar. |
| `capEarn` | İşlem yapmak yerine getiri elde etmek için ayrılan para. [`earned` bloğu ve `actionsEarn`](078-earn-staking-and-lending.md) tarafından kullanılır. |
| `capUnifiedAccount` / `capUnifiedCollateral` | Hangi işlem ailelerinin tek bir cüzdanı paylaştığı. Asla ikisi birden olmaz. |
| `capStaking` / `capLending` | Bir zincirin işletilmesine konan para; bir zincirde ödünç verilen ve karşılığında borçlanılan para. |
| `capTransferMain2Main` / `capTransferMain2Sub` / `capTransferSub2Main` / `capTransferSub2Sub` / `capTransferExternal` | [Fonlama ve Transferler](020-funding-and-transfers.md)'deki transfer yolları. |
| `capChain` | Zincir vault operasyonları (bakiyeler ve okumalar). |
| `capChainNativeTransfer` / `capChainTokenTransfer` | Zincir üstü native ve token transferleri. |
| `capChainContractCall` / `capChainDexSwap` / `capChainDexLiquidity` | Kontrat çağrıları, DEX takasları ve likidite. |
| `capReadTransactions` / `capReadSubAccounts` | Bazı borsaların ayrı bir kapsam olarak sattığı okumalar. Bunlar kısıtlı değil, verilmiş olarak başlar. |

> **Henüz uygulanmıyor.** `requires` yukarıda anlatıldığı gibi vault'a karşı denetlenir. Profilinizin geri kalanına karşı *çapraz* denetlenmez: yönlendirilen alias'ın hiç tanımlamadığı bir yeteneğe ihtiyaç duyan bir metrik veya aksiyon şu anda kabul edilir. `requires`'ı vault üzerinde bir koruma ve profilin neyi kullandığının belgelenmesi olarak görün; kendi tanımlarınızın eksiksizlik denetimi olarak değil.

## Hesap türleri

Tek bir CEX vault'u **birden fazla bakiye/emir kovası** tutar. Spot bunlardan biridir; marjin ve vadeli ise diğerleridir. Rapid Hunter bunları kebab-case **hesap türü alias'larıyla** adlandırır:

| Alias | Hesap türü | Notlar |
| --- | --- | --- |
| `spot` | Spot cüzdan | `route.accType` atlandığında varsayılan. |
| `funding` / `funding-crypto` / `funding-fiat` | Fonlama (işlem dışı) cüzdanı | Yatırımların indiği yer; bkz. [Fonlama ve Transferler](020-funding-and-transfers.md). |
| `margin-cross` / `margin-isolated` / `margin-portfolio` | Marjin hesapları | Bkz. [Marjin İşlemleri](030-margin-trading.md). |
| `futures-usdtm` / `futures-coinm` / `futures-usdcm` | Uzlaşı para birimine göre vadeli | Bkz. [Vadeli İşlemler ve Perpetualler](040-futures-and-perpetuals.md). Çoğu borsa perpetual'larını da, vadeli kontratlarının yanında burada işler. |
| `perpetuals-usdtm` / `perpetuals-coinm` | Perpetual swaplar | Perpetual'ları ayrı tutan borsalarda: Phemex (`perpetuals-usdtm`) ve Deribit (`perpetuals-coinm`). Aynı bölüm. |
| `unified` | Filtre nöbetçisi | "herhangi bir hesap türü"nü seçer; gerçek bir kova değildir. |
| `options` | Ayrılmış | Yer tutucu; henüz hiçbir profil bloğu üzerinde işlem yapmaz. |

Bu alias'lar platformun dahili hesap türü kodlarını yansıtır (referans için: `spot`=210, `margin-cross`=320, `margin-isolated`=310, `funding`=100, `futures-usdtm`=402, `perpetuals-usdtm`=412, …). **Siz yalnızca alias'ı yazarsınız**; kodlar platform-dahilidir.

### `accountTypes` bloğu — kullanım üst sınırları

`accountTypes`, bir vault'un hangi kovaları kullandığını tanımlar ve her birinin vault portföyünün ne kadarını tüketebileceğini sınırlar. Yalnızca **tanım amaçlıdır** — hiçbir tahsis hedefi taşımaz. (Bir kovaya bakiye *taşımak* [`actionsTransfer`](020-funding-and-transfers.md)'in işidir, bu bloğun değil.)

```jsonc
"accountTypes": {
  "primary": {                          // vault alias'ına göre anahtarlanır
    "spot":             { "utilisation": "60%" },
    "margin-cross":     { "utilisation": "100%" },
    "futures-usdtm":    { "utilisation": "50%" }   // vault vadeli de işliyorsa, bir OKX ya da Bybit vault'unun yaptığı gibi
  },
}
```

`utilisation` üst sınırı normal [bütçe kademenizin](../008-core-concepts.md#bütçe-kademesi) üzerine çarpılır: `spot` üzerindeki %60'lık bir üst sınır, oradaki kapışmanın kademenin aksi halde ayıracağı miktarın en fazla %60'ını kullanabileceği anlamına gelir.

**Zincir vault'ları burada yer almaz.** Bu bloğun sınırladığı kovalar borsa hesap türleridir ve bir zincir vault'unun hiçbiri yoktur - tuttuğu şey bunun yerine kendi [`chainState`](050-blockchain-wallets.md) bloğuyla tanımlanır. Dolayısıyla tek vault'u bir zincir vault'u olan bir profilin hiç `accountTypes` bloğu olmaz ve bir zincir vault'u için böyle bir blok adlandırmak profil yüklenirken reddedilir.

## Kapsamlar ve tarama birimleri

Ana kılavuzda her [tur](../140-glossary.md#tur) **varlıkları** tarar. Spot ötesinde, bir turun üzerinde yinelendiği *şey* hesap türüne bağlıdır. Rapid Hunter buna **kapsam** (veya tarama birimi) der. Yedi tane vardır:

| Kapsam | Neyin üzerinde yinelenir | Kullanan |
| --- | --- | --- |
| `asset` | temel varlık sembolü (örn. `BTC`) | spot, funding, çapraz marjin |
| `tradePair` | bir çift (örn. `BTC/USDT`) | izole marjin |
| `contract` | bir kontrat sembolü (örn. `BTCUSDT`) | vadeli, perpetualler |
| `address` | sahip olunan bir adres alias'ı | zincir gönderimleri, lending ve staking |
| `holding` | bir `(adres, token)` çifti | zincir bakiyeleri |
| `pool` | bir DEX havuzu alias'ı | DEX takasları ve likidite |
| `accountType` | bir vault'un hesap türü kovaları, vault başına bir birim | hesaplar arası tahsis, earn hedefleri |

Kapsam normalde bir bloğun yönlendirildiği hesap türünden **çıkarılır** (çapraz marjin → `asset`, izole → `tradePair`, vadeli → `contract`, zincir üst sınırları → `address`/`holding`, DEX → `pool`). Elle nadiren ayarlarsınız; ayarladığınızda ise aşağıdaki `route` niteleyicisi aracılığıyla yaparsınız.

## Aşağı akış bloklarını yönlendirme — `route` nesnesi

Herhangi bir metrik, limit, emir dağılımı, aksiyon veya hedef, **hangi vault, hesap türü ve kapsam** üzerinde işlediğini sabitlemek için isteğe bağlı bir `route` taşıyabilir:

```jsonc
"route": {
  "vault":          "primary",        // alias; varsayılanı "default" vault'tur
  "accType":        "margin-cross",   // varsayılanı "spot"
  "scope":          "asset",          // genellikle accType'tan çıkarılır
  "addressAlias":   "main",           // yalnızca zincir kapsamları
  "tokenAlias":     "usdc",           // zincir holding kapsamı
  "poolAlias":      "uniUsdcEth",     // DEX kapsamı
  "contractSymbol": "BTCUSDT",        // vadeli kapsamı
  "earned":         "usdtFlex",       // yalnızca earn okumaları: earned bloğunun bir girdisi
  "lent":           "wethLoan",       // yalnızca lending okumaları: lent bloğunun bir girdisi
  "staked":         "ethStake"        // yalnızca staking okumaları: staked bloğunun bir girdisi
}
```

`route`'u tümüyle atlayın; blok o zaman **varsayılan vault'u, spot hesabını ve varlık kapsamını** hedefler — yani zaten bildiğiniz spot davranışı. Yalnızca ihtiyaç duyduğunuz anahtarları eklersiniz; geri kalan her şey varsayılana döner.

Vault adlandırmayan bir rota varsayılan vault üzerinde çalışır: `default` olarak işaretlenen alias, ya da `vaults` bloğu olmayan bir profilde stratejinin çalıştığı ve motorun `default` dediği tek vault. Bu; transferler, borçlar, pozisyonlar, zincir çağrıları, takaslar ve bunların hedefleri ile `earned` girdileri için geçerlidir. `lent` ve `staked` girdileri de `default` olarak işaretlenen alias'ı aynı şekilde alır, ancak vault'larının bir `chainState` bloğu taşıması gerektiğinden bir `vaults` bloğuna ihtiyaç duyarlar.

## Kapsam başına durum makinesi girişi

**Varlık kapsamı** (spot, çapraz marjin, funding), [durum makinesini](../080-states-and-start.md) tam olarak ana kılavuzun anlattığı gibi başlatır — `stateBeginBuy` / `stateBeginSell` / `stateBeginTags` / `stateBeginForbidden` ile. (Eşdeğer olarak, bunları bir `stateBegin.asset` nesnesi altında yuvalayabilirsiniz: `{ "buy": …, "sell": …, "tags": …, "forbidden": … }` — iki biçim birbirinin yerine kullanılabilir; ikisini aynı anda kullanmayın.) Bu, spot için değişmemiştir.

**Diğer kapsamlar `stateBegin` kullanmaz.** Her biri, kendi `states` bloğunuzda tanımladığınız **kurallı olarak adlandırılmış bir giriş durumundan** başlar; motor onu sabit bir adla arar:

| Kapsam | Tanımladığınız giriş durum(lar)ı |
| --- | --- |
| `accountType`, `holding`, `address`, `pool`, `tradePair` | `default` adlı bir durum |
| `contract` (vadeli / perpetualler) | `long`, `short`, `flat` adlı durumlar — motor **canlı pozisyon** tarafına uyanına girer |

Yani bir transfer, zincir veya DEX profili `default` adlı bir durum tanımlar; bir vadeli profili `long` / `short` / `flat` tanımlar (genellikle hepsi aynı pozisyon-uzlaştırma aksiyonuna yönlenir):

```jsonc
// Transfer / zincir / DEX (varlık dışı) profili — motor "default"ta başlar:
"metricsSimple": {
  "accountBalance": { "total": { "targetAsset": "USDT", "route": { "accType": "spot" } } }   // sabitlenmiş: burada hiçbir varlık yürünmez
},
"states": {
  "default": { "check": "accountBalance.total >= 0", "onTrue": "topUpSpot", "onFalse": "misc.skip", "onUnknown": "misc.skip" }
}

// Vadeli (kontrat kapsamı) — motor canlı tarafa göre long / short / flat'te başlar:
"metricsSimple": {
  "position": { "markPrice": { "route": { "contractSymbol": "BTCUSDT" } } }                 // kontrata sabitlenmiş
},
"states": {
  "flat":  { "check": "position.markPrice > 0", "onTrue": "reconcileBtcPerp", "onFalse": "misc.skip", "onUnknown": "misc.skip" },
  "long":  { "check": "position.markPrice > 0", "onTrue": "reconcileBtcPerp", "onFalse": "misc.skip", "onUnknown": "misc.skip" },
  "short": { "check": "position.markPrice > 0", "onTrue": "reconcileBtcPerp", "onFalse": "misc.skip", "onUnknown": "misc.skip" }
}
```

**Bu kapsamlardaki okumalar.** Bu kapsamlarda hiçbir varlık yürünmez; dolayısıyla bakiye ya da piyasa fiyatı gibi bir varlıkla ilgili bir okuma bildiriminde `targetAsset` ister, bir pozisyon okuması da `route.contractSymbol`. Sabitlenmezse kullanılamaz okunur ve durum her tur `onUnknown`'ı alır.

**Varlık kapsamı dışında emir ve rekabet aksiyonları.** Bir rekabet aksiyonu ve `ordersSideCurrent.cancel_all` gibi basit bir emir aksiyonu, takip edilen bir varlığın çiftinde işlem yapar. Bir `default` durumundan ulaşıldığında hiçbir şey yapmaz ve birimin tur raporundaki satırı aksiyonu adlandırarak bunu söyler. Kontrat kapsamının `long`, `short` ve `flat` durumlarından ise **kontratın baz varlığı** için çalışır:

- Baz, borsanın kontrat kataloğunun verdiği yerde borsanın ona verdiği addır; aksi hâlde sembolden okunur: `BTCUSDT`, `BTC-USD-SWAP` ve `ETH_USDT` sırasıyla `BTC`, `BTC` ve `ETH` verir. `positions` bloğundaki her kontratın bazı, hiçbir şey onu alım-satım için seçmese bile yüklemeden itibaren takip edilir. Hiçbir takip edilen varlık eşleşmediğinde aksiyon hiçbir şey yapmaz ve birimin satırı kontratı adlandırır.
- Emirleri varlığın coin'i cinsinden, coin başına fiyatıyla hesaplanır ve borsaya kontratın kendi büyüklüğüyle sayılarak gider: kontrat başına 0.01 BTC tutan OKX'in `BTC-USDT-SWAP`'ında 0.5 BTC'lik bir emir, kontratın adımına aşağı yuvarlanarak 50 kontrat olarak gider. Borsanın aldığı miktar coin olarak geri okunur; dolayısıyla bütçeler, bakiyeler ve tur raporu coin olarak kalır. Ters (inverse) bir kontrat hiç emir almaz ve birimin satırı nedenini söyler; vault'un henüz listelemediği bir kontrat listelenmesini bekler. Bin coin olarak sayılan bir kontrat (`1000PEPEUSDT`), fiyatı bin coin başına olduğundan hiçbir takip edilen varlıkla eşleşmez.
- Aksiyon emirlerini aynı vault'taki coin'in kendi piyasasına göre fiyatlar ve denetler; dolayısıyla yalnızca vault'un o piyasayı kontratın yanında listelediği yerde emir verir, OKX, Gate.io, Bybit ve Bitget vault'larının yaptığı gibi. KuCoin, MEXC, HTX ve Kraken Futures vault'ları hiçbir piyasa listelemez, dolayısıyla orada hiçbir şey vermez; oradaki bir pozisyon hedefi üzerinden kapatılır (bkz. [Vadeli İşlemler ve Perpetualler](040-futures-and-perpetuals.md#yakınsama--actionsposition)).
- Aksiyon o varlık için varlık kapsamının çalıştıracağı gibi çalışır, ancak emirleri kontratın rotasını alır: `positions` girdisinin vault'u, hesap türü ve kontrat sembolü.
- Bir dağılım yalnızca `side` değerinin adlandırdığı yönde emir verir; `reduceOnly` olan bir dağılım ise yalnızca canlı pozisyonu kapattığı yerde: bir long'da reduce-only bir satış, bir short'ta reduce-only bir alış; pozisyonun tuttuğundan boyutlandırılır ve mark fiyatından değerlenir. Her reduce-only emir bir spot varlığa göre değil, pozisyonun tuttuğu coin'lere göre denetlenir ve onlardan kalana göre kırpılır; dolayısıyla bir merdiven asla tutulandan fazlasını kapatmaz. Flat bir kontratta reduce-only bir dağılım hiçbir şey vermez.
- Açan bir alış, vault'un o varlığı vadeli bakiyeleri arasında listelediği yerde, kontratın uzlaştığı vadeli cüzdanı kullanır. Varlığın [bütçesini](../030-assets-and-budget.md) hedefler: `compete` değeri o cüzdanın değerinin bir payı ya da bir tutar olarak, `max` değerine kadar alınır, zaten tutulan long'un değeri düşülür ve cüzdanda kullanılabilir olandan fazlası kullanılmaz. Böyle bir cüzdan tutmayan bir vault'ta varlık kapsamındaki gibi spot'tan bütçelenir. Reduce-only olmayan bir satış hâlâ vault'un spot'ta tuttuğu coin'den boyutlandırılır ve ona göre denetlenir; dolayısıyla orada hiç tutulmuyorsa hiçbir şey vermez; bir short'u bir pozisyon hedefiyle açın.
- Varlığın kendi bekleyen emirlerine dokunulmaz ve kontratın zaten açık bir emri olan ya da son bir dakikada, vault'un henüz listelemeyebileceği bir emir verilmiş bir yönüne emir eklenmez.
- Basit bir emir aksiyonunun burada kendi yönü yoktur, dolayısıyla varlığın her iki yönünde çalışır. Motor vadeli emirleri henüz izlemediğinden kontratın değil, varlığın takip edilen emirlerini iptal eder.

`misc.skip` ve `misc.pause` her durumdan çalışır ve sessiz kalır. Bir vadeli pozisyonu doğrudan kapatmanın en basit yolu, `positions` girdisine verilen ve `actionsPosition` tarafından yakınsanan `flat` bir hedef olmaya devam eder.

Yalnızca varlık dışı kapsamları kullanan bir profil hiçbir `stateBegin` bloğuna ihtiyaç duymaz — ve `useBuySide` / `useSellSide` varsayılanı `false` olduğundan, hiçbir varlık giriş durumu da gerekmez. (Bir `stateBegin` bloğu eklerseniz, o blok bir `asset` alt nesnesi içermelidir.)

## Geriye dönük uyumluluk

Yukarıdaki her şey tercihe bağlıdır. Asgari uygulanabilir omurga *hiçbir şeydir*: `vaults`, `accountTypes`, `route` ve `stateBegin`'i atlayın; strateji ana kılavuzun belgelediği tek-varsayılan-vault, spot-hesap, varlık-kapsamı yolunu çalıştırır. Blokları yalnızca istediğiniz yetenekler için ekleyin.

## Nelere dikkat etmeli

- **Tam olarak bir** alias'ın `default: true` olması. İki varsayılan (ya da birden fazla alias varken hiç varsayılan olmaması) bir hatadır.
- Bir alias'ın `requires`'ı eşleşen vault ile uyuşmalıdır — bir uyumsuzluk, tasarım gereği profili başlangıçta durdurur.
- `accountTypes` **kullanımı** sınırlar; bir kovayı *fonlamaz*. Bakiye taşımak için [`actionsTransfer`](020-funding-and-transfers.md)'i kullanın.
- Bir metrik kullanılamaz olarak okunuyorsa, `route`'unun platformun o yeteneği gerçekten verdiği bir vault'a işaret ettiğini kontrol edin. Yeteneği o alias'ın `requires`'ına eklemek onu vermez — yalnızca eksikliğin sonradan ortaya çıkması yerine profili başlangıçta durdurmasını sağlar.
- Varlık dışı bir kapsam `default` adlı bir durumdan (veya kontrat kapsamı için `long`/`short`/`flat`) başlar — onu `states` içinde tanımlayın. `stateBegin` yalnızca varlık kapsamını yapılandırır. Profil yüklenirken bunlar açısından denetlenir; dolayısıyla eksik bir giriş durumu her turda sessizce başarısız olmak yerine başlangıçta bir kez bildirilir.
- Bu kapsamların her biri durum makinesini tarama birimi başına **bir kez** yürür. Tanımladıkları şey bir hedeftir ve yön, tutulan ile istenen arasındaki farkta örtüktür; dolayısıyla varlık kapsamındaki gibi ayrı bir alış ve satış yönü yoktur.

## Sonraki

- [Fonlama ve Transferler](020-funding-and-transfers.md) — en küçük yeni alan; vault'ları, hesap türlerini ve yönlendirmeyi tek başlarına çalıştırır.
- Eşlik eden profil: [`example-multi-vault-spine.jsonc`](../examples/example-multi-vault-spine.jsonc).
