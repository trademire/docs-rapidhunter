# Sabit Metrikler
Sabit metrikler, kullanıcıların profilin başka yerlerinde daha sonra kullanabilecekleri bir parametre kümesi tanımlamasını sağlar; böylece aynı sabit değerin birçok yerde tekrar tekrar yazılması önlenir, hata olasılığı azalır ve profilin okunabilirliği artar.

```jsonc
"metricsConstant": {
  "hourMax": 100,                     // Keyfi olarak "hourMax" adında bir metrik tanımla ve değerini 100.0 yap
  "date1": "2022-09-27T18:00:00.000Z" // ISO 8601 biçiminde bir tarih belirt (https://www.iso.org/iso-8601-date-and-time-format.html). Bu tarih, metrik işlemlerinde kullanılabilmesi için otomatik olarak saniye cinsinden Unix zaman damgasına çevrilir (örnek bir çevrim için bkz. https://www.epochconverter.com)
},
```
