# Hata Yönetimi

Borsadan ya da stratejinin kendi hesaplamasından gelen bir hata, ya tüm stratejiyi duraklatabilir ya da soğurulup yeniden denenebilir. Hangisi olacağına `errorHandling` bloğu karar verir: belirli hataları yakala, bir gecikme sonra yeniden dene veya yalnızca varlıkların bir kısmı aynı anda başarısız olduğunda yükselt.

**Bloğu dışarıda bırakırsanız katı değil, hoşgörülü bir politika elde edersiniz.** `errorHandling` tanımlanmamış bir profil, şunları yazmış gibi davranır:

- ilk hatada stratejiyi durdurmak yerine her hata yakalanır
- tur, ancak kapışılan varlıkların **&percnt;20**'si başarısız olduğunda duraklar
- metninde **maintenance** geçen bir hata, gerçekleştiği varlıkta **60 saniye** bekler ve sonra yeniden dener

Bu son kural, bakımdaki bir borsanın kendine ait bir hata kodu üretmemesinden kaynaklanır; onu tanımlayan tek şey kendi ifadesidir. Bir `errorHandling` bloğu tanımlarsanız yukarıdakilerin hiçbiri geçerli olmaz - yazdığınız şey hepsinin yerine geçer, bakım kuralı dâhil; hâlâ istiyorsanız onu yeniden yazmanız gerekir.

Aşağıdaki yapı, hangi tür hataların hangi koşullarda yönetileceğini ve duraklamak mı yoksa kapışmayı tanımlı bir zamana ertelemek mi gerektiğini belirtir.

```jsonc
"errorHandling": {              // Hata yönetimi ana yapısı
  "roundPauseThreshold": "20%", // Belirli bir turda kapışan varlıkların %20'sinde hata oluşursa hemen durakla. Borsanın sürekli teknik sorun yaşadığı (örneğin bakım, sistematik hatalar, dahili sunucu hataları, tam kapanma) durumlardan kaçınmak için global bir eşiktir.
  "always": {                   // Hata mesajı içeriğinden bağımsız olarak her zaman herhangi bir tür hatayı yönetmek için yapı
    "enabled": true,            // Bu özelliği etkinleştir (true); aksi halde (`false`) devre dışı
    "assets": "all",            // Tüm varlıklara uygulanmalı; aksi halde belirli varlıklar bir dizide verilebilir, örneğin ["EJD", "MEH", "SEL", "OZG"]
    "endpointOnly": true,       // Yalnızca uç nokta/borsa hatalarını yönet (true); aksi halde (false) uç nokta artı strateji ilgili hataları yönetir
    "skipAndScheduleSecs": 60,  // Hata yakalandığında/yönetildiğinde hedef varlığı atla ve 60 saniye sonra tekrar dene
  },
  "specific": {                   // Hata mesajı içeriğine göre belirli hataları yönetmek için yapı
    "maintenance": {              // Bu yönetimi keyfi olarak "maintenance" adıyla adlandır
      "enabled": true,            // Bu yöneticiyi etkinleştir
      "assets": "all",            // Tüm varlıklara uygulanmalı; aksi halde belirli varlıklar bir dizide verilebilir, örneğin ["EJD", "MEH", "SEL", "OZG"]
      "endpointOnly": true,       // Yalnızca uç nokta/borsa hatalarını yönet (true); aksi halde (false) uç nokta artı strateji ilgili hataları yönetir
      "catches": ["maintenance"], // Hata mesajında "maintenance" büyük/küçük harf duyarlı metin varsa hatayı yönetebilir. Bir mesajda yayılan birden fazla ifade için ["ifade1", "ifade2"] gibi bir dizi kullanın
      "skipAndScheduleSecs": 60   // Hata yakalandığında/yönetildiğinde hedef varlığı atla ve 60 saniye sonra tekrar dene
    }
  }
}
```

Tanımlanmış bir `errorHandling` içinde `always` bloğu yazılmayabilir ve yokluğu onu boş yazmakla aynı okunur: **tümünü-yakalayan kapalıdır**, dolayısıyla hiçbir `specific` yöneticisinin eşleşmediği bir hata stratejiyi duraklatır. Bu bir kestirme değil, güvenli yöndür - tümünü-yakalayan istiyorsanız onu yazın. `specific` yöneticileri ilk çalışır (en yüksek öncelik); `always` ise yedek tümünü-yakalayandır. `roundPauseThreshold`, varlıkların büyük bir bölümü aynı turda başarısız olduğunda diğer her şeyi geçersiz kılan global devre kesicidir. [Risk Yönetimli Grid](015-recipes/040-risk-managed-grid.md) tarifi bu kalıbı uygulamada gösterir.

Bir hatayı birden fazla kural yakaladığında varlık, gecikmelerinin en uzununu bekler ve bir gecikme, varlığa daha önce verilmiş daha geç bir zamanı asla kısaltmaz. Konsol, hatayı yakalayan kuralı ve varlığın ne zaman yeniden deneneceğini söyler. Kurallar ne karar verirse versin, borsanın reddettiği ya da yolda başarısız olan bir emir, platformun stratejinin sorunlarıyla birlikte sakladığı bir uyarı olarak da bildirilir. Aynı hata yeniden olduğunda azalan bir tempoyla bildirilir - önce bir dakika arayla, en fazla bir saat.

Borsa bir alımı yetersiz bakiye nedeniyle reddettiğinde, kasanın serbest nakdi bakiyeleri yeniden okunana kadar sıfır sayılır; böylece borsanın az önce yalanladığı rakamlarla yeni bir alım gönderilmez.

Para taşıyan bir yazım, örneğin yeni bir emir, hesaplar arası bir transfer, bir marjin borcu ya da geri ödemesi, bir pozisyonun marjininde bir değişiklik ya da earn'e giren veya çıkan bir hamle, borsa üzerinde işlem yapmış olabileceği sürece yeniden gönderilmez. Yanıtı yolda, bir zaman aşımına, kopan bir bağlantıya, boş bir yanıta ya da bir ağ geçidi hata sayfasına kaybolduğunda, sonucu bilinmeyen olarak başarısız olur ve hata onu netleştirecek okumayı adlandırır: bir emir için açık emirler ve işlemler, bir transfer için iki hesabın bakiyeleri, bir borç için marjin borçları, marjini için pozisyon, bir earn hamlesi için earn bakiyeleri. Borsanın kendisinin bildirdiği bir arıza, bir iç hata ya da bir zaman aşımı, sonucu aynı şekilde bilinmeyen bırakır. Yazım yalnızca istek borsaya hiç ulaşmadığında ya da borsanın yanıtı isteği hiç dokunmadan geri çevirdiğini gösterdiğinde yeniden gönderilir: bir oran sınırı, eskimiş bir zaman damgası ya da nonce, çok meşgul ya da bakımda olan bir borsa, veya süresi dolmuş bir oturum. Okumalar, iptaller ve kaldıraç gibi ayarlar eskisi gibi yeniden denenir; bir zincir işlemi ise bir kez yayınlanır ve asla yeniden gönderilmez.
