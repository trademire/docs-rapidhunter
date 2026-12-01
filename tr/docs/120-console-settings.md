# Konsol Ayarları

Bu blok, Rapid Hunter çalışırken ne kadar konuşkan olduğunu kontrol eder. İki ana düğme `level` (genel ayrıntı düzeyi) ve `columnsSimple` içindeki sütun başına anahtarlardır (her varlık satırında ne görünür). Hata ayıklama için belirli metrik değerlerini göstermek üzere özel sütunlar da eklenebilir.

Tur sırasında gerçekleşen tüm operasyonlar ve kapışmanın genel görüntüsü (etkinse) konsola raporlanır. Aşağıdaki yapı, daha iyi hata ayıklama ve analiz yapılabilmesi için kullanıcıların konsol ayarlarını özelleştirmesine olanak tanır. Kullanıcılar varlıkların kapışma evrimini izleyebilir ve ilgili metrikleri, emir dağılımlarını, aksiyonları, durumları vb. kontrol edebilir.

```jsonc
"console": {                // Konsol ayarları için ana yapı
  "level": "competing",     // Tüm varlıklar için ayrıntı düzeyi; yalnızca şu anda kapışan varlıkların ayrıntılarını gösterir. Diğer seçenekler: 1) hiçbir şey göstermemek için "none" 2) tüm varlıkların yalnızca basit bilgisi için "basic", 3) emir değişikliği oluştuğunda ayrıntılı bilgi için "orderChange", 4) emir değişikliğinden bağımsız olarak kapışma gerçekleştiğinde "competing", 5) hata ayıklama amacıyla tüm ayrıntılar için "detailed". Genel olarak konsol mesajlarında netlik açısından düzeyi minimumda tutmak iyidir.
  "levelByAssets": {        // Belirli varlıklar için ayrıntı düzeyi
    "XRP": "detailed"       // "XRP" varlığının operasyonlarını daima ayrıntılı göster
  },
  "measurementVisibility": "none", // Zamansal metriklerin hesaplanması için kullanılan ölçümlerin ayrıntılarını (bin'ler ve pencereler açısından) gösterme ("none"). Basit bilgi için "basic" kullanın. Çok ayrıntılı bilgi için "detailed". Bu, hata ayıklama ve ölçümleri izleme için yararlıdır.
  "measurementMetricGroup": "all",  // Ölçümler gösterildiği takdirde, "all" ilgili metrik gruplarını göster. Aksi halde, ölçümlerin belirli gösterimi için ["lastPrice10Mins", "group2", "group3"] gibi bir dizi formatı kullanabilirsiniz
  "columnsSimple": {        // Kapışma sırasında gösterilen konsol tablosunun basit sütunları; bu sütunlar gösterilebilir (true) veya gizlenebilir (false)
    "market": true,         // market
    "type": true,           // Varlık kapışma türü (ve varsa etiket adı)
    "score": true,          // Skor
    "buyStatus": true,      // Son alış durumu ve aksiyonu (varsa)
    "sellStatus": true,     // Son satış durumu ve aksiyonu (varsa)
    "buyBudget": false,     // Mevcut ve hedef alış bütçesi
    "sellBudget": false,    // Mevcut ve hedef satış bütçesi
    "keepBudget": false,    // Mevcut ve hedef tutma bütçesi
    "dustBudget": false,    // Toz bütçe
    "sumBudget": true,      // Toplam bütçe
    "partition": false,     // Parçalama bilgisi (fiyat, hacim, makas)
    "listing": false,       // Listelendiğinden bu yana geçen gün sayısı
    "duration": true,       // Hedef varlık için kapışma süresi
    "requests": false,      // Yapılan borsa istek sayısı
    "rate": false,          // Kapışma hızı
    "age": false            // Kapışmanın yaşı (örneğin 2 saniye önce)
  },
  "columnsCustom": {                      // Basit sütunlara ek olarak, kullanıcılar hata ayıklama ve analiz amacıyla metriklere ve limitlere dayanan özel sütunlar da gösterebilir
    "testKolonu": {                       // Keyfi olarak "testKolonu" adında bir özel sütun oluştur
      "enabled": true,                    // Bu sütunun gösterilmesini etkinleştir (true); aksi halde (false) gizli
      "use": "marketSummary.bestBid",     // "marketSummary.bestBid" metrik değerini göster
      "lazy": true,                       // Tembel mod; açıkça hesaplama yapmaz (veya istek göndermez) ancak bu tür bir metrik kapışma sırasında daha önce hesaplanmışsa değeri gösterir. Tembel değilse, gerekli hesaplamalar/istekler tetiklenebilir.
      "precision": 8,                     // Ondalık noktasından sonra hassasiyet
      "rounding": false,                  // Yuvarlamayı etkinleştir (true) veya devre dışı bırak (false)
      "beautify": false                   // Güzelleştir (true) veya olduğu gibi bırak (false). Büyük sayıları göstermek için yararlı olabilir
    }
  }
}
```

Özel bir kolonda yalnızca `use` zorunludur — kolonun neyi gösterdiğini o adlandırır. Gerisini yazmazsanız kolon görünür, her şeyle birlikte hesaplanır, otomatik hassasiyetle, yuvarlanmış ve düz sayı olarak gösterilir.

Hata ayıklarken `level: "detailed"` ayarlayın, ardından üretim için `"competing"` veya `"basic"`'e geri dönün. SSS'de [her seviyenin ne gösterdiğine dair ipuçları](145-faq.md#hataları-nerede-görüyorum) vardır.
