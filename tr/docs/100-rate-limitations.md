# Hız Sınırlandırmaları

Hız sınırları varlık başına bir *hız regülatörüdür*. Stratejinin belirli bir varlıkta saniye, dakika, saat ve gün başına kaç kez kapışabileceğini sınırlarlar. Dört değerden en katısı kazanır.

**Bloğu dışarıda bıraksanız bile bir sınır geçerlidir**: varlık başına dakikada altmış kapışma; saniye, saat ve gün pencereleri sınırsız. Bu, ayarlanmış bir rakam değil, kontrolden çıkmış bir profile karşı bir frendir; dolayısıyla varlık başına saniyede birden hızlı davranması gereken bir stratejinin bunu belirtmesi gerekir. Bloğu tanımlamak dört pencerenin tamamını yazdığınızla değiştirir.

Herhangi bir hız sınırlandırması olmadan, yerel işlemenin sınırlayıcı faktör olmaması koşuluyla strateji, borsa istek limitlerinin izin verdiği maksimum hızda operasyonlar gerçekleştirir. Ancak kullanıcılar, özellikle çok fazla değişikliğin kasıtlı olarak gerekli olmadığı strateji yapılandırmaları için varlık başına kapışma hızını özelleştirmenin yararlı olduğunu görebilir. Etkinleştirildiğinde strateji, varlık başına aşağıda verilen hız sınırlandırmalarını elde etmeyi amaçlar. Çok hızlı turlar durumunda, bu varlıklar hedef hızlara ulaşmak için sonraki turlara zamanlanır.

```jsonc
"rateLimitations": {  // Hız sınırlandırmaları ana yapısı
    "sec": 0.01,    // Hedef varlıkta saniyede 0.01 kez kapışmaya çalış, VE
    "min": 6,       // Hedef varlıkta dakikada 6 kez kapışmaya çalış, VE
    "hour": "+",    // Hedef varlıkta saatte sınırsız kez kapışmaya çalış, VE
    "day": "+"      // Hedef varlıkta günde sınırsız kez kapışmaya çalış.
  }
},
```

Aynı regülatör varlık dışı kapsamları da frenler. Bir kontrat, holding, adres, havuz, alım-satım çifti ya da hesap türü girdisi kendi başına taranan bir şeydir; dolayısıyla yukarıdaki sınırlar her birinin ne sıklıkla yürüneceğini aralıklandırır — takas gibi olay biçimli bir aksiyonu bir tempoya dönüştüren de budur.

Aynı tempo, yapacak hiçbir şeyi olmayan bir turu da aralıklandırır. Hiçbir varlıkta kapışılmadığında - boş bir kasa ya da atlanan tüm varlıklar - bir sonraki tur hemen başlamak yerine bu sınırlarda tek bir kapışmanın sürdüğü kadar bekler. Sahte mod (`fakeMode`) da aynı tempoyu izler.

> [`radarHours`](020-portfolio-and-activation.md) ile aynı değildir. `rateLimitations` kapışma *hızını* sınırlar; `radarHours` ise bir varlık kapışılmayı bıraktıktan sonra zamansal metrik *ölçümlerinin* ne kadar süre devam etmesi gerektiğini kontrol eder. Bkz. [SSS](145-faq.md#radarhours-ile-ratelimitations-arasındaki-fark-nedir).
