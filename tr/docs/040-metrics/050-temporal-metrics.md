# Zamansal Metrikler
Basit, platform, türetilmiş ve fonksiyonel metriklerin zamana göre belli bir kayan pencerede takibini yapıp, bu kayan pencere içindeki kutucuk/mumlar arası farklı kombinasyonları kullanarak piyasadaki göstergeleri tanımlamak, zamansal metrikler vasıtası ile mümkündür. Örnek bir yapı şu şekilde tanımlanmıştır:

```jsonc
"metricsTemporal": {
  "lastPrice10Mins": {                  // Keyfi olarak "lastPrice10Mins" isminde zamansal metrik grubu tanımla
    "use": "marketSummary.lastPrice",   // Ölçüm yapacağımız referans metrik olarak "marketSummary.lastPrice" kullan
    "binSecs": 60,                      // Kayan penceredeki her bir mumun/kutucuğun saniye cinsinden uzunluğu 60 olsun
    "counts": 10,                       // Kayan penceredeki toplam mum sayısı 10 olsun (hâliyle 60 * 10 = 600 saniyelik yani 10dk lik bir kayan pencere)
    "minimumBins": 1,                   // En az 1 tane mumun/kutucuğun oluşması gerektiğini belirtir (aksi hâlde bu metrik "NaN" yani bilinmeyen/tanımsız bir değer döndürür) 
    "calculate": {                      // Yapılacak hesaplamaların tanımlamaları bu yapı içindedir
        "change": "change",                     // Keyfi olarak "lastPrice10Mins.change" isminde zamansal metrik tanımla, ve penceredeki değişimi yüzdelik olarak gözlemle
        "mx": "high / 2.0",                     // Keyfi olarak "lastPrice10Mins.mx" isminde zamansal metrik tanımla, ve penceredeki en yüksek değeri alıp 2 ye böl.
        "x1": "bin{1}.last + bin{2}.last",      // Keyfi olarak "lastPrice10Mins.x1" isminde zamansal metrik tanımla, ve en eskiden başlayarak 1. mum ile 2. mumun son değerlerini topla 
        "x2": "bins{1,10}.high",                // Keyfi olarak "lastPrice10Mins.x2" isminde zamansal metrik tanımla, ve 1 mumdan 10. muma kadar (dahil) en yüksek değeri ver
        "x3": "bins{1,2,10}.close",             // Keyfi olarak "lastPrice10Mins.x3" isminde zamansal metrik tanımla, ve 1 mumdan 10. muma kadar (dahil) ikişer adım ilerleyerek kapanış değerini bul (hâliyle 10. mumun kapanış değeri)
        "b2": "bins{open > close, 1}.avg",      // Keyfi olarak "lastPrice10Mins.b2" isminde zamansal metrik tanımla, ve mumlardan açılış değeri kapanış değerinden büyük olanlardan (eskiye doğru 1 mum gitmek kaydıyla) ortalama değeri bul
        "b3": "bins{open > close, 10}.avg"      // Keyfi olarak "lastPrice10Mins.b3" isminde zamansal metrik tanımla, ve mumlardan açılış değeri kapanış değerinden büyük olanlardan (eskiye doğru 10 mum gitmek kaydıyla) ortalama değeri bul
    }
  },
  "changeEvolution": {                // Keyfi olarak "changeEvolution" isminde zamansal metrik grubu tanımla
    "use": "lastPrice10Mins.change",  // Ölçüm yapacağımız referans metrik olarak bu sefer daha önce tanımlanmış başka bir zamansalın yani ""lastPrice10Mins.change"" kaydını/kutucuklarını tut
    "binSecs": 60,                    // Kayan penceredeki her bir mumun/kutucuğun saniye cinsinden uzunluğu 60 olsun
    "counts": 10,                      // Kayan penceredeki toplam mum sayısı 10 olsun (hâliyle 60 * 10 = 600 saniyelik yani 10dk lik bir kayan pencere)
    "minimumBins": 1,                   // En az 1 tane mumun/kutucuğun oluşması gerektiğini belirtir (aksi hâlde bu metrik "NaN" yani bilinmeyen/tanımsız bir değer döndürür) 
    "calculate": {                    // Yapılacak hesaplamaların tanımlamaları bu yapı içindedir
      "high1": "high + marketSummary.askPrice", //  Keyfi olarak "changeEvolution.high1" isminde zamansal tanımla, kutucuklar arasından en yüksek değer (yani "high") ile "marketSummary.askPrice" metriğinin değerini topla 
      "low1": "bin{-1}.low + marketSummary.bidPrice", // Keyfi olarak "changeEvolution.low1" isminde zamansal tanımla, en yeni birinci kutunun en düşük değeri (yani "bin{-1}.low") ile "marketSummary.bidPrice" metriğin değerini topla
      "hlAvg": "(changeEvolution.high1 + changeEvolution.low1) / 2", // Keyfi olarak "changeEvolution.hlAvg" isminde zamansal tanımla, daha önceden tanımlanmış "changeEvolution.high1" ile "changeEvolution.low1" değerlerini toplayıp ikiye böl
      "sum1": "bins{changeEvolution.hlAvg > 0}.last_sum" // Keyfi olarak "changeEvolution.sum1" isminde zamansal tanımla, ve "changeEvolution.hlAvg > 0" koşulunu sağlayan tüm kutucukları seçip bunların son değerlerini toplamını hesapla 
    }
  }
},
```

Yukarıda örneği verilen örneklerde `10` adet kayan pencereli mumdan oluşur, her bir mumun süresi de `60` saniyedir. Yukarıdaki `"calculate"` yapısı içinde oluşturulan zamansal metriklerin tanımlamalarında çok farklı varsayımlar yapılıp karmaşık göstergeler oluşturulabilir. Genel olarak:
- Fonksiyonel metriklerde olduğu gibi herhangi bir aritmetik işlem ve dahili fonksiyonlar (örneğin `log2`, `max`) kullanılabilir
- Daha önceden tanımlanmış sabit, basit, platform, türetilmiş, fonksiyonel ve zamansal metrikler kullanılabilir.
- **Hesaplayıcılar**: Tüm pencereyi kapsayan, örneğin `high`, `last`, `open`, vs. ya da seçiciler ile belli bir kutucuğu hedefleyen hesaplayıcılar kullanılabilir. Tüm hesaplayıcılar ve çeşitleri için aşağıdaki bölümlere bakınız.
- **Seçiciler**: Tüm penceredeki mumlar, belli bir mum, belli bir mum aralığı, ya da filtrelenmiş mum aralığında hesaplayıcılar uygulanabilir. Tek bir mum seçimi için `bin{...}`, çoklu mum seçimi için `bins{...}` notasyonu kullanılır ve `.` işaretinden sonra da hesaplayıcı uygulanır, örneğin `bin{1}.open` ile en eski mumun açılış fiyatını elde ederiz. Herhangi bir seçici olmadan bir hesaplayıcı kullanıldığında tüm penceredeki kutucuklar/mumlar dikkate alınır.
- İkinci dereceden zamansal metrikler tanımlanabilir, yani daha önceden tanımlanmış zamansal bir metriğin son değerini alıp tekrar başka bir zamansal oluşturulabiliriz (örneğin yukarıdaki `changeEvolution` grubundaki zamansal metrikler), bu sayede mum/kutucuklar oluşturulur ve daha da kompleks göstergeler oluşturulabilir.

## Seçiciler
Tek mum seçici: `bin{MUM_NUMARASI}` ya da `bin{-MUM_NUMARASI}`
  - Örneğin `bin{2}.open` ile en eski 2. mumu seçip hesaplayıcımız `open` ile açılış fiyatını almış oluruz. Benzer şekilde `bin{-2}.open` dediğimizde bu sefer en yeni 2. mumu seçip onun açılış değerini hesaplamış oluruz. En eski mumun 1 numaralı, en yeni mumun da 10 numaralı mum olduğu bir pencere varsayalım. Burada veya aşağıdaki yerlerde pozitif notasyon olan `MUM_NUMARASI` ile  eski mum notasyonu, negatif notasyon yani `-MUM_NUMARASI` ise en yeni mum olacak şekilde seçim yapabilmekteyiz. Örneğin `bin{2}` ile en eski 2. mumu (yani 2 numaralı mumu), ve `bin{-2}` ile en yeni 2. mumu (yani 9 numaralı) seçmiş oluyoruz.

Basit çoklu mum seçici: `bins{BASLANGIC}` ya da `bins{-BASLANGIC}`
  - Örneğin `bins{4}.high` ile en eski 4. mumdan en yeniye doğru tüm mumları seçip (yani 6 tane mum, eğer 10 mumlu pencere ise) hesaplayıcımız `high` ile bunlardan en yükseğe sahip olan değeri almış oluruz. Benzer şekilde `bins{-4}.high` dediğimiz takdirde en yeni 4. mumdan en yeniye doğru tüm mumları seçip (yani 4 tane mum, eğer 10 mumlu pencere ise) hesaplayıcımız `high` ile bunlardan en yükseğe sahip olan değeri almış oluruz.

Aralıklı çoklu mum seçici: `bins{BASLANGIC,BITIS}` ya da `bins{-BASLANGIC,-BITIS}`
  - Örneğin `bins{5,10}.avg` ile 5-10 arası dahil mumları seçip, hesaplayıcımız `avg` ile bunların ortalama değerini bulmuş oluruz. Benzer şekilde negatif mum numaraları da seçilebilir, üst bölümlerde açıklandığı gibi.

Aralık ve adımlı çoklu mum seçici: `bins{BASLANGIC,ADIM,BITIS}` ya da `bins{-BASLANGIC,ADIM,-BITIS}`
  - Örneğin `bins{5,2,10}.avg` ile 5-10 arası dahil) mumlardan ikişer adıma denk gelenleri seçip (yani 6, 8, 10 numaralı mumlar), hesaplayıcımız `avg` ile bunların ortalama değerini bulmuş oluruz. Benzer şekilde negatif mum numaraları da seçilebilir, üst bölümlerde açıklandığı gibi.

Basit filtreli çoklu mum seçici: `bins{FILTRE}`:
  - Örneğin `bins{low < 3*high}.close`: Tüm mumlar arasında en düşük değerin en yüksek değerden 3 kat daha düşük olan mumları seçip, bu bulunan mumlardan hesaplayıcımız `close` ile en sonuncu mumun kapanış değerini alırız. Filtre terimi içinde o mum ile ilgili kullanılabilecek yerel hesaplayıcılar şunlardır: `open`, `close`, `last`, `change`, `low`, `worst`, `high`, `best`, `span`, `span_avg`, `freq`, `avg`, `std`, `stderr`, `cv`, `wlen`, `wlenPos`, `wlenNeg`. Bu hesaplayıcılar filtre içinde herhangi bir denklem ve basit/türetilmiş/fonksiyonel metrik ile harmanlanabilir, ve bu filtrenin çalışabilmesi için bir koşul oluşturulmalıdır. Kullanılabilecek tüm koşullar (örneğin `<` küçüktür koşulu) ve diğer ilgili şartlar aşağıdaki [**Durumlar ve Başlangıç**](../080-states-and-start.md#check-ifadelerindeki-operatörler) bölümündeki tabloda detaylandırılmıştır, ve tekrar olmaması adına burada eş geçilmiştir.

Aralıklı filtreli çoklu mum seçici: `bins{FILTRE, MUM_ADEDI}`: 
  - Örneğin `bins{open > close, 5}.avg`: En yeniden geriye doğru 5 tane mumu hesaba kattığımızda bunlardan açılış fiyatı kapanış fiyatından büyük olanları seçip, hesaplayıcımız `avg` ile bunların ortalamasını alırız. Bu filtre bir üstteki basit filtreli çoklu mum seçici ile benzer işlevselliktedir, sadece ek olarak geriye doğru kaç tane mumun ilk etapta hesaba katılacağını da belirtme imkânına sahibiz. 

Pencere seçici: 
  - Herhangi bir seçiciye gerek olmadan doğrudan hesaplayıcı belirtilmesi yeterlidir, örneğin `last` ile penceredeki tüm mumlardan en sonuncusunun son değerini almış oluruz.

## Açılış değeri (open) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `open` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **açılış değeri** (bir önceki kutucuğun kapanışı mevcut kutucuğun açılışıdır, yoksa ilk ölçüm değeri) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`open`							      | `a`
|`open_avg`							  | `(a + b + c) / 3`  
|`open_sum`							  | `a  +  b  +  c`
|`open_absSum`						| `\|a\| + \|b\| + \|c\|`
|`open_powSum`						| `a^2 + b^2 + c^2`
|`open_diffSum`						| `(b - a)      +    (c - b)`
|`open_diffAbsSum`				| `\|b - a\|      +    \|c - b\|`
|`open_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`open_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`open_best`						  |	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`open_bestDist`					| `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`open_worst`						  |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`open_worstDist`					|	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`open_high`						  | `max(a, b, c)`
|`open_highDist`					| `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`open_low`							  | `min(a, b, c)`
|`open_lowDist`						| `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## Kapanış değeri (close) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `close` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **kapanış değeri**  (en son ölçüm değeri ayrıca kapanış değeridir ve yeni ölçüm oldukca güncellenir) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`close`							    | `c`
|`close_avg`						  | `(a + b + c) / 3`  
|`close_sum`						  | `a  +  b  +  c`
|`close_absSum`						| `\|a\| + \|b\| + \|c\|`
|`close_powSum`			      | `a^2 + b^2 + c^2`
|`close_diffSum`			    | `(b - a)      +    (c - b)`
|`close_diffAbsSum`				| `\|b - a\|      +    \|c - b\|`
|`close_diffAbsPowSum`		| `\|b - a\|^2    +    \|c - b\|^2`
|`close_absDiffPowSum`		|	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`close_best`						  |	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`close_bestDist`					| `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`close_worst`					  |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`close_worstDist`			  |	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`close_high`						  | `max(a, b, c)`
|`close_highDist`					| `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`close_low`						  | `min(a, b, c)`
|`close_lowDist`				  | `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## Son değer (last) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `last` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **son değeri** (kutucuk içinde en son ölçülen değer) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`last`							      | `c`
|`last_avg`							  | `(a + b + c) / 3`  
|`last_sum`							  | `a  +  b  +  c`
|`last_absSum`						| `\|a\| + \|b\| + \|c\|`
|`last_powSum`						| `a^2 + b^2 + c^2`
|`last_diffSum`						| `(b - a)      +    (c - b)`
|`last_diffAbsSum`				| `\|b - a\|      +    \|c - b\|`
|`last_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`last_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`last_best`						  |	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`last_bestDist`					| `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`last_worst`						  |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`last_worstDist`					|	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`last_high`						  | `max(a, b, c)`
|`last_highDist`					| `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`last_low`							  | `min(a, b, c)`
|`last_lowDist`						| `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## Açılış kapanış arası değişim yüzdesi (change) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `change` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **açılış kapanış arası değişim yüzdesi** (kutucuktaki kapanış fiyatının açılış fiyatına yüzdelik orani) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Ayrıca ilk kutucuğun açılış fiyatını `o1` ve son kutucuğun kapanış fiyatını `c3` olarak varsayalım. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`change`							    | `100 * (c3/o1) - 100`
|`change_avg`						  | `(a + b + c) / 3`  
|`change_sum`						  | `a  +  b  +  c`
|`change_absSum`				  | `\|a\| + \|b\| + \|c\|`
|`change_powSum`				  | `a^2 + b^2 + c^2`
|`change_diffSum`				  | `(b - a)      +    (c - b)`
|`change_diffAbsSum`		  | `\|b - a\|      +    \|c - b\|`
|`change_diffAbsPowSum`   | `\|b - a\|^2    +    \|c - b\|^2`
|`change_absDiffPowSum`   |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`change_best`					  |	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`change_bestDist`			  | `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`change_worst`					  |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`change_worstDist`			  |	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`change_high`					  | `max(a, b, c)`
|`change_highDist`			  | `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`change_low`						  | `min(a, b, c)`
|`change_lowDist`				  | `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## En düşük değer (low) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `low` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **en düşük değeri** (bir kutucuk içindeki tekli/çoklu ölçümler arasındaki en düşük ölçüm) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`low`							      | `min(a, b, c)`
|`lowDist`							  | `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası
|`low_avg`							  | `(a + b + c) / 3`  
|`low_sum`							  | `a  +  b  +  c`
|`low_absSum`						  | `\|a\| + \|b\| + \|c\|`
|`low_powSum`						  | `a^2 + b^2 + c^2`
|`low_diffSum`						| `(b - a)      +    (c - b)`
|`low_diffAbsSum`				  | `\|b - a\|      +    \|c - b\|`
|`low_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`low_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`low_best`						    |	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`low_bestDist`					  | `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`low_worst`						  |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`low_worstDist`					|	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`low_high`						    | `max(a, b, c)`
|`low_highDist`					  | `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`low_low`							  | `min(a, b, c)`
|`low_lowDist`						| `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## En kötü değer (worst) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `worst` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **en kötü değeri** (alımda en düşük, satışta ise en yüksek değer) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`worst`							      | alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`worstDist`							  | `a`, `b`, ve `c` değerlerinin en kötü olduğu ilk kutucuğun numarası
|`worst_avg`							  | `(a + b + c) / 3`  
|`worst_sum`							  | `a  +  b  +  c`
|`worst_absSum`						  | `\|a\| + \|b\| + \|c\|`
|`worst_powSum`						  | `a^2 + b^2 + c^2`
|`worst_diffSum`						| `(b - a)      +    (c - b)`
|`worst_diffAbsSum`				  | `\|b - a\|      +    \|c - b\|`
|`worst_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`worst_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`worst_best`						    |	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`worst_bestDist`					  | `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`worst_worst`						  |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`worst_worstDist`					|	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`worst_high`						    | `max(a, b, c)`
|`worst_highDist`					  | `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`worst_low`							  | `min(a, b, c)`
|`worst_lowDist`						| `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## En yüksek değer (high) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `high` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **en yüksek değeri** (bir kutucuk içindeki tekli/çoklu ölçümler arasındaki en yüksek ölçüm) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`high`							      | `max(a, b, c)`
|`highDist`							  | `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`high_avg`							  | `(a + b + c) / 3`  
|`high_sum`							  | `a  +  b  +  c`
|`high_absSum`				    | `\|a\| + \|b\| + \|c\|`
|`high_powSum`						| `a^2 + b^2 + c^2`
|`high_diffSum`						| `(b - a)      +    (c - b)`
|`high_diffAbsSum`			  | `\|b - a\|      +    \|c - b\|`
|`high_diffAbsPowSum`	    | `\|b - a\|^2    +    \|c - b\|^2`
|`high_absDiffPowSum`	    |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`high_best`						  |	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`high_bestDist`				  | `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`high_worst`						  |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`high_worstDist`					|	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`high_high`						  | `max(a, b, c)`
|`high_highDist`				  | `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`high_low`							  | `min(a, b, c)`
|`high_lowDist`						| `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## En iyi değer (best) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `best` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **en iyi değeri** (alımda en yüksek, satışta ise en düşük değer) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`best`							      | alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`bestDist`							  | `a`, `b`, ve `c` değerlerinin en iyi olduğu ilk kutucuğun numarası
|`best_avg`							  | `(a + b + c) / 3`  
|`best_sum`							  | `a  +  b  +  c`
|`best_absSum`					  | `\|a\| + \|b\| + \|c\|`
|`best_powSum`						| `a^2 + b^2 + c^2`
|`best_diffSum`						| `(b - a)      +    (c - b)`
|`best_diffAbsSum`			  | `\|b - a\|      +    \|c - b\|`
|`best_diffAbsPowSum`	    | `\|b - a\|^2    +    \|c - b\|^2`
|`best_absDiffPowSum`	    |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`best_best`						  |	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`best_bestDist`				  | `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`best_worst`						  |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`best_worstDist`					|	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`best_high`						  | `max(a, b, c)`
|`best_highDist`				  | `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`best_low`							  | `min(a, b, c)`
|`best_lowDist`						| `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## Yayılım yüzdesi (span) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `span` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **yayılım yüzdesi** (en yüksek değerin en düşüğe göre yüzdelik farkı) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Ayrıca bu kutucukların en yüksek değerleri `h1`, `h2`, `h3` olarak ve en düşük değerler `l1`, `l2`, `l3`  olarak varsayılsın. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`span`							      | `100 * (max(h1, h2, h3) - min(l1, l2, l3)) / min(l1, l2, l3)).`
|`span_avg`						    | `(a + b + c) / 3`  
|`span_sum`						    | `a  +  b  +  c`
|`span_absSum`						| `\|a\| + \|b\| + \|c\|`
|`span_powSum`			      | `a^2 + b^2 + c^2`
|`span_diffSum`			      | `(b - a)      +    (c - b)`
|`span_diffAbsSum`				| `\|b - a\|      +    \|c - b\|`
|`span_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`span_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`span_best`						  |	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`span_bestDist`					| `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`span_worst`					    |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`span_worstDist`			    |	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`span_high`						  | `max(a, b, c)`
|`span_highDist`					| `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`span_low`						    | `min(a, b, c)`
|`span_lowDist`				    | `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## Frekans değeri (freq) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `freq` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **frekans değeri** (her yeni ölçümün o kutu içindeki mevcut ortalama değerin altina/ustune kaç defa yon değiştirdiği) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`freq`							      | `a + b + c`
|`freq_avg`						    | `(a + b + c) / 3`  
|`freq_sum`						    | `a  +  b  +  c`
|`freq_absSum`						| `\|a\| + \|b\| + \|c\|`
|`freq_powSum`			      | `a^2 + b^2 + c^2`
|`freq_diffSum`			      | `(b - a)      +    (c - b)`
|`freq_diffAbsSum`				| `\|b - a\|      +    \|c - b\|`
|`freq_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`freq_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`freq_best`						  |	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`freq_bestDist`					| `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`freq_worst`					    |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`freq_worstDist`			    |	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`freq_high`						  | `max(a, b, c)`
|`freq_highDist`					| `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`freq_low`						    | `min(a, b, c)`
|`freq_lowDist`				    | `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## Ortalama değer (avg) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `avg` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **ortalama değeri** (bir kutucuk içinde toplam ölçümlerin ortalaması) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`avg`							      | `(a + b + c) / 3`
|`avg_avg`						    | `(a + b + c) / 3`  
|`avg_sum`						    | `a  +  b  +  c`
|`avg_absSum`						  | `\|a\| + \|b\| + \|c\|`
|`avg_powSum`			        | `a^2 + b^2 + c^2`
|`avg_diffSum`			      | `(b - a)      +    (c - b)`
|`avg_diffAbsSum`				  | `\|b - a\|      +    \|c - b\|`
|`avg_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`avg_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`avg_best`						    |	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`avg_bestDist`					  | `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`avg_worst`					    |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`avg_worstDist`			    |	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`avg_high`						    | `max(a, b, c)`
|`avg_highDist`					  | `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`avg_low`						    | `min(a, b, c)`
|`avg_lowDist`				    | `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## Standard sapma (std) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `std` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **standard sapması** (bir kutucuk içinde toplam ölçümlerin standard sapması) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Ayrıca bu kutucukların sırasıyla ortalama değerlerini `o1`, `o2`, `o3` olarak varsayalım ve karekok işlemi `sqrt(...)` ile gösterilsin. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`std`							      | sonuc `sqrt(x - y^2)` idir, burada `x = (o1^2 + o2^2 + o3^2) / 3` ve `y = (o1 + o2 + o3)/3`
|`std_avg`						    | `(a + b + c) / 3`  
|`std_sum`						    | `a  +  b  +  c`
|`std_absSum`						  | `\|a\| + \|b\| + \|c\|`
|`std_powSum`			        | `a^2 + b^2 + c^2`
|`std_diffSum`			      | `(b - a)      +    (c - b)`
|`std_diffAbsSum`				  | `\|b - a\|      +    \|c - b\|`
|`std_diffAbsPowSum`		  | `\|b - a\|^2    +    \|c - b\|^2`
|`std_absDiffPowSum`		  |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`std_best`						    |	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`std_bestDist`					  | `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`std_worst`					    |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`std_worstDist`			    |	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`std_high`						    | `max(a, b, c)`
|`std_highDist`					  | `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`std_low`						    | `min(a, b, c)`
|`std_lowDist`				    | `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası
 
 ### Standard hata (stderr) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `stderr` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **standard hatası** (bir kutucuk içinde toplam ölçümlerin standard hatası) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Ayrıca bu kutucukların sırasıyla ortalama değerlerini `o1`, `o2`, `o3` olarak varsayalım, bu ortalamaların ortalaması `x` ve standard sapması `y` olsun. Karekok işlemi de `sqrt(...)` ile gösterilsin. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`stderr`							    | `y / sqrt(3)`
|`stderr_avg`						  | `(a + b + c) / 3`  
|`stderr_sum`						  | `a  +  b  +  c`
|`stderr_absSum`				  | `\|a\| + \|b\| + \|c\|`
|`stderr_powSum`			    | `a^2 + b^2 + c^2`
|`stderr_diffSum`			    | `(b - a)      +    (c - b)`
|`stderr_diffAbsSum`		  | `\|b - a\|      +    \|c - b\|`
|`stderr_diffAbsPowSum`   | `\|b - a\|^2    +    \|c - b\|^2`
|`stderr_absDiffPowSum`   |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`stderr_best`					  |	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`stderr_bestDist`			  | `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`stderr_worst`					  |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`stderr_worstDist`			  |	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`stderr_high`					  | `max(a, b, c)`
|`stderr_highDist`			  | `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`stderr_low`						  | `min(a, b, c)`
|`stderr_lowDist`				  | `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## Varyasyon katsayisi (cv) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `cv` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **varyasyon katsayisi** (bir kutucuk içinde toplam ölçümlerin varyasyon katsayisi) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım.  Ayrıca bu kutucukların sırasıyla ortalama değerlerini `o1`, `o2`, `o3` olarak varsayalım, bu ortalamaların ortalaması `x` ve standard sapması `y` olsun. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`cv`							        | `y / x`
|`cv_avg`						      | `(a + b + c) / 3`  
|`cv_sum`						      | `a  +  b  +  c`
|`cv_absSum`						  | `\|a\| + \|b\| + \|c\|`
|`cv_powSum`			        | `a^2 + b^2 + c^2`
|`cv_diffSum`			        | `(b - a)      +    (c - b)`
|`cv_diffAbsSum`				  | `\|b - a\|      +    \|c - b\|`
|`cv_diffAbsPowSum`		    | `\|b - a\|^2    +    \|c - b\|^2`
|`cv_absDiffPowSum`		    |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`cv_best`						    |	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`cv_bestDist`					  | `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`cv_worst`					      |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`cv_worstDist`			      |	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`cv_high`						    | `max(a, b, c)`
|`cv_highDist`					  | `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`cv_low`						      | `min(a, b, c)`
|`cv_lowDist`				      | `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## Değişim uzunluk yüzdeliği (wlen) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `wlen` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **değişim uzunluk yüzdeliği** (bir kutucuk içinde her yeni bir ölçümün bir önceki ölçüme göre yüzdelik değişimlerinin toplamı) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`wlen`							      | `a + b + c`
|`wlen_avg`						    | `(a + b + c) / 3`  
|`wlen_sum`						    | `a  +  b  +  c`
|`wlen_absSum`				    | `\|a\| + \|b\| + \|c\|`
|`wlen_powSum`			      | `a^2 + b^2 + c^2`
|`wlen_diffSum`			      | `(b - a)      +    (c - b)`
|`wlen_diffAbsSum`			  | `\|b - a\|      +    \|c - b\|`
|`wlen_diffAbsPowSum`	    | `\|b - a\|^2    +    \|c - b\|^2`
|`wlen_absDiffPowSum`	    |	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`wlen_best`						  |	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`wlen_bestDist`				  | `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`wlen_worst`					    |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`wlen_worstDist`			    |	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`wlen_high`						  | `max(a, b, c)`
|`wlen_highDist`				  | `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`wlen_low`						    | `min(a, b, c)`
|`wlen_lowDist`				    | `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## Yükseliş değişim uzunluk yüzdeliği (wlenPos) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `wlenPos` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **yükseliş değişim uzunluğu yüzdeliği** (bir kutucuk içinde her yeni bir ölçümün bir önceki ölçüme göre yüzdelik pozitif değişimlerinin toplamı) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`wlenPos`							  | `a + b + c`
|`wlenPos_avg`					  | `(a + b + c) / 3`  
|`wlenPos_sum`					  | `a  +  b  +  c`
|`wlenPos_absSum`				  | `\|a\| + \|b\| + \|c\|`
|`wlenPos_powSum`			    | `a^2 + b^2 + c^2`
|`wlenPos_diffSum`			  | `(b - a)      +    (c - b)`
|`wlenPos_diffAbsSum`			| `\|b - a\|      +    \|c - b\|`
|`wlenPos_diffAbsPowSum`	| `\|b - a\|^2    +    \|c - b\|^2`
|`wlenPos_absDiffPowSum`	|	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`wlenPos_best`						|	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`wlenPos_bestDist`				| `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`wlenPos_worst`				  |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`wlenPos_worstDist`		  |	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`wlenPos_high`					  | `max(a, b, c)`
|`wlenPos_highDist`			  | `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`wlenPos_low`					  | `min(a, b, c)`
|`wlenPos_lowDist`			  | `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## Düşüş değişim uzunluk yüzdeliği (wlenNeg) hesaplayıcısı ve çeşitleri
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `wlenNeg` ve çeşitleri olan hesaplayıcıları kullanabiliriz. Örnek olarak eskiden yeniye kronik sırayla üç tane mum seçilmiş olduğunu varsayalım ve bunların kendi içinde her birinin **düşüş değişim uzunluğu yüzdeliği** (bir kutucuk içinde her yeni bir ölçümün bir önceki ölçüme göre yüzdelik negatif değişimlerinin toplamı) sırasıyla `a`, `b` ve `c` ile gösterildiğini varsayalım. Bu senaryoda ilgili hesaplayıcılarımız şu şekilde özetlenmiştir:

| Hesaplayıcı	ismi        |  Örnek hesaplama
|-------------------------|-----------------------------------------------
|`wlenNeg`							  | `a + b + c`
|`wlenNeg_avg`					  | `(a + b + c) / 3`  
|`wlenNeg_sum`					  | `a  +  b  +  c`
|`wlenNeg_absSum`				  | `\|a\| + \|b\| + \|c\|`
|`wlenNeg_powSum`			    | `a^2 + b^2 + c^2`
|`wlenNeg_diffSum`			  | `(b - a)      +    (c - b)`
|`wlenNeg_diffAbsSum`			| `\|b - a\|      +    \|c - b\|`
|`wlenNeg_diffAbsPowSum`	| `\|b - a\|^2    +    \|c - b\|^2`
|`wlenNeg_absDiffPowSum`	|	`(\|b\| - \|a\|)^2  +  (\|c\| - \|b\|)^2`
|`wlenNeg_best`						|	alım tarafında `max(a, b, c)` satış tarafında ise `min(a, b, c)`
|`wlenNeg_bestDist`				| `a`, `b`, ve `c` değerlerinin en iyisinin olduğu ilk kutucuğun numarası
|`wlenNeg_worst`				  |	alım tarafında `min(a, b, c)` satış tarafında ise `max(a, b, c)`
|`wlenNeg_worstDist`		  |	 `a`, `b`, ve `c` değerlerinin en kötüsünün olduğu ilk kutucuğun numarası
|`wlenNeg_high`					  | `max(a, b, c)`
|`wlenNeg_highDist`			  | `a`, `b`, ve `c` değerlerinin en yüksek olduğu ilk kutucuğun numarası
|`wlenNeg_low`					  | `min(a, b, c)`
|`wlenNeg_lowDist`			  | `a`, `b`, ve `c` değerlerinin en düşük olduğu ilk kutucuğun numarası

## Toplam mum sayısı (nrOfBins) hesaplayıcısı
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `nrOfBins` ile kaç tane mumun seçilmiş olduğunu bulabiliriz.

## Toplam ölçüm sayısı (nrOfSamples) hesaplayıcısı
Kayan penceredeki tüm mumlar ya da seçiciler ile belli mumlar seçilip bunlar üzerinde `nrOfSamples` ile toplam kaç tane ölçüm yapıldığını bulabiliriz.

