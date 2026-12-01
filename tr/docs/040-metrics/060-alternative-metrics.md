# Alternatif Metrikler
Alternatif metrikler, hedef bir metriğin değeri mevcut olmadığında ya da tanımsız olduğunda, o metriğe alternatif değerler/metrikler atanmasını sağlar. Böylece asıl değer yokken bile stratejinin sorunsuz çalışması sağlanır; hedef metriğin değeri oluştuğunda ise yeniden o kullanılır.

```jsonc
"metricsAlternative": {
  "lastPriceApprox": {                // Keyfi olarak "lastPriceApprox" adında bir alternatif metrik tanımla
    "use": "marketSummary.lastPrice", // Ana metrik olarak "marketSummary.lastPrice" kullan
    "options": [                      // Ana metriğin değeri yokken kullanılacak seçenekler
      "marketSummary.bestBid",       // Alternatif olarak "marketSummary.bestBid" kullanılabilir
      "marketSummary.bestAsk"        // Alternatif olarak "marketSummary.bestAsk" kullanılabilir
    ],
    "type": "first",                  // "options" içindeki metriklerden sıraya göre değeri bulunan ilkini seç. Şu aşamada yalnızca "first" türü vardır.
    "freshnessSecs": "+"              // Alternatif değer etkinken (yani ana metriğin değeri yokken) bu değer kaç saniyede bir tazelensin? Tazelenmemesi için "+" kullanın.
  }
},
```

