# LP Yeniden Dengeleyici

Yoğunlaştırılmış likidite sağlayarak işlem ücretleri kazanın ve pozisyonu otomatik olarak **aralıkta** tutun — fiyat banttan uzaklaştığında yeniden aralıklayarak.

> **Likidite ekleme henüz kullanılamıyor**, bu yüzden bu tarif bugün çalıştırılacak bir şey değil, bir tasarım referansıdır. Bir likidite hedefini havuzun aldığı iki token miktarına çevirmek havuzun fiyatını ve bandının sınırlarını gerektirir; bu henüz işlenmedi. Bir ekleme, zincire gönderilip geri alınmak yerine bir mesajla reddedilir. Likidite çıkarma çalışır. Bkz. [DEX](../070-dex-swaps-and-liquidity.md#likidite-pozisyonları--lppositions--liquidity-fiili-hedef-biçimli).

## Profil

Çalıştırılabilir: [`recipe-lp-rebalancer.jsonc`](../../examples/recipe-lp-rebalancer.jsonc). Portföyün ~%40'ında, %5 aralıkla, %10 sapmada yeniden aralıklayan bir Uniswap V3 USDC/ETH pozisyonu.

## Ayrıntılı inceleme

- **Tek bir LP hedefi.** [`dexState.lpPositions.core`](../070-dex-swaps-and-liquidity.md#likidite-pozisyonları--lppositions--liquidity-fiili-hedef-biçimli) `liquidityValue: "40%"`, `rangeWidth: "5%"` ve `rebalanceWhenDriftPct: 10` tanımlar.
- **İdempotent yakınsama.** `actionsDex.syncLiquidity` (`liquidity` fiili) hedefe ulaşmak için likidite eklemek veya çıkarmak ve fiyat %10'u aştığında yeniden aralıklamak (çıkar + yeni bir bantta yeniden ekle) için tasarlanmıştır. Hedef içinde hiçbir şey yapmaz. Bugün yalnızca çıkarma yarısı çalışır; bir ekleme reddedilir.
- **Gas farkında.** Durum `check`'i, gas 40 gwei'in üzerindeyken tüm likidite işini erteleyen bir metrik koşuludur (`gasPrice.current <= 40`); böylece gas'a, ücretlerin değdiğinden fazlasını ödemezsiniz.
- **Görünürlük.** `dexLpPosition.isInRange` / `feesEarned` ve `dexPool.currentPriceTick` konsol için okunur.

## Ayar düğmeleri

- **`liquidityValue`** — ne kadar sermaye ayrılacağı.
- **`rangeWidth`** — daha dar aralıklar, aralıktaki dolar başına daha fazla ücret kazanır ama daha çabuk aralık dışına düşer.
- **`rebalanceWhenDriftPct`** — yeniden aralıklamadan önce fiyatın ne kadar gezinebileceği; daha düşük = daha sıkı takip, daha fazla gas.
- **Gas tavanı** — acele varsa yükseltin, daha cimri olmak için düşürün.

## Hata modları

- **Yeniden aralıklama çalkalanması.** Düşük bir `rebalanceWhenDriftPct` ile dar bir `rangeWidth` sürekli yeniden aralıklar ve her yeniden aralıklama gas'a mal olur. İkisini dengeleyin.
- **`rangeWidth` yok sayılıyor.** Yalnızca yoğunlaştırılmış-likidite havuzları için geçerlidir (Uniswap / PancakeSwap / SushiSwap v3, Uniswap v4, Raydium CLMM, Orca Whirlpool); v2 tarzı havuzlarda etkisi yoktur.
- **Geçici kayıp (impermanent loss).** Likidite sağlamak bedava para değildir — trend halindeki bir piyasa sizi tutmaktan daha kötü durumda bırakabilir. Ücretlerin bunu aşması gerekir.
- **Metrik kullanılabilirliği.** Protokol başına LP analizleri hâlâ yaygınlaştırılıyor; `dexLpPosition` alanlarını olabilecek-en-iyi olarak değerlendirin ve pozisyonun kendi yakınsamasına güvenin. Bkz. [referans](../080-metrics-and-limits-reference.md#kullanılabilirlik-özeti).
- **Eklemeler reddediliyor.** Bir likidite hedefi canlı olanın üzerinde durduğu sürece her tur, ekleme yapmak yerine bir mesajla reddeder. Hiçbir şey gönderilmez ve gas harcanmaz, ama pozisyon hiç dolmaz.
