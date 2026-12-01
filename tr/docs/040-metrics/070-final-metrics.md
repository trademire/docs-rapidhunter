# Final Metrikler
Final metrikler, daha önce tanımlanmış sabit, basit, platform, türetilmiş, fonksiyonel, zamansal ve alternatif metrikleri tek bir denklemde birleştirerek yeni bir metrik oluşturmayı sağlar. Örnek bir yapı şu şekildedir:

```jsonc
  "metricsFinal": { 
    "indicator1": "min(lastPrice10Mins.mx, lastPriceApprox)",  // Keyfi olarak "indicator1" adında bir final metrik tanımla ve denkleminde daha önce tanımlanmış iki metriği kullanarak bu ikisinin en küçüğünü al
  },
```

