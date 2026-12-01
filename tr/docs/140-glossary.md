# Sözlük

Bu kılavuzda kullanılan her terimin alfabetik araması. Tanımlar bilinçli olarak kısa tutulmuştur; ayrıntılı işleyiş için ilgili kavram sayfalarına veya referans bölümlerine bakın.

## Aksiyon

Stratejinin bir tura bir varlık üzerinde gerçekleştirebileceği iş birimi. İki tür: **basit aksiyonlar** (emir iptal et, atla, duraklat) ve **kapışma aksiyonları** (limitlere ve bütçeye tabi olarak bir emir kümesi yerleştir/ayarla). Bkz. [Aksiyonlar](070-actions.md).

## Alan grubu

Tek bir platform veri kategorisinin içindeki, birbiriyle ilişkili alanlardan oluşan adlandırılmış demet; örneğin `markets` içindeki `ticker` ya da `profile`. Bir [platform metriği](#platform-metriği) yolunun orta parçasıdır: `markets.ticker.lastPrice`, `markets` kategorisindeki `ticker` alan grubunun `lastPrice` alanını okur. Bkz. [Platform Metrikleri](040-metrics/025-platform-metrics.md).

## Alış emri (bid)

Genel emir defterindeki bir alım emri. **En iyi alış**, şu an birinin ödemeye razı olduğu en yüksek fiyattır. Ayrıca bkz. [satış emri](#satış-emri-ask), [emir defteri](#emir-defteri).

## Alış yönü

Stratejinin alım emirleri açtığı veya değerlendirdiği emir defteri yönü. `useBuySide` ile açılır/kapatılır. Ayrıca bkz. [satış yönü](#satış-yönü), [mevcut yön](#mevcut-yön), [karşı yön](#karşı-yön).

## Alternatif metrik

Birincil metriği ölçüm sırasında değer üretmediğinde yedek değer döndüren bir metrik. `metricsAlternative` içinde tanımlanır. Bkz. [Alternatif Metrikler](040-metrics/060-alternative-metrics.md).

## Atlanabilir limit

Ölçüm sırasında değeri olmadığında sessizce yok sayılabilen bir limit. `skippable` olmadan eksik bir limit stratejiyi duraklatır.

## Basit metrik

Genel, özel veya çevresel verileri okuyan önceden tanımlı bir metrik (emir defteri derinliği, alım-satım geçmişi, bakiyeler, duvar saati vb.). Yeni basit metrik ekleyemezsiniz; ancak türetilmiş metrikler aracılığıyla parametrelerini ayarlayabilirsiniz. Bkz. [Basit Metrikler](040-metrics/020-simple-metrics.md).

## Baz varlık (base)

Bir [marketin](#market) sol tarafı, alınıp satılan varlık: `BTC/USDT`'de `BTC`. Fiyat onun bir biriminin değeridir, miktar da onu sayar. Diğer taraf [kote varlıktır](#kote-varlık-quote).

## Bin

Bir zamansal metriğin hareketli penceresindeki zaman kovası. Her bin, altta yatan metriğin o kova zaman aralığında alınan her ölçümünü tutar. Bkz. [zamansal metrik](#zamansal-metrik) ve [Temel Kavramlar › Zamansal pencereler ve bin'ler](008-core-concepts.md#zamansal-pencereler-ve-binler).

## Bütçe

Belirli bir varlıkta kapışma için ayrılmış portföy değeri (portföy varlığı cinsinden, örneğin USDT). Kademeli katmanlar halinde tanımlanır: `default`, `byVolumePartitions`, `byTags`, `byAssetsSpecific`. Bkz. [Varlıklar ve Bütçe](030-assets-and-budget.md).

## Dinamik varlık

İsim yerine, çalışma sırasında fiyat, hacim ve makas aralıklarına göre seçilen bir varlık. Bkz. [Varlıklar ve Bütçe › Dinamik Varlıklar](030-assets-and-budget.md#dinamik-varlıklar).

## Durum

Sonlu durum makinenizdeki adlandırılmış bir karar düğümü. Her durumun bir `check`'i ve diğer durumlara veya aksiyonlara yönlendiren `onTrue` / `onFalse` / `onUnknown`'u vardır. Birden fazla dal bir durumu paylaşabilir; geri dönen bir yol ise profil yüklenirken reddedilir. Bkz. [Durumlar ve Başlangıç](080-states-and-start.md).

## Dış limit

Mevcut yöndeki en iyi fiyattan daha uzakta olan (yani [en kötü fiyata](#en-kötü-fiyat) daha yakın) bir limit. Emir dağılımları dış limitte yürümeyi durdurur. Ayrıca bkz. [iç limit](#iç-limit).

## Emir dağılımı

Mod, limitler, fiyat aralıkları ve bütçe dağılımı ile parametrelenmiş, bir veya birçok emir üretmeye yarayan kullanıcı tanımlı bir tarif. Bir kapışma aksiyonu içinde kullanılır. Bkz. [Emir Dağılımları](060-order-distributions.md).

## Emir defteri

Bir borsadaki belirli bir alım-satım çiftine ait açık alım ve satım emirlerinin kümesi. İki yığını vardır: alış emirleri (bids) ve satış emirleri (asks). Bkz. [Temel Kavramlar › Emir defteri temelleri](008-core-concepts.md#emir-defteri-temelleri).

## En iyi alış / en iyi satış

Sırasıyla alış yığınının en üstü (en yüksek alış fiyatı) ve satış yığınının en üstü (en düşük satış fiyatı). Bkz. [Temel Kavramlar › Emir defteri temelleri](008-core-concepts.md#emir-defteri-temelleri).

## En kötü fiyat

İlgili yönün en alt sırasındaki fiyat — o yönün aktörü için en az çekici olan. Alış yönü metriklerinde en kötü fiyat en düşük alıştır; satış yönünde ise en yüksek satıştır.

## Etiket

Bir grup sabit varlığa atanmış kullanıcı tanımlı bir etiket. Etiketler, varlıkları tek tek listelemek zorunda kalmadan etikete göre bütçe, skorlama ve başlangıç durumu geçersiz kılmaları belirlemenizi sağlar.

## Final metrik

Önceden tanımlanmış herhangi bir metriği (sabit, basit, platform, türetilmiş, fonksiyonel, zamansal, alternatif) tek bir ifadede birleştiren metrik. `metricsFinal` içinde tanımlanır. Bkz. [Final Metrikler](040-metrics/070-final-metrics.md).

## Fiyat grubu

Tek bir fiyattaki emirlerin kümesi. Genellikle [sıra](#sıra) ile birbirinin yerine kullanılabilir. `orderCountPerPrice` profil parametresi, kendi emirlerinizden kaçının tek bir fiyat grubunda yer alabileceğini sınırlar.

## Fonksiyonel metrik

Mevcut sabit, basit, platform ve türetilmiş metrikler üzerinde aritmetik/mantıksal bir ifade olarak tanımlanan metrik. Bkz. [Fonksiyonel Metrikler](040-metrics/040-functional-metrics.md).

## Hacim parçası

Bir varlığa 24 saatlik hacim sıralamasına dayanarak atanan kova. `byVolumePartitions` bütçe tahsisinde ve dinamik varlık filtrelemesinde kullanılır.

## Hareketli pencere

Bir [zamansal metrik](#zamansal-metrik) tarafından korunan [bin'ler](#bin) topluluğu. Zaman ilerledikçe en eski bin düşer ve yeni bir bin girer; toplam yayılım (`binSecs × counts`) sabit kalır.

## Havuz direktifi

Bir havuzun merkezî olarak tuttuğu kontrol - bir kill switch, bir kaydırıcı, sınırlı bir sayı, bir metin satırı, listeden bir seçim ya da adlandırılmış girdilerden oluşan bir tablo. Herhangi bir profilin dışında ayarlanır ve `pools.directiveValue` altında bir [platform metriği](#platform-metriği) olarak okunur. Çalışan bir stratejinin yeniden yayına alınmadan yönlendirilme biçimidir. Bkz. [Havuz direktifleri](040-metrics/025-platform-metrics.md#havuz-direktifleri).

## Hız sınırlandırmaları

Varlık başına kapışma hızı hedefleri; saniye/dakika/saat/gün başına maksimum tur olarak ifade edilir. Bilinçli olarak kapışmayı yavaşlatmak için kullanılır. Bkz. [Hız Sınırlandırmaları](100-rate-limitations.md).

## İndirgeme

Sayısal olmayan bir platform alanını sayıya çeviren kural; bir [platform metriği](#platform-metriği) üzerinde `project` ile bir kez tanımlanır. Rapid Hunter'da her metrik değeri bir sayıdır; dolayısıyla metin eşleştirilmeli ya da ölçülmeli (`equals`, `oneOf`, `length`, `toNumber`), listeler ise indirgenmelidir (`count`, `sum`, `avg`, `min`, `max`, `at`, `contains`). Bkz. [Sayıya indirgeme](040-metrics/025-platform-metrics.md#sayıya-indirgeme).

## İç limit

Mevcut yöndeki en iyi fiyata daha yakın bir limit. Emir dağılımları iç limitte başlar ve dış limite doğru ilerler. Alış yönünde iç limit daha yüksek bir fiyat, satış yönünde ise daha düşük bir fiyattır.

## Kapışma

Diğer katılımcılara karşı daha iyi piyasa konumu elde etmek için emir verme ve düzenleme eylemi. "EJD varlığında alış yönünde kapışmak", `EJD/USDT` emir defterinde alış emirleri açmak/ayarlamak anlamına gelir.

## Kapışma aksiyonu

Bütçe çarpanı, hız çarpanı, iç/dış limitler ve bir veya daha fazla emir dağılımı birleştirerek "şu kısıtlarla şu emirleri aç" ifade eden kullanıcı tanımlı aksiyon. Bkz. [Aksiyonlar › Kapışma Aksiyonları](070-actions.md#kapışma-aksiyonları).

## Karşı yön

[Mevcut yönün](#mevcut-yön) tersi. Mevcut alışsa karşı satıştır. `depthSideCross` gibi metrik grup adlarında kullanılır.

## Kote varlık (quote)

Bir [marketin](#market) sağ tarafı, baz varlığın fiyatlandığı varlık: `BTC/USDT`'de `USDT`. Fiyatlar ve emir toplamları onun cinsindendir. [Portföy varlığı](#portföy-varlığı), varsayılan marketlerin kote varlığıdır.

## Limit

Emir dağılımlarını kısıtlamak için kullanılan fiyat sınırı. Üç tür: **basit** (metrik + yüzde ofset), **fonksiyonel** (denklem), **özel** (x/y enterpolasyonu). Bkz. [Limitler](050-limits.md).

## Makas

En iyi alış ile en iyi satış arasındaki yüzdelik fark. `spreadSimple` bunu bildirir; varlıklar `spreadMin` / `spreadMax` ile filtrelenebilir.

## Makro endeks

Platformun yayımladığı, belirtilen bir ağırlıklandırma yöntemiyle bir varlık sepetinden oluşturulan, piyasa geneline ait bileşik bir ölçüm. Bir [platform metriği](#platform-metriği) olarak okunur: değeri, günlük hareketi ve kaç varlıktan oluştuğu düz birer sayıdır. Bileşik her rakam gibi, ona yaslanmadan önce kapsam genişliğine göre kapılamaya değer. Bkz. [Makro endeksler](040-metrics/025-platform-metrics.md#makro-endeksler).

## Market

Borsadaki bir alım-satım çifti, örneğin `EJD/USDT`: `/` işaretinin solunda [baz varlık](#baz-varlık-base), sağında [kote varlık](#kote-varlık-quote) bulunur. [Varlıktan](#varlık) farklıdır.

## Metrik

Profilin kararlar için kullandığı adlandırılmış herhangi bir veri noktası. Sekiz tür vardır — sabit, basit, platform, türetilmiş, fonksiyonel, zamansal, alternatif, final — neye dayanabileceklerine göre katmanlanmıştır. Bkz. [Temel Kavramlar › Profil hattı](008-core-concepts.md#profil-hattı).

## Mevcut yön

Belirli bir turda belirli bir varlık için o anda değerlendirilen yön. Önce satış yönü değerlendirilir (bakiye varsa), sonra alış yönü. `depthSideCurrent` gibi metrik grup adlarında kullanılır.

## Mod (emir yerleştirme)

Bir emrin yerel olarak hesaplanan fiyatının genel emir defterine göre yaklaştırılma biçimi. Beş mod: `soft`, `softer`, `hard`, `harder`, `direct`. `soft` yeni fiyat oluşturmadan diğerlerini takip eder; `hard` diğerlerini bir tick farkla geçer. Bkz. [Emir Dağılımları](060-order-distributions.md).

## Özel skorlama

Varsayılan varlık başına önceliklendirmeyi geçersiz kılan bir profil ayarı. Varlıkları parçalara bölmenize ve her parça içinde herhangi bir metriğe göre sıralamanıza olanak tanır. Bkz. [Özel Skorlama](090-custom-scoring.md).

## Parça

Tek bir boyutta varlık gruplaması. Profiller, dinamik varlık evrenini filtrelemek için fiyat → hacim → makas kademesinde parçaları zincirleyebilir. Bkz. [Kademeli Parçalama](030-assets-and-budget.md#kademeli-parçalama).

## Platform API

TradeMire platformunun kendi kimlik doğrulamalı veri arayüzü (platform uygulama programlama arayüzünün kısaltması). [Platform metriklerinin](#platform-metriği) okuduğu yerdir; kategori ve alan listesini kendisi yayımlar, böylece bir strateji her zaman güncel olanı görür ve her çağıranın kaç istek yapabileceğini ölçer. Bir profilden onu kendiniz çağırmaz ve onun için kimlik bilgisi yapılandırmazsınız.

## Platform metriği

Değeri, stratejinin bağlı olduğu borsada ölçülmek yerine platformdan çekilen metrik: borsalar arası birleşik değerler, derlenmiş varlık verisi, makro seriler, uzun geçmiş. `metricsPlatform` içinde, adı sizin seçtiğiniz ve platform yolunu bir kez yazdığınız bir [açık katalog](040-metrics/025-platform-metrics.md#açık-bir-katalog) olarak tanımlanır. Bkz. [Platform Metrikleri](040-metrics/025-platform-metrics.md).

## Portföy varlığı

Genel portföyü değerlemek için kullanılan varlık (genellikle `USDT` gibi bir stablecoin). Aynı zamanda varsayılan marketlerin [kote varlığıdır](#kote-varlık-quote): `portfolioAsset: "USDT"` ile `EJD` varlığı için varsayılan market `EJD/USDT`'dir.

## Radar saatleri

Strateji için artık ilgi çekici olmaktan çıkmış varlıklar için zamansal metriklerin ölçülmeye devam etmesini sağlayan parametre. Bir varlığın daha sonra filtrenize geri girebileceği ve zamansal verilerinde süreklilik istediğiniz durumlarda yararlıdır.

## Raporlama

Grafik ve analiz için metrik değerlerinin platforma periyodik olarak gönderilmesi. Bkz. [Raporlama](130-reporting.md).

## Sabit metrik

Kullanıcı tarafından adlandırılmış sayısal veya ISO-8601 tarih sabiti; bir kez tanımlanır ve profil boyunca tekrar kullanılır. Bkz. [Sabit Metrikler](040-metrics/010-constant-metrics.md).

## Sabit varlık

Sembolle (`fixed.assetsSpecific` dizisinde, örneğin `["BTC", "ETH"]`) veya alfabetik ön ek aralığıyla açıkça seçilen varlık. Bkz. [Varlıklar ve Bütçe › Sabit Varlıklar](030-assets-and-budget.md#sabit-varlıklar).

## Sahte mod (fake mode)

Stratejiyi normal şekilde çalıştıran ancak bir hesabı değiştirecek hiçbir şeyi göndermeyen profil bayrağı (`fakeMode: true`). Emir aç/iptal istekleri tutulur, diğer her aksiyon da: pozisyon açma, büyütme-küçültme ve kapatma, kaldıraç, marjin, marjin modu ve pozisyon modu, marjin borçlanma ve geri ödeme, hesaplar arası transferler, zincir transferleri, onaylar, kontrat çağrıları (alias ile ve ham), imzalı yayınlar, DEX takasları ve likidite, earn subscribe ve redeem'leri ile lending ve staking hamleleri. Bunların her biri profil ve kasa üzerindeki kendi denetimlerini yine yapar; çözülemeyen bir alias ya da eksik bir imza anahtarı yine hata verir. Ardından hiçbir şey göndermeden başarılı döner. Hiçbir şey değişmediği için bir sonraki tur hesabı olduğu gibi bulur ve aynı hedefe doğru yeniden çalışır. Limit emirleri bunun yerine stratejinin kendi sanal defterinde tutulur: sonraki turlar onları gerçek emirler gibi bulur, korur ya da yeniler; tuttukları bakiye de stratejinin kendi görünümünde ayrılır. Kasanın gerçek emirleri hiç okunmaz ve dokunulmaz; defterin hiçbir parçası kasanın veya havuzun emir ve bakiyelerine ulaşmaz, strateji sayfası sanal emirleri ayrı listeler. Defter her başlatmada ve kayıtta boş başlar, durdurulunca boşalır. Sanal bir limit emir, piyasa fiyatına ulaştığında kendi fiyatından tamamıyla gerçekleşir: alışta en iyi satış fiyatı, satışta en iyi alış fiyatı, borsanın en iyi fiyat vermediği yerde son fiyat. Sanal bir piyasa emri, denetlendiği fiyattan hemen gerçekleşir. Bir gerçekleşme, alınan ve harcanan varlığı stratejinin kendi bakiye görünümünde, borsanın maker ücreti (piyasa emrinde taker ücreti) düşülerek değiştirir; ortalama alış fiyatı ile son kendi alış veya satış zamanı da onu sayar, böylece kâr al, zarar durdur ve tekrar etmeme denetimleri sanal olarak da çalışır. Yalnızca spot emirler gerçekleşir; pozisyonlar, borçlar, transferler, zincir çağrıları ve takaslar benzetilmez, dolayısıyla etkileri hiç görünmez. Kasanın işlem geçmişi ve ondan çekilen okumalar sanal gerçekleşmeleri göstermez. Gerçekleşmeler defterle birlikte unutulur. Sanal bir çalıştırma her başlatmadan 24 saat sonra, profil belirtiyorsa `fakeModeHours` (1 ile 720) sonunda kendiliğinden durur.

## Satış emri (ask)

Genel emir defterindeki bir satım emri. **En iyi satış**, şu an birinin satmaya razı olduğu en düşük fiyattır. Ayrıca bkz. [alış emri](#alış-emri-bid), [emir defteri](#emir-defteri), [makas](#makas).

## Satış yönü

Stratejinin satım emirleri açtığı veya değerlendirdiği emir defteri yönü. `useSellSide` ile açılır/kapatılır.

## Sıra

Bir fiyat grubunun emir defterindeki konumu; en iyi fiyattan itibaren sayılır. 1. sıra en iyi fiyattır; 2. sıra bir sonraki fiyat seviyesidir vb. Metrikler aralıkları seçmek için `rankStart` / `rankEnd` kullanır; sona kadar her seviye için `"+"` yazılır. Derinlik okumalarında negatif bir sıra en kötü seviyeden geriye sayar (-1 en kötü seviyenin kendisidir) ve `count` kaç seviyenin kapsanacağını sınırlar. Bkz. [Basit Metrikler › Sıra aralıkları](040-metrics/020-simple-metrics.md#sıra-aralıkları).

## Tarama

Bir tur içinde tek bir varlığı tek bir yönde değerlendirme eylemi — metriklerini hesaplama, durum makinesini yürütme ve sonuçta gelen aksiyonu çalıştırma.

## Teknik gösterge

Platformun kendi fiyat geçmişi üzerinde önceden hesapladığı ve yerel olarak ölçülmek yerine bir [platform metriği](#platform-metriği) olarak okunan gösterge. Her biri kendi adı altında düz bir sayı olarak yayımlanır ve geriye bakış süresi de o adın parçasıdır - `markets.marketIndicators.ema21_val` - dolayısıyla hiçbir [indirgeme](#indirgeme) söz konusu değildir ve hız, alan seçilerek belirlenir. Bkz. [Teknik göstergeler](040-metrics/025-platform-metrics.md#teknik-göstergeler).

## Tick

Bir market için izin verilen en küçük fiyat (veya miktar, ya da toplam) artışı. Borsa tarafından belirlenir. `bestBid + tick`, `bestBid`'in üzerindeki bir sonraki yasal fiyattır.

## Toz

Altında bir varlığın tutulan değerinin yok sayıldığı kullanıcı tanımlı eşik. Profil bazında `budget.dust` ile ayarlanır. Etkili toz değeri ayrıca market minimumlarına da uyar.

## Tur

Strateji döngüsünün bir yinelemesi. Her turda strateji varlık listesini seçer, her varlığı tarar (önce satış yönü, sonra alış yönü) ve hareket eder. Turlar sürekli tekrarlanır.

## Türetilmiş metrik

Bir veya daha fazla parametresi geçersiz kılınmış basit metrik (örneğin farklı bir sıra aralığı, farklı bir hedef varlık/market). `metricsDerived` içinde tanımlanır. Bkz. [Türetilmiş Metrikler](040-metrics/030-derived-metrics.md).

## Uygun varlık

Listeden çıkarılmamış ve yapılandırılmış `markets` listesinde en az bir kullanılabilir markete sahip varlık. Uygun olmayan varlıklar tarama öncesinde filtrelenir.

## Varlık

Borsada işlem gören her şey, bir para birimi ya da token (örneğin `BTC`, `ETH`, `EJD`). `BTC/USDT` gibi bir alım-satım çifti olan **market**'ten farklıdır.

## Vault

Borsa bağlantısından sorumlu TradeMire servisi. Borsa API anahtarınızı saklar, Rapid Hunter adına her emir aç/iptal ve veri çağrısını aracılık eder ve stratejinin aşmaması için borsa tarafı istek hız sınırlarını uygular. Bir profil **aynı anda birden fazla vault'u** sürebilir — her birine profile özgü bir [vault alias](#vault-alias) ile başvurulur — ve bir vault bir borsa yerine bir blok zinciri uç noktası da olabilir. Bkz. [Vault'lar ve Hesap Türleri](200-beyond-spot/010-vaults-and-account-types.md).

## Yasaklı varlık

Üzerinde kapışmanın devre dışı olduğu varlık — tamamen, yalnızca alış yönünde veya yalnızca satış yönünde. Kaldıraçlı tokenları, sorunlu varlıkları veya geçici olarak askıya alınmış marketleri hariç tutmak için kullanılır. Bkz. [Yasaklı Varlıklar](030-assets-and-budget.md#yasaklı-varlıklar).

## Yön

Emir defterinin yarısı. Bkz. [alış yönü](#alış-yönü), [satış yönü](#satış-yönü), [mevcut yön](#mevcut-yön), [karşı yön](#karşı-yön).

## Zamansal metrik

Başka bir metriğin zaman bin'leri üzerinde hareketli bir pencere boyunca nasıl evrildiğini takip eden ve `change`, `high`, `low`, `avg`, `std` gibi hesaplayıcılar sunan metrik. Bkz. [Zamansal Metrikler](040-metrics/050-temporal-metrics.md).

---

Aşağıdaki terimler [Bölüm II — Spot Ötesi](200-beyond-spot/README.md)'nde kullanılır. Çekirdek spot kılavuzu bunları gerektirmez.

## Alt hesap

Bir ana borsa hesabı altındaki adlandırılmış bir alt hesap; transferler aralarında `fromSubAccount` / `toSubAccount` alanları aracılığıyla yönlenir. Bkz. [Fonlama ve Transferler](200-beyond-spot/020-funding-and-transfers.md).

## Borçlanılan miktar

Bir marjin hesabında borçlanılan miktar — stratejinin borçlanma/geri ödeme yoluyla bir hedefe doğru yakınsadığı bir kaynak. `borrowed` bloğunda tanımlanır. Bkz. [Marjin İşlemleri](200-beyond-spot/030-margin-trading.md).

## Çapraz marjin

Hesaptaki tüm pozisyonları tek bir paylaşılan teminat havuzunun desteklediği bir marjin modu (hesap türü `margin-cross`; kapsam = asset). Bkz. [Marjin İşlemleri](200-beyond-spot/030-margin-trading.md).

## DEX havuzu

`dexState.pools` içinde tanımlanan, stratejinin üzerinden takas yaptığı veya likidite sağladığı bir merkeziyetsiz-borsa likidite havuzu. Bkz. [DEX](200-beyond-spot/070-dex-swaps-and-liquidity.md).

## Earn

Bir borsanın esnek ya da belirli gün kilitli earn ürününe, işlem yapmak yerine yıllık bir oran kazanmak için ayrılan para. Bir profil `earned` bloğu ve `actionsEarn` ile orada bir miktar tutar, `earned` ve `earnOffers` gruplarıyla da okur. Bkz. [Earn, Staking ve Lending](200-beyond-spot/078-earn-staking-and-lending.md).

## Fonlama hesabı

Yatırımların indiği ve harici çekimlerin ayrıldığı, işlem dışı cüzdan (`funding`). Bkz. [Fonlama ve Transferler](200-beyond-spot/020-funding-and-transfers.md).

## Fonlama oranı

Bir perpetualde longlar ve shortlar arasında değiştirilen periyodik ödeme. `fundingRate` metrik grubu aracılığıyla okunur. Bkz. [Vadeli İşlemler ve Perpetualler](200-beyond-spot/040-futures-and-perpetuals.md).

## Ham kontrat çağrısı

Herhangi bir kontrata ham adres ve metot imzasıyla, konumsal argümanlarla yazma (`actionsChain` fiili `contractCallRaw`). Olay biçimli; kayıtlı olmayan kontratlar için kaçış kapısı. Bkz. [Kontrat Çağrıları](200-beyond-spot/060-contract-calls.md).

## Hedef (yakınsama)

Bir kaynağın bildirilen son durumu — bir pozisyon boyutu, borçlanılan miktar, zincir üstü tutulan bakiye, hesap bakiyesi veya LP boyutu. Strateji her tur ona doğru bir adım gönderir; toleransı dahilinde hiçbir şey yapmaz. Bkz. [Spot Ötesi](200-beyond-spot/README.md).

## Hedge modu

Bir kontratın aynı anda bir long ve bir short bacak tuttuğu bir vadeli modu (`positionMode: "hedge"`). Motor, borsanın değiştirme sunduğu yerde vadeli hesabı bir çalıştırmanın ilk açılışından önce bu moda alır; başka yerlerde hesabın zaten hedge modunda olması gerekir. Bkz. [Vadeli İşlemler ve Perpetualler](200-beyond-spot/040-futures-and-perpetuals.md).

## Hesap türü

Bir vault içindeki bir bakiye/emir kovası: `spot`, `funding`, `margin-cross` / `margin-isolated`, `futures-*`, `perpetuals-*`. Kebab-case alias'ıyla başvurulur. Bkz. [Vault'lar ve Hesap Türleri](200-beyond-spot/010-vaults-and-account-types.md).

## Hesaplar arası transfer

`actionsTransfer` aracılığıyla, hesap türleri (veya alt hesaplar) arasında bir hedefe doğru bakiye taşıma. Bkz. [Fonlama ve Transferler](200-beyond-spot/020-funding-and-transfers.md).

## Holding (zincir üstü)

Sahip olunan bir adreste bir token'ın hedef bakiyesi; `chainState.holdings` altında tanımlanır ve `holding` kapsamında yakınsanır. Bkz. [Blok Zinciri Cüzdanları](200-beyond-spot/050-blockchain-wallets.md).

## İzole marjin

Teminat ve borçlanmanın alım-satım çifti başına ayrıldığı (ring-fenced) bir marjin modu (hesap türü `margin-isolated`; kapsam = tradePair). Bkz. [Marjin İşlemleri](200-beyond-spot/030-margin-trading.md).

## Kaldıraç

Bir pozisyonun kontrol ettiği teminat katı. Bir pozisyon hedefinde ayarlanır ve durum kontrolündeki bir `position.leverage` koşuluyla korunur. Bkz. [Vadeli İşlemler ve Perpetualler](200-beyond-spot/040-futures-and-perpetuals.md).

## Kapsam (tarama birimi)

Bir turun üzerinde yinelendiği varlık: `asset`, `tradePair`, `contract`, `address`, `holding`, `pool` veya `accountType`. Genellikle hesap türünden çıkarılır. Bkz. [Vault'lar ve Hesap Türleri](200-beyond-spot/010-vaults-and-account-types.md).

## Kayma (slippage)

Bir takasın fiyatlandırılması ile dolması arasında aleyhinize hareket eden fiyat. Takas başına `slippageBps` ile sınırlanır; bunu borsa yürütme anında uygular. Bugün profil tarafında çalışan bir koruma yoktur. Bkz. [DEX](200-beyond-spot/070-dex-swaps-and-liquidity.md).

## Kontrat çağrısı

Kayıtlı bir akıllı kontrat metoduna yazma — hedef biçimli ve idempotent (`actionsChain` fiili `contractCall`). [Ham kontrat çağrısı](#ham-kontrat-çağrısı) ile karşılaştırın. Bkz. [Kontrat Çağrıları](200-beyond-spot/060-contract-calls.md).

## Likidasyon fiyatı

Kaldıraçlı bir pozisyonun zorla kapatıldığı mark fiyatı. Ona olan mesafe, durum kontrolünde `position.markPrice` ve `position.liquidationPrice` üzerine yazılan bir ifadeyle korunur. Bkz. [Vadeli İşlemler ve Perpetualler](200-beyond-spot/040-futures-and-perpetuals.md).

## LP pozisyonu

Bir DEX havuzundaki bir likidite-sağlayıcı pozisyonu; `dexState.lpPositions` içinde tanımlanır ve `actionsDex` `liquidity` fiili aracılığıyla yakınsanır. Bkz. [DEX](200-beyond-spot/070-dex-swaps-and-liquidity.md).

## Marjin sağlığı

Bir marjin hesabındaki güvenlik metrikleri (`marginLevel`, `freeMargin`, …); `marginHealth` grubu aracılığıyla okunur ve durum kontrolünde bu okumalar üzerine yazılan bir koşulla korunur. Bkz. [Marjin İşlemleri](200-beyond-spot/030-margin-trading.md).

## Perpetual

Vadesi olmayan, periyodik fonlama ödemeleriyle endekse yakın tutulan bir vadeli kontrat (hesap türleri `perpetuals-*`). Bkz. [Vadeli İşlemler ve Perpetualler](200-beyond-spot/040-futures-and-perpetuals.md).

## Pozisyon

Bir yakınsama kaynağı olarak ele alınan bir vadeli/perpetual maruziyeti (taraf, boyut, kaldıraç, marjin); `positions` bloğunda tanımlanır. Bkz. [Vadeli İşlemler ve Perpetualler](200-beyond-spot/040-futures-and-perpetuals.md).

## Route

Bir bloğun hangi vault, hesap türü ve kapsam üzerinde işlediğini sabitleyen, isteğe bağlı `{ vault, accType, scope, … }` niteleyicisi. Varsayılanı varsayılan vault, `spot`, asset kapsamıdır. Bkz. [Vault'lar ve Hesap Türleri](200-beyond-spot/010-vaults-and-account-types.md).

## Sonuç (outcome)

Bir tahmin piyasasının olası bir yanıtı; kote varlığın 0 ile 1 arasında bir payı olarak işlem görür, yanıt kazanırsa 1, kaybederse 0 öder. Bir tahmin vault'unda bir sonuç sıradan bir spot çifttir ve `outcome` okumaları onun kapanış zamanını, durumunu ve sonucunu verir. Bkz. [Tahmin Piyasaları](200-beyond-spot/075-prediction-markets.md).

## Vault alias

Bir vault için profile özgü bir ad (örn. `primary`, `eth`); `vaults.aliases` altında tanımlanır ve başlangıçta bağlı bir vault'a eşleştirilir. Bkz. [Vault'lar ve Hesap Türleri](200-beyond-spot/010-vaults-and-account-types.md).

## Yetenek (capability)

Bir işlem sınıfına izin verilip verilmediğini bildiren, vault başına bir bayrak (`capSpot`, `capMarginCross`, `capChain`, …). Bir vault alias'ının `requires` bloğunda listelenir ve başlangıçta doğrulanır. Bkz. [Vault'lar ve Hesap Türleri](200-beyond-spot/010-vaults-and-account-types.md).

## Zincir vault'u

Bir borsa yerine tek bir blok zincirine bağlı, sahip olunan adresleri, takip edilen token'ları, kontratları ve DEX havuzlarını açığa çıkaran bir vault. Bkz. [Blok Zinciri Cüzdanları](200-beyond-spot/050-blockchain-wallets.md).
