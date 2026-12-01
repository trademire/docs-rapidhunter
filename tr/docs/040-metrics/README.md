# Metrikler

> Örnekle öğrenmek mi? [Başlangıç Rehberi](../012-getting-started.md), sabit metrik ve basit metrik tanımlayan tam bir profil üzerinden yürütür.

Bu bölüm, profilde kullanılan metrik sistemini açıklar. Metrikler stratejinin gözleri ve kulaklarıdır — her karar bir metrik değerinden başlar. Sekiz tür vardır; **bağımlılık hiyerarşisinde** düzenlenmiştir: her tür solundakileri girdi olarak kullanabilir.

```
sabit → basit → platform → türetilmiş → fonksiyonel → zamansal → alternatif → final
```

- **[Sabit Metrikler](010-constant-metrics.md)** — bir kez isimlendirip her yerde tekrar kullandığınız sabit sayılar (ve ISO tarihleri).
- **[Basit Metrikler](020-simple-metrics.md)** — Rapid Hunter'ın nasıl çekeceğini bildiği önceden tanımlı veri kaynakları: emir defteri alanları, bakiyeleriniz, son alım-satımlar, duvar saati. Yeni basit metrik eklemezsiniz, ancak hangilerinin hesaplanacağını açıp kapatırsınız.
- **[Platform Metrikleri](025-platform-metrics.md)** — yerel olarak hesaplanmak yerine TradeMire platformundan çekilen değerler: borsalar arası birleşik değerler, derlenmiş varlık verisi, makro seriler. Adı siz seçersiniz ve platform yolunu bir kez yazarsınız.
- **[Türetilmiş Metrikler](030-derived-metrics.md)** — parametreleri değiştirilmiş basit metrikler (sıra aralıkları, hedef varlık/market, vb.).
- **[Fonksiyonel Metrikler](040-functional-metrics.md)** — daha önceki metrikler üzerinde aritmetik ve yerleşik fonksiyonlar. `100 * (a / b) - 100` tarzında ifadeler yazabileceğiniz ilk yerdir.
- **[Zamansal Metrikler](050-temporal-metrics.md)** — yukarıdakilerden herhangi biri üzerinde hareketli pencere toplamaları (`change`, `high`, `std`, vb.). Turlar arası durum tutan tek türdür.
- **[Alternatif Metrikler](060-alternative-metrics.md)** — birincil metriğin ölçüm anında değeri olmadığında devreye giren yedek zincirler.
- **[Final Metrikler](070-final-metrics.md)** — yukarıda tanımlanan *her şeye* referans verebilen, yığının tepesindeki birleşim.

Platform metrikleri hiçbir yerel ölçümün ulaşamadığı alanları da kapsar: platformun kendi fiyat geçmişi üzerinde hesaplanmış alışılmış **teknik göstergeler**, bir varlık sepetinden oluşturulan **makro endeksler** ve **[havuz direktifleri](025-platform-metrics.md#havuz-direktifleri)** — havuzunuzun merkezî olarak ayarladığı kill switch'ler, kaydırıcılar ve varlık başına tablolar; böylece çalışan bir strateji yeniden yayına alınmadan yönlendirilebilir. Üçü de diğer her platform değeriyle aynı şekilde okunur.

Yanlarında üretilmiş tek bir referans durur: **[Platform Metrikleri Referansı](026-platform-metrics-reference.md)** — `metricsPlatform` içinde adlandırabileceğiniz her platform kategorisinin, alan grubunun ve alanının güncel listesi.

## Bir metriği adlandırmak

Getirdiği okumanın adını taşıyan basit metrikler dışında her türde adı siz seçersiniz. Adın kendisi için birkaç kural geçerlidir:

- **Yalnızca harf, rakam ve alt çizgi.** Başka hiçbir karakter kabul edilmez, çünkü bir ifadede tire çıkarma olarak okunur. Varlık adları daha esnektir ve tire ya da nokta da içerebilir; bkz. [Varlık adları](../030-assets-and-budget.md#varlık-adları).
- **`_X` ayrılmıştır.** İfadeler dahili olarak `_X0`, `_X1` biçimindeki adlara yeniden yazılır; bu yüzden herhangi bir yerinde `_X` geçen bir ad reddedilir.
- **Yerleşik ifade adları ayrılmıştır.** İfade ayrıştırıcısının kendi tanıdığı matematik fonksiyon ve sabitleri — `min`, `max`, `avg`, `sum`, `abs`, `log`, `exp`, `sqrt`, `sign`, trigonometrik aile, `_pi`, `_e` — ve her [zamansal çıkarıcı](050-temporal-metrics.md) adı metrik adı olarak kullanılamaz.
- **Örtüşen adlar sorun değil.** `dip` ile `dipThreshold` birlikte var olabilir. Bir ifade yalnızca tam adları bağlar; dolayısıyla hiçbiri diğerinin içinde bulunmaz, `marketSummary.lastPrice` gibi bir yerleşiğin içinde de bulunmaz.
- **Tanım sırası önemlidir.** Bir ifade yalnızca kendisinden *önce* tanımlanmış metrikleri adlandırabilir; blokların yukarıdaki listedeki sırası ve blok içindeki girdilerin sırası geçerlidir. Bir metrik kendisini adlandıramaz; bu, özyinelemeye bırakılmak yerine yüklemede reddedilir.

Metriklerin limitlere, aksiyonlara ve durumlara nasıl aktığının zihinsel modeli için bkz. [Temel Kavramlar › Profil hattı](../008-core-concepts.md#profil-hattı).
