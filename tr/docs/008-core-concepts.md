# Temel Kavramlar

Bu sayfa size Rapid Hunter'ın arkasındaki zihinsel modeli verir. Bir kez okuyun, referans bölümleri hemen anlamlı gelecektir.

## Emir defteri temelleri

Bir kripto borsa, her alım-satım çifti (örneğin `EJD/USDT`) için **emir defteri** kullanarak alıcı ve satıcıları eşleştirir. Emir defterinin iki yığını vardır:

- **Alış emirleri (bids)** — alış teklifleri, en yüksek fiyattan aşağıya sıralı.
- **Satış emirleri (asks)** — satış teklifleri, en düşük fiyattan yukarıya sıralı.

Her yığının en üstündeki, o yöndeki en iyi fiyattır:

- **En iyi alış** (`bestBid`) — birinin şu an ödemeye razı olduğu en yüksek fiyat.
- **En iyi satış** (`bestAsk`) — birinin şu an satmaya razı olduğu en düşük fiyat.

Aralarındaki fark **makas** (spread) olarak adlandırılır:

```
makas = 100 * (bestAsk - bestBid) / bestAsk    (yüzde olarak)
```

Fiyatlar borsanın **tick** boyutuna (o çift için izin verilen en küçük fiyat artışı, örneğin `0.00000001 USDT`) yuvarlanır. İki tick arasındaki bir fiyata emir veremezsiniz; `bestBid + tick` `bestBid`'in bir üstündeki yasal fiyattır.

Aynı fiyatta birden fazla emir bulunabilir. Tek bir fiyattaki emirlerin oluşturduğu kümeye **fiyat grubu** denir (Rapid Hunter, bu grupları saydığı zaman "sıra" olarak adlandırır). Alış emirlerinde 1. sıra en iyi alış, 2. sıra bir tick daha kötü fiyattır vb. Aynısı satış emirleri için de geçerlidir.

```mermaid
graph LR
    subgraph "Satışlar (asks)"
        A3["3. sıra: 1.0003"]
        A2["2. sıra: 1.0002"]
        A1["1. sıra: 1.0001 ← bestAsk"]
    end
    subgraph "Alışlar (bids)"
        B1["1. sıra: 0.9999 ← bestBid"]
        B2["2. sıra: 0.9998"]
        B3["3. sıra: 0.9997"]
    end
    A1 -.-> B1
    classDef spread fill:#fef3c7,stroke:#92400e
    class A1,B1 spread
```

1. sıra satış ile 1. sıra alış arasındaki gölgeli boşluk makastır.

## Yönler: alış, satış, mevcut, karşı

Rapid Hunter emir defterinin iki yönünde bağımsız olarak çalışır. Birçok metrik ve parametre bir **yöne** atıfta bulunur, ancak yönü adlandırmanın iki yolu vardır:

| Dokümanlarda kullanılan ifade | Anlamı |
| --- | --- |
| `useBuySide` / `useSellSide` | Stratejinin o yönde hareket edip etmeyeceğini açar/kapatır. |
| **Mevcut yön (current)** | Belirli bir turda belirli bir varlık için o anda değerlendirilen yön. Bir varlığa turda ilk dokunulduğunda (satılacak bakiye varsa) satış yönüdür; ikinci dokunuşta alış yönüdür. |
| **Karşı yön (cross)** | Mevcut yönün tersi. Mevcut alışsa karşı satıştır. |
| **Alış yönü / Satış yönü** (metrik adlarında) | Hangi yön değerlendiriliyorsa olsun, belirli yöne sabitlenmiştir. |

`depthSideCurrent` ve `depthSideCross` metrik gruplarının `depthSideBuy` ve `depthSideSell` ile birlikte var olmasının nedeni budur: ilk ikisi turun akışını izler; son ikisi sabittir.

## Tur / tarama döngüsü

Rapid Hunter sürekli bir döngü çalıştırır. Her geçiş bir **tur**dur. Bir turda:

```mermaid
flowchart TD
    A[1. İlgili varlıkları seç<br/>forbidden, fixed, dynamic, partitions]
    B[2. Skorla ve sırala]
    C[3. Her varlık için skor sırasında:<br/>önce satış yönü, sonra alış yönü değerlendirilir]
    D[4. Her yön için, bir aksiyona ulaşana<br/>kadar durum makinesini yürüt]
    E[5. Aksiyonu çalıştır<br/>emirleri Vault aracılığıyla aç veya iptal et]
    F[6. Bir sonraki varlığa geç]
    G([Tur biter → bir sonraki tur başlar])
    A --> B --> C --> D --> E --> F --> C
    F -.->|tüm varlıklar bitti| G
    G -.->|döngü| A
```

İki nokta dikkat edilmelidir: her varlık için satış yönü alış yönünden önce değerlendirilir ve varlık listesi her turda yeniden oluşturulur (sabit değildir).

## Profil hattı

Bir profil katmanlıdır. Her katman, üstündeki katmanlardaki her şeye referans verebilir:

```mermaid
graph TD
    A[Varlıklar & Bütçe<br/><i>hangi marketler, ne kadar para</i>]
    B[Metrikler<br/><i>ölçümler</i>]
    C[Limitler<br/><i>fiyat sınırları</i>]
    D[Emir Dağılımları<br/><i>emir kümeleri</i>]
    E[Aksiyonlar<br/><i>basit aksiyonlar + kapışma aksiyonları</i>]
    F[Durumlar<br/><i>koşullu mantık</i>]
    A --> B --> C --> D --> E --> F
    F -.->|geri referans| B
    F -.->|çağırır| E
```

Bunları profilinizde bu sırayla tanımlarsınız. Bir durumun `check` ifadesi herhangi bir metriğe referans verebilir; bir aksiyon herhangi bir limiti veya emir dağılımını kullanabilir; bir limit herhangi bir metriği kullanabilir. Kesik oklar, durumların metriklerden veri çektiğini ve aksiyonları tetiklediğini gösterir.

Sekiz farklı türde metrik vardır; her biri solundakilere bağımlı olabilir:

```
sabit → basit → platform → türetilmiş → fonksiyonel → zamansal → alternatif → final
```

Her tür solundaki her şeyi kullanabilir. Sabitler sadece adlandırdığınız sayılardır; basit metrikler borsadan taze veri çeker; platform metrikleri borsalar arası birleşik değerler gibi platformun zaten tuttuğu değerleri çeker; türetilmiş metrikler basit metrik parametrelerini değiştirir; fonksiyonel metrikler metrikleri matematikle birleştirir; zamansal metrikler diğer metrikleri hareketli bir zaman penceresi üzerinde takip eder; alternatifler eksik değerler için yedek sağlar; final metrikler her şeyi tek bir ifadeye sıkıştırır.

## Durum makineleri

Rapid Hunter'ın karar mantığı, tur başına yön başına varlık başına değerlendirilen bir **durum makinesidir**. Bir durum şu biçime sahiptir:

```jsonc
"wild": {
  "check":     "potentialGainPercentage >= 10.0",
  "onTrue":    "competeWild",      // bu aksiyonu çalıştır
  "onFalse":   "conditional",      // bu duruma atla
  "onUnknown": "misc.pause"        // bu basit aksiyonu yap (örneğin duraklat)
}
```

`check`, `true`, `false` veya bilinmeyen (örneğin bir metrik henüz hazır değilse) döndüren bir ifadedir. Her sonuç ya başka bir duruma ya da bir aksiyona yönlendirilir. Birden fazla sonuç aynı duruma yönlenebilir, ama hiçbir yol üzerindeki bir duruma geri dönemez - bkz. [Bir durumu dallar arasında paylaşmak](080-states-and-start.md#bir-durumu-dallar-arasında-paylaşmak).

```mermaid
flowchart TD
    Start(["Tur başlar<br/>stateBeginBuy / stateBeginSell"])
    Start --> Wild{"wild<br/>potentialGainPercentage >= 10?"}
    Wild -- true --> CW["aksiyon: competeWild"]
    Wild -- false --> Cond{"conditional<br/>potentialGainPercentage >= 1?"}
    Wild -- unknown --> Pause["aksiyon: misc.pause"]
    Cond -- true --> Pause
    Cond -- false --> Rush{"rush<br/>orderLossValue <= ...?"}
    Cond -- unknown --> Pause
    Rush -- any --> Pause
    style CW fill:#86efac
    style Pause fill:#fca5a5
```

Başlangıç durumları alış ve satış için ayrı ayrı `stateBeginBuy` ve `stateBeginSell` ile yapılandırılır. Etiketli varlıklar `stateBeginTags` ile başlangıç durumunu özelleştirebilir.

## Zamansal pencereler ve bin'ler

Bir **zamansal metrik**, bir değeri sadece bir kez okumaz; o değerin zamanla nasıl değiştiğini takip eder. Mekanizma **bin** adı verilen kutucuklara bölünmüş bir **hareketli penceredir**. Bin'ler zaman ekseni boyunca eskiden yeniye yan yana sıralanır; toplu olarak pencereyi oluştururlar:

```mermaid
flowchart LR
    classDef bin fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef oldest fill:#fca5a5,stroke:#dc2626,color:#7f1d1d
    classDef newest fill:#86efac,stroke:#16a34a,color:#14532d
    B1["bin 1<br/>en eski<br/>(−10 dk)"]:::oldest
    B2["bin 2"]:::bin
    B3["bin 3"]:::bin
    B4["bin 4"]:::bin
    B5["bin 5"]:::bin
    B6["bin 6"]:::bin
    B7["bin 7"]:::bin
    B8["bin 8"]:::bin
    B9["bin 9"]:::bin
    B10["bin 10<br/>en yeni<br/>(şimdi)"]:::newest
    B1 --> B2 --> B3 --> B4 --> B5 --> B6 --> B7 --> B8 --> B9 --> B10
```

Yukarıdaki örnekte `binSecs: 60` ve `counts: 10`, her bin'in 60 saniyelik ölçüm tuttuğu 10-bin'lik bir pencereyi tarif eder (toplam 10 dakika). Zaman ilerledikçe en eski bin soldan düşer ve yeni bir bin sağdan girer.

Her bin'in içinde Rapid Hunter, alttaki metriğin her ölçümünü kaydeder. `high`, `low`, `avg`, `std`, `change`, `wlen` gibi hesaplayıcılar tek bir bin, seçili bir bin aralığı veya tüm pencere üzerinde çalışır. Seçiciler (`bin{1}`, `bins{-3,−1}`, `bins{open > close}`) hangi bin'ler üzerinde hesap yapılacağını belirler. Tam hesaplayıcı menüsü için [Zamansal Metrikler referansına](040-metrics/050-temporal-metrics.md) bakın.

## Bütçe kademesi

Bütçe tahsisi katmanlıdır. Strateji `EJD` varlığı için ne kadar portföy değeri kullanacağına karar verirken kademeyi yukarıdan aşağıya yürür ve en spesifik eşleşme kazanır:

```mermaid
flowchart LR
    Default["default<br/><i>tüm varlıklara uygulanır</i>"]
    Volume["byVolumePartitions<br/><i>hacim parçasına göre</i>"]
    Tags["byTags<br/><i>kullanıcı tanımlı etikete göre</i>"]
    Specific["byAssetsSpecific<br/><i>varlık semboline göre</i>"]
    Default --> Volume --> Tags --> Specific
    style Default fill:#e0e7ff
    style Specific fill:#a7f3d0
```

`EJD` `byAssetsSpecific` içinde eşleşirse o kazanır. Yoksa `byTags` kontrol edilir. Yoksa içine düştüğü hacim parçası kontrol edilir. Yoksa `default` kullanılır. Her katman `compete`, `max`, `tolerance` ve `keep` değerlerini bağımsız olarak geçersiz kılabilir.

## Sırada ne var

Zihinsel modele sahip olduğunuza göre:

- Her üst seviye parametre grubunu bir bakışta görmek için **[Genel Bakış](010-overview.md)**'a göz atın.
- Bir terim tanıdık gelmediğinde **[Sözlük](140-glossary.md)**'ü kullanın.
- Referans bölümlerine (020 ile 130 arası) istediğiniz sırada dalın — hepsi bu sayfayı anladığınızı varsayar.
