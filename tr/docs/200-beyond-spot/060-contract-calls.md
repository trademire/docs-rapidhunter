# Kontrat Çağrıları

> **Ön koşul:** [Blok Zinciri Cüzdanları ve Transferler](050-blockchain-wallets.md). Kontrat etkileşimi bir zincir vault'unda yaşar ve `chainState` içindeki `contracts` bildirimlerini kullanır.

Transferlerin ötesinde, bir zincir vault'u **rastgele akıllı kontratlardan okuyabilir ve onlara yazabilir**. Üç araç vardır:

- Herhangi bir kontrat değerini bir metriğe **okuyun** — `metricsContract`.
- *Kayıtlı* bir kontrat metoduna, idempotent olarak, bir hedefe doğru **yazın** — `actionsChain` fiili `contractCall`.
- *Herhangi* bir kontrata ham adres ve imzayla **yazın** — `actionsChain` fiili `contractCallRaw`, kaçış kapısı.

## Bir kontratı ve metotlarını bildirmek

Bir kontrat `chainState.<vault>.contracts` altında bir kez bildirilir; okumalar ve çağrılar onu ve metotlarını alias'larıyla anar. Bir metot okunmadan ya da çağrılmadan önce bir `signature` ister: `{}` olarak bildirilen bir metot profil yüklenirken kabul edilir, ardından üzerindeki her okuma ya da çağrı "has no stored signature" ile başarısız olur.

```jsonc
"chainState": {
  "eth": {
    "contracts": {
      "vaultLimits": {
        "address": "0x1111111111111111111111111111111111111111",
        "label":   "Zincir üstü harcama limiti",
        "methods": {
          "getSpendingLimit": { "signature": "getSpendingLimit(address owner)", "outputs": ["uint256 amount"] },
          "setSpendingLimit": { "signature": "setSpendingLimit(uint256 newLimit)" }
        }
      }
    }
  }
}
```

| Anahtar | Anlamı |
| --- | --- |
| `signature` | Metot, kontratın ABI'sının ya da kaynağının yazdığı gibi, parametre adlarıyla birlikte: `"supply(address asset, uint256 amount, address onBehalfOf, uint16 referralCode)"`. Metot yalnızca türlerden bulunur, dolayısıyla `"setSpendingLimit(uint256)"` aynı metodu çağırır; adlar, adlandırılmış argümanların sıraya konmasını sağlar. `memory` ve `calldata` gibi sözcükler atlanır; Solidity kaynağının çoğu zaman yazdığı gibi `uint` ya da `int` yazılan bir tür, `uint[]` gibi listeler dahil, `uint256` ya da `int256` olarak okunur, çünkü metot türlerinin tam hâliyle bulunur. İmza olarak okunamayan bir imza yüklemede reddedilir. |
| `outputs` | İsteğe bağlı. Metodun döndürdüklerinin adları, sırasıyla; bir çıktıyı adıyla seçen okumalar için. `"uint256 amount"` ve `"amount"` ikisi de `amount` çıktısını adlandırır. |

### Adlandırılmış argümanlar

Okumalar ve alias çağrıları argümanlarını adlandırılmış bir harita olarak alır: `"args": { "owner": "main" }`. Motor bunları, profil hangi sırayla yazarsa yazsın, imzadaki parametrelerin sırasına koyar. Okuma ya da çağrı çalıştığında:

- Her parametre bir argüman ister. Eksik olan adıyla reddedilir ("the argument "owner" of getSpendingLimit(address) is missing"), metodun parametresi olmayan bir ad da öyle.
- Parametrelerini adlandırmayan bir imza, yalnızca metodun tek parametresi varsa argüman alır. Başka her metot, sırayı tahmin etmek yerine parametrelerinin imzada adlandırılması istenerek reddedilir.

Bir argümanın değeri neyi temsil eder:

| Yazılan değer | Kontratın aldığı |
| --- | --- |
| Aynı vault'un `chainState`'indeki bir adres alias'ını, takip edilen bir token alias'ını ya da bir kontrat alias'ını adlandıran metin | O adres. Takip edilen bir token kendi kontrat adresini verir. |
| Profildeki bir metriği adlandıran metin | Metriğin, yürünen birim için değeri, tam sayıya yuvarlanmış olarak. Henüz değeri olmayan bir metrik çağrıyı ya da okumayı reddettirir; kendi argümanlarında, doğrudan ya da başka bir kontrat okuması üzerinden geri adlandırılan bir kontrat okuması da öyle: orada henüz değeri yoktur. |
| Başka her metin | Yazıldığı gibi metin, örneğin ham bir `0x…` adresi. |
| Bir sayı | Sayı; kontratın kendi biriminde tam sayı olmalıdır (wei, ya da bir token'ın en küçük birimi: 6 ondalıklı 1 USDC `1000000`'dır). Kesirli bir sayı reddedilir. Düz yazılmış bir tam sayı, 18446744073709551615'e kadar, kontrata her basamağıyla ulaşır; üslü ya da kesirli yazılmış (`1e18`) ya da bu sınırı aşan 9007199254740992 veya daha büyük bir sayı yüklemede reddedilir. Böyle bir sayıyı `"1000000000000000000"` gibi bir basamak dizisi olarak yazın; bu her zaman tam olarak gönderilir. |
| `true` / `false` | Bayrak. |

## Kontrat durumunu okuma — `metricsContract`

`metricsSimple`'ın (sabit bir katalog) aksine, `metricsContract` bir **açık katalogdur**: her okuma girdisini siz adlandırırsınız ve strateji o değeri zincirden okur.

```jsonc
"metricsContract": {
  "currentSpendingLimit": {
    "route":       { "vault": "eth" },
    "contract":    "vaultLimits",      // chainState.<vault>.contracts'tan bir kontrat alias'ı
    "method":      "getSpendingLimit", // o kontrattaki bir metot alias'ı
    "outputField": "amount",           // metodun outputs'undan bir ad VEYA "0" gibi sıfırdan sayılan bir konum
    "args":        { "owner": "main" } // adlandırılmış argümanlar: alias / değişmez / metrik adı
  },
  "hasVoted42": {
    "route": { "vault": "eth" }, "contract": "governance", "method": "hasVoted",
    "outputField": "0",                                  // konuma göre seçilen ilk çıktı
    "args": { "proposalId": 42, "voter": "main" }
  }
}
```

| Alan | Anlamı |
| --- | --- |
| `route` | Kontratın bulunduğu vault; yazılmazsa varsayılan vault. O vault'un kontratı bildiren bir `chainState` bloğu olmalıdır. |
| `contract` / `method` | `chainState.<vault>.contracts` altında tanımlanan alias'lar. İkisi de yüklemede denetlenir. |
| `outputField` | **Zorunlu.** Metodun `outputs`'undan bir ad, ya da sıfırdan sayılan bir konum (`"0"`, `"1"`). Metodun listelemediği bir ad okumayı başarısız kılar. |
| `args` | Yukarıda anlatıldığı gibi adlandırılmış argümanlar. Parametresiz bir metot için isteğe bağlı. |

Her çıktı, kontratın yanıtının baştan sayılan 32 baytlık bir sözcüğü olarak okunur ve sözcüğün tamamı okunur: 27 ondalıklı birimdeki bir oran kadar büyük bir değer de doğru okunur, yaklaşık 15 anlamlı basamakla. Değer kontratın kendi birimindedir, ondalık uygulanmaz; bir bayrak `0` ya da `1` okunur. Bu; sayılara, bayraklara ve adreslere, tek ya da birkaç tane olarak uyar. Bir `string`, `bytes` ya da dizi çıktısı bu haliyle okunmaz, çünkü onun sözcüğü verinin kendisini değil, verinin nerede durduğunu tutar; böyle bir çıktıyı okumayın.

Bir kontrat okuması bildirildikten sonra diğer metrikler gibidir: bir durum `check`'i, fonksiyonel bir metrik, fonksiyonel bir limit ya da final bir metrik onu adıyla anabilir; bir `contractCall` onu `liveMetric`'i olarak alır. Türetilmiş metrikler kontrat okumalarından önce okunur, dolayısıyla türetilmiş bir metrik onu kullanamaz. Bir kontrat okuması zinciri okur, dolayısıyla her kapsamda yanıt verir. Girdi adları, diğer metrik adlarıyla aynı kurallara tabidir — bkz. [Bir metriği adlandırmak](../040-metrics/README.md#bir-metriği-adlandırmak).

## Kayıtlı bir kontrata yazma — `contractCall`

`contractCall` **hedef biçimli ve idempotenttir**: bir yazma metodunu bir `liveMetric` (ortaya çıkan durumun bir `metricsContract` okuması) ile eşler ve yalnızca canlı değer `target`'tan `tolerance`'ı aşacak biçimde saptığında tetiklenir.

```jsonc
"actionsChain": {
  "ensureSpendingLimit": {
    "verb":         "contractCall",
    "route":        { "vault": "eth" },
    "fromAddress":  "main",                 // sahip olunan adres alias'ı (vault imzalar)
    "contract":     "vaultLimits",          // kontrat + metot alias'ları
    "method":       "setSpendingLimit",
    "target":       1000,                   // canlı okumanın istenen değeri, kendi biriminde
    "tolerance":    10,                     // bir sayı, ya da hedefin "1%" gibi bir yüzdesi
    "liveMetric":   "currentSpendingLimit", // mevcut değerin metricsContract okuması
    "amountArg":    "newLimit",             // miktarı taşıyan parametre
    "stepStrategy": "setTarget",            // setTarget: miktar = target;  deltaToTarget: miktar = target - canlı
    "args":         {}                      // diğer adlandırılmış argümanlar
  }
}
```

| Alan | Anlamı |
| --- | --- |
| `fromAddress`, `contract`, `method` | Adres/kontrat/metot alias'ları. Metodun bir `signature`'ı olmalıdır. |
| `target` | `liveMetric`'in okuması gereken değer, o okumanın biriminde bir sayı olarak. Çağrı bir miktar taşıyorsa yüzde olarak yazılan bir hedef yüklemede reddedilir, çünkü miktar okumanın kendi biriminde sayılır. |
| `tolerance` | Hedefin çevresindeki ölü bant: bir sayı, ya da hedefin bir yüzdesi. İçinde hiçbir şey gönderilmez. |
| `liveMetric` | **Zorunlu.** Bu çağrının sürdüğü zincir üstü değeri adlandıran bir `metricsContract` girdisi. Yürünen birim için okunur. |
| `amountArg` | **İsteğe bağlı.** Miktarı alan, imzada adlandırılmış metot parametresi. Miktarı çağrının parası olarak göndermek için onun yerine `_msgValue` yazın. Miktar, hesaplandığı canlı okumanın birimini korur (okuma zincirin parasını sayıyorsa wei) ve her miktar gibi tam sayıya yuvarlanır; yalnızca ham bir çağrının `msgValue`'su tam coin'lerle yazılır. Miktar taşımayan bir çağrı için atlayın. |
| `stepStrategy` | `amountArg` varsa **ancak ve ancak** o zaman gereklidir: `setTarget` hedefi gönderir; `deltaToTarget` canlı okumadan hedefe olan farkı gönderir. Miktar, kontratın biriminde tam sayıya yuvarlanır. Sıfır ya da daha az bir miktar hiçbir şey göndermez; dolayısıyla `deltaToTarget` ile hedefinin üstündeki bir canlı okuma olduğu gibi bırakılır. |
| `args` | Metodun diğer adlandırılmış argümanları. `amountArg` ile, miktar parametresi dışındaki her parametre. |

Hedef biçimli olduğundan, `contractCall`'a her tur yönlendirebilirsiniz; zincir üstü değer sapana kadar sessiz kalır. [Sahte modda](../140-glossary.md#sahte-mod-fake-mode) denetimlerini yapar ve hiçbir şey göndermez.

Bir kontrat okuması zincirin en son durumunu okur ve bu durum henüz madenlenmeyi bekleyen bir çağrıyı göstermez; bu yüzden gönderen adres, bir çağrı yeniden gitmeden önce son yazımının yerleşmesini bekler, yoksa aynı fark iki kez ödenirdi. Çağrı ancak o adresten gelen son yazım, bir kontrat çağrısı ya da bir [lending veya staking hamlesi](078-earn-staking-and-lending.md#oraya-getirmek-actionslending-ve-actionsstaking), makbuzunu aldıktan ve 30 saniye daha geçtikten sonra gönderilir. Başarısız bir çağrıdan sonra adres iki dakika bekler; zincirin reddettiği bir çağrı turda bildirilir, 30 dakika içinde onaylanmayan bir çağrıdan vazgeçilir ve tur bunu da söyler. Sanal bir çalıştırma her çağrıdan sonra aynı 30 saniyeyi bekler.

## Herhangi bir kontrata yazma — `contractCallRaw` (kaçış kapısı)

Bir metodu kaydetmeye değmezse — bir tahmin-piyasası bahsi, tek seferlik bir borç verme aksiyonu, bir yönetişim oyu — onu **ham** olarak çağırın. `fromAddress`'i bir alias olarak tutarsınız (anahtarın sahibi hâlâ vault'tur), ancak **ham kontrat adresini ve metot imzasını** ve **konumsal** bir argüman listesini geçersiniz:

```jsonc
"actionsChain": {
  "placeBet": {
    "verb":            "contractCallRaw",
    "route":           { "vault": "eth" },
    "fromAddress":     "main",                           // sahip olunan adres alias'ı
    "contractAddress": "0xPredictionMarket…",            // HAM adres, alias çözümlemesi yok
    "methodSignature": "buy(uint256,uint8,uint256)",     // HAM imza
    "args":            [ 73, 1, 100000000 ],             // KONUMSAL: marketId, outcome, amount
    "msgValue":        0                                  // payable metotlar için isteğe bağlı native değer
  }
}
```

| Alan | Anlamı |
| --- | --- |
| `fromAddress` | Sahip olunan adres alias'ı — işlemi vault imzalar. |
| `contractAddress` | Ham `0x…` kontrat adresi (alias yok). |
| `methodSignature` | Ham imza, örn. `"castVote(uint256,uint8)"`. Düğüm `args`'ı buna göre kodlar ve metodu imzanın tam yazıldığı hâliyle bulur; dolayısıyla onu buradaki gibi yazın: yalnızca türler, tam hâlleriyle (`uint` değil `uint256`), adsız ve boşluksuz. |
| `args` | İmza sırasına göre değişmezlerden (metin / sayı / boolean) oluşan **konumsal** dizi. Metinler yazıldığı gibi geçer, asla alias ya da metrik olarak okunmaz. Sayılar kontratın kendi biriminde tam sayı olmalıdır; kesirli bir sayı reddedilir ve büyük bir sayı adlandırılmış bir argümanın kuralına uyar: düz yazılır ya da bir basamak dizisi olarak. |
| `msgValue` | İletilecek isteğe bağlı native varlık (payable metotlar için), zincirin tam coin'leriyle; varsayılanı 0'dır. |

`contractCallRaw` **olay biçimlidir** — durum ona her yönlendiğinde tetiklenir. Yerleşik bir sapma geçidi yoktur, dolayısıyla **koruma sizin durum `check`'inizdir**. Onu, çağrı etkisini gösterdikten sonra değişen bir şeye bağlayın: kontrat sunuyorsa, çağrının değiştirdiği durumun bir kontrat okumasına (bir oydan önce `hasVoted` görünümü), ya da tahmin-piyasası örneğinin yaptığı gibi `chainHoldings` aracılığıyla takip edilen bir sonuç-token bakiyesi gibi bir metriğe ("yalnızca hiç tutmuyorken bahse gir"). İkisi de yoksa, tekrarları bir [hız sınırıyla](../100-rate-limitations.md) sınırlayın ve kontratın yinelenenleri reddetmesine güvenin.

## Alias `contractCall` ile ham `contractCallRaw`

| | `contractCall` | `contractCallRaw` |
| --- | --- | --- |
| Kontrat / metot | Alias'lar (`chainState.contracts`'a imzasıyla kayıtlı) | Ham adres + ham imza |
| Argümanlar | Adlandırılmış harita, imza sırasına konur; alias'lar ve metrik adları çözülür | Değişmezlerden konumsal dizi |
| Biçim | Hedef biçimli, **idempotent** (`liveMetric` ile sapma-kapılı) | Olay biçimli, yönlendirildiğinde tetiklenir |
| En uygun olduğu | Bir hedefe uzlaştırdığınız setter'lar/biriktiriciler | Tahmin piyasaları, borç verme, oylama, her türlü anlık iş |
| Koruma | Yerleşik (`target`/`tolerance`/`liveMetric`) | Durum `check`'iniz |

## Çözümlü örnekler

- [`example-contract-call-alias.jsonc`](../examples/example-contract-call-alias.jsonc) — hedef biçimli bir `contractCall` aracılığıyla zincir üstü bir harcama limitini bir hedefe eşit tutun.
- [`example-raw-contract-call-prediction-market.jsonc`](../examples/example-raw-contract-call-prediction-market.jsonc) — `contractCallRaw` aracılığıyla bir tahmin-piyasası kontratına bahis koyun; yalnızca bir kez bahse girmesi için sonuç-token bakiyesine (bir `chainHoldings` metriği) bağlanmıştır.
- [`example-raw-contract-call-voting.jsonc`](../examples/example-raw-contract-call-voting.jsonc) — `contractCallRaw` aracılığıyla bir yönetişim oyu verin; ucuz gas'a bağlanmış ve günlük bir hız sınırıyla sınırlandırılmıştır. (Tahmin-piyasası örneğinden ayrı, kendi içinde bütün bir örnek.)

> **Tahmin piyasalarında işlem yapmanın iki yolu.** Yukarıdaki ham çağrı bahsi, piyasa kontratıyla doğrudan zincir üstünde etkileşir: her çağrı parametresi üzerinde tam denetim sağlar ve yerleşik bir sağlayıcısı olmayan platformlar için tek yoldur. **Polymarket**, **Kalshi** ve **Limitless** için yönetilen bir yol da vardır: platform mağazasında bir tahmin vault'u ekleyin; sonuç token'ları gerçek emir defterleri ve çıkışlarla, işlem kurmadan sıradan spot çiftleri gibi işlem görür. İş akışınıza uyanı seçin; vault yolu [Tahmin Piyasaları](075-prediction-markets.md) bölümünde ve tariflerinde anlatılır.

## Nelere dikkat etmeli

- Okuduğunuz ya da çağırdığınız her metotta bir `signature` bildirin; birden fazla argüman alıyorsa parametre adlarıyla. Olmadan okuma ya da çağrı her tur başarısız olur.
- `contractCallRaw` sizin için hiçbir şeyi kontrol etmez — onu, çağrıdan sonra değişen bir okumaya (bir kontrat okuması ya da bir sonuç-token bakiyesi) ve/veya bir hız sınırına bağlayın, yoksa her tur yeniden gönderir.
- Argümanlardaki sayılar kontratın kendi biriminde tam sayılardır ve kontrat okumaları da o birimde döner; insan miktarlarıyla karşılaştırırken ondalıkları kendiniz uygulayın. Büyük bir sayıyı düz ya da bir basamak dizisi olarak yazın: `1e18` yüklemede reddedilir.
- Ham bir çağrı, `fromAddress` için yine vault'un anahtarıyla imzalar; yalnızca kontrat adresi ve imza "ham"dır.
- Kontrat etkileşimi vault alias'ında `capChainContractCall` gerektirir.

## Sonraki

- [DEX: Takaslar ve Likidite](070-dex-swaps-and-liquidity.md) — havuzlar, takaslar ve likidite pozisyonları.
