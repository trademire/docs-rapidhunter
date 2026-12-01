# Fonksiyonel Metrikler
Fonksiyonel metrikler, yerleşik fonksiyonlar ve daha önce tanımlanmış metrikler (yani sabit, basit, platform, türetilmiş) kullanılarak karmaşık denklemler tanımlanmasını sağlar. Örnek bir yapı şu şekildedir:

```jsonc
  "metricsFunctional": { 
    "potentialGainPercentage": "100.0 * (depthSideCurrentAvgPrice5/tradesSideCross.last_price) - 100.0",  // Keyfi olarak "potentialGainPercentage" adında bir fonksiyonel metrik tanımla ve denkleminde daha önce tanımlanmış metrikleri kullan 
    "orderLossValue": "100.0 * (marketSummary.bestPriceSideCurrent /tradesSideCross.last_price) - 100.0", // ...
    "orderLossTarget": "5.0 + (10.0 - 0.1*max(tradesSideCross.last_durationHours, hourMax))",             // ...
    "rushWildLimit": "0.4 * tradesSideCross.last_durationHours"                                           // ...
  },
```

Daha önce belirtildiği gibi, kullanıcı önceden tanımlanmış metrikleri ve matematiksel işlemleri/fonksiyonları kullanabilir. Desteklenen yerleşik fonksiyonların listesi şu şekildedir:

| İsim	    | Argüman Sayısı | Açıklama
|-----------|----------------|--------------------------------
|`sin`			  | 1			| sinüs fonksiyonu
|`cos`			  | 1			| kosinüs fonksiyonu
|`tan`			  | 1			| tanjant fonksiyonu
|`asin`			  | 1			| ark sinüs fonksiyonu
|`acos`			  | 1			| ark kosinüs fonksiyonu
|`atan`			  | 1			| ark tanjant fonksiyonu
|`sinh`			  | 1			| hiperbolik sinüs fonksiyonu
|`cosh`			  | 1			| hiperbolik kosinüs
|`tanh`			  | 1			| hiperbolik tanjant fonksiyonu
|`asinh`			| 1			| hiperbolik ark sinüs fonksiyonu
|`acosh`			| 1			| hiperbolik ark kosinüs fonksiyonu
|`atanh`			| 1			| hiperbolik ark tanjant fonksiyonu
|`log2`			  | 1			| `2` tabanına göre logaritma
|`log10`			| 1			| `10` tabanına göre logaritma
|`log`			  | 1			| `e (2.71828...)` tabanına göre logaritma
|`ln`				  | 1			| `e (2.71828...)` tabanına göre logaritma
|`exp`			  | 1			| `e` sayısının `x`. kuvveti
|`sqrt`			  | 1			| bir değerin karekökü
|`sign`			  | 1			| işaret fonksiyonu: `x<0` ise `-1`, `x>0` ise `1`
|`rint`			  | 1			| en yakın tam sayıya yuvarla
|`abs`			  | 1			| mutlak değer
|`min`			  | çoklu		| tüm argümanların en küçüğü
|`max`			  | çoklu		| tüm argümanların en büyüğü
|`sum`			  | çoklu		| tüm argümanların toplamı
|`avg`			  | çoklu		| tüm argümanların ortalama değeri
