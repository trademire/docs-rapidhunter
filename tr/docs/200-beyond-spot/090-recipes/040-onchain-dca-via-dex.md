# DEX Üzerinden Zincir Üstü DCA

Doğrudan zincir üstünde, bir program dahilinde sabit miktarda USDC takas ederek ETH'ye maliyet ortalaması (DCA) yapın — gas pahalı olduğunda veya fonlar azaldığında alımı atlayarak.

## Profil

Çalıştırılabilir: [`recipe-onchain-dca-via-dex.jsonc`](../../examples/recipe-onchain-dca-via-dex.jsonc). 100 USDC → ETH, saatte en fazla bir kez.

## Ayrıntılı inceleme

- **Zincir vault'u + havuz.** Bir `ethereum` vault'u, token'ları ve bir Uniswap V3 USDC/ETH [havuzunu](../070-dex-swaps-and-liquidity.md#havuzları-tanımlama--dexstatepools) tanımlar.
- **Alım.** `actionsDex.dcaBuyEth`, 50 bps kayma üst sınırı ve 120 sn son tarih ile 100 USDC'lik bir [`swapImmediate`](../070-dex-swaps-and-liquidity.md#takaslar--swapimmediate-olay-biçimli)'dir.
- **Zamanlama.** `swapImmediate` olay biçimlidir — durum ona her yönlendiğinde tetiklenir. `rateLimitations.hour: 1` üst sınırı "her turu" "saatte bir kez"e çevirerek DCA temposunu verir. Durum `check`'i, gas pahalı olduğunda alımı atlayan bir **metrik** koşuludur (`gasPrice.current <= 35`).
- **Havuz kapsamı.** Havuz kapsamı `default` adlı durumda başlar (`stateBegin` bloğu yok).

## Ayar düğmeleri

- **`amountValue`** — alım başına boyut.
- **Tempo** — `rateLimitations.hour` / `day` DCA sıklığını belirler (örn. günlük için `day: 1`).
- **`slippageBps`** ve `check`'teki gas eşiği — alım başına ne kadar fiyat etkisi ve gas'a tolerans gösterdiğiniz.

## Hata modları

- **Sel oluyor.** `hour` hız sınırı ve geçitler olmadan, olay biçimli bir takas her tur tetiklenir. Program aksiyonda değil, `rateLimitations`'ta yaşar.
- **İzin (allowance).** Havuzun router'ının USDC çekmesine izin verilmiş olmalıdır. Takaslar izin nedeniyle geri alınıyorsa, ilk takastan önce router için tek seferlik bir [`approve`](../050-blockchain-wallets.md#değer-gönderme-olay-biçimli) aksiyonu ekleyin.
- **İnce havuzlar / yüksek kayma.** Likit olmayan bir havuzda dar bir `slippageBps` yalnızca atlar — onu genişletin veya daha derin bir havuz seçin.
