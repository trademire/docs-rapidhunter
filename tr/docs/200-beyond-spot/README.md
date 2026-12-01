# Spot Ötesi: Çoklu Vault, Marjin, Vadeli ve Zincir Üstü

> **Spot'ta durabilirsiniz.** [Kılavuzun](../../README.md) 1–17. bölümlerindeki her şey, eksiksiz ve kendi içinde bütün bir spot işlem referansıdır. Bu bölüm **tamamen eklemelidir**: buradaki hiçbir şey bir spot profilinin nasıl davrandığını değiştirmez. Yalnızca tek bir borsa hesabında alıp satmaktan *fazlasını* yapmak istediğinizde okumaya devam edin.

Ana kılavuz, Rapid Hunter'ı tek bir spot hesabında **emir** açan ve iptal eden bir motor olarak ele alır. Strateji aslında daha geneldir: bir avuç **kaynak ailesini** (emirler, hesaplar arası bakiyeler, borçlanılan miktarlar, vadeli pozisyonlar, zincir üstü tutulan bakiyeler, DEX likiditesi, earn'de tutulan para ve zincirlerde lending'e verilen ve stake edilen para) tanımladığınız hedeflere doğru yakınsar. Spot işlem bunların en basitidir. Bu bölüm geri kalanını belgeler.

## Tek yeni fikir: hedefler ve yakınsama

Spot kapışması, ana kılavuz bunu böyle ifade etmese de, zaten bu şekilde çalışır: bir kapışma aksiyonu bir *hedef* emir ızgarası hesaplar ve yalnızca ona ulaşmak için gereken aç/iptal isteklerini gönderir. Spot ötesinde, **aynı yakınsama modeli** her şey için geçerlidir:

- Bir **hedef tanımlarsınız** — "5× kaldıraçla 0.5 BTC'lik bir long tut", "spot cüzdanda 1000 USDT tut", "öz sermayenin en fazla %30'unu borçlan", "zincir üstünde %60 ETH / %40 USDC koru", "portföyün %20'si büyüklüğünde bir LP pozisyonu işlet".
- Strateji her tur **canlı** durumu okur, hedefle karşılaştırır ve ona doğru **tek bir minimal adım** gönderir (pozisyon aç/azalt, transfer et, borçlan/geri öde, token gönder, likidite ekle/çıkar).
- Canlı durum hedefe **toleransı** dahilinde zaten eşit olduğunda fark boştur ve **hiçbir şey olmaz** — istek yok, ücret yok.

Yani çoğu yeni aksiyon tek seferlik olaylar değil, **idempotent (yinelenmeye dayanıklı) yakınsama adımlarıdır**. Gerçekten olay biçimli olan tek fiil, üç zincir üstü `*Immediate` fiilidir (harici transfer, önceden imzalanmış yayın, takas); burada idempotentlik sizin sorumluluğunuzdadır — durum makinesinin `check`'i sizin korumanızdır. Bkz. [Kontrat Çağrıları](060-contract-calls.md) ve [DEX](070-dex-swaps-and-liquidity.md).

## Okuma sırası

Önce **omurgayı** okuyun — vault'ları, hesap türlerini, yetenekleri, kapsamları ve yönlendirmeyi tanıtır; sonraki her bölüm bunlara dayanır. Bundan sonra alan bölümleri birbirinden bağımsızdır; hangisine ihtiyacınız varsa onu okuyun.

| # | Bölüm | Neyi ekler |
| --- | --- | --- |
| 1 | [Vault'lar ve Hesap Türleri](010-vaults-and-account-types.md) | **Omurga.** Birden fazla vault, yetenek geçidi, hesap türü kodları, kapsamlar/tarama birimleri ve `route` kuralı. Buradaki diğer bölümlerden önce okuyun. |
| 2 | [Fonlama ve Transferler](020-funding-and-transfers.md) | Fonlama cüzdanı, hesaplar arası transferler (`actionsTransfer`) ve **alt hesap yönlendirmesi**. |
| 3 | [Marjin İşlemleri](030-margin-trading.md) | Çapraz ve izole marjin, borçlanma/geri ödeme hedefleri (`actionsBorrow`) ve marjin sağlığı metrikleri. |
| 4 | [Vadeli İşlemler ve Perpetualler](040-futures-and-perpetuals.md) | Kontratlar, bir kaynak olarak pozisyonlar (`actionsPosition`), kaldıraç/marjin/mod, hedge modu ve fonlama oranları. |
| 5 | [Blok Zinciri Cüzdanları ve Transferler](050-blockchain-wallets.md) | Zincir vault'ları, sahip olunan adresler, takip edilen token'lar, tutulan bakiye yakınsaması, native/token transferleri, onaylar ve önceden imzalanmış yayın. |
| 6 | [Kontrat Çağrıları](060-contract-calls.md) | Herhangi bir kontratı `metricsContract` ile okuma; ve hedef biçimli `contractCall` **ile** ham `contractCallRaw` kaçış kapısı aracılığıyla yazma. |
| 7 | [DEX: Takaslar ve Likidite](070-dex-swaps-and-liquidity.md) | Havuzlar, takaslar ve likidite ekleme/çıkarma (`actionsDex`); kayma (slippage) ve son tarih denetimleriyle. |
| 8 | [Tahmin Piyasaları](075-prediction-markets.md) | Polymarket, Kalshi ve Limitless vault'ları, spot çiftler olarak sonuçlar, bir platformun listesi dışındaki sonuçlar (`fixed.marketNames`), yinelenen piyasa serileri (`fixed.series`), onaylar, kapanış zamanı ve sonuç okumaları (`outcome`), sonuçlanma ve ücretler. |
| 9 | [Earn, Staking ve Lending](078-earn-staking-and-lending.md) | Bir platformun earn ürünlerinde tutulan para (`earned`, `actionsEarn`, `earned` ve `earnOffers` okumaları) ve zincirlerde lending'e verilen ve stake edilen para (`lent`, `staked`, `actionsLending`, `actionsStaking`, sağlık faktörüne göre kendiliğinden geri ödeme). |
| 10 | [Metrik ve Limit Referansı](080-metrics-and-limits-reference.md) | **Her yeni metrik grubunun** ve yeni fonksiyonel limit yardımcılarının tek bir tablosu. |
| 11 | [Tarifler (İleri Düzey)](090-recipes/README.md) | Yukarıdakileri birleştiren, eksiksiz ve çalıştırılabilir stratejiler. |

## Ön koşullar

Ana kılavuza aşina olmalısınız — en azından [Temel Kavramlar](../008-core-concepts.md), [Başlangıç Rehberi](../012-getting-started.md), [Aksiyonlar](../070-actions.md) ve [Durumlar ve Başlangıç](../080-states-and-start.md). İleri düzey bölümler aynı metrik → limit → emir/aksiyon → durum hattını yeniden kullanır; yalnızca yeni kaynaklar, hedefler ve fiiller eklerler.

İleri düzey her şey aynı zamanda **yeteneğe bağlı ve platform tarafından sağlanır**: bir vault, yalnızca TradeMire hesabınızda etkinleştirilmişse marjin, vadeli veya zincir operasyonlarını sunar; ve zincir varlıkları (adresler, token'lar, kontratlar, havuzlar) platform düzeyinde bir kez kaydedilir — profil bunları *tanımlar ve doğrular*, oluşturmaz. Omurga bölümü bunu ayrıntılı olarak açıklar.

## Yeni alanların kullanılabilirliği

Bazı ileri düzey **metrikler**, motorun şemada kabul ettiği ancak her mekânda henüz doldurmadığı verileri tanımlar. Böyle olduğu durumlarda, bölüm bunu şöyle bir **Kullanılabilirlik** notuyla işaretler:

> **Kullanılabilirlik.** `fundingRate.nextPredicted`, `position.realisedPnl`/`adlRank` ve marjin sağlığı sayıları şemada vardır, ancak bazı mekânlarda bugün kullanılamaz olarak okunabilir. Üretim mantığını her zaman dolu olan alanlar (`fundingRate.currentRate`, `position.size`/`leverage`, bakiyeler) üzerine kurun ve geri kalanını olabilecek-en-iyi (best-effort) olarak değerlendirin. `openInterest` ve `indexPrice` grupları ayrılmıştır ancak **henüz yayımlanmamaktadır**.

Aksiyonların ve hedeflerin kendileri uçtan uca çalışır; notlar yalnızca tekil metrik *değerleriyle* ilgilidir. Konsolide [Metrik ve Limit Referansı](080-metrics-and-limits-reference.md) her alanın durumunu tek bir yerde işaretler.

## Örnek profiller

Her bölümün [`../examples/`](../examples/) altında çalıştırılabilir eşlik eden profilleri vardır; hepsi `fakeMode`'da, dolayısıyla çalıştırmaları güvenlidir: sahte mod onların emirlerini, transferlerini, borçlarını, pozisyon değişikliklerini, zincir çağrılarını ve takaslarını göndermez. **Yapı taşları:**

| Bölüm | Örnek profiller |
| --- | --- |
| [Vault'lar ve Hesap Türleri](010-vaults-and-account-types.md) | [`example-multi-vault-spine.jsonc`](../examples/example-multi-vault-spine.jsonc) |
| [Fonlama ve Transferler](020-funding-and-transfers.md) | [`example-cross-account-transfer.jsonc`](../examples/example-cross-account-transfer.jsonc), [`example-sub-account-transfer.jsonc`](../examples/example-sub-account-transfer.jsonc) |
| [Marjin İşlemleri](030-margin-trading.md) | [`example-margin-borrow.jsonc`](../examples/example-margin-borrow.jsonc) |
| [Vadeli İşlemler ve Perpetualler](040-futures-and-perpetuals.md) | [`example-futures-position.jsonc`](../examples/example-futures-position.jsonc) |
| [Blok Zinciri Cüzdanları](050-blockchain-wallets.md) | [`example-onchain-holdings.jsonc`](../examples/example-onchain-holdings.jsonc), [`example-bitcoin-send.jsonc`](../examples/example-bitcoin-send.jsonc) |
| [Kontrat Çağrıları](060-contract-calls.md) | [`example-contract-call-alias.jsonc`](../examples/example-contract-call-alias.jsonc), [`example-raw-contract-call-prediction-market.jsonc`](../examples/example-raw-contract-call-prediction-market.jsonc), [`example-raw-contract-call-voting.jsonc`](../examples/example-raw-contract-call-voting.jsonc) |
| [DEX: Takaslar ve Likidite](070-dex-swaps-and-liquidity.md) | [`example-dex-swap.jsonc`](../examples/example-dex-swap.jsonc) |

**Tam stratejiler:** yedi [tarif](090-recipes/README.md) `recipe-*.jsonc` profilleri olarak gelir; ikisi tahmin piyasası vault'larında (Polymarket, Kalshi, Limitless) çalışır. Herhangi bir profili kopyalayın ve önce [sahte modda](../140-glossary.md#sahte-mod-fake-mode) çalıştırın. Sahte mod yalnızca emirleri değil, bir hesabı değiştiren her aksiyonu tutar: her biri denetimlerini yapar, başarılı döner ve hiçbir şey göndermez; böylece bir sonraki tur aynı hedefe doğru yeniden çalışır. Sanal spot emirler piyasa fiyatlarına ulaştığında gerçekleşir, ancak pozisyonlar, borçlar, transferler, zincir çağrıları ve takaslar benzetilmez; dolayısıyla sanal bir çalıştırma bunlarda stratejinin ne kazanacağını değil, neye karar verdiğini gösterir. Sanal bir çalıştırma 24 saat sonra, ya da `fakeModeHours` sonunda durur. `fakeMode`'u yalnızca konsol beklediğiniz gibi okuduğunda `false` yapın.
