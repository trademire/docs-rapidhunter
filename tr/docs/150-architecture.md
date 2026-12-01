# Mimari

Bu sayfa, Rapid Hunter'ın yaptığı işi başlık altında *nasıl* yaptığını anlamak isteyenler içindir. Profil yazmak için zorunlu okuma değildir — bunun için [Temel Kavramlar](008-core-concepts.md) yeterlidir — ancak zamanlamayı tahmin etmek, gecikmeyi ayıklamak veya uç durumları muhakeme etmek istiyorsanız model budur.

## Yürütme döngüsü

Rapid Hunter temelde tek bir döngüdür. Her yineleme bir [tur](140-glossary.md#tur)dur. Eksiksiz bir tur:

```mermaid
flowchart TD
    Start([Tur başlar])
    Filter[Varlıkları filtrele<br/><i>forbidden, fixed, dynamic, partitions</i>]
    Score[Skorla ve sırala<br/><i>varsayılan veya özel skorlama</i>]
    Iter{Her varlık için, skor sırasında}
    Sell{Satış yönü?<br/>satılacak bakiye var mı?}
    SellSM[Satış yönü durum makinesini yürüt]
    Buy{Alış yönü?<br/>alım için bütçe var mı?}
    BuySM[Alış yönü durum makinesini yürüt]
    Sleep[Hız sınırlarını uygula<br/><i>bir sonraki turu varlık başına planla</i>]
    End([Tur biter])
    Start --> Filter --> Score --> Iter
    Iter -->|sıradaki varlık| Sell
    Sell -->|evet| SellSM --> Buy
    Sell -->|hayır| Buy
    Buy -->|evet| BuySM
    Buy -->|hayır| Iter
    BuySM --> Iter
    Iter -->|bitti| Sleep --> End --> Start
```

İki özellik önemlidir:

- **Varlıklar bir tur içinde sıralı olarak değerlendirilir**, paralel değil. Skor sırası globaldir; en yüksek skorlu varlığa önce dokunulur.
- **Her varlık için satış yönü alış yönünden önce değerlendirilir.** Bu global bir geçiş değildir (önce *tüm* satış yönlerini, sonra *tüm* alış yönlerini yapmıyoruz). Varlık başına iç içe geçmiştir.

## Metrik hesaplama yaşam döngüsü

Metrikler varsayılan olarak tembel hesaplanır. Durum makinesi `marketSummary.bestBid`'i yalnızca ona referans veren bir ifadeye ulaşıldığında ister. Aynı metrik aynı varlığın aynı taramasında üç farklı `check` ifadesinde referans alındıysa, bir kez çekilir ve o tarama için önbelleğe alınır.

Üç yaşam döngüsü aşaması:

1. **Tur başlangıcı.** Bir varlık için tarama başlar. Bu tarama için metrik önbelleği boştur.
2. **İlk referans.** Durum makinesi metriğe ihtiyacı olan bir `check` değerlendirdiğinde Rapid Hunter onu hesaplar. [Basit metrikler](140-glossary.md#basit-metrik) için bu, Vault aracılığıyla borsaya bir ağ çağrısı anlamına gelebilir (emir defteri derinliği, son alım-satımlar vb.). Değer taramanın metrik önbelleğinde saklanır.
3. **Sonraki referanslar.** Okumalar önbelleğe çarpar. Başka iş yoktur.

[Türetilmiş](140-glossary.md#türetilmiş-metrik), [fonksiyonel](140-glossary.md#fonksiyonel-metrik) ve [final](140-glossary.md#final-metrik) metrikler, bağımlılıklarındaki önbelleğe alınmış değerlerden oluşur. [Alternatif metrikler](140-glossary.md#alternatif-metrik) yalnızca birincil değer eksikse yedek zincirine danışır.

[Zamansal metrikler](140-glossary.md#zamansal-metrik) farklıdır — *turlar arası* duruma sahiptirler. Hareketli pencereleri, durum makinesi değerlendirmesinden bağımsız olarak bir arka plan ölçüm döngüsü tarafından sürekli olarak korunur. Bir durum bir zamansal değere referans verdiğinde, mevcut pencereden okur; okuma esasen ücretsizdir.

## Emir yönetimi

Bir durum makinesi bir kapışma aksiyonuna yönlendirildiğinde emir yönetim katmanı devreye girer. Aksiyonun var olmasını *istediği* emir kümesini (**hedef grid**) hesaplar, borsada hâlihazırda var olanla (**canlı grid**) karşılaştırır ve bunları eşleştirmek için aç/iptal istekleri yayınlar.

```mermaid
flowchart LR
    Action[Kapışma aksiyonu<br/>bir varlık/yön için tetiklenir]
    Compute[Hedef grid'i hesapla<br/><i>emir dağılımları × limitler</i>]
    Fetch[Canlı grid anlık görüntüsü<br/><i>borsadaki mevcut emirlerimiz</i>]
    Diff[Hedef ile canlı arasındaki farkı al<br/><i>orderStepPercentage'a uyarak</i>]
    Issue[Yalnızca gerekli olan<br/>aç/iptal isteklerini yayınla]
    Done([Bitti])
    Action --> Compute
    Compute --> Diff
    Fetch --> Diff
    Diff --> Issue --> Done
```

`orderStepPercentage`, farkın toleransıdır. Mevcut bir emrin hedef fiyatı `orderStepPercentage`'den daha az farklıysa, iptal edilip yeniden yayınlanmak yerine canlı emir olduğu gibi tutulur. Bu, hızlı hareket eden bir piyasada istek hacmini önemli ölçüde azaltır.

`orderCountPerPrice` hedef grid'i daha da sıkıştırır: bir emir dağılımı aynı borsa-yuvarlamalı fiyatta üç emir yerleştirecekse, farktan önce bir daha büyük emirde birleştirilirler.

## Hız sınırları ve zamanlama

`rateLimitations` **varlık başına** uygulanır; `sec`/`min`/`hour`/`day`'in en katı olanı kazanır. Bir varlık tarandıktan sonra Rapid Hunter zaman damgasını kaydeder ve tekrar taranmasına izin verilen en erken anı hesaplar. Bir tur o andan önce gelirse, varlık sessizce atlanır.

Bağımsız olarak her borsa kendi istek sınırlarını uygular (saniye başına, dakika başına, IP başına, API anahtarı başına). Vault bunları Rapid Hunter adına uygular — yani etkili kapışma hızı her zaman (profil `rateLimitations`'ı, Vault tarafından uygulanan borsa istek sınırları, yerel işleme verimi) ifadesinin minimumudur.

Yüksek frekanslı profiller için bu, çoğu turun varlık listenizin yalnızca bir alt kümesine dokunduğu anlamına gelir. Tasarım gereğidir — döngü olabildiğince hızlı çalışır; hız sınırları bireysel varlıkların borsa istek kotalarını doyurmasını önler.

`errorHandling.skipAndScheduleSecs` aynı şekilde çalışır: bir hata yakalandığında, hatalı varlık tekrar taranmadan önce bir soğuma penceresine konur ve döngü diğer varlıklarla devam eder.

## Özel skorlama

[Özel skorlama](090-custom-scoring.md) etkinleştirildiğinde, her turun başındaki varlık sıralaması bir önceki turda toplanan metrik değerleri kullanılarak yeniden hesaplanır. İlk tur bu nedenle bir istisnadır: henüz önceki metrik değerleri yoktur, bu yüzden strateji aksiyon almaz ve yalnızca ölçer.

Özel skorlama profilini çalıştıran taze bir sürecin görünür bir şey yapmadan önce bir tur "boş" görünmesinin nedeni budur.

## Zamanlamayı bir araya getirmek

Bir turun toplam duvar saati maliyeti yaklaşık olarak şudur:

```
filtre_süresi + skor_süresi
+ taranan varlıklar için toplam:
    (satış yönü tarama süresi + alış yönü tarama süresi)
+ tur sonrası muhasebe
```

Hâkim terim varlık başına tarama süresidir; o da durum makinesinin dokunduğu önbelleğe alınmamış herhangi bir [basit metrik](140-glossary.md#basit-metrik) için Vault üzerinden ağ gidiş-dönüşleri tarafından domine edilir. Turları hızlandırmak için sahip olduğunuz en büyük kaldıraç, stratejinin gerçekten ihtiyaç duymadığı metrikleri istememektir — `metricsSimple` içinde `true` olarak ayarlanmış her giriş potansiyel bir istektir.

Bir turun neden yavaş olduğunu merak ederseniz, konsolu `level: "detailed"` ile kontrol edin ve hangi metrik okumalarının hangi varlık taramalarına karşılık geldiğini izleyin. Pahalı olanlar — derinlik, alım-satım geçmişi — genellikle şüphelilerdir.
