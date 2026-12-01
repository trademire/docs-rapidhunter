# Tarifler (İleri Düzey)

Eksiksiz, çalıştırılabilir **Spot Ötesi** stratejilerinin bir yemek kitabı. Her biri [Bölüm II](../README.md)'deki yapı taşlarını çalışan bir profilde birleştirir; gerekçe, ayrıntılı inceleme, çevirmeye değer ayar düğmeleri ve dikkat edilecek hata modlarıyla birlikte.

Onları [spot tarifleri](../../015-recipes/README.md) gibi kullanın: profili kopyalayın, konsol beklediğiniz gibi okuyana kadar [sahte modda](../../140-glossary.md#sahte-mod-fake-mode) çalıştırın, ardından `fakeMode`'u `false` yapın.

## Bir başlangıç noktası seçin

| Tarif | Alan | Neyi gösterir |
| --- | --- | --- |
| [Hesaplar Arası Hazine](010-cross-account-treasury.md) | Transferler | `actionsTransfer` ile spot / marjin / perp'ler arasında hedef tahsisleri tutma |
| [Vadeli Kaldıraç Scalper](020-futures-leverage-scalper.md) | Vadeli | Likidasyon ve kaldıraç korumalarıyla korunan kaldıraçlı bir perpetual long |
| [Marjin Çift İşlemi](030-margin-pair-trade.md) | Marjin | Çapraz marjinde bir varlıkta long, diğerinde (borçlanma yoluyla) short |
| [DEX Üzerinden Zincir Üstü DCA](040-onchain-dca-via-dex.md) | Zincir + DEX | Gas'a bağlı, zamanlanmış USDC→ETH takasları |
| [LP Yeniden Dengeleyici](050-lp-rebalancer.md) | DEX | Bir Uniswap V3 likidite pozisyonunu koruma ve yeniden aralıklama |
| [Tahmin: Saatlik Yukarı-Aşağı Momentumu](060-prediction-hourly-updown-momentum.md) | Tahminler | Saatlik bir BTC yukarı-aşağı kontratının son bölümünde olasılık sürüklenmesini sürme |
| [Tahmin: Eşik Ortalamaya Dönüş](070-prediction-threshold-mean-reversion.md) | Tahminler | Uzun vadeli eşik piyasalarında olasılık aşırı tepkilerini pasif alışlarla söndürme |

## Çalıştırmadan önce

- [Omurgayı](../010-vaults-and-account-types.md) ve tarifin alanına ait bölümü okuyun.
- Tarifin yetenekleri vault'unuzda etkinleştirilmiş olmalı ve tüm zincir varlıkları (adresler, token'lar, kontratlar, havuzlar) platform düzeyinde sağlanmış olmalıdır — profil bunları yalnızca tanımlar ve doğrular.
- Tahmin piyasası tarifleri, platform mağazasında eklenmiş bir tahmin vault'u gerektirir (sağlayıcı **polymarket**, **kalshi** ya da **limitless**); alım-satım çiftleri platformun tahmin listesinden gelir. Kurulum [Tahmin Piyasaları](../075-prediction-markets.md) bölümünde ele alınır; kazançları vault'tan talep etmek Polymarket'te Polygon RPC Link'ine, Limitless'ta Base RPC Link'ine ihtiyaç duyar.
- Sayılar örnekleyicidir. Boyutları, hedefleri, kaldıracı ve toleransları kendi riskinize göre ayarlayın.

## Kurallar

- Tüm profiller `"fakeMode": true` ayarlar.
- Örneklerdeki adresler, havuz adresleri ve kontrat adresleri yer tutuculardır — bunları sağlanmış varlıklarınızla değiştirin.
- Her tarif, çalıştırılabilir profilini [`docs/examples/`](../../examples/) altında bağlar.
