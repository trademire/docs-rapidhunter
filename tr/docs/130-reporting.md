# Raporlama

Raporlama, metrik değerlerini Rapid Hunter'dan platforma gönderir; orada grafiklenebilir, uyarı için kullanılabilir veya alt analizlerde işlenebilir. Bir metrik yalnızca tur sırasında gerçekten hesaplandıysa raporlanabilir; burada hiçbir şey, stratejinin zaten yapmadığı ek ölçüm işini zorlamaz (eğer eager moda katılmazsanız).

Metriklerin platforma periyodik raporlanması aşağıdaki yapı ile tanımlanabilir. Bir metriğin raporlanabilmesi için, daha önce tanımlanmış strateji mantığına göre mevcut/ölçülü/hesaplanmış olması gerekir; aksi halde raporlama yapılmaz.

```jsonc
"reporting": {
  "enabled": true,    // Metrik raporlamayı etkinleştir (true) veya devre dışı bırak (false)
  "mode": "lazy",     // "lazy" veya "eager" raporlama modu. Lazy modda metrikler durum ağacı hesaplamaları sırasında daha önce hesaplanmışsa raporlanır; eager modda ise raporlama, kapışan/seçilen varlıklarda veya radar saatleri kapsamındaki seçilmemiş varlıklarda metrikleri açıkça hesaplar.
  "onlySpecificAssets": true, // Yalnızca aşağıda metrikleri tanımlanan belirli varlıkların değerlerini raporla (true), aksi halde (false) verilen çalışma moduna göre tüm uygun varlıkları raporla + her zaman belirli varlıkların raporlamasını zorla
  "metrics": {        // Tüm raporlanabilir metriklerin "name": true/false formatında haritası; false raporlama olmadığı anlamına gelir
    "marketSummary.lastPrice": false, // Basit metrik "marketSummary.lastPrice" raporlaması tanımlı ama raporlama yok
    "rushWildLimit": true,  // Fonksiyonel metriklerden "rushWildLimit" raporla, varlıkta ölçüm olduğunda
    "lastPrice10Mins.x1": true  // Zamansal metriklerden "lastPrice10Mins.x1" raporla, varlıkta ölçüm olduğunda
  },
  "specificAssets": { // Platforma açıkça hesaplayıp raporlamak istediğimiz varlıklar haritası
    "BTC": true,    // "BTC" varlığı için yukarıda tanımlanan metriklerin raporlamasını etkinleştir
    "ETH": false    // "ETH" için metrik raporlamayı tanımla ama etkinleştirme (false)
  }
}
```

Tanımlanmış bir `reporting` bloğunda `metrics` haritası yazılmayabilir; o zaman hiçbir şey raporlanmaz, ki boş bir harita da bunu söylüyordu.

**Lazy vs eager.** `lazy` modda (varsayılan), yalnızca durum makinesinin tur sırasında gerçekten değerlendirdiği metrikler raporlanır — sıfır ek maliyet. `eager` modda, listelenen metrikler durum makinesi onları hiç okumamış olsa bile yeniden hesaplanır. Grafiklemek için sürekli zaman serileri istiyorsanız eager kullanın; yalnızca stratejinin gerçekten aldığı kararları önemsiyorsanız lazy kullanın.
