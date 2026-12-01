# DEX: Takaslar ve Likidite

> **Ön koşul:** [Blok Zinciri Cüzdanları ve Transferler](050-blockchain-wallets.md). DEX çalışması bir zincir vault'unda, `pool` kapsamında çalışır ve `capChainDexSwap` / `capChainDexLiquidity` yeteneklerini gerektirir.

Bir zincir vault'unda Rapid Hunter merkeziyetsiz borsalarda işlem yapabilir: bir token'ı bir başkasıyla **takas etme** (yarı-piyasa-emri) ve yakınsanmış bir pozisyon olarak **likidite sağlama**. Diğer zincir varlıkları gibi, havuzlar da platform düzeyinde sağlanır; profil bunları tanımlar ve doğrular.

## Havuzları tanımlama — `dexState.pools`

```jsonc
"dexState": {
  "eth": {                                  // zincir-vault alias'ına göre anahtarlanır
    "pools": {
      "uniUsdcEth": {
        "poolAddress": "0x8ad599c3A0…",
        "label":       "uniV3 USDC/ETH 0.05%",
        "protocol":    "uniswap-v3",        // aşağıdaki desteklenen protokollere bakın
        "tokenA":      "usdc",              // chainState.trackedTokens'tan token alias'ları
        "tokenB":      "eth"
      }
    },
    "lpPositions": { /* aşağıdaki Likidite'ye bakın */ }
  }
}
```

`tokenA` / `tokenB`, `chainState.trackedTokens` içinde tanımlanan token alias'larıdır. `protocol`, aşağıdaki tanımlayıcılardan biri olmalıdır — havuzunuz için **tam** adı kullanın (bilinmeyen bir değer başlangıçta reddedilir):

| Zincir ailesi | Desteklenen `protocol` değerleri |
| --- | --- |
| EVM AMM'leri | `uniswap-v2`, `uniswap-v3`, `uniswap-v4`, `pancakeswap-v2`, `pancakeswap-v3`, `sushiswap-v2`, `sushiswap-v3` |
| Solana | `raydium-cpmm`, `raydium-clmm`, `orca-whirlpool`, `jupiter` |

PancakeSwap ve SushiSwap **birinci sınıftır**, "Uniswap" olarak yapılandırılmaz — Uniswap tarzı AMM'ler olsalar da, motor her birini kendi router'ı üzerinden yönlendirir ve eşleşen matematiği kullanır; bu nedenle protokolü tam olarak adlandırın (örn. BSC'deki bir PancakeSwap V3 havuzu için `pancakeswap-v3`).

## Takaslar — `swapImmediate` (olay biçimli)

Bir takas, tıpkı bir piyasa emri gibi tek seferliktir. **Durum ona her yönlendiğinde tetiklenir**, dolayısıyla onu sonrasında doğru olmaktan çıkan bir koşula bağlayın (bir bakiye eşiği, bir fiyat bandı, bir bekleme süresi).

```jsonc
"actionsDex": {
  "swapUsdcToEth": {
    "verb":              "swapImmediate",
    "route":             { "vault": "eth" },
    "fromAddress":       "main",
    "dexIdentifier":     "uniswap-v3",       // takasın yapılacağı protokol
    "fromTokenContract": "usdc",             // token alias'ları
    "toTokenContract":   "eth",
    "amountStrategy":    "fixedQuantity", "amountValue": 500,
    "slippageBps":       30,                  // kabul edilebilir maksimum kayma, baz puan
    "deadlineSecs":      60                   // 60sn içinde dolmazsa geri al
  }
}
```

| Alan | Anlamı |
| --- | --- |
| `dexIdentifier` | Takasın yapılacağı protokol, örneğin `uniswap-v3`. Bir havuz alias'ı değildir - havuz aşağıdaki iki token kontratından bulunur. |
| `fromTokenContract` / `toTokenContract` | Giriş/çıkış bacakları için token alias'ları. |
| `amountStrategy` / `amountValue` | Girdi token'ından ne kadarının takas edileceği (`fixedQuantity`, `fixedNotional`, `fromMetric`, `fromExpression`). Hesaplanan ikisinin varlık kapsamı dışında neyi okuyabildiği için bkz. [Hesaplanmış miktarlar](030-margin-trading.md#hesaplanmış-miktarlar). |
| `slippageBps` | **Zorunlu.** Tolere edilen maksimum kayma, baz puan cinsinden. Motor bunu, havuzdan fiyatlanan bir *çıktı* tabanına çevirir. Bunsuz bir takasın hiçbir tabanı olmazdı, bu yüzden onu yazmayan bir profil yüklemede reddedilir. |
| `deadlineSecs` | İşlem son tarihi, saniye cinsinden. Yazılmazsa 600 varsayılır. |

## Likidite pozisyonları — `lpPositions` + `liquidity` fiili (hedef biçimli)

Bir LP pozisyonu **yakınsanmış bir kaynaktır**: istediğiniz likiditeyi tanımlarsınız ve strateji ona ulaşmak için ekler veya çıkarır.

```jsonc
"dexState": {
  "eth": {
    "pools": { /* yukarıdaki gibi uniUsdcEth */ },
    "lpPositions": {
      "uniV3UsdcEthCore": {
        "pool":        "uniUsdcEth",
        "fromAddress": "main",
        "target": {
          "liquidityStrategy":     "fixedNotional",  // vault portföyünün değeri/yüzdesi
          "liquidityValue":        "20%",
          "rangeWidth":            "5%",              // yoğunlaştırılmış-likidite bandı (V3/V4/CLMM); V2 için yok sayılır
          "rebalanceWhenDriftPct": 10                  // fiyat bant merkezinden %10 saptığında yeniden aralıkla
        }
      }
    }
  }
}
```

```jsonc
"actionsDex": {
  "syncLiquidity": { "verb": "liquidity", "route": { "vault": "eth" }, "lpPositions": ["uniV3UsdcEthCore"] }
}
```

Her tur, `liquidity` fiili canlı likiditeyi hedefle karşılaştırır ve canlı pozisyon hedefin üzerindeyken bir çıkarma gönderir. Hedef içinde hiçbir şey yapmaz.

> **Likidite ekleme henüz kullanılamıyor.** Yakınsanan büyüklük bir likidite miktarıdır; oysa havuza iki token'ının her birinden birer miktar verilmelidir ve birini diğerine çevirmek havuzun fiyatını ve bandının sınırlarını gerektirir. Bu henüz işlenmedi, dolayısıyla bir ekleme, zincire gönderilip gaz pahasına geri alınmak yerine bir mesajla reddedilir. Çıkarma çalışır. Canlı pozisyonun üzerindeki bir hedef bu yüzden, büyüklükler işlenebilene kadar her turda reddedilir; hedefi canlı olanın seviyesine ya da altına ayarlayın veya pozisyonu şimdilik havuzun kendi arayüzünden yönetin.

## DEX metrikleri

```jsonc
"metricsSimple": {
  "dexPool": {
    "priceTokenAPerB": true, "priceTokenBPerA": true,
    "reserveA": true, "reserveB": true,        // yoğunlaştırılmış-likidite havuzları için 0
    "currentPriceTick": true, "totalLiquidity": true, "feeBps": true, "volume24h": false
  },
  "dexLpPosition": {
    "tokenAAmount": true, "tokenBAmount": true, "valueInMain": true,
    "feesEarned": true, "isInRange": true       // 0/1, yalnızca V3+
  },
  "dexQuote": { "expectedOut": true, "priceImpactBps": true, "routeHops": false }
}
```

Bir `dexPool` okuması bir havuzla ilgilidir ve rotasındaki `poolAlias` ile adlandırılır. Bir `dexLpPosition` okuması bir likidite pozisyonuyla ilgilidir ve rotasındaki `poolAlias` havuzu değil pozisyonu (`lpPositions` girdisini) adlandırır. `pool` kapsamında rotanın dışarıda bıraktığı, vault'unu, havuzunu ve likidite pozisyonunu getiren yürünen birimden gelir; dolayısıyla pool kapsamındaki bir `check`'te yalın bir `dexPool.priceTokenAPerB` ya da `dexLpPosition.isInRange` yürünen pozisyonu okur. Başka yerlerde bunları rotada adlandırın, yoksa okuma kullanılamaz. Birini adlandıran bir rota her zaman kazanır.

**Fiyat etkisi bugün bir profilden korunamaz.** `dexQuote` grubunun tamamı bir taslaktır: `priceImpactBps` ve `expectedOut` tanımlıdır, ayrıştırılır ve sonra her turda kullanılamaz olarak okunur; çünkü geldikleri teklif önbelleğini dolduran bir şey yoktur. Bunlardan biri üzerine yazılan bir `check` asla geçmez, dolayısıyla bir takası zayıflatmaz - hiç gerçekleşmemesine yol açar.

Bir takası bugün gerçekten koruyan şey, takasın kendisindeki yürütme düzeyi `slippageBps` değeridir; onu borsa işlem anında uygular ve bu, profil tarafında bir koruma değildir. Varsayılanı bırakmak yerine onu bilerek ayarlayın. Durumu işe yarayan okumalar üzerine kapılayın - gaz ve takas edilecek miktar:

```jsonc
"check": "gasPrice.current <= 40 && chainHoldings.amountHuman > 600"
```

> **Adlandırılmış limit yardımcıları ve aksiyon limitleri reddedilir.** `slippageCap` ve diğer adlandırılmış yardımcılar ayrıştırılır ve denetlenir, ama onları işleyen bir şey yoktur; o yolla yazılan bir koruma bağlı görünür ve hiç devreye girmez. Böyle bir tanım yapan bir profil yüklemede reddedilir; `actionsDex`, `actionsChain`, `actionsBorrow` veya `actionsPosition` üzerindeki bir `limits` bloğu da öyle. Korumayı yukarıdaki gibi durum `check`'ine koyun. Varlık dışı bir `check`'in yalnızca bazı metrik ailelerini okuyabildiğini unutmayın - bkz. [varlık dışı bir durum kontrolünün okuyabildikleri](080-metrics-and-limits-reference.md#varlık-dışı-bir-durum-checki-neyi-okuyabilir).

> **Kullanılabilirlik.** Havuz fiyatları talep üzerine hesaplanır ve güvenilirdir. `dexQuote` grubu **değildir**: `expectedOut` ve `priceImpactBps`'in arkasında bir kaynak yoktur ve her turda kullanılamaz olarak okunur, bu yüzden hiçbirine asla bağlanmayın. Protokol başına LP-pozisyonu çekimi ve yerel fiyat oracle'ı hâlâ yaygınlaştırılıyor, dolayısıyla `dexLpPosition` alanları ve `volume24h` olabilecek-en-iyi düzeydedir. Üretim takaslarını, borsanın yürütmede uyguladığı `slippageBps` üzerine kurun. Bkz. [referans](080-metrics-and-limits-reference.md#yeni-metrik-grupları-metricssimple).

## Çözümlü örnek

[`example-dex-swap.jsonc`](../examples/example-dex-swap.jsonc) — fazla USDC'yi bir Uniswap V3 havuzunda ETH'ye dönüştürün, ancak yalnızca gas ucuz, fiyat etkisi kabul edilebilir ve takas etmeye değecek kadar USDC olduğunda.

## Nelere dikkat etmeli

- `swapImmediate` olay biçimlidir — bir geçit olmadan her tur takas yapar. "Bir oran tut" için `swapVia` ile holdings yakınsamasını (bkz. [Blok Zinciri Cüzdanları](050-blockchain-wallets.md#tutulan-bakiye-yakınsaması-hedef-biçimli)) veya bir LP pozisyonunu tercih edin.
- Bir takasın kendini koruyacağı bir fiyata ihtiyacı vardır. Üzerinden geçtiği havuz, `dexState`'inizin o protokol ve token çifti için tanımladığı havuzdur ve çıktının altındaki taban o havuzun kendi anlık görüntüsünden fiyatlanır. Anlık görüntü gelene kadar takas gönderilmez — korumasız gitmek yerine bir sonraki turu bekler.
- Bir takas ya da likidite değişikliği, bir kontrat çağrısında olduğu gibi, gönderen adresin zincirdeki son yazımının kesinleşmesini bekler; böylece henüz ona yetişmemiş bir bakiye okuması onu iki kez göndermez.
- Uniswap **v3** tarzı bir pozisyondan likidite çekmek, havuzun fiyatının o likidite için verdiğinin en az %0,5 eksiğini ister; böylece yolda tüm değeri için alınamaz. Havuzun fiyatı okunamadığında hiçbir şey gönderilmez.
- Bir token'ın Uniswap **v4** takası `approve` eylemi gerektirmez: vault önce Permit2'nin tam o miktarı almasına izin verir, sonra Permit2'ye router'ın onu otuz gün boyunca almasına izin verdirir. Her biri takasın yerine gönderilir ve beklenir; bu yüzden takasın kendisi bir iki tur sonra gider. Bir token'ın **v2** ya da **v3** takası ise token'ın router'a onaylanmasını hâlâ gerektirir (bkz. [Zincir Üstü DCA](090-recipes/040-onchain-dca-via-dex.md)).
- Sahip bu Permit2 izinlerine önce onay verir. Bir zincir vault'unun genel ayarlarında **Permit2 allowances**, *Ask me each time* (varsayılan), *Agree ahead for the tokens listed, ask for the rest* ya da *Agree to all of them ahead* olarak seçilir. Platformdan gönderilen bir takas ya da ekleme, formundaki *I agree to the Permit2 allowances this needs* kutusu işaretliyse kendi onayını taşır. Bir strateji soramaz; bu yüzden yalnızca önceden onaylanmış izinleri gönderir, diğerleri *Allowance not agreed* olarak reddedilir ve hiçbir şey gönderilmez. Gerekebilecek her izinden sonra hâlâ eksik okunan izinler yeniden gönderilmez.
- Her protokol ve token çifti için tam olarak bir havuz tanımlayın. Aynı üçlüye uyan iki havuz motora seçim yapacak bir yol bırakmaz; motor tahmin etmek yerine reddeder.
- Bir zincir miktarı oluşturulabilmeden önce token ondalıkları bilinmelidir. Meta verisi henüz okunmamış bir token'ın takası, transferi ya da onayı, varsayılan bir rakamla gönderilmek yerine bekletilir.
- `rangeWidth` yalnızca yoğunlaştırılmış-likidite havuzları için önemlidir — Uniswap / PancakeSwap / SushiSwap **v3**, Uniswap **v4**, Raydium **CLMM**, Orca Whirlpool; v2 tarzı havuzlar için yok sayılır.
- Havuzlar ve token'lar `dexState` / `chainState` içinde tanımlanmalı ve canlı vault'ta var olmalıdır.

## Sonraki

- [Tahmin Piyasaları](075-prediction-markets.md): spot çiftler olarak işlem gören Polymarket, Kalshi ve Limitless sonuçları.
- [Metrik ve Limit Referansı](080-metrics-and-limits-reference.md) — yeni metrik gruplarının ve limit yardımcılarının tam kataloğu.
