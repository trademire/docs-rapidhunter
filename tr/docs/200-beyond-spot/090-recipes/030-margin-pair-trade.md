# Marjin Çift İşlemi

Aynı çapraz marjin hesabında bir varlıkta long, diğerinde short olun — piyasa yönü yerine aralarındaki *makas* üzerine piyasa-nötr bir bahis. Burada: BTC long, ETH short.

## Profil

Çalıştırılabilir: [`recipe-margin-pair-trade.jsonc`](../../examples/recipe-margin-pair-trade.jsonc).

## Ayrıntılı inceleme

- **Borçlanma yoluyla short.** Tutmadığınız şeyi satamazsınız, dolayısıyla short bacak ETH üzerinde bir [`borrowed`](../030-margin-trading.md#borçlanma-hedefleri--borrowed-bloğu) hedefiyle başlar (`actionsBorrow.reconcileEth`). Borçlanıldıktan sonra ETH satılabilir.
- **Varlık başına tek bacak, etiketlerle sabitlenmiş.** `fixed.tags`, BTC'yi `longLeg` ve ETH'yi `shortLeg` olarak etiketler. [`stateBegin.asset.tags`](../010-vaults-and-account-types.md#kapsam-başına-durum-makinesi-girişi) haritası (varlık kapsamı) BTC'nin alış yönünü `doLong`'a gönderir; ETH için ise alış-yönü taramasında borçlanmayı uzlaştırır (`doBorrow`) ve satış-yönü taramasında ETH'yi short satar (`doShort`). Kullanılmayan yönler bir `idle` durumuna gider. Her durum `check`'i bir **metrik** koşuludur (`marketSummary.bestBid`/`bestAsk`), asla bir limit değil.
- **Marjin emirleri.** `longBtc` ve `shortEth` sıradan [kapışma aksiyonlarıdır](../../070-actions.md), yalnızca `accType: "margin-cross"`'a yönlendirilmiş.
- **Sağlık geçidi.** Borçlanmanın `default` durumu `marginHealth.marginLevel > 1.5` koşulunu kontrol eder; böylece paylaşılan teminat inceldiğinde geri çekilir, borsa okumayı bildirmediğinde ise `misc.skip` üzerinde bekler.

## Ayar düğmeleri

- **Çift** — farklı bir makasta işlem yapmak için etiketlenen varlıkları ve borçlanılan varlığı değiştirin.
- **`borrowed.target`** — short bacağı boyutlandırır; `maxAmount` kesin tavandır.
- **Bacak bütçeleri** (`budget.default.compete`) ve limit ofsetleri — her bacağın ne kadar agresif fiyat verdiği.
- **Sağlık tabanı** — paylaşılan teminatta daha geniş bir güvenlik payı için onu yükseltin.

## Hata modları

- **Short bacak hiç açılmıyor.** Short olmak borçlanma kapasitesi ve `capMarginCross` gerektirir; `borrowed` uzlaştırmasının tetiklendiğini ve `marginThin`'in kalıcı olarak doğru olmadığını kontrol edin.
- **Paylaşılan likidasyon.** Çapraz marjin teminatı her iki bacakta birleştirir — *herhangi* bir varlıktaki keskin bir hareket hesabı tehdit edebilir. Kaldıracı örtük-düşük tutun ve `marginHealth`'i izleyin.
- **Her iki taraf da aktif.** Short bacak için `useSellSide` `true` olmalıdır; her varlığı tek bir bacakta tutan şey `idle` durumudur.
