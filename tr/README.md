# TradeMire Rapid Hunter

TradeMire Rapid Hunter, sabit ya da dinamik olarak birden fazla varlıkta kapışabilen yüksek hızlı bir stratejidir. Özelleştirilebilir profili sayesinde kullanıcılar kendi metriklerini, limitlerini, aksiyonlarını ve durumlarını tanımlayabilir; böylece hedef kripto borsada istedikleri strateji davranışını büyük ölçekte gerçekleştirebilirler. Bu kılavuzun amacı, hiçbir programlama bilgisi gerekmeden tamamen JSON formatında uygulanan stratejinin profil parametrelerini açıklamaktır. Aşağıdaki açıklamalarda çift eğik çizgi (`//`) ile başlayan metinler, ilgili parametrenin yorumudur.

> **Yeni misiniz?** Önce [Giriş](docs/005-introduction.md) sayfasını okuyun, ardından [Temel Kavramlar](docs/008-core-concepts.md)'ı, sonra [Başlangıç Rehberi](docs/012-getting-started.md)'ni uygulayın. Bu üç sayfa sizi sıfırdan çalıştırılabilir ilk profile götürür. Sonrasında gerçekçi strateji şablonları için [Tarifler](docs/015-recipes/README.md)'e göz atın. Takıldığınızda [SSS](docs/145-faq.md)'ye bakın. Başlık altında nasıl çalıştığını merak ediyorsanız [Mimari](docs/150-architecture.md) sayfasına gidin. [Sözlük](docs/140-glossary.md)'ü her zaman yanınızda bulundurun. Spot ötesinde işlem mi yapıyorsunuz — marjin, vadeli, fonlama veya zincir üstü? Bu, temel konularda rahat ettiğinizde [Bölüm II — Spot Ötesi](docs/200-beyond-spot/README.md)'nde ele alınır.

## İçindekiler

1. [Giriş](docs/005-introduction.md)
2. [Temel Kavramlar](docs/008-core-concepts.md)
3. [Genel Bakış](docs/010-overview.md)
4. [Başlangıç Rehberi](docs/012-getting-started.md)
5. [Tarifler](docs/015-recipes/README.md)
   1. [Düşüşte Al](docs/015-recipes/010-buy-the-dip.md)
   2. [Momentum Scalper](docs/015-recipes/020-momentum-scalper.md)
   3. [Bütçe Ölçeklendirmeli DCA](docs/015-recipes/030-dca-with-budget-scaling.md)
   4. [Risk Yönetimli Grid](docs/015-recipes/040-risk-managed-grid.md)
   5. [Borsalar Arası Kopukluk](docs/015-recipes/050-cross-exchange-dislocation.md)
6. [Portföy Varlığı ve Alış/Satış Aktivasyonu](docs/020-portfolio-and-activation.md)
7. [Varlıklar ve Bütçe](docs/030-assets-and-budget.md)
8. [Metrikler](docs/040-metrics/README.md)
   1. [Sabit Metrikler](docs/040-metrics/010-constant-metrics.md)
   2. [Basit Metrikler](docs/040-metrics/020-simple-metrics.md)
   3. [Platform Metrikleri](docs/040-metrics/025-platform-metrics.md)
   4. [Platform Metrikleri Referansı](docs/040-metrics/026-platform-metrics-reference.md)
   5. [Türetilmiş Metrikler](docs/040-metrics/030-derived-metrics.md)
   6. [Fonksiyonel Metrikler](docs/040-metrics/040-functional-metrics.md)
   7. [Zamansal Metrikler](docs/040-metrics/050-temporal-metrics.md)
   8. [Alternatif Metrikler](docs/040-metrics/060-alternative-metrics.md)
   9. [Final Metrikler](docs/040-metrics/070-final-metrics.md)
9. [Limitler](docs/050-limits.md)
10. [Emir Dağılımları](docs/060-order-distributions.md)
11. [Aksiyonlar](docs/070-actions.md)
12. [Durumlar ve Başlangıç](docs/080-states-and-start.md)
13. [Özel Skorlama](docs/090-custom-scoring.md)
14. [Hız Sınırlandırmaları](docs/100-rate-limitations.md)
15. [Hata Yönetimi](docs/110-error-handling.md)
16. [Konsol Ayarları](docs/120-console-settings.md)
17. [Raporlama](docs/130-reporting.md)
18. [Sözlük](docs/140-glossary.md)
19. [SSS](docs/145-faq.md)
20. [Mimari](docs/150-architecture.md)

> **Spot ötesinde mi işlem yapıyorsunuz?** Bu sayfanın sonundaki **[Bölüm II — Spot Ötesi](docs/200-beyond-spot/README.md)**'ne (ileri düzey) bakın.

## Örnekler

Her çalıştırılabilir profil [`docs/examples/`](docs/examples/) altında yer alır:

- [`first-profile.jsonc`](docs/examples/first-profile.jsonc) — [Başlangıç Rehberi](docs/012-getting-started.md)'nde inşa edilen profil.
- [`recipe-buy-the-dip.jsonc`](docs/examples/recipe-buy-the-dip.jsonc) — bkz. [Düşüşte Al](docs/015-recipes/010-buy-the-dip.md).
- [`recipe-momentum-scalper.jsonc`](docs/examples/recipe-momentum-scalper.jsonc) — bkz. [Momentum Scalper](docs/015-recipes/020-momentum-scalper.md).
- [`recipe-dca-with-budget-scaling.jsonc`](docs/examples/recipe-dca-with-budget-scaling.jsonc) — bkz. [Bütçe Ölçeklendirmeli DCA](docs/015-recipes/030-dca-with-budget-scaling.md).
- [`recipe-risk-managed-grid.jsonc`](docs/examples/recipe-risk-managed-grid.jsonc) — bkz. [Risk Yönetimli Grid](docs/015-recipes/040-risk-managed-grid.md).
- [`recipe-cross-exchange-dislocation.jsonc`](docs/examples/recipe-cross-exchange-dislocation.jsonc) — bkz. [Borsalar Arası Kopukluk](docs/015-recipes/050-cross-exchange-dislocation.md).
- [`example-platform-indicators.jsonc`](docs/examples/example-platform-indicators.jsonc) — bkz. [Platform Metrikleri › Teknik göstergeler](docs/040-metrics/025-platform-metrics.md#teknik-göstergeler).

## Bölüm II — Spot Ötesi (ileri düzey)

> İsteğe bağlı ve tamamen eklemeli — yukarıdaki bölümler eksiksiz bir spot işlem kılavuzudur. Bu bölümler çoklu vault, marjin, vadeli, fonlama ve zincir üstü işlemi ekler. [Spot Ötesi genel bakış](docs/200-beyond-spot/README.md) ile başlayın.

- [Spot Ötesi — genel bakış](docs/200-beyond-spot/README.md)
  - [Vault'lar ve Hesap Türleri](docs/200-beyond-spot/010-vaults-and-account-types.md)
  - [Fonlama ve Transferler](docs/200-beyond-spot/020-funding-and-transfers.md)
  - [Marjin İşlemleri](docs/200-beyond-spot/030-margin-trading.md)
  - [Vadeli İşlemler ve Perpetualler](docs/200-beyond-spot/040-futures-and-perpetuals.md)
  - [Blok Zinciri Cüzdanları ve Transferler](docs/200-beyond-spot/050-blockchain-wallets.md)
  - [Kontrat Çağrıları](docs/200-beyond-spot/060-contract-calls.md)
  - [DEX: Takaslar ve Likidite](docs/200-beyond-spot/070-dex-swaps-and-liquidity.md)
  - [Tahmin Piyasaları](docs/200-beyond-spot/075-prediction-markets.md)
  - [Earn, Staking ve Lending](docs/200-beyond-spot/078-earn-staking-and-lending.md)
  - [Metrik ve Limit Referansı](docs/200-beyond-spot/080-metrics-and-limits-reference.md)
  - [Tarifler (İleri Düzey)](docs/200-beyond-spot/090-recipes/README.md)
    - [Hesaplar Arası Hazine](docs/200-beyond-spot/090-recipes/010-cross-account-treasury.md)
    - [Vadeli Kaldıraç Scalper](docs/200-beyond-spot/090-recipes/020-futures-leverage-scalper.md)
    - [Marjin Çift İşlemi](docs/200-beyond-spot/090-recipes/030-margin-pair-trade.md)
    - [DEX Üzerinden Zincir Üstü DCA](docs/200-beyond-spot/090-recipes/040-onchain-dca-via-dex.md)
    - [LP Yeniden Dengeleyici](docs/200-beyond-spot/090-recipes/050-lp-rebalancer.md)
    - [Tahmin Piyasaları: Saatlik Yukarı-Aşağı Momentumu](docs/200-beyond-spot/090-recipes/060-prediction-hourly-updown-momentum.md)
    - [Tahmin Piyasaları: Eşik Ortalamaya Dönüş](docs/200-beyond-spot/090-recipes/070-prediction-threshold-mean-reversion.md)

İleri düzey örnek profiller her bölümden bağlanır (ve [`docs/examples/`](docs/examples/) altında bulunur).
