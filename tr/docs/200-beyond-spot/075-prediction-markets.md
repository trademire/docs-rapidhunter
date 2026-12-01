# Tahmin Piyasaları

> **Ön koşul:** [Vault'lar ve Hesap Türleri](010-vaults-and-account-types.md). Bir tahmin piyasası bir tahmin vault'u üzerinden işlem görür ve sonuçları varlık kapsamında spot çiftler olarak işlem görür.

Bir tahmin piyasası, "BTC bu saati açılışının üzerinde kapatacak mı?" gibi bir soru sorar ve yanıtına göre öder. Her olası yanıt bir **sonuçtur** (outcome) ve kote varlığın 0 ile 1 arasında fiyatlanan bir payı olarak işlem görür. Kazanan sonucun bir payı tam olarak 1 öder; kaybeden bir sonucun payı 0 öder. Fiyat, piyasanın olasılık tahminidir.

Rapid Hunter, **Polymarket**, **Kalshi** ve **Limitless** üzerindeki sonuçlarda bir tahmin vault'u aracılığıyla işlem yapar. Vault bağlandıktan sonra bir sonuç sıradan bir spot çifttir: zaten bildiğiniz metrikler, limitler, emir dağılımları, aksiyonlar ve durumlar geçerlidir. Bu bölüm tahmin piyasalarına özgü olanı anlatır. [Saatlik Yukarı-Aşağı Momentumu](090-recipes/060-prediction-hourly-updown-momentum.md) ve [Eşik Ortalamaya Dönüş](090-recipes/070-prediction-threshold-mean-reversion.md) tarifleri bunu uygulamaya döker.

## Vault'lar ve kimlik bilgileri

Platform mağazasında bir vault ekler ve sağlayıcıyı seçersiniz: **polymarket**, **kalshi** ya da **limitless**. Düğüm, sağlayıcının arayüzüyle doğrudan konuşur; dolayısıyla alım-satım hiçbir blok zinciri işlemi inşa etmez, imzalamaz ya da yayınlamaz. Bunu yalnızca kazançları talep etmek ve alım-satıma izin vermek yapar, vault'un kendi RPC bağlantısı üzerinden; bkz. [Kazançları talep etmek ve alım-satıma izin vermek](#kazançları-talep-etmek-ve-alım-satıma-izin-vermek). (Piyasa kontratlarıyla doğrudan zincir üstünde etkileşmek diğer yoldur ve [Kontrat Çağrıları](060-contract-calls.md) bölümünde ele alınır.)

| Sağlayıcı | Kimlik bilgileri | Notlar |
| --- | --- | --- |
| Polymarket | Wallet Private Key (zorunlu), Funder Address (isteğe bağlı), Polygon RPC Link (isteğe bağlı) | Cüzdan anahtarı emirleri imzalar; işlem kimlik bilgileri ondan otomatik olarak türetilir. Funder Address, fonlarınızı tutan ve Polymarket profilinizde görünen vekil cüzdandır. İmzalayan cüzdan fonları kendisi tutuyorsa boş bırakın. Polygon RPC Link, herhangi bir sağlayıcıdan alınmış bir Polygon ağı RPC bağlantısıdır; talepler ve onaylar onun üzerinden gönderilir. O olmadan vault işlem yapar ama talep edemez. |
| Kalshi | API Key ID (zorunlu), Private Key (PEM) (zorunlu) | İkisi de Kalshi hesap sayfanızda oluşturduğunuz API anahtarından gelir: anahtarın yanında gösterilen kimlik ve anahtar oluşturulurken indirilen özel anahtar dosyası, bütün olarak yapıştırılır. Hem RSA hem Ed25519 anahtarı imzalar. Vault, hesabın birincil alt hesabını (subaccount) ya da bir anahtarın kısıtlandığı tek alt hesabı okur ve onda işlem yapar: açık emirleri, gerçekleşmeleri ve uzlaşmaları, bakiyesi ve pozisyonları gibi o alt hesap için okunur. Düzenlemeye tabi ABD borsası. |
| Limitless | Personal API Key (zorunlu), Wallet Private Key (zorunlu), Base RPC Link (isteğe bağlı) | Kişisel API anahtarı Limitless hesap sayfanızda oluşturulur ve bakiyeler ile emirler için gereklidir. Cüzdan anahtarı emirleri Base ağında imzalar. Base RPC Link, taleplerin ve onayların gönderildiği ve cüzdanın ETH'sinin okunduğu bağlantıdır; USDC onsuz da okunur, aşağıya bakın. |

Polymarket'te hesap türü için bir alan yoktur: düğüm onu, Polymarket'in kendi istemcisinin yaptığı gibi Funder Address'ten çıkarır. Funder yoksa cüzdan kendi adına imzalar ve fonları kendisi tutar. Polymarket'in cüzdanınızdan türettiği vekil cüzdana eşit bir funder e-posta girişli bir hesap, Polymarket'in cüzdanınız için kurduğu Safe'e eşit olan ise tarayıcı cüzdanlı bir hesap demektir. Polymarket'in cüzdanınız için kurduğu yatırma cüzdanlarından (deposit wallet) birine eşit bir funder o yatırma cüzdanıdır; başka herhangi bir funder ise anahtarınızın oturum anahtarı (session key) olarak adına işlem yaptığı bir yatırma cüzdanı olarak alınır; ikisi de emirlerini, emir sürümü 2'den itibaren, bir yatırma cüzdanının okuduğu biçimde imzalar. Dolayısıyla yanlış yazılmış bir Funder Address de oraya düşer: emirleri reddedilir ve ret, funder'ın böyle bir cüzdan olarak alındığını söyler. Bunların hiçbiri bir giriş akışı değildir: e-posta girişli hesaplar cüzdan anahtarlarını Polymarket hesap ayarlarından bir kez dışa aktarır; sonrasında işlem sırasında hiçbir zaman kod ya da onay istenmez.

**Polymarket'in emir sürümleri.** Polymarket her emri, borsasının istediği sürümde imzalar. Düğüm bu sürümü borsadan bir kez okur ve saklar; borsa hiçbir sürüm adlandırmadığında ya da okunamadığında sürüm 2'yi alır. Sürüm 2 emirleri Polymarket'in sürüm 2 borsa kontratlarına gider, ikinci protokolündeki bir piyasanın sonucu sürüm 3 olarak imzalanır, sürüm 1 ise eski borsa kontratlarını korur. Borsanın yanlış sürümde imzalandığı için geri çevirdiği bir emir, yeniden okunan sürümde bir kez daha imzalanır. Sürüm 2'den itibaren borsa USDC.e yerine pUSD ile uzlaşır: vault'un okuduğu nakit ve Allow Trading'in borsanın almasına izin verdiği şey pUSD'dir; vault'un çiftleri ve bakiyeleri ise ona USDC demeyi sürdürür.

Nakit platforma göre değişir. Polymarket nakdinizi, USDC adıyla pUSD'yi, Kalshi de USD'nizi kendisi bildirir. Limitless ise hiçbir USDC bakiyesi bildirmez; dolayısıyla düğüm cüzdanınızdaki USDC'yi doğrudan zincirden okur: vault bir **Base RPC Link** adlandırıyorsa onun üzerinden (herhangi bir sağlayıcıdan, örneğin Alchemy'den alınmış bir Base ağı RPC bağlantısı), aksi hâlde Base'in kendi açık bağlantısı üzerinden; böylece Limitless üzerindeki bir strateji hiçbir şey kurmadan USDC'sini görür. Açık bağlantı ne sıklıkla sorulabileceğini sınırlar; bu yüzden düğüm ona vault başına en fazla beş saniyede bir sorar ve başarısız olan bir okuma bir sonrakine kadar nakit yok sayılır. Taleplerin ve onayların ağ ücretini ödeyen cüzdan ETH'si yalnızca vault'un kendi Base RPC Link'i üzerinden okunur.

Platformu vault alias'ında [`capPrediction`](010-vaults-and-account-types.md#yetenekler--requires-geçidi) ile şart koşun; bunu yalnızca bir tahmin platformundaki ve spot iznine sahip bir vault karşılar:

```jsonc
"portfolioAsset": "USDC",                // Kalshi'de "USD"

"vaults": {
  "aliases": {
    "predict": {
      "default": true,
      "include": ["polymarket"],         // ya da ["kalshi"], ya da ["limitless"]
      "exclude": [],
      "matchAuto": true,
      "matchManual": false,
      "tolerancePercentage": 1.0,
      "requires": { "capPrediction": true }
    }
  }
}
```

## Çiftler ve birimler

[Portföy varlığı](../140-glossary.md#portföy-varlığı) çiftin kote tarafıdır; varlık ise sonucun kendisidir:

| Sağlayıcı | Alım-satım çifti | Tick | Minimum | Kote |
| --- | --- | --- | --- | --- |
| Polymarket | `<outcomeTokenId>/USDC`, uzun ondalık token kimliği; her Yes/No sonucunun kendi kimliği vardır | Piyasaya göre değişir: 0,1 / 0,01 / 0,005 / 0,0025 / 0,001 / 0,0001; her emrin nakit tutarı, borsanın o tick'te aldığı ondalık basamakları taşır | Yaygın olarak 5 pay civarı | USDC; emir sürümü 2'den itibaren pUSD |
| Kalshi | `<MARKET_TICKER>-YES/USD` ya da `<MARKET_TICKER>-NO/USD`, örn. `KXBTCD-26JAN3017-T105000-YES/USD` | 0,01 (1 sent), fiyatlar 0,01-0,99 | 1 kontrat; kesirli işlem yapılan bir piyasada bir kontratın yüzde biri | USD |
| Limitless | `<outcomeTokenId>/USDC` | 0,001 | Piyasa başına belirlenir ve emir defterinden pay olarak okunur | Base üzerinde USDC |

Polymarket ve Limitless'ta 77 ya da 78 basamaklı token kimliği varlık adının *ta kendisidir*; daha kısa bir adı yoktur. Polymarket'in ikinci protokolündeki bir piyasanın sonucu ise pozisyon kimliğiyle, aynı türden uzun bir sayıyla anılır. Kalshi sonuçları okunabilir ticker'lar kullanır ve `-YES` ile `-NO` bacakları ayrı varlıklardır. Sonucu kotesi olmadan yazın: [varlık adları](../030-assets-and-budget.md#varlık-adları) tire ve nokta taşıyabilir, dolayısıyla bir Kalshi ticker'ı platformun yazdığı gibi yüklenir. Kimlikleri elle aramak zorunda değilsiniz: platformun tahmin listesi her sonucun tam alım-satım çiftini bir profile kopyalanmaya hazır biçimde gösterir.

Fiyatlar pay başına kote varlıkta olasılıklardır, miktarlar ise paylardır (Kalshi'de kontratlar). Bir piyasanın Yes ve No sonuçları yaklaşık 1'e eşit toplanır; dolayısıyla No'yu `p` fiyattan almak, Yes'i `1 - p` fiyattan satmakla aynı işlemdir. [Eşik Ortalamaya Dönüş](090-recipes/070-prediction-threshold-mean-reversion.md#yapısı-gereği-çift-taraflı-yesno-denkliği) bunu, short olmadan her iki yöndeki hareketleri söndürmek için kullanır.

`balance.total` tutulan payları sayar ve tutulmayan bir sonuç 0 okunur. Vault tutulan her şeyi okur: Kalshi'de tam olanların yanı sıra kesirli tutulan kontratları, Polymarket'te bir payın yüzde biri ve üzerindeki her bakiyeyi, ikinci protokolün pozisyonları dahil, ilk 500 pozisyonun ötesinde sayfa sayfa, ve Limitless'ın emir defterli piyasalarındaki payları, gruplanmış piyasalar dahil. Kalshi'nin pozisyonları sayfa sayfa okunur; yüz sayfadan sonra hâlâ süren bir liste okumayı başarısız kılar ve vault, dışarıda kalan kontratları satılmış saymak yerine son bakiyelerini korur. Limitless'ın otomatik piyasa yapıcı (AMM) piyasalarında tutulan paylar da, Limitless'ın piyasalarının pozisyonlarına verdiği kimlikler altında okunur, ancak düğüm yalnızca emir defterli piyasalarda işlem yaptığından onlarla hiçbir şey işlem yapmaz.

Üç borsa da sonuç başına tek bir rakam bildirir ve açık emirler için hiçbir şeyi ayrı tutmaz; dolayısıyla vault, kendi açık satış emirlerinin hâlâ tuttuğu payları serbest miktardan çıkarır: `balance.held` onları sayar, `balance.available` ise dışarıda bırakır; böylece bir strateji aynı payları iki kez satışa çıkarmaz. Toplam değişmez ve vault'a hiç ulaşmayan stratejinin sanal emirleri sayılmaz. Vault'un verdiği bir satış, verildiği andan itibaren, borsanın ona verdiği yanıtın hâlâ beklediğini söylediği kadarıyla tutulur: verilirken tamamen gerçekleşen bir satış hiçbir şey tutmaz, kısmen gerçekleşen kalanını tutar ve gerçekleşmeleri açık emirlerin bir sonraki okumasıyla okunur. Yanıt bu konuda hiçbir şey söylemediğinde, örneğin bir Polymarket eşleşmesi geciktirildiğinde, satışın tamamı o okumaya kadar tutulur. Başka bir yerde, örneğin platformun kendi sitesinde verilen bir satış ve bir gerçekleşme, vault'un açık emirlerini bir sonraki okumasından itibaren görünür; bu okuma Limitless'ta yalnızca vault'un okuduğu piyasaları kapsar.

## Sonuç seçmek: `fixed.assetsSpecific` ve `fixed.marketNames`

Platformlar piyasalarının yalnızca bir kısmını toplu olarak listeler: Kalshi sekiz kripto serisi, Polymarket örneklenmiş piyasalarının beş sayfası, Limitless en yüksek değerli 250 piyasası. `fixed.assetsSpecific` içinde adlandırılan bir sonuç bu listelere bağlı değildir. Bir tahmin platformunda motor, adlandırılan her sonucu profilin işlem yaptığı her markette, her liste okumasından sonra ve en fazla beş dakikada bir, ayrı ayrı okur; böylece kuralları, kapanış zamanı ve sonucu, piyasası kapandıktan sonra da güncel kalır. Platformun listesine de bağlı değildir, dolayısıyla listeden çıkmış bir sonuç da işlem görmeye devam eder.

Polymarket ve Kalshi bir sonucu yalnızca kimliğiyle ya da ticker'ıyla bulur; Polymarket ikinci protokoldeki bir sonucu pozisyon kimliğiyle, açık ve kapanmış piyasalar arasında aynı biçimde bulur. Limitless ise listesi dışındaki bir piyasayı yalnızca piyasanın kendi adıyla bulur; bu yüzden profil bu adı, sonuca göre anahtarlanmış olarak `fixed.marketNames` içinde verir:

```jsonc
"fixed": {
  "enabled": true,
  "duplex": true,
  "assetsSpecific": [
    // yer tutucu, gerçek bir piyasa değil - kendi piyasanızın token kimliğini buraya yapıştırın
    "70000000000000000000000000000000000000000000000000000000000000000000000001"
  ],
  "marketNames": {
    // yalnızca Limitless: platformun sonucun piyasasına verdiği ad (yer tutucu)
    "70000000000000000000000000000000000000000000000000000000000000000000000001": "btc-up-or-down-placeholder"
  }
}
```

Platform, tahmin listesinden bir sonuç seçtiğinizde `marketNames`'i sizin için yazar. Bir ad harf, rakam, alt çizgi, tire ve nokta içerebilir. [Dinamik seçim](../030-assets-and-budget.md#dinamik-varlıklar) yalnızca platformların toplu listelerini görür, dolayısıyla bunların dışındaki bir sonucun adlandırılması gerekir.

Üç platformun hiçbiri bir varlık listesi yayınlamaz; dolayısıyla strateji varlıklarını platformun piyasalarından alır: bir sonuç ve kotesi, piyasalarından biri listelendiği sürece listelenmiş sayılır. Platformların listeleri binlerce sonuca ulaşır; bu yüzden bir tahmin platformunda strateji yalnızca profilin adlandırdığı sonuçları (`fixed.assetsSpecific` içinde, seri seçimleri dahil) ve vault'un tuttuklarını izler. Varlıkları kendisi seçen bir profil, dinamik seçimle ya da `fixed.assetsPrefixInterval` ile, listelerin her sonucunu tutar. Sonuçlanmış kontratlar ve bir günden uzun süredir kapalı olanlar, platformdaki bir vault onları tutmadıkça ya da son bir gün içinde bir şey onları ayrı okumadıkça düğümün piyasa listelerinden çıkar; adlandırılmış her sonuç ve seri seçimi her piyasa okumasında böyle okunur.

## Bir seriyi izlemek: `fixed.series`

Saatlik ya da günlük bir piyasa her oturumda kapanır ve bir sonraki oturum, kendi sonuçları olan yeni bir piyasadır. Kalshi, Limitless ve Polymarket bu tür yinelenen piyasaları bir **seri** (series) altında toplar. Profil tek bir sonucu sabitlemek yerine `fixed` bloğunda seriyi adlandırabilir; strateji o anda açık olan kontratta işlem yapar ve o kapandığında bir sonrakine geçer:

```jsonc
"fixed": {
  "enabled": true,
  "duplex": true,
  "assetsSpecific": [],
  "series": {
    "market": {                  // seçtiğiniz bir alias
      "series": "KXBTCD",        // platformun seriye verdiği ad
      "side":   "yes",           // isteğe bağlı; "yes" (varsayılan) ya da "no"
      "price":  0.5              // isteğe bağlı; 0'ın üzerinde ve 1'in altında, yazılmazsa 0.5
    }
  }
}
```

| Anahtar | Anlamı |
| --- | --- |
| `series` | **Zorunlu.** Platformun seriye verdiği ad: `KXBTCD` gibi bir Kalshi seri ticker'ı, Limitless'ın yinelenen bir seriye verdiği `btc-hourly-price` gibi sabit ad ya da bir Polymarket serisinin kısa adı (slug) veya sayısal kimliği. |
| `side` | Varsayılan `"yes"`, platformun ilk sonucunda işlem yapar: Kalshi'de `-YES` bacağı, yukarı-aşağı bir piyasada Up. `"no"` diğerinde işlem yapar. |
| `price` | Kontratı seçer: ilk kapanan kontratlar arasından, tarafı ona en yakın fiyatlanan. Varsayılan 0,5 paraya en yakın kontrattır; 1'e yakın bir fiyat, tarafın kazanmasının neredeyse kesin olduğu bir kontratı seçer. |

Bir girdideki başka herhangi bir anahtar yüklemede reddedilir; böylece yanlış yazılmış bir `side`, seriyi karşı oynamak istediğiniz sonuçta işlem yapar hâlde bırakamaz. Bir seri varsayılan vault üzerinde okunur ve onun platformunun seri listelemesi gerekir: Kalshi, Limitless ve Polymarket listeler; başka herhangi bir platformda seri adlandıran bir profil yüklemede reddedilir.

Her turun başında şöyle işler:

- **Seçim.** Seçili bir kontrat yokken strateji seriyi en fazla dakikada bir okur ve emir alan ve kapanışı önde olan kontratlar arasından seçer: ilk kapananlar ve bunlardan tarafı `price`'a en yakın fiyatlanan. Kalshi'de `KXBTCD` gibi bir seri açık oturumlarının her strike'ını bir kerede listeler; Limitless'ta sabit ad, o anda açık olan piyasayı ya da onun strike merdivenini gösterir; Polymarket'te serinin açık olayları (event), en fazla beş sayfası okunur ve iki sonuçlu her piyasa bir kontrattır; ilk sonucu en iyi alış ve satış fiyatlarının ortasından, o yoksa listelenen fiyatından, o da yoksa son işleminden fiyatlanır. Seçilen kontratın piyasası aynı turda, adlandırılmış herhangi bir sonuç gibi ayrı okunur ve konsol artık hangi kontratın işlem gördüğünü ve ne zaman kapandığını söyler.
- **Devir.** Platform kontratı kapattığında ya da sonuçlandırdığında, ya da kapanışı geçtiğinde, kontrat kenara çekilir ve bir sonraki seçilir. Açık kontratı olmayan bir seri konsolda bir kez söylenir, ardından her dakika yeniden okunur.
- **Tutulan kontratlar.** Bırakılan kontrat, vault onun paylarını tuttuğu ve sonucu bilinmediği sürece sabit listede kalır; böylece profilin durumları onları yönetmeyi sürdürür, örneğin kalanı satar. Satıldığında ya da sonuçlandığında listeden çıkar ve [talep etme](#kazançları-talep-etmek-ve-alım-satıma-izin-vermek) devralır.
- **Seçimler adlandırılmış sonuçlardır.** Her seçim `fixed.assetsSpecific`'e katılır; böylece sabit listeyi okuyan her şey onu adlandırılmış bir sonuç olarak ele alır ve adlandırılmış her sonuçta olduğu gibi `fixed.enabled` `true` olmalıdır.
- **Profili değiştirmek.** Adı değiştirilen ya da diğer tarafına çevrilen bir seri, bir sonraki kontratından yeniden başlar. Profilden çıkarılan bir seri, tutulan kontratlarını bitene kadar listede tutar.

Bir katalog stratejisinin ayarlarında seri, bir seri seçiciyle seçilir. Seçici, platformun tahmin listesini bir seride yinelenen kontratlarla daraltılmış olarak gezer ve orada seçilen bir kontrat serisini verir. Polymarket kontratları listede serilerinin kısa adını taşır, dolayısıyla Polymarket serileri de sunulur. Listenin adlandırmadığı bir Limitless serisi sabit adıyla yazılır.

## Onaylar

Kalshi hiçbirine ihtiyaç duymaz. Polymarket ve Limitless'ta kendi adına imzalayan bir cüzdan, bir emrin gerçekleşebilmesi için platformun kontratlarının nakdini, Polymarket'te pUSD'yi ve Limitless'ta USDC'yi, almasına ve sonuç paylarını taşımasına önceden izin vermiş olmalıdır. Platformun kendi sitesi bu onayları, cüzdan orada ilk kez işlem yaptığında bir kez gönderir; vault'un **Allow Trading** işlemi de gönderir (bkz. [Kazançları talep etmek ve alım-satıma izin vermek](#kazançları-talep-etmek-ve-alım-satıma-izin-vermek)); dolayısıyla borsanın sitesinde hiç işlem yapmamış bir cüzdan platformdan hazırlanabilir. Cüzdan başına bir kez gerekir.

- **Polymarket.** E-posta girişli ve tarayıcı cüzdanlı hesaplar, onaylarını Polymarket'in genellikle ayarladığı bir vekil cüzdan üzerinden işlem yapar. Funder Address'i olmayan bir cüzdan kendi adına imzalar ve onlara ihtiyaç duyar. Polymarket hem para eksikliği hem de eksik bir onay için "not enough balance" yanıtını verir; düğüm her borsa kontratının ne kadar alabileceğini okur, dolayısıyla reddedilen bir alış, nedeni onay olduğunda bunu söyler; kendi adına imzalayan bir cüzdanda reddedilen bir satış da paylarını taşıma onayının eksik olabileceğini söyler. Polymarket ayrıca bir cüzdanın nakdini ve izinlerini kendi okumasında tutar: Allow Trading bittiğinde vault ondan nakdi, işlem bir sonucu adlandırıyorsa o sonucun paylarını da yeniden okumasını ister; para ya da izin eksikliği nedeniyle reddettiği bir emir de onları yeniden okuduktan sonra bir kez daha gönderilir.
- **Limitless.** Cüzdan her zaman kendi adına imzalar, dolayısıyla onaylara her zaman ihtiyaç duyar. Limitless de para eksikliği ile eksik bir onaya aynı yanıtı verir; bu yüzden düğüm denetler: reddedilen bir alış, borsa kontratının (ve ücret USDC olarak alınıyorsa ücret modülünün) ne kadar alabileceğini, reddedilen bir satış ise borsa kontratının (ve çok sonuçlu bir piyasada adaptörünün) payları taşıyıp taşıyamayacağını okur ve ret eksik olan onayı adlandırır. Bu denetim zinciri vault'un Base RPC Link'i, o yoksa Base'in açık bağlantısı üzerinden okur.

Sanal işlem hiçbir emri göndermez, dolayısıyla eksik bir onay ancak strateji gerçek çalıştığında görünür.

## Okumalar: kapanış zamanı, durum, sonuç ve olasılık

`outcome` grubu, bir tahmin piyasasının defterinin ötesinde taşıdığını okur. Her okuma, herhangi bir spot okuma gibi, varlık kapsamında yürünen sonuçla ilgilidir:

```jsonc
"metricsSimple": {
  "outcome": {
    "secondsToClose":     true,   // işlem durana kadar kalan saniye; kapanınca sıfırın altında
    "isOpen":             true,   // piyasa işlem görürken 1, durduğunda 0
    "payout":             true,   // bir payın ödediği: kazanınca 1, kaybedince 0
    "impliedProbability": true    // piyasanın sonuca verdiği olasılık, 0 ile 1 arası
  }
}
```

| Okuma | Değer |
| --- | --- |
| `outcome.secondsToClose` | Platformun belirttiği kapanışa kalan saniye. Kapanınca sıfırın altındadır; platformun kapanış belirtmediği yerde kullanılamaz. |
| `outcome.isOpen` | Piyasa işlem görürken `1`, durduğunda `0`. |
| `outcome.payout` | Bir payın sonuçta ödediği: kazanan sonuç için `1`, kaybeden için `0`. Piyasa sonuçlanana kadar kullanılamaz. |
| `outcome.impliedProbability` | Sonuçlandıktan sonra ödeme. Ondan önce en iyi alış ile en iyi satış fiyatının ortası; platformun ticker'ları en iyi fiyat taşımadığında emir defterinden okunur, bir taraf eksikse son fiyat kullanılır. 0 ile 1 arasında tutulur. |

Kapanış ve sonuç borsadan gelir: Kalshi'nin kapanış zamanı ve sonucu, Polymarket'in bitiş tarihi ve kapanmış bir piyasanın kazanan token'ı, Limitless'ın sona erme zamanı ve kazanan sonucu.

Bir kapanış zamanı, son tarihi bir takvim sabiti yerine piyasanın parçası yapar. Örneğin kapanıştan beş dakika önce geri çekilin:

```jsonc
"check": "outcome.secondsToClose > 300 && outcome.isOpen == 1"
```

Aynı soruyu başka bir tahmin vault'unda okumak için türetilmiş bir okumayı o vault'a ve o sonuca sabitleyin. Sonuç, diğer vault'un yüklediği bir sonuç olmalıdır: platformunun toplu listesinde ya da `fixed.assetsSpecific` içinde adlandırılmış.

```jsonc
"metricsDerived": {
  "kalshiYesProbability": {
    "use": "outcome.impliedProbability",
    "override": {
      "targetAsset":  "KXBTCD-26JAN3017-T105000-YES",   // yer tutucu ticker
      "targetMarket": "USD",
      "route":        { "vault": "kalshi" }
    }
  }
}
```

## Sonuçlanma

Bir piyasa sonuçlandığında `outcome.isOpen` `0`, `outcome.payout` `1` ya da `0` okunur ve vault sonucun paylarını ödedikleri değerle değerler: kazanan pay başına bir birim kote varlık, kaybeden pay başına hiçbir şey; son işlem gördükleri fiyatla değil. Sonuç yüklü kalır, dolayısıyla paylar tutulduğu sürece okumaları yanıt vermeye devam eder.

Paylara ardından ne olacağı platforma bağlıdır. Kalshi onları kendisi öder. Polymarket ve Limitless'ta kazanan paylar biri onları talep edene kadar cüzdanda token olarak kalır: borsanın kendi sitesinde ya da vault'un kendiliğinden de çalıştırabildiği **Claim Winnings** işlemiyle (bkz. [Kazançları talep etmek ve alım-satıma izin vermek](#kazançları-talep-etmek-ve-alım-satıma-izin-vermek)). Strateji talep etmez. Paylar talep edilene kadar vault'un değerinde her biri 1 sayılır.

Sonuçlanmış bir pozisyonun ödediği, vault'un işlemlerinde bir **Prediction Settlement** işlemi olarak tutulur: piyasası, ödediği sonuç ve düğümün bildiği yerde o sonucun varlığı, nasıl ödendiği, tutar, ücret ve kapattığı paylar. Her borsanın kendi kaydı okunur:

- **Kalshi**: sonuçlanan her piyasa için bir tane olmak üzere settlement'ları, gelir ve ücretle birlikte.
- **Polymarket**: fonları tutan cüzdanın redeem ve merge'leri. Bir redeem her sonucu kendi satırında listeler, kaybeden hiçbir şey ödemez ve hiçbiri ücret taşımaz.
- **Limitless**: claim ve merge'leri.

Bir merge, bir piyasanın her sonucundan birer payı yeniden bir birim nakde çevirir. Settlement'lar, bir strateji vault'u yönetsin ya da yönetmesin, bir saat öncesine kadar, yaklaşık saatte bir okunur; ilk okuma bir hafta geriye bakar. Her ödeme, kaç kez okunursa okunsun bir kez kaydedilir ve borsanın reddettiği bir okuma bir saat, sonra her seferinde iki katı, en fazla altı saat bekler.

Bir strateji bir sonuçta işlem yapmayı sonuçlanmadan önce bırakmalıdır: girişleri `outcome.secondsToClose`'a bağlayın ve çıkışları, alınacak alış emirleri hâlâ varken tetiklenecek biçimde yönlendirin. Sabitlenmiş bir sonuç bir serinin bir sonraki piyasasına geçmez: bir piyasa kapandığında `fixed.assetsSpecific`'i yeniden yönlendirin ya da seriyi [`fixed.series`](#bir-seriyi-izlemek-fixedseries) içinde adlandırın; strateji kendiliğinden geçer.

## Kazançları talep etmek ve alım-satıma izin vermek

Bir Polymarket ya da Limitless vault'undan iki işlem zincire işlem gönderir. İkisini de platformda bir Polymarket ya da Limitless kontratının işlemlerinden, o kontratın piyasası ya da her piyasa için başlatın. Kalshi ikisine de ihtiyaç duymaz: kendiliğinden öder ve onay almaz.

| İşlem | Ne yapar |
| --- | --- |
| **Claim Winnings** | Sonuçlanan piyasaların vault'un tuttuğu paylar için ödediği nakdi toplar: kontratın piyasasını ya da tutulan her sonuçlanmış piyasayı, çalıştırma başına en fazla 20. Hepsi kaybetmiş paylara dokunulmaz, çünkü onları talep etmek yalnızca ücret harcatır. Bir Polymarket ya da Limitless piyasası yalnızca cüzdan paylarını zincirde hâlâ tuttuğu sürece talep edilir; böylece talep edildikten sonra platformun hâlâ listelediği bir ödeme yeniden talep edilmez. Polymarket taleplerini pUSD olarak öder: koşullu token'lardan (conditional token) oluşan bir piyasa Polymarket'in teminat adaptörü üzerinden, çok sonuçlu bir piyasaysa bu piyasalar için olanı üzerinden talep edilir; ikinci protokoldeki bir piyasa ise Polymarket'in yönlendiricisi (router) üzerinden, her seferinde bir sonuç olarak talep edilir; talebin ihtiyaç duyduğu ve cüzdanda eksik olan bir onay önce verilir. Hâlâ emir sürümü 1'de olan bir borsa eskisi gibi, USDC.e olarak talep eder. Düğümün ayrıntılarını okuyamadığı sonuçlanmış bir Limitless piyasası ya da adaptör adlandırmayan gruplanmış bir piyasa, bunu söyleyen bir notla sonraki bir talebe bırakılır. Limitless'ın otomatik piyasa yapıcısının sonuçlanmış bir piyasası da aynı şekilde, doğrudan pay kontratından talep edilir, çünkü onun payları da orada birer pozisyondur. Talep edilecek bir şey yoksa başarısız olur ve nedenini söyler. |
| **Allow Trading** | Borsanın kontratlarının cüzdanın nakdini almasına ve paylarını taşımasına izin verir. Limitless'ta bunlar USDC alan borsa kontratlarıdır. Polymarket'te, emir sürümü 2'den itibaren, Polymarket'in kendi kurulumunun verdiği listeyi verir: borsa kontratları, teminat adaptörleri, yönlendirici (router), otomatik talep ve modüller, pUSD alarak; sürüm 1'de eski borsa kontratları ve adaptör, USDC.e alarak. Zaten izin verilmiş olanı okur ve yalnızca eksik olanı verir; dolayısıyla zaten hazırlanmış bir cüzdan hiçbir şey göndermez. |

İkisi de vault'un cüzdan anahtarıyla imzalanır ve vault'un kendi zincir bağlantısı üzerinden gönderilir: Polymarket'te **Polygon RPC Link**, Limitless'ta **Base RPC Link**. Bağlantısı olmayan bir vault hiçbir şey okunmadan reddedilir. Zincirin tahmininin başarısız olacağını söylediği bir işlem hiçbir ücret harcanmadan reddedilir ve her işlem, bir sonraki imzalanmadan önce onaylanır. Ağ ücretini imzalayan cüzdan öder: Polymarket'te POL, Limitless'ta ETH olarak; dolayısıyla orada biraz bulundurun. E-posta girişli bir Polymarket hesabında bu, fonları tutan vekil cüzdan değil, anahtarını dışa aktardığınız cüzdandır; ona biraz POL koyun. Vault bunları, vault'un tutmadığı anahtarlara ihtiyaç duyan Polymarket relayer'ı yerine kendisi gönderir; e-posta girişli bir hesapta çağrılar vekil cüzdanı üzerinden, tarayıcı cüzdanlı bir hesapta ise imzalayan cüzdanın sahip olarak gönderdiği Safe üzerinden gider. Bir yatırma cüzdanı için iki işlem de nedeniyle birlikte reddedilir, çünkü Polymarket onun onaylarını ve taleplerini o relayer üzerinden gönderir: alım-satıma izni ve talebi Polymarket'in sitesinde verin.

**Kazançları kendiliğinden talep etmek.** Bir Polymarket ya da Limitless vault'unun genel ayrıntılarında **Claim winnings by itself** seçeneğini açın (`autoClaimPredictions`, sahibi açana kadar kapalıdır); vault sorulmadan talep eder. Platformun görevleri arasında, on dakikada bir, tuttuğu bir sonucun piyasasının ödeme yapıp yapmadığını denetler; saatte bir de düğümün izlemediği piyasalar için borsanın kendi pozisyonlarına sorar; ikisinden biri, bekleyen her şeyin talebini başlatır. Bir talep gönderildiğinde ve gönderilemediğinde platforma bildirilir; gönderilemezse vault yeniden denemeden önce bir saat bekler. Talep edilecek bir şey yoksa sessiz kalır. Nakit ardından bakiyelerde, ödeme ise saatlik okuma onu aldığında vault'un işlemlerinde bir Prediction Settlement olarak görünür.

## Ücretler

| Sağlayıcı | Ücret okumalarının gösterdiği | Kendi gerçekleşmeler |
| --- | --- | --- |
| Kalshi | `market.feeTakerPercentage` taker ücretini okur: kontrat başına fiyatın bir eksi fiyatla çarpımının %7'si, çarpı piyasanın serisinin çarpanı; harcanan paranın payı olarak bir eksi fiyatın %7'sinin o katıdır. `market.feeMakerPercentage` maker'lardan ücret alan bir seride bunun dörtte birini, kombinasyon maker'larından alan bir seride yarısını, diğerlerinde 0 okur, çünkü maker'lar çoğu piyasada ücret ödemez. Her piyasa, varsa olayının (event) kendi ücret koşullarını, yoksa serisininkini alır; bunlar saatte bir okunur ve ücretleri piyasa listesi okunurken fiyatından belirlenir. Sabit ücret tablolu bir seri ve koşulları okunamayan bir piyasa genel oranı korur ve maker ücreti almaz. | Platformun aldığı ücreti taşır. |
| Polymarket | İkisi de 0 okunur, çünkü çoğu piyasa ücret almaz. | Bir taker gerçekleşmesi platformun ücretini taşır: ücret oranı çarpı fiyat ile tümleyeninden küçük olanı, çarpı paylar, USDC olarak. Maker'lar ücret ödemez. |
| Limitless | İkisi de 0 okunur, çünkü platform bir emrin ücretini verilmeden önce hesaplamanın bir yolunu sunmaz. | Düğümün kendi emrinin, emir verilirken eşleşen bir gerçekleşmesi, platformun yanıtının belirttiği ücreti sonucun payları ya da USDC olarak taşır. Emir beklerken sonradan eşleşen bir gerçekleşme ücret ödemez, düğüm dışında verilmiş bir emrin gerçekleşmesi de hiçbir ücret taşımaz. |

Bir kâr al denetimi, siz yazmadıkça ücretleri içermez. Ücretin 0,50 civarında en büyük olduğu Kalshi'de onu hedefe ekleyin, örneğin `100 * (marketSummary.bestBid / balance.avgBuyPrice) - 100 >= takeProfitPct + market.feeTakerPercentage`; `market.feeTakerPercentage` `metricsSimple` içinde bildirilmiş olarak.

## Sanal mod

[Sahte mod](../140-glossary.md#sahte-mod-fake-mode) tahmin vault'larında herhangi bir spot vault'taki gibi çalışır. Sanal bir limit emir defter fiyatına ulaştığında, sanal bir piyasa emri hemen gerçekleşir ve maker ücreti (piyasa emrinde taker ücreti) alınır; dolayısıyla bir Kalshi piyasa emri taker ücretini sanal olarak da öder. Gerçekleşmeler tamdır ve hiç sırada beklemez; bu da ince bir tahmin defterini olduğundan iyi gösterir. Hiçbir emir platforma ulaşmadığından onaylar hiç sınanmaz. `fakeModeHours` (1 ile 720) aksini söylemedikçe sanal bir çalıştırma 24 saat sürer; onu sınadığınız piyasanın ömrüne uydurun. `fixed.series` ile çalıştırma, sürdüğü boyunca kontrattan kontrata geçer.

## Sonraki

- [Earn, Staking ve Lending](078-earn-staking-and-lending.md): bir platformun earn ürünlerinde tutulan para ve zincirlerde lending'e verilen ve stake edilen para.
