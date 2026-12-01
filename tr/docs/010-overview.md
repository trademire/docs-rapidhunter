# Genel Bakış

> Rapid Hunter'da yeniyseniz, önce [Giriş](005-introduction.md) ve [Temel Kavramlar](008-core-concepts.md)'ı okuyun, ardından [Başlangıç Rehberi](012-getting-started.md)'ne göz atın. Gerçekçi strateji şablonları için [Tarifler](015-recipes/README.md)'e bakın. Belirli bir soruda takıldıysanız [SSS](145-faq.md)'ye bakın. Başlık altındaki ayrıntılar için [Mimari](150-architecture.md) sayfasına gidin. Bu sayfa her üst seviye parametre grubunun tek ekranlık turudur. Tanıdık olmayan terimler [Sözlük](140-glossary.md)'e bağlanır.

Profilin yapısı aşağıdaki şekilde özetlenebilir; ayrıntılar sonraki bölümlerde verilmiştir:

[**Portföy Varlığı ve Alış/Satış Aktivasyonu**](020-portfolio-and-activation.md)
- `"portfolioAsset": "USDT"`: Genel [portföyü](140-glossary.md#portföy-varlığı) (yani "USDT") hesaplamak için hangi varlığın kullanılacağını tanımlar; varsayılan olarak [kapışma](140-glossary.md#kapışma) ilgili [marketlerde](140-glossary.md#market) (yani "X/USDT", "Y/USDT") gerçekleşir.
- `"useBuySide": true`: Etkinleştirilirse (`true`) ilgili varlıklarda [alış yönünde](140-glossary.md#alış-yönü) kapışma gerçekleşir; aksi halde (`false`) hiçbir varlıkta kapışma olmaz ve strateji çalışırken mevcut alış emirleri iptal edilir.
- `"useSellSide": true`: Etkinleştirilirse (`true`) ilgili varlıklarda [satış yönünde](140-glossary.md#satış-yönü) kapışma gerçekleşir; aksi halde (`false`) hiçbir varlıkta kapışma olmaz ve strateji çalışırken mevcut satış emirleri iptal edilir.
- `"fakeMode": true`: Etkinleştirilirse (`true`) hesabı değiştirecek hiçbir şey göndermez: ne emir aç/iptal isteği, ne de diğer aksiyonlar (pozisyonlar, kaldıraç ve marjin, borçlanma ve geri ödeme, transferler, zincir çağrıları, takaslar ve likidite, earn, lending ve staking). Bunun yerine tüm gerekli hesaplamaları yapar ve veriyi bir tür emüle edilmiş modda toplar; limit emirleri ise piyasa fiyatlarına ulaştığında sanal olarak gerçekleşir. [Sahte mod](140-glossary.md#sahte-mod-fake-mode) etkinse, strateji her başlatmadan 24 saat sonra otomatik (ve bilinçli) olarak durur.
- `"fakeModeHours": 24`: [İsteğe bağlı] Sanal bir çalıştırmanın kendiliğinden durmadan önce ne kadar süreceği, 1 ile 720 arasında tam sayı olarak saat. Yazılmazsa bir çalıştırma 24 saat sürer. Yalnızca `fakeMode` açıkken kullanılır.
- `"insistBuySideIfHold": false`: Etkinleştirilirse (`true`) ve bir varlıktan elde miktar varsa kullanıcı tarafından tanımlanan alış mantığı o varlık için daima zorlanır; aksi halde (`false`) strateji yalnızca [uygun](140-glossary.md#uygun-varlık) varlıkların (kullanıcı tarafından tanımlanan filtrelerden geçen) alış mantığını kontrol eder. Standart davranış bu bayrağı kapalı tutmak ve stratejinin hangi markete girip alış mantığını çalıştıracağına dinamik karar vermesine izin vermektir; ancak bazı kenar durumlarda kullanıcılar bunu zorlamak isteyebilir.

- `"radarHours": 0,`: Rapid Hunter [zamansal metrikleri](140-glossary.md#zamansal-metrik) (kullanıcı tarafından tanımlanan, bkz. sonraki bölümler) [hareketli pencere](140-glossary.md#hareketli-pencere) biçiminde takip eder; uzak veriyi zaman serisi şeklinde ölçer ve bunu kullanıcının dikte ettiği karmaşık göstergeleri oluşturmakta kullanır. Bu ölçümler otomatik olarak ve tüm varlıklar için yapılmakla beraber, hız kazanmak ve karmaşıklığı azaltmak için bazı varlıkların ölçümü belirli süre sonra durdurulur (örneğin alış fırsatı yoksa vb.). [Radar saatleri](140-glossary.md#radar-saatleri) parametresi, kullanıcının bu güncel olmayan varlıkların metriklerini kaç saat daha takip etmek istediğini stratejiye söylemesine olanak tanır. Şu an ilgi çekmeyen bir varlığın ileride tekrar ilgi çekme olasılığı olan durumlarda, bu ölçümler önceden hazır olur.

- `"markets": [...],`: Kapışma yalnızca kote varlığı portföy varlığı olan marketlerde (yani "X/USDT", "Y/USDT") yapılıyorsa isteğe bağlı bir yapıdır. Birden fazla kote varlığın marketlerinden (yani "X/USDT", "X/BTC") bilgi toplanmak ya da emir manipüle edilmek isteniyorsa, bu yapı izin verilen tüm kote varlıkları belirtmelidir, örneğin `"markets": ["USDT", "BTC"],`; aksi takdirde strateji duraklar.

[**Varlıklar ve Bütçe**](030-assets-and-budget.md)
- [`"forbidden": {...},`](030-assets-and-budget.md#yasaklı-varlıklar): Alış, satış veya her iki yönde [yasaklı](140-glossary.md#yasaklı-varlık) varlıkları tanımlar.
- [`"fixed": {...},`](030-assets-and-budget.md#sabit-varlıklar): Olası kapışma için [sabit](140-glossary.md#sabit-varlık) sayıda varlık burada tanımlanabilir.
- [`"dynamic": {...},`](030-assets-and-budget.md#dinamik-varlıklar): Olası kapışma için [dinamik](140-glossary.md#dinamik-varlık) sayıda varlık, bu yapıda tanımlanan fiyat, hacim ve [makas](140-glossary.md#makas) aralıklarına göre kullanılabilir.
- [`"partitionByPrice": {...},`](030-assets-and-budget.md#kademeli-parçalama): Hedef borsadaki çok sayıda market göz önüne alındığında varlıklar belirli sayıda [parçaya](140-glossary.md#parça) (fiyata göre) bölünebilir ve seçilenler olası kapışma için kullanılabilir.
- [`"partitionByVolume": {...},`](030-assets-and-budget.md#kademeli-parçalama): Fiyat parçalamasından seçilen (veya yoksa tüm marketlerden) çok sayıda market göz önüne alındığında, seçilen varlıklar belirli sayıda parçaya (hacme göre) daha fazla bölünebilir ve olası kapışma için kullanılabilir.
- [`"partitionBySpread": {...},`](030-assets-and-budget.md#kademeli-parçalama): Önceki sıralı parçalamalardan (veya yoksa tüm marketlerden) çok sayıda market göz önüne alındığında, varlıklar belirli sayıda parçaya (makasa göre) bölünebilir ve olası kapışma için kullanılabilir.
- [`"budget": {...},`](030-assets-and-budget.md#bütçe): Bu yapı, kapışma için genel olarak ve özellikle her varlığa ne kadar [bütçe](140-glossary.md#bütçe) ayrılması gerektiğini tanımlar.

[**Metrikler**](040-metrics/README.md)
- [`"metricsConstant": {...},`](040-metrics/010-constant-metrics.md): [Sabit metrikler](140-glossary.md#sabit-metrik) burada tanımlanabilir; bu da kullanıcıların bu metrikleri sonraki bölümlerde (diğer metrik tipleri, limitler, aksiyonlar ve durumlar) kullanmasını sağlar. Bu, sabit kodlu değerleri profilin her yerine dağıtmak yerine tek yerden hızlıca değiştirmeyi mümkün kılar.
- [`"metricsSimple": {...},`](040-metrics/020-simple-metrics.md): Genel veri (market özeti, genel [emir defteri](140-glossary.md#emir-defteri)), özel veri (emirler, alım-satım geçmişi, portföy), borsa ve diğerleri ile ilgili [basit metrikler](140-glossary.md#basit-metrik) strateji tasarımcısı için belge amacıyla açıkça listelenmiştir; ilgili parametreler değiştirilebilir, ancak yeni basit metriklerin eklenmesi/silinmesi kullanıcı tarafından yapılamaz (strateji tarafından önceden tanımlandıkları için).
- [`"metricsPlatform": {...},`](040-metrics/025-platform-metrics.md): [Platform metrikleri](140-glossary.md#platform-metriği), stratejinin bağlı olduğu borsada ölçülmek yerine platformdan çekilen değerlerdir; borsalar arası birleşik fiyatlar, derlenmiş varlık verisi ve piyasa geneli seriler gibi. Kullanıcılar her girdiyi istedikleri gibi adlandırır ve platform veri yolunu tanımın içinde bir kez yazar; isteğe bağlı olarak bir borsa sabitleyebilir, metin ya da liste değerlerini bir sayıya indirgeyebilirler.
- [`"metricsDerived": {...},`](040-metrics/030-derived-metrics.md): [Türetilmiş metrikler](140-glossary.md#türetilmiş-metrik), özelleştirilmiş parametrelerle basit metriklere dayanır ve burada tanımlanır. Ayrıca türetilen basit metriğin varsayılan davranışını değiştirerek, kullanıcıların hedef market yerine sabit bir markette metrik toplamasına olanak tanır.
- [`"metricsFunctional": {...},`](040-metrics/040-functional-metrics.md): Sabit, basit, platform ve türetilmiş metrikler kullanılarak bu yapıda karmaşık [fonksiyonel metrikler](140-glossary.md#fonksiyonel-metrik) (denklemlerle) oluşturulabilir.
- [`"metricsTemporal": {...},`](040-metrics/050-temporal-metrics.md): Bu bölüm kullanıcıların [zamansal metrikler](140-glossary.md#zamansal-metrik) tanımlamasına olanak tanır; basit, platform, türetilmiş ve fonksiyonel metrikler zamansal metrik tanımı için kullanılabilir. Bu sayede, belirli bir hareketli zaman penceresinde basit/türetilmiş/fonksiyonel metriklerin evrimi mümkündür; böylece kullanıcılar durumlarda ve aksiyonlarda kullanılabilecek çok karmaşık göstergeler tanımlayabilir.
- [`"metricsAlternative": {...},`](040-metrics/060-alternative-metrics.md): [Alternatif metrikler](140-glossary.md#alternatif-metrik), temel/orijinal metriğin ölçüm anında değer üretmediği durumlarda kullanıcıların başka metriklerden alternatif bir değer almasını sağlar.
- [`"metricsFinal": {...},`](040-metrics/070-final-metrics.md): Daha önce tanımlanmış tüm metriklerin (sabit, basit, platform, türetilmiş, fonksiyonel, zamansal, alternatif) bir ifadede kullanılmasına olanak tanıyan [final metrikler](140-glossary.md#final-metrik).

[**Limitler**](050-limits.md)
- [`"limitsSimple": {...},`](050-limits.md#basit-limitler): Daha önce tanımlanan metriklere dayanarak, emir dağılımlarına sınırlar sağlamak için kullanılan basit [limitler](140-glossary.md#limit) tanımlamaya olanak tanır.
- [`"limitsFunctional": {...},`](050-limits.md#fonksiyonel-limitler): Daha önce tanımlanan metriklere dayanarak limitleri denklemlerle fonksiyonel biçimde belirtmeye olanak tanır.
- [`"limitsCustom": {...},`](050-limits.md#özel-limitler): Daha önce tanımlanan metriklere dayanarak x/y noktalarının lineer enterpolasyonu ile özel limitler tanımlamaya olanak tanır.

[**Emir Dağılımları**](060-order-distributions.md)
- [`"ordersMarketSimple": {...},`](060-order-distributions.md#basit-market-emir-dağılımları): Her emir dağılımının tek bir piyasa emri operasyonunu temsil ettiği kullanıcı tanımlı basit piyasa [emir dağılımlarını](140-glossary.md#emir-dağılımı) içerir.
- [`"ordersLimitSimple": {...},`](060-order-distributions.md#basit-limit-emir-dağılımları): Her emir dağılımının tek bir limit emri operasyonunu temsil ettiği kullanıcı tanımlı basit limit emir dağılımlarını içerir.
- [`"ordersLimitFunctional": {...},`](060-order-distributions.md#fonksiyonel-limit-emir-dağılımları): Her emir dağılımının fiyat ve bütçe fonksiyonlarına göre birden çok emir operasyonunu temsil edebileceği kullanıcı tanımlı fonksiyonel limit emir dağılımlarını içerir.
- [`"ordersLimitCustom": {...},`](060-order-distributions.md#özel-limit-emir-dağılımları): Her emir dağılımının birden çok fiyat ve bütçe değerine göre birden çok emir operasyonunu temsil ettiği kullanıcı tanımlı özel limit emir dağılımlarını içerir.

[**Aksiyonlar**](070-actions.md)
- [`"actionsSimple": {...},`](070-actions.md#basit-aksiyonlar): Bu bölüm, kullanıcı tarafından belirtilirse strateji tarafından bir tur sırasında gerçekleştirilebilecek basit önceden tanımlanmış [aksiyonları](140-glossary.md#aksiyon) içerir. Liste önceden tanımlıdır ve kullanıcı tarafından değiştirilemez.
- [`"actionsCompetition": {...},`](070-actions.md#kapışma-aksiyonları): Bu bölüm, kullanıcı tanımlı [kapışma aksiyonlarını](140-glossary.md#kapışma-aksiyonu) içerir; kullanıcıların daha önce tanımlanmış karmaşık emir dağılımlarını kullanmasına ve diğer iş türlerini (bütçeyi artırma/azaltma, kapışma hızını artırma/azaltma, emir dağılımı üzerinde limitler zorlama, vb.) gerçekleştirmesine olanak tanır.

[**Durumlar ve Başlangıç**](080-states-and-start.md)
- `"states": {...},`: [Durumlar](140-glossary.md#durum), bir dizi koşulun kontrol edilebildiği ve belirli bir durumda koşulların geçerliliğine bağlı olarak bir sonraki durumun kontrol edilebileceği veya kullanıcı tarafından bir aksiyon gerçekleştirilebileceği kullanıcı tanımlı yapılardır. Bu, kullanıcıların kapışma aksiyonlarıyla karmaşık durum mekanizmaları (birden fazla dalın bir durumu paylaşabildiği ama hiçbirinin geri dönemediği bir karar çizgesi) tanımlamasına olanak tanır. Bir turdaki her aday varlığa, önce satış yönünde (mümkünse), sonra alış yönünde (mümkünse) durum kontrolleri uygulanır.
- `"stateBeginBuy": "...",`: Tur sırasında bir varlığın durumunu belirlemek için alış yönünde hangi başlangıç durumunun (daha önce kullanıcı tarafından tanımlanan) kullanılacağını belirtir.
- `"stateBeginSell": "...",`: Tur sırasında bir varlığın durumunu belirlemek için satış yönünde hangi başlangıç durumunun (daha önce kullanıcı tarafından tanımlanan) kullanılacağını belirtir.
- `"stateBeginTags": "...",`: Başlangıç durumları tüm varlıklar için kullanılırken, bu yapı manuel olarak [etiketlenmiş](140-glossary.md#etiket) varlıkların (daha önce kullanıcılar tarafından tanımlanmış) başlangıç durumlarını belirtmeye olanak tanır; böylece diğer tüm varlıklardan farklı başlangıç durumu kararlarını çalıştırmak mümkün olur.

[**Özel Skorlama**](090-custom-scoring.md)
- `"scoringCustom": {...},`: Her varlığın varsayılan skorlaması, gerçek bütçe (tutulan miktar ve emirler dahil) ile hedef bütçe arasındaki mesafe kontrol edilerek yapılır; bu da belirli bir turda mevcut kaynakları/bütçeyi dağıtırken bazı varlıkları diğerlerine göre önceliklendirir. Bu davranış, kullanıcıların önceden tanımlanmış metriklere göre grup içinde parçalama/gruplama ve skorlama tanımlayabileceği [özel skorlama](140-glossary.md#özel-skorlama) ile özelleştirilebilir. Bu yapı, bu özelleştirmelerden sorumludur.

[**Hız Sınırlandırmaları**](100-rate-limitations.md)
- `"rateLimitations": {...},`: Varlık başına saniye, dakika, saat, gün ayrıntısında hedef kapışma hızı bu yapıda belirtilebilir. Bu, kullanıcıların istenen davranışa bağlı olarak yüksek hızlı işlemler yapmasına veya kapışmayı yavaşlatmasına olanak tanır. Bkz. [Hız Sınırlandırmaları](140-glossary.md#hız-sınırlandırmaları).

[**Hata Yönetimi**](110-error-handling.md)
- `"errorHandling": {...},`: Strateji veya borsa isteklerinden kaynaklanan hatalar varsayılan olarak stratejinin operasyonlarını duraklatır; bu istenen ya da istenmeyen bir durum olabilir. Bu yapı, kullanıcıların hangi tür hataların hangi koşullarda yönetilebileceğini belirtmesine olanak tanır ve tanımlanmış kurallara bağlı olarak duraklamak mı yoksa gelecekte önceden tanımlanmış bir zamana kapışmayı zamanlamak/ertelemek mi gerektiğini belirlemesine olanak tanır.

[**Konsol Ayarları**](120-console-settings.md)
- `"console": {...},`: Tur sırasında gerçekleşen tüm operasyonlar ve kapışmanın genel görüntüsü (etkinse) konsola raporlanır. Bu yapı, daha iyi hata ayıklama ve analiz yapılabilmesi için kullanıcıların konsol ayarlarını özelleştirmesine olanak tanır. Kullanıcılar varlıkların kapışma evrimini izleyebilir ve ilgili metrikleri, emir dağılımlarını, aksiyonları, durumları vb. kontrol edebilir.

[**Raporlama**](130-reporting.md)
- `"reporting": {...},`: Stratejinin kataloğunda zaten bulunan veya kullanıcılar tarafından tanımlanan metrikler, daha fazla gözlem, grafik ve analiz için platforma periyodik olarak [raporlanabilir](140-glossary.md#raporlama).

---

> **Daha ileriye.** Bu sayfa spot parametre gruplarını listeler. Çoklu vault, marjin, vadeli, fonlama ve zincir üstü/DEX blokları — `vaults`, `accountTypes`, `positions`, `borrowed`, `chainState`, `dexState` ve `actionsTransfer` / `actionsBorrow` / `actionsPosition` / `actionsChain` / `actionsDex` aileleri — [Bölüm II — Spot Ötesi](200-beyond-spot/README.md)'nde ele alınır.

