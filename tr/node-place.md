<!-- breadcrumb -->
[Ana Sayfa](Home) › [Dönüştür](nodes-transform) › Yerleştir

‹ Önceki: [Dizi: Yönlü](node-array-directed) | Sonraki: [PlaceVariant](node-placevariant) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-place.png" width="60" alt="Yerleştir düğümü simgesi">&nbsp;&nbsp;&nbsp;Yerleştir (düğüm)</h1>

*Bir geometrinin bir kopyasını bir listedeki her noktaya damgala; Taban Noktası her noktaya iner (bağlı değilse ağırlık merkezi).*

<p align="center"><a href="../images/tr/diagrams/node-place-effect.png"><img src="../images/tr/diagrams/node-place-effect.png" width="540" alt="Yerleştir etkisi: L şeklindeki tek bir geometri, 3'e 2'lik bir ızgaranın her noktasına değişmeden damgalanmış, orijinal nötr mürekkeple, damgalanan kopyalar vurgu renginde, her biri taban noktasıyla iniyor."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-place.png"><img src="../images/tr/diagrams/node-place.png" width="334" alt="Yerleştir düğümü şeması"></a></p>

Döndürme/Ölçek, taban noktası etrafında uygulanır ve her biri bir sayı ya da bir değer Alanı alır (kopyanın indiği yerde örneklenir)

**Kategori:** [Dönüştür](nodes-transform) · **Ekle menüsü:** Dönüştür ▸ Yerleştir


## Girişler

- **Geometri** (herhangi) — her noktaya damgalanacak şekil.
- **Noktalar** (nokta) — hedef siteler; her birine bir kopya iner.
- **Taban Noktası** (nokta) — kaynağın her noktaya inen yeri; varsayılan olarak ağırlık merkezidir.
- **Döndürme°** (herhangi) — taşımadan önce taban noktası etrafında döndür; bir sayı, kopyanın indiği yerde örneklenen bir değer alanı, ya da bir **liste** (kopya başına bir tane).
- **Ölçek** (herhangi) — taşımadan önce taban noktası etrafında yeniden boyutlandır; bir sayı, kopyanın indiği yerde örneklenen bir değer alanı, ya da bir **liste** (kopya başına bir tane).

## Çıkışlar

- **Geometri** (herhangi) — damgalanan kopyalar bir liste olarak, her biri kendi grubunda.

## Döndürme° ve Ölçek — sayı mı, alan mı

Hem **Döndürme°** hem **Ölçek**, *herhangi* türündedir ve kopya taşınmadan önce taban noktası etrafında uygulanır:

- **Bir sayı** — her kopya için aynı döndürme / ölçek.
- **Bir değer alanı** — her **hedef noktasında** örneklenir, böylece her kopya indiği yerdeki görüntüye göre döner ya da yeniden boyutlanır.

## İlgili

- [PlaceVariant](node-placevariant) — her sitede sabit tek bir şekil yerine bir Koleksiyon'un farklı bir üyesini damgala.
- [Dönüştür düğümleri](nodes-transform)
