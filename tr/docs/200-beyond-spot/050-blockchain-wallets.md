# Blok Zinciri Cüzdanları ve Transferler

> **Ön koşul:** [Vault'lar ve Hesap Türleri](010-vaults-and-account-types.md). Zincir üstü çalışma bir **zincir türü vault**, `address` / `holding` kapsamları ve `route` niteleyicisi kullanır.

Bir zincir vault'u tek bir blok zincirine bağlıdır (Ethereum, Arbitrum, Optimism, Polygon, BSC, Base, Solana, …). Bunun aracılığıyla Rapid Hunter bakiyeleri/fiyatları/gas'ı okuyabilir, **adres başına tutulan bakiyeleri** hedeflere doğru yakınsayabilir ve native/token transferleri, onaylar ve önceden imzalanmış işlemler gönderebilir. Akıllı kontrat okumaları ve yazmaları ayrıca [Kontrat Çağrıları](060-contract-calls.md)'nda ele alınır; DEX çalışması ise [DEX](070-dex-swaps-and-liquidity.md)'te.

Bir zincir vault'unun varlıkları — sahip olunan adresler, takip edilen token'lar, kontratlar, DEX havuzları — **platform düzeyinde bir kez sağlanır** (arayüz/API). Profil bunları başlangıçta yalnızca *tanımlar ve doğrular*; asla oluşturmaz veya kaldırmaz. İhtiyaç duyduğunuz yetenekleri vault alias'ında tanımlayın: `capChain`, artı duruma göre `capChainTokenTransfer`, `capChainContractCall`, `capChainDexSwap`, `capChainDexLiquidity`, `capTransferExternal`.

## Zincir varlıklarını tanımlama — `chainState` bloğu

```jsonc
"chainState": {
  "eth": {                                  // zincir-vault alias'ına göre anahtarlanır
    "addresses": {
      "main": { "address": "0xabc…", "isPrimary": true, "label": "Ana cüzdan" }
    },
    "trackedTokens": {
      "eth":  { "assetId": "native",  "label": "Ether" },          // "native" = zincirin yerel varlığı
      "usdc": { "assetId": "0xA0b8…", "label": "USDC", "atAddresses": ["main"] }
    },
    "contracts": {                          // isteğe bağlı; bkz. Kontrat Çağrıları bölümü
      "lidoStaking": {
        "address": "0xae7a…", "label": "Lido stETH",
        "methods": { "stake": { "signature": "submit(address referral)" }, "unstake": { "signature": "withdraw(uint256)" } }
      }
    },
    "holdings": {                           // adres başına, token başına yakınsama hedefleri
      "main": {
        "eth":  { "target": { "amountStrategy": "fixedQuantity", "amountValue": 0.5  }, "tolerance": 0.05 },
        "usdc": { "target": { "amountStrategy": "fixedQuantity", "amountValue": 1000 }, "tolerance": 10   }
      }
    }
  }
}
```

| Alt blok | Anahtarlar | Notlar |
| --- | --- | --- |
| `addresses.<alias>` | `address` (ham), `isPrimary`, `label` | Profile özgü alias → gerçek bir zincir adresi. |
| `trackedTokens.<alias>` | `assetId` (`"native"` veya token kontratı), `label`, `atAddresses` | Stratejinin izlediği token'lar. |
| `contracts.<alias>` | `address`, `label`, `methods.<alias>` (`signature`, isteğe bağlı `outputs`) | Stratejinin okuduğu/çağırdığı kontratlar — bkz. [Kontrat Çağrıları](060-contract-calls.md). `signature`'ı olmayan bir metot yüklenir ama okunamaz ve çağrılamaz. |
| `holdings.<addr>.<token>` | `target` (`amountStrategy`/`amountValue`), `tolerance` | `(adres, token)` başına istenen bakiye. Buradaki [hesaplanmış bir miktar](030-margin-trading.md#hesaplanmış-miktarlar) yalnızca sabitleri, sabitlenmiş okumaları ve varlığa hiç bakmayan okumaları okur. |

Her yerde alias'lar ham hex'i mantığınızdan uzak tutar: adresler, token'lar, kontratlar ve metotların hepsine profile özgü adlarıyla başvurulur. Tanımlanan her varlık canlı vault'ta var olmalıdır, aksi halde profil başlangıçta reddedilir.

**Birincil adresi platform yazar.** `isPrimary` olarak işaretlenen adres, zincir vault'unun kendisinin imzaladığı adrestir. Vault'lar stratejiye katıldığında ve profilin her kaydında, kaydı kim yaparsa yapsın (ayarlar sayfası, profil düzenleyicisi, asistan ya da bir katalog yükseltmesi), platform oraya vault'un kendi adresini yazar; motorun bir zincir vault'una verdiği her alias'ta, alias'ları motorun eşleştirdiği gibi eşleştirerek. Oraya yazılmış bir adresin üzerine yazılır; böylece bir strateji, vault'unun tutmadığı bir cüzdana yönlendirilemez. İki zincir vault'unun alabileceği ya da hiçbirinin alamayacağı bir alias olduğu gibi bırakılır, bloğun diğer adreslerine asla dokunulmaz ve stratejinin vault'larını okuyamayan bir kayıt reddedilir. Bir zincir vault'unun kendi adresi de genel ayarlarından değiştirilemez. Motor da bunu denetler: strateji başladığında her zincir bloğunun birincil adresi vault'un kendi adresleriyle, imzalama anahtarlarını tuttuğu adresler ve platformun onu adlandırdığı adresle karşılaştırılır; vault'un tutmadığı bir adres, lax ayarı ne olursa olsun başlatmayı reddettirir ve hata, platformun vault'un kendi adresini yazması için stratejinin yeniden kaydedilmesini ister. Bloğun diğer adresleri, bir karşı tarafın ya da yalnızca izlenen bir adres, denetlenmez.

## Tutulan bakiye yakınsaması (hedef biçimli)

`holdings` bildirimleri, `holding` kapsamındaki yakınsama hedefleridir (tarama birimi = bir `(adres, token)` çifti). `actionsChain` **`holdings`** fiili bunları yürür:

```jsonc
"actionsChain": {
  "syncHoldings": {
    "verb":      "holdings",
    "route":     { "vault": "eth" },
    "addresses": ["main"],              // adlandırılmış alias'lar ya da her adres için ["*"]
    "swapVia":   "uniUsdcEth"
  }
}
```

Her tur, taranan `(adres, token)` için canlı bakiyeyi hedefle karşılaştırır ve sapma `tolerance`'ı aştığında farkı, karşı-token'ı `swapVia` havuzu üzerinden takas ederek taşır. Tolerans içinde hiçbir şey olmaz — idempotenttir.

> **`addresses` zorunludur.** Aksiyonun değer taşıyabileceği adres alias'larını adlandırın ya da vault'un sahip olduğu her adres için `["*"]` yazın. Alanı dışarıda bırakmak "hepsi" olarak okunmaz, reddedilir: değer taşıyan bir aksiyonda unutulmuş bir alan, erişimini sessizce elinizdeki her cüzdana genişletmemelidir.

> **`swapVia` zorunludur.** Takas edilecek bir havuz olmadan holding'in gidip geleceği bir yer yoktur ve bir holding henüz çekeceği bir kaynak adresi adlandıramaz. Bunu atlayan bir aksiyon yakınsamayı reddeder ve bunu söyler; token'ı adresten yine kendisine göndermez, ki bu gas harcar ve sapmayı olduğu yerde bırakırdı.

## Değer gönderme (olay biçimli)

Üç zincir fiili, yakınsama adımları değil, **tek seferlik olaylardır**. **Durum onlara her yönlendiğinde** tetiklenirler, dolayısıyla durumun `check`'i sizin idempotentlik korumanızdır — onları dikkatle kapılayın yoksa her tur tekrar ederler.

**Native / token transferi** — `transferImmediate`:

```jsonc
"actionsChain": {
  "sweepUsdc": {
    "verb": "transferImmediate", "route": { "vault": "eth" },
    "fromAddress": "main",                 // sahip olunan adres alias'ı
    "toAddress":   "0xTreasury…",          // sahip olunan bir alias VEYA ham bir harici adres
    "asset":       "usdc",                 // bu zincirin kendi bloğundaki izlenen bir token alias'ı
    "amountStrategy": "fixedQuantity", "amountValue": 500
  }
}
```

Ham bir harici adrese gönderim `capTransferExternal` gerektirir. `asset` her zaman aynı zincirin bloğundaki **izlenen bir token alias'ını** adlandırır, asla bir kontratı ya da zincirin kendi varlığının adını değil; zincirin yerel varlığını göndermek için onu `assetId`'si `native` olan bir alias ile izleyin ve burada o alias'ı adlandırın. Bu, EVM olmayanlar dahil **herhangi bir** zincirde çalışır: Bitcoin zincirinde native bir gönderim BTC taşır; Solana'da SOL. Örneğin, izlenen alias'ın `btc` olduğu durumda sıcak bir cüzdandan soğuk depolamaya native BTC süpürmek:

```jsonc
"actionsChain": {
  "sweepToCold": {
    "verb": "transferImmediate", "route": { "vault": "btc" },
    "fromAddress": "hot",                  // sahip olunan bir Bitcoin adresi alias'ı
    "toAddress":   "bc1qcold…",            // ham bir harici Bitcoin adresi
    "asset":       "btc",                  // id'si "native" olan izlenen alias
    "amountStrategy": "fixedQuantity", "amountValue": 0.1
  }
}
```

**Harcayıcı onayı** — `approve` (bir kontrat token çekebilmeden önce bir ERC-20 izni verir):

```jsonc
"actionsChain": {
  "approveRouter": {
    "verb": "approve", "route": { "vault": "eth" },
    "fromAddress":     "main",
    "tokenContract":   "usdc",             // onaylanacak token alias'ı
    "spenderAddress":  "0xRouter…",        // ham harcayıcı (spender) kontrat adresi
    "amountStrategy":  "fixedQuantity", "amountValue": 1000000
  }
}
```

> **Onay tutarını açıkça yazın.** `approve` üzerinde yüzdelik bir `amountStrategy` reddedilir. Yürürlükteki izin henüz hiçbir yerde okunmaz, dolayısıyla onun bir payı sıfıra denk gelir ve sıfırı onaylamak bir *izni geri alan* çağrıdır — o harcayıcı üzerinden yapılan sonraki her takas, bir şey yeniden onaylayana kadar başarısız olurdu. `fixedQuantity` ya da `fixedNotional` kullanın.

**Önceden imzalanmış yayın** — `broadcastSignedImmediate` (çevrimdışı imzaladığınız baytları iletir):

```jsonc
"actionsChain": {
  "pushSigned": { "verb": "broadcastSignedImmediate", "route": { "vault": "eth" }, "signedBytesHex": "0x02f8…" }
}
```

## Zincir metrikleri

```jsonc
"metricsSimple": {
  "chainHoldings": { "amountHuman": true, "valueInMain": true, "totalValueInMain": false },  // kapsam = holding
  "tokenPrice":    { "spotInMain": true },                                                    // token başına
  "gasPrice":      { "current": true, "trendShort": false, "blobBase": false },               // zincir geneli
  "chainTx":       { "lastNonceUsed": false, "lastTimestamp": false }                          // adres başına
}
```

Her zincir okuması tek bir şeyle ilgilidir: bir `chainHoldings` okuması bir `(adres, token)` holding'iyle, bir `tokenPrice` okuması bir token'la, bir `chainTx` okuması bir adresle. `route`'u bunları adlandırabilir (`vault`, `addressAlias`, `tokenAlias`). Rotanın dışarıda bıraktığı yürünen birimden gelir: `holding` kapsamında onun vault'u, adresi ve token'ı, `address` kapsamında vault'u ve adresi, diğer varlık dışı kapsamlarda da vault'u. Dolayısıyla holding kapsamında yalın bir `chainHoldings.amountHuman` yürünen holding'i okur; address kapsamında ise rotasında bir `tokenAlias` ister. Gereken adres ya da token olmadan kalan bir okuma kullanılamaz okunur. Birini adlandıran bir rota her zaman kazanır.

`tokenPrice.spotInMain`'in okuduğu ve `chainHoldings.valueInMain`, `dexPool.totalLiquidity` ile lending, staking ve zincir aksiyonlarının üzerinden değer biçtiği bir token fiyatı, on saniyelik olduğunda yeniden hesaplanır. Yenisi hesaplanamadığı sürece son geçerli fiyat okunur.

Zincir üstü risk korumalarını durumun `check`'inde **metrik** koşulları olarak yazın. Örneğin gas pahalıyken beklemek için `gasPrice.current <= 40`, ya da holding kapsamında küçük bakiyelere dokunmamak için `chainHoldings.amountHuman > 600`. Çözümlü örnek süpürmesini tam olarak bu şekilde kapılar.

> **Adlandırılmış limit yardımcıları ve aksiyon limitleri reddedilir.** `gasCeilingGwei`, `chainBalanceFloor` ve diğer adlandırılmış yardımcılar ayrıştırılır ve denetlenir, ancak hiçbir şey onları hesaplamaz; bu şekilde yazılmış bir koruma bağlıymış gibi görünür ve hiç tetiklenmezdi. Bunlardan birini tanımlayan bir profil yükleme sırasında reddedilir; `actionsChain`, `actionsDex`, `actionsBorrow` veya `actionsPosition` üzerindeki bir `limits` bloğu da öyle. Korumayı yukarıdaki gibi durumun `check`'ine koyun. Varlık dışı bir `check`'in yalnızca bazı metrik ailelerini okuyabildiğini unutmayın - bkz. [varlık dışı bir durum kontrolünün okuyabildikleri](080-metrics-and-limits-reference.md#varlık-dışı-bir-durum-checki-neyi-okuyabilir).

> **Kullanılabilirlik.** `chainHoldings.amountHuman`/`valueInMain`, `tokenPrice.spotInMain` ve `gasPrice.current` güvenilir alanlardır. `totalValueInMain` ve `chainTx` alanları varsayılan olarak kapalıdır ve en iyi şekilde bilgilendirici olarak değerlendirilir. `tokenPrice.fairValue`, `gasPrice.trendShort` ve `gasPrice.blobBase` alanlarının bugün arkasında bir kaynak yoktur: ayrıştırılırlar, sonra her turda kullanılamaz okunurlar; dolayısıyla bunlardan birine dayanan bir kontrol her zaman `onUnknown`'a yönlenir.

## Çözümlü örnekler

- [`example-onchain-holdings.jsonc`](../examples/example-onchain-holdings.jsonc) — bir cüzdanın USDC tutmasını izleyin ve fazlalığı bir hazine adresine **yalnızca gas ucuz ve bakiye yeterince yüksek olduğunda** süpürün (metrik kontrolleriyle korunan, olay biçimli bir token transferi).
- [`example-bitcoin-send.jsonc`](../examples/example-bitcoin-send.jsonc) — **Bitcoin** zincirinde sıcak bir cüzdandan bir soğuk-depolama adresine **native BTC** gönderin; bakiyeyi bir rezerve kadar süpürün.

## Nelere dikkat etmeli

- **Olay biçimli fiiller (`transferImmediate`, `approve`, `broadcastSignedImmediate`) idempotent değildir.** Sıkı bir `check` olmadan her tur tekrar ederler. "Bir bakiye koru" için `holdings` yakınsamasını tercih edin; gerçek tek seferlikler için olay fiillerini kullanın ve onları, aksiyondan sonra yanlış hale gelen bir koşula bağlayın.
- Her alias (`address`, token, kontrat, metot, havuz) `chainState` / `dexState` içinde tanımlanmalı ve canlı vault'ta var olmalıdır, aksi halde başlangıç başarısız olur.
- Harici gönderimler `capTransferExternal` gerektirir; kontrat çağrıları `capChainContractCall`; DEX ise `capChainDex*` bayraklarını gerektirir.

## Sonraki

- [Kontrat Çağrıları](060-contract-calls.md) — herhangi bir kontratı `metricsContract` ile okuyun ve `contractCall` ile ham `contractCallRaw` kaçış kapısı aracılığıyla yazın.
