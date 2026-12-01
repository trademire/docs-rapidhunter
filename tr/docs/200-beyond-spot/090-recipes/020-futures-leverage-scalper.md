# Vadeli Kaldıraç Scalper

Sıkı, kaldıraçlı bir perpetual long tutun ve onu her tur yakınsanmış halde koruyun; likidasyon veya aşırı kaldıraçtan önce pozisyon yönetimini geri çeken kesin risk korumalarıyla.

## Profil

Çalıştırılabilir: [`recipe-futures-leverage-scalper.jsonc`](../../examples/recipe-futures-leverage-scalper.jsonc). ~%50 nominal değerde 3× izole BTC perpetual long; `futures-usdtm` altında Binance'in `binance-futures-usdtm` vault'unda.

## Ayrıntılı inceleme

- **Tek bir pozisyon hedefi.** [`positions.btcScalp`](../040-futures-and-perpetuals.md#bir-kaynak-olarak-pozisyonlar--positions-bloğu) `side: "long"`, `leverage: 3`, izole marjin ve %3'lük bir boyut toleransı tanımlar. `actionsPosition.reconcile` canlı pozisyonu ona doğru yürütür.
- **Hızlı yeniden yakınsar.** `contract` kapsamı `long` / `short` / `flat`'te (canlı tarafa göre) başlar; her biri `reconcile` aksiyonuna yönlenir. Pozisyon kendi toleransı içinde yakınsar ve `rateFactor: 2.0` onun çevik davranmasını sağlar.
- **Risk korumaları.** `long` ve `short` kontrolleri, 3× kaldıracın üzerinde veya likidasyona %15 kalmışken stratejiyi geri çeker; `flat` durumunda korunacak açık bir şey yoktur, bu yüzden yalnızca okunabilir bir fiyat bekler. Okumaları bildirmeyen bir borsa, kontrolü `onUnknown`'a gönderir; bu da körlemesine işlem yapmak yerine `misc.skip` üzerinde bekler.
- **Fonlama farkında.** `fundingRate.currentRate` okunur; böylece fonlama long'un aleyhine döndüğünde kırpmak için mantığı genişletebilirsiniz.

## Ayar düğmeleri

- **`leverage`** ve **`sizeValue`** — temel risk/getiri kadranları. Daha yüksek kaldıraç likidasyon bandını daraltır; boyut ise maruziyeti ölçeklendirir.
- **`tolerance.size`** — daha küçük olan daha agresif yeniden yakınsar (daha fazla emir), daha büyük olan ise pozisyonun nefes almasına izin verir.
- **`long` / `short` kontrollerindeki `0.15`** — güvenlik payınız; daha erken geri çekilmek için onu genişletin.
- **Talep üzerine çıkış** — `target.side`'ı `"flat"` yapın ve sonraki uzlaştırma pozisyonu tek adımda kapatsın.

## Hata modları

- **Likidasyon.** Varlığın oynaklığı için fazla yüksek bir kaldıraç, turlar arasında likidasyon mesafesi koşulunu aşıp geçer. Kaldıracı ölçülü, korumayı cömert tutun.
- **İzole marjin.** `marginAmount*`, `marginMode: "isolated"` için gereklidir; `cross` için yüklemede reddedilir. Paradır, vadeli hesabın özkaynağının bir payı: `17%`, %50'lik bir boyutta pozisyonun 3x'teki kendi marjini ve biraz fazlasıdır; dolayısıyla açılış yalnızca o biraz fazlasını ekler. `100%` yazılırsa, cüzdanın tamamını bu pozisyonun marjini olarak ister.
- **Pozisyon modu reddedildi.** Hedef one-way'dir ve strateji ilk açılıştan önce hesabı one-way moduna alır. Binance, Bybit ve OKX'in hesap pozisyon ya da açık emir tutarken yaptığı gibi değişikliği reddeden bir borsa, çalıştırmanın geri kalanında pozisyonun açılmasını engeller. Hesabı boşaltın ya da borsada modu değiştirin, sonra stratejiyi yeniden başlatın.
- **Fonlama sürtünmesi.** Israrla aleyhte olan bir `fundingRate.currentRate`, fiyat yatay olsa bile tutulan bir pozisyonu aşındırır — onu okuyun ve tepki verin.
