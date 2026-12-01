# Türetilmiş Metrikler
Türetilmiş metrikler, kullanıcıların mevcut parametre değerlerini değiştirerek basit metrikleri özelleştirmesini sağlar; ayrıca birkaç ek parametreyle başka varlıklarda ve marketlerde ölçüm yapmak için de kullanılabilirler. Örnek bir yapı aşağıda verilmiştir:

```jsonc
"metricsDerived": {
  "depthSideCurrentAvgPrice5": {          // Keyfi olarak "depthSideCurrentAvgPrice5" adında türetilmiş bir metrik tanımla
    "use": "depthSideCurrent.avg_price",  // Özelleştirilecek hedef olarak "depthSideCurrent.avg_price" basit metriğini kullan
    "override": {                         // Özelleştirilecek parametre kümesi burada tanımlanır
      "rankStart": 2,                     // Sıra başlangıcını 2 olarak değiştir
      "rankEnd": 3,                       // Sıra bitişini 3 olarak değiştir
      "count": 2,                         // [İsteğe bağlı] Sıra başlangıcından itibaren en fazla 2 seviyeyi kapsa (1 ile 1000 arası); sınır istemiyorsanız yazmayın
      "my": false,                        // Kendi emirlerimi dahil etme
      "others": true,                     // Diğerlerinin emirlerini dahil et
      "targetAsset": "ETH",   // [İsteğe bağlı] Tanımlanmazsa hedef varlık otomatiktir ve o anki varlığın sembolünü alır; aksi hâlde sabit biçimde belirli bir sembole zorlanır
      "targetMarket": "BTC"   // [İsteğe bağlı] Tanımlanmazsa hedef market otomatiktir ve o anki portföy varlığının sembolünü alır (örn. USDT); aksi hâlde sabit biçimde belirli bir sembole zorlanır. targetAsset/targetMarket sembol çifti, metrik için hedef bir alım-satım çifti tanımlar.
    }
  }
},
```

> **Bir rota `override` içine aittir.** `route` anahtarını türetilmiş metriğin en üstünde, `use` yanında yazmak yüklemede reddedilir. Orada onu okuyan bir şey yoktur; `override` içinde ise alttaki basit metriğe ulaşır ve kastettiğiniz işi yapar - okumanın geldiği vault'u, hesap türünü veya kontratı adlandırır.

Yukarıda belirtildiği gibi `"override": {...}` yapısı, kullanıcıların basit metriklerin parametrelerini değiştirmesine olanak tanır; böylece basit metriklerin farklı yapılandırmalarına dayanan birden fazla metriğe sahip olabilirler. Hiçbir parametresi olmayan basit metrikler (örneğin `marketSummary` grubundaki `bestBid` yalnızca `true` değerini alır), aşağıda açıklanan hedef varlık ve market (isteğe bağlı) dışında hiçbir özelleştirme gerektirmez.

[Platform metrikleri](025-platform-metrics.md) de geçerli birer `use` hedefidir; dolayısıyla önceden tanımlanmış bir platform metriği, parametrelerinden biri değiştirilerek buraya kopyalanabilir. Bir platform metriğinin mekânının bu yolla değiştirilemeyeceğini unutmayın: mekânı platform metriğinin kendisinin tanımlandığı yerde sabitleyin ve ikinci bir mekâna ihtiyacınız varsa ikinci bir platform metriği tanımlayın.

## Hedef Varlık ve Market Özelleştirmesi
Basit ve türetilmiş metrikler, hedef varlık ve market özelleştirilmediğinde, kapışma turundaki o anki varlığın sembolünü ve portföyün marketini (örn. USDT marketi) otomatik olarak alır. Yukarıdaki örnekte olduğu gibi belirtilirse (metrik, verisini `ETH/BTC` pazarından toplamaya zorlanmıştır), kullanıcılar belirli bir varlık ve markete bakabilir ve böylece daha karmaşık stratejiler tasarlayabilirler.

İsteğe bağlı olan bu parametreler, yani `"targetAsset"` ve `"targetMarket"`, türetilmiş bir metrik tanımlanırken şu metrik ya da metrik gruplarında kullanılabilir:
- `balance.avgBuyPrice` metriği
- yalnızca `"targetAsset"` alan `balance.available`, `balance.held`, `balance.total` ve onların dönüştürülmüş biçimleri: sabitlendiklerinde o varlığı her kapsamda okurlar, başka bir varlığın yüründüğü varlık kapsamında da
- `ordersSideCurrent`, `ordersSideCross`, `ordersSideBuy` ve `ordersSideSell` gruplarındaki tüm metrikler
- `depthSideCurrent`, `depthSideCross`, `depthSideBuy` ve `depthSideSell` gruplarındaki tüm metrikler
- `tradesSideCurrent`, `tradesSideCross`, `tradesSideBuy` ve `tradesSideSell` gruplarındaki tüm metrikler
- `exchange.volumeOfCompetingAssets`, `exchange.volumeOfFeasibleAssets`, `exchange.volumeOfSelectedAssets`, `exchange.volumeOfUnselectedAssets` metriklerinde ise yalnızca `"targetMarket"` parametresi dikkate alınır.

## Hedef Vault
Basit ya da türetilmiş bir metrik, stratejinin varsayılan vault'undan okur. Profilin başka bir vault'undan okumak için onu, [`vaults` bloğundaki](../200-beyond-spot/010-vaults-and-account-types.md#vaultları-tanımlama--vaults-bloğu) o vault'un alias'ına sabitleyin. Aynı sabitlemenin iki yazımı vardır, `targetVault` ve `route` içindeki `vault`; ikisi de `override` içine yazılır:

```jsonc
"metricsDerived": {
  "polyBestBid": {                        // Aynı varlığın en iyi alış fiyatı, "poly" alias'lı vault üzerinde okunur
    "use": "marketSummary.bestBid",
    "override": {
      "route": { "vault": "poly" }        // "targetVault": "poly" ile aynı
    }
  }
},
```

İkisini birlikte yazmak, aynı alias'ı adlandırdıkları sürece kabul edilir; iki farklı vault adlandırmak profil yüklenirken reddedilir. Profilin hiçbir vault'uyla eşleşmeyen bir alias da reddedilir. Aynı sabitleme basit bir metrikte de, onun kendi ayarlarına yazılarak çalışır (bkz. [Basit Metrikler](020-simple-metrics.md#başka-bir-vaulttan-okumak)).

`targetMarket` adlandırmayan, başka bir vault'taki bir okuma, o vault'un portföy varlığında marketleri varsa portföy varlığında, yoksa profilin `markets` listesinde yazıldığı sırayla vault'un kote ettiği ilk markette kote edilir; bu, vault'un profil yüklenirken listelediği marketlere göre belirlenir. Hiçbirinde kote etmeyen bir vault portföy varlığını korur. Böylece `markets` listesi `USDC`'yi de sayan bir Kalshi profilinde (portföy varlığı USD), bir Polymarket vault'una sabitlenmiş bir okuma, adlandırmadan sonucun USDC marketini okur. Yazılmış bir `targetMarket` yazıldığı gibi kullanılır ve profilin `markets` listesinden biri olmalıdır. Vault'lar arasında hiçbir sembol eşleştirmesi uygulanmadığından varlık diğer vault'ta aynı adla okunur: diğer mekânın yazımı farklıysa `targetAsset`'i ona sabitleyin.
