# Hesaplar Arası Hazine

Bir işlem cüzdanını, fonlama cüzdanından beslenen — ve oraya geri süpürülen — bir hedef çalışma bakiyesinde tutun. Masada her zaman kullanılacak sermaye bulunur, hiçbir şey atıl kalmaz ve bir hareket yalnızca bakiye bir tolerans bandının dışına saptığında gerçekleşir.

## Profil

Çalıştırılabilir: [`recipe-cross-account-treasury.jsonc`](../../examples/recipe-cross-account-treasury.jsonc). Hedef: spot cüzdanda yaklaşık 5000 USDT.

## Ayrıntılı inceleme

- **Vault ve kovalar.** Bir CEX vault'u, [`accountTypes`](../010-vaults-and-account-types.md#accounttypes-bloğu--kullanım-üst-sınırları) içinde `funding` ve `spot` tanımlar.
- **Tek bir çift yönlü transfer.** [`keepSpotAt`](../020-funding-and-transfers.md#para-taşıma--actionstransfer), `funding`'den çekilerek `spot`'ta 5000 USDT'yi hedefler; `side: "either"` ile — spot düşükken üste tamamlar ve yüksekken fazlalığı geri döndürür. Spot hedefin 100 birimi içindeyken hiçbir şey taşımaz.
- **Bir metrik geçidi.** `accountType` kapsamı, `check`'i bir metrik koşulu olan (`accountBalance.total >= 0` — "bakiyeler bilindiğinde harekete geç") `default` adlı durumda başlar; hiçbir `stateBegin` bloğu gerekmez. Okuma `"targetAsset": "USDT"` ve `"route": { "accType": "spot" }` ile bildirilir: bu kapsamda hiçbir varlık yürünmez, dolayısıyla varlık olmadan okuma kullanılamaz olur, durum `onUnknown`'ı alır ve transfer hiç çalışmazdı. Transfer zaten bandı içinde sessiz kaldığından, check yalnızca yönetme iznidir — isterseniz buraya gerçek bir koşul koyun (örneğin, yalnızca sakin piyasalarda).

## Ayar düğmeleri

- **`target` / `tolerance`** — çalışma bakiyesi ve çevresindeki bant. Daha seyrek yeniden dengelemek için bandı genişletin.
- **`side`** — `either` spot'u hedefte her iki yönde tutar; `to-positive` yalnızca üste tamamlar.
- **Daha fazla kova** — marjin veya vadeli cüzdanları da yönetmek için, başka bir `actionsTransfer` aksiyonu (kendi hedefiyle) ve onun için bir durum ekleyin. Her transfer bağımsızdır.

## Hata modları

- **Yanlış yöne taşıyor.** `side`'ı yeniden kontrol edin: `to-positive` yalnızca doldurur, `from-positive` yalnızca boşaltır, `either` ikisini de yapar.
- **Sürekli çalkalanma.** Normal bakiye dalgalanması için fazla dar bir `tolerance` her tur transfer eder — onu genişletin.
- **Hiçbir şey olmuyor.** `capTransferMain2Main`'in vault'un `requires`'ında olduğunu doğrulayın.
