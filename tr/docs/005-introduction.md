# Giriş

TradeMire Rapid Hunter'a hoş geldiniz.

Bu sayfa, bu kılavuzun geri kalanını okumaya hazırlanan herkes içindir. Sonunda Rapid Hunter'ın ne olduğunu, hangi sorunu çözdüğünü ve sırada ne okumanız gerektiğini bilmelisiniz.

## Rapid Hunter nedir

Rapid Hunter, bir kripto borsasında çalışan ve aynı anda birçok marketle kapışan — tek satır kod yazmanıza gerek kalmadan — **yüksek hızlı bir alım-satım stratejisidir**. Stratejinin nasıl davranması gerektiğini **profil** adı verilen tek bir JSON dosyasında tarif edersiniz; strateji her çalıştığında bu profili yorumlar.

Bir profil, Rapid Hunter'a dört şey söyler:

1. **Nereye bakacağı** — alım-satım yapmak istediğiniz kripto varlıklar; isimle sabit verilebilir veya fiyat, hacim ve makas filtreleriyle dinamik olarak seçilebilir.
2. **Neyi ölçeceği** — her varlık için stratejinin izlemesi gereken canlı veri noktaları (son fiyat, emir defteri derinliği, kendi bakiyeleriniz, günün saati, vb.).
3. **Nasıl karar vereceği** — bu ölçümler üzerinde kontrol etmek istediğiniz koşullar ve her durumda alınması gereken aksiyon (emir aç, emir iptal et, duraklat, atla).
4. **Ne kadar agresif davranacağı** — varlık başına bütçe, emir yoğunluğu, kapışma hızı ve borsa hata verdiğinde nasıl geri çekileceği.

Varlıkların üzerinden yapılan her geçişe [tur](140-glossary.md#tur) denir. Bir turda strateji ilgili her varlığı tarar, koşullarınızı değerlendirir ve aksiyon alır. Turlar sürekli tekrarlanır.

## Çözdüğü problem

Onlarca markette borsa hızında manuel olarak emir vermek imkânsızdır. Her strateji için özel bir bot yazmak ise aylarca süren iş ve sürekli bakım demektir. Rapid Hunter bu ikisinin arasında durur: gerçek piyasalarda yarışacak kadar hızlı, ancak herhangi bir metin editöründe düzenleyebileceğiniz bir profille kontrol edilen genel amaçlı bir yürütme motorudur. Stratejiler arasında geçiş — momentum, ortalamaya dönüş, grid, DCA — kod değişikliği değil, profil değişikliğidir.

## Kimler için

Aşağıdakiler size uyuyorsa Rapid Hunter'dan en iyi şekilde yararlanırsınız:

- Nasıl alım-satım yapmak istediğinize dair net bir fikriniz var ve bunu kod yazmadan ifade etmek istiyorsunuz.
- JSON düzenlemekte ve parametre referans materyallerini okumakta rahatsınız.
- Birçok varlık üzerinde aynı anda yüksek hızda çalışmak istiyorsunuz.

Sıfır yapılandırma ile "kur ve unut" tek tık şablonlar arıyorsanız, ya da stratejiniz profilin metrik/limit/aksiyon/durum yapı taşlarına uymayan özel Python/JavaScript mantığına ihtiyaç duyuyorsa Rapid Hunter size daha az uygun gelebilir.

## 30 saniyelik tur

Bir çalışma oturumu şuna benzer:

1. JSON formatında bir profil yazarsınız.
2. Rapid Hunter'ı bu profile yönlendirerek başlatırsınız. Rapid Hunter borsa ile doğrudan konuşmaz — borsa API anahtarınızı saklayan ve stratejinin adına her borsa isteğini aracılık eden TradeMire servisi olan **Vault** üzerinden gider.
3. Strateji profili okur, ardından turları çalıştırmaya başlar.
4. Her turda belirttiğiniz varlıkları tarar, tanımladığınız metrikleri hesaplar, tarif ettiğiniz durum makinesini değerlendirir ve buna göre emirleri (Vault aracılığıyla) açar veya iptal eder.
5. Konsol ne olduğunu yazar. Raporlama (etkinleştirilmişse) metrik değerlerini grafik, alarm ve sonraki analizler için **TradeMire platformuna** gönderir.

`fakeMode` açıksa hesabınızı değiştirecek hiçbir şey gönderilmez: ne emir, ne de transfer, borç, pozisyon değişikliği, kontrat çağrısı ya da takas. Rapid Hunter tüm işi yine yapar, böylece yeni bir profili gerçek para harcamadan kuru olarak çalıştırabilirsiniz.

## Sırada ne var

- **[Temel Kavramlar](008-core-concepts.md)** — zihinsel model: emir defteri, yönler, tur döngüsü, profil hattı, durum makineleri, zamansal pencereler ve bütçe kademesi. Referansları okumadan önce bunu okuyun.
- **[Genel Bakış](010-overview.md)** — her üst seviye parametre grubunun tek sayfada turu; ayrıntılı referans bölümlerine bağlantılar içerir.
- **[Sözlük](140-glossary.md)** — bu kılavuzda kullanılan her terimin alfabetik olarak aranabileceği yer.

Temel Kavramlar'ı okuduktan sonra, kılavuzun geri kalanı (020 ile 130 arası bölümler) referans materyalidir. Baştan sona okuyabilir veya istediğiniz bölüme atlayabilirsiniz.
