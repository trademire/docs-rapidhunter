# Portföy Varlığı ve Alış/Satış Aktivasyonu

> Örnekle öğrenmek mi? [Başlangıç Rehberi](012-getting-started.md), bu alanları kullanan tam bir profil üzerinden yürütür.

Bu üst seviye alanlar, Rapid Hunter'a *neyi* alıp satacağı ve her yönde *hareket edip etmeyeceği* hakkındaki temel bilgileri verir. Bunlar, sonraki varlık ve bütçe bölümleriyle birlikte profilin kökünde yer alır.

```jsonc
"portfolioAsset": "USDT",     // Portföy toplamının hangi varlık cinsinden (örneğin "USDT") hesaplanacağını ve taranacak marketlerin kote varlığını belirler ("X/USDT", "Y/USDT", vb.).
"useBuySide": true,           // Açık (`true`) ise ilgili varlıklarda alış yönünde kapışma gerçekleşir, aksi halde (`false`) hiçbir varlıkta kapışma olmaz ve mevcut alış emirleri iptal edilir.
"useSellSide": true,          // Açık (`true`) ise ilgili varlıklarda satış yönünde kapışma gerçekleşir, aksi halde (`false`) hiçbir varlıkta kapışma olmaz ve mevcut satış emirleri iptal edilir.
"fakeMode": true,             // Açık (`true`) ise turlamayı sahte bir biçimde yapar, yani ilgili kripto borsasından gerekli (ve gerçek) bilgileri çeker ama emir göndermez, hesabı değiştirecek başka bir aksiyon da (pozisyonlar, borçlar, transferler, zincir çağrıları, takaslar) göndermez; limit emirlerini borsada veya kasanın emirlerinde değil, stratejinin kendi sanal defterinde tutar. Bir sanal emir, piyasa fiyatına ulaştığında kendi fiyatından, yalnızca stratejinin kendi görünümünde gerçekleşir. Bu özellik açıksa strateji her başlatmadan 24 saat sonra, ya da fakeModeHours sonunda, otomatik durur ve bunu bir uyarıyla söyler.
"fakeModeHours": 24,          // [İsteğe bağlı] Sanal bir çalıştırmanın kendiliğinden durmadan önce ne kadar süreceği, 1 ile 720 arasında tam sayı olarak saat (yazılmazsa 24). Yalnızca sahte mod açıkken kullanılır.
"insistBuySideIfHold": false, // Açık (`true`) ise ve elde bir varlık varsa alış mantığını daima çalıştırır, aksi halde (`false`) yalnızca alış potansiyeli olan seçilmiş varlıklarda alış mantığı çalışır. Normal şartlarda yalnızca alış potansiyeli olan seçilmiş varlıklara girilmesi tavsiye edilir (`false`); ama sürekli alış mantığı çalıştırılması gereken stratejiler için bu seçenek eklenmiştir.
"radarHours": 0,              // Aşağıda tanımlanan zamansal metriklerin hareketli penceredeki ölçümleri yalnızca alım/satımla ilgilendiğimiz varlıklarda yapılır; ancak bazı durumlarda ilgi alanından çıksa bile bir süre ölçüm yapmaya devam edilmesi gerekebilir (tekrar ilgi alanına girdiğinde bu metriklerin ölçümlerini kullanabilmek için). Bu süre radar saatleri olarak parametrelenmiştir; burada saat cinsinden bir tam sayı değer verilebilir.
```

> **`radarHours` hakkında:** Bu parametre yalnızca [zamansal metrikler](040-metrics/050-temporal-metrics.md) tanımlamışsanız ve yalnızca bulunan varlıklar açıkken (`dynamic.enabled: true`) önemlidir, çünkü seçime yalnızca bulunan bir varlık geri dönebilir; sabit bir listede yok sayılır. Hareketli pencerelerin nasıl çalıştığının özeti için bkz. [Temel Kavramlar › Zamansal pencereler ve bin'ler](008-core-concepts.md#zamansal-pencereler-ve-binler). `radarHours` ile `rateLimitations` arasındaki fark için bkz. [SSS](145-faq.md#radarhours-ile-ratelimitations-arasındaki-fark-nedir).
