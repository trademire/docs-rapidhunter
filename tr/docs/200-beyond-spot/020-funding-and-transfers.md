# Fonlama ve Transferler

> **Önce okuyun:** [Vault'lar ve Hesap Türleri](010-vaults-and-account-types.md). Bu sayfa oradaki vault alias'larını, hesap türlerini ve `route` niteleyicisini kullanır.

Tek bir borsa hesabı aslında birkaç cüzdandır: yatırımların geldiği işlem dışı bir **fonlama** cüzdanı ile spot, marjin ve vadeli için işlem cüzdanları. Rapid Hunter sizin için bu cüzdanlar arasında — ve alt hesaplar arasında — para taşıyabilir; böylece stratejinizin her parçası her zaman ihtiyaç duyduğu fona sahip olur. Burası, her ileri düzey özelliğin arkasındaki fikirle tanışmak için en basit yerdir: **istediğiniz bakiyeyi tanımlarsınız ve Rapid Hunter onu öyle tutar.**

## Fonlama cüzdanı

Yatırımlar fonlama cüzdanında iner (`funding` veya varyantları `funding-crypto` / `funding-fiat`) ve çekimler oradan ayrılır. Fonlama cüzdanı işlem yapmaz. Tipik bir akış şöyledir: yatırım fonlamaya gelir → çalışma sermayesini bir işlem cüzdanına (spot, marjin veya vadeli) taşırsınız → işlem yaparsınız → kârları fonlamaya geri süpürürsünüz.

## Para taşıma — `actionsTransfer`

Tek tek transferleri siz yazmazsınız. Bunun yerine bir cüzdanın tutmasını istediğiniz bakiyeyi belirtirsiniz ve Rapid Hunter, cüzdan eşleşene kadar onu üste tamamlar — veya kırpar. Bir transfer kuralı şöyle görünür:

```jsonc
"actionsTransfer": {
  "topUpSpot": {
    "route":        { "vault": "primary" },  // isteğe bağlı; atlanırsa varsayılan vault kullanılır
    "from":         "funding",                // parayı buradan al
    "to":           "spot",                   // buraya koy
    "asset":        "USDT",                   // hangi varlığın taşınacağı ya da tümü için "*" (zorunlu)
    "target":       "1000",                   // hedef cüzdanda istediğiniz bakiye
    "tolerance":    "50",                      // hedefin 50 birimi içindeyken dokunma
    "stepStrategy": "deltaToTarget",          // eksik kısmı hedefe doğru taşı
    "side":         "to-positive",            // hedefi yalnızca üste tamamla (aşağıya bakın)
    "rateFactor":   1.0                        // hız çarpanı; yazılması zorunludur
  }
}
```

| Ayar | Ne yapar |
| --- | --- |
| `from` / `to` | Paranın arasında taşındığı cüzdanlar (hesap türleri). |
| `asset` | Taşınacak varlık ya da izlenen tüm varlıklar için `"*"`. **Zorunlu** — bkz. [Hangi varlık taşınır](#hangi-varlık-taşınır). |
| `target` / `tolerance` | `to` cüzdanında istediğiniz bakiye ve Rapid Hunter harekete geçmeden önce ne kadar sapabileceği. |
| `stepStrategy` | Hedefe doğru nasıl adım attığı. `deltaToTarget` eksik kısmı taşır; `setTarget` doğrudan hedefe nişan alır. (Sabit boyutlu adımlar için `fixedValue` ve `fixedPercent` de kabul edilir.) |
| `side` | Paranın hangi yöne taşınabileceği. Bkz. [Hangi yön](#hangi-yön). |
| `fromSubAccount` / `toSubAccount` | İsteğe bağlı alt hesap adları — bkz. [Alt hesaplar](#alt-hesaplar). |
| `rateFactor` | Kapışma aksiyonlarında olduğu gibi, tur başına hız üzerinde bir çarpan. Varsayılanı yoktur ve yazılması zorunludur. |

**Bir hedef nasıl okunur.** Düz bir sayı mutlak bir miktardır, dolayısıyla `"1000"` "varlığın 1000'i" anlamına gelir. `"50%"` gibi bir yüzde, **kaynak** cüzdanın mevcut bakiyesine göre ölçülür — "hedef, `from` cüzdanının sahip olduğunun %50'sini tutacak kadar taşı".

**Ne zaman harekete geçer.** Her tur Rapid Hunter, hedef cüzdandaki gerçek bakiyeye bakar ve hedefinizle karşılaştırır. Toleranstan daha fazla farklılarsa, farkı kapatmak için tek bir hareket yapar. Cüzdan zaten tolerans içindeyse hiçbir şey yapmaz — transfer yok, ücret yok. Bu nedenle kuralı her tur çalışır halde bırakabilirsiniz; bakiye gerçekten sapana kadar sessiz kalır.

### Hangi varlık taşınır

`asset` ayarı **zorunludur** ve iki biçimden birini alır:

- **Bir varlık adlandırın** (örn. `"USDT"`) ve kural yalnızca o varlığı yönetir.
- **`"*"` yazın** ve kural **takip ettiğiniz her varlığı** yönetir. Rapid Hunter varlıklarınızı tek tek dolaşır ve her biri için hedef cüzdanı hedefe getirir — böylece tek bir kural, her bir varlığı listelemeden tüm portföyünüzün bakiyelerini cüzdanlar arasında hizalı tutabilir.

Onu dışarıda bırakmak reddedilir. Para taşıyan bir kuralda sessizlik ile "her şey" aynı girdi olmamalıdır: joker karakter bilerek yazılmalıdır ki unutulmuş bir alan bir transferi sessizce tüm portföye genişletmesin.

### Hangi yön

`side` ayarı paranın hangi yöne taşınmasına izin verildiğini sınırlar:

| `side` | Para taşınabilir… | Şunun için kullanın |
| --- | --- | --- |
| `to-positive` | yalnızca **hedefe doğru** (üste tamamla) | bir taban: "burada en az bu kadar tut" |
| `from-positive` | yalnızca **kaynağa geri** (hedefi boşalt) | atıl fonları bir ana cüzdana geri döndürmek |
| `either` *(varsayılan)* | hedefe ulaşan hangi yön olursa | bir cüzdanı tam bir bakiyede tutmak |

Yani "spot'ta 1000 USDT tut" kuralı `to-positive` kullanır: spot hedefin altına düşerse üste tamamlanır ve tesadüfen daha fazla tutuyorsa kural ona dokunmaz.

## Ne zaman taşınacağına karar verme

Bir transfer, yalnızca [durum makineniz](../080-states-and-start.md) cüzdanı ona gönderdiğinde gerçekleşir, tıpkı bir emir vermek gibi. Bir durumun `check`'i, [metriklerinizden](080-metrics-and-limits-reference.md#yeni-metrik-grupları-metricssimple) yazılan bir koşuldur — spot için zaten kullandığınız, metrikler ve sabitlerden inşa edilen türden bir ifade. Transfer **tolerans içindeyken zaten sessiz kaldığından**, `check` yalnızca onu yönetme izninizdir: çoğu zaman sadece "bakiyeler bilindiğinde harekete geç" olur, ancak buraya herhangi bir koşul koyabilirsiniz (örneğin, parayı yalnızca sakin piyasalarda taşı).

```jsonc
"metricsSimple": {
  "accountBalance": {
    "total": { "targetAsset": "USDT", "route": { "accType": "spot" } }   // spot cüzdandaki USDT
  }
},
"states": {
  "default": {                                   // accountType kapsamlı profiller "default" adlı durumda başlar
    "check":     "accountBalance.total >= 0",    // bir metrik koşulu (burada: bakiyeler bilindiğinde devam et)
    "onTrue":    "topUpSpot",                     // transfere adıyla başvur
    "onFalse":   "misc.skip",
    "onUnknown": "misc.skip"
  }
}
```

Dikkat edilecek üç şey:

- `check` bir **metrik** kullanır (`accountBalance.total`), asla bir limit değil. Durum koşulları her zaman metriklerden ve sabitlerden inşa edilir.
- `onTrue` transferi doğrudan adlandırır (`"topUpSpot"`), tıpkı bir spot durumunun bir kapışma aksiyonunu adlandırması gibi.
- Okuma, ilgili olduğu varlığı `targetAsset` ile adlandırır. `accountType` kapsamında hiçbir varlık yürünmez; dolayısıyla sabitlenmemiş bir `accountBalance.total` kullanılamaz okunur, durum `onUnknown`'ı alır ve transfer hiç çalışmaz.

Cüzdanlar arasında para taşıma, giriş noktası **`default`** adlı durum olan `accountType` [kapsamında](010-vaults-and-account-types.md#kapsamlar-ve-tarama-birimleri) gerçekleşir — dolayısıyla `stateBegin` bloğu yoktur (bkz. [Kapsam başına durum makinesi girişi](010-vaults-and-account-types.md#kapsam-başına-durum-makinesi-girişi)). Birkaç cüzdanı yönetmek için koşulları zincirleyin (`default`'tan, `onFalse`'u bir sonraki cüzdanı kontrol eden başka bir duruma gönderin) — ilgi gerektiren ilk cüzdan ele alınır ve tur devam eder.

Kapsam vault başına bir birim yürür: [`accountTypes`](010-vaults-and-account-types.md#accounttypes-bloğu--kullanım-üst-sınırları) girdisi olan her vault ve bir transferin yönlendiği her vault. Bir transfer yalnızca kendi vault'unun biriminde çalışır; dolayısıyla birkaç vault olduğunda her transfer, durum makinesi hangi birimi yürüyor olursa olsun, geçiş başına bir kez kendi vault'unda çalışır. Transferlerinin bir şey taşıması için bir profilin `accountTypes` bloğu olmalıdır: o olmadan, [earn](078-earn-staking-and-lending.md) girdileri kapsamı yürütse bile hiçbir şey yapmazlar.

## Alt hesaplar

Birçok borsa, bir hesabın **alt hesaplar** tutmasına izin verir. Rapid Hunter, `fromSubAccount` / `toSubAccount` ekleyerek ana hesap ile adlandırılmış bir alt hesap arasında para taşıyabilir:

```jsonc
"actionsTransfer": {
  "fundDeskA": {
    "route":         { "vault": "primary" },
    "from":          "spot", "fromSubAccount": "",        // boş = ana hesap
    "to":            "spot", "toSubAccount":   "deskA",   // adlandırılmış bir alt hesap
    "asset":         "USDT",
    "target":        "5000",
    "tolerance":     "100",
    "stepStrategy":  "deltaToTarget",
    "side":          "to-positive"
  }
}
```

Boş (veya eksik) bir alt hesap adı ana hesabı ifade eder. Rapid Hunter doğru yolu, hangi adları doldurduğunuza göre seçer ve her yol vault üzerinde kendi iznine ihtiyaç duyar:

| `fromSubAccount` | `toSubAccount` | Yol | İzin |
| --- | --- | --- | --- |
| boş | boş | ana ↔ ana (cüzdanlar arası) | `capTransferMain2Main` |
| boş | dolu | ana → alt | `capTransferMain2Sub` |
| dolu | boş | alt → ana | `capTransferSub2Main` |
| dolu | dolu | alt → alt | `capTransferSub2Sub` |

(Platformdan tümüyle çekim yapmak ayrı, zincir üstü bir adımdır — bkz. [Blok Zinciri Cüzdanları](050-blockchain-wallets.md) — ve `capTransferExternal` gerektirir.) Kullandığınız izinleri vault alias'ının `requires` bloğuna ekleyin.

## Cüzdan bakiyelerini okuma

Durum makinesinin bir cüzdanın ne kadar dolu olduğunu görmesini sağlamak için `accountBalance` metriklerini bildirin. Her biri okuduğu varlığı (`targetAsset`) ve cüzdanı (`route.accType`) adlandırır; cüzdanı olmayan bir okuma yüklemede reddedilir, varlığı olmayan bir okuma ise varlık kapsamı dışında kullanılamaz okunur:

```jsonc
"metricsSimple": {
  "accountBalance": {
    "total":  { "targetAsset": "USDT", "route": { "accType": "spot" } },   // cüzdandaki her şey
    "free":   { "targetAsset": "USDT", "route": { "accType": "spot" } },   // yeni emirler veya transferler için kullanılabilir
    "locked": { "targetAsset": "USDT", "route": { "accType": "spot" } }    // açık emirlerde veya teminatta bağlı
  }
}
```

`borrowed` (marjin cüzdanlarında borçlanılan kısım) ve `equityShare` (bu cüzdanın, vault'un ana varlık değerindeki payı) aynı şekilde bildirilir. Bir metriğin adı grubu ve alanıdır, dolayısıyla her alan tek bir cüzdanda tek bir varlığı okur; başkasını `targetAsset` ve `route`'u geçersiz kılan bir [türetilmiş metrikle](../040-metrics/030-derived-metrics.md) okuyun.

> **Kullanılabilirlik.** `total`, `free` ve `locked`, borsanın bunları raporladığı her yerde doldurulur. `borrowed` ve `equityShare` varsayılan olarak kapalıdır ve en iyi şekilde bilgilendirici olarak değerlendirilir.

## Kopyalanacak örnekler

- [`example-cross-account-transfer.jsonc`](../examples/example-cross-account-transfer.jsonc) — spot cüzdanda fonlamadan üste tamamlanan 1000 USDT'lik bir taban tutun.
- [`example-sub-account-transfer.jsonc`](../examples/example-sub-account-transfer.jsonc) — ana hesaptan bir `deskA` alt hesabını fonlayın.

## Sık yapılan hatalar

- **Yanlış yöne (veya hiç) taşımıyor.** `side`'ı kontrol edin: `to-positive` yalnızca hedefi doldurur, `from-positive` yalnızca onu boşaltır. "En az X tut" tabanı için `to-positive` istersiniz.
- **Sürekli transfer ediyor.** `tolerance`'ınız normal bakiye dalgalanması için fazla dar — onu genişletin.
- **Bir yüzde hedefi sizi şaşırtıyor.** `"50%"`, tüm portföyünüzün değil, **kaynak** cüzdanın %50'sidir. Sabit bir miktar için düz bir sayı kullanın.
- **Hiçbir şey olmuyor.** Yolun `capTransfer…` izninin vault'un `requires`'ında listelendiğinden ve durumun `check`'inin `onTrue`'ya ulaştığından emin olun.

## Sonraki

- [Marjin İşlemleri](030-margin-trading.md) — sağlık kontrolleriyle birlikte bakiyenize karşı borçlanma.
