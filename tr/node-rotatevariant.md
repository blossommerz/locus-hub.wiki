<!-- breadcrumb -->
[Ana Sayfa](Home) › [Dönüştür](nodes-transform) › RotateVariant

‹ Önceki: [PlaceVariant](node-placevariant) | Sonraki: [MirrorVariant](node-mirrorvariant) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rotatevariant.png" width="60" alt="RotateVariant düğüm simgesi">&nbsp;&nbsp;&nbsp;RotateVariant (düğüm)</h1>

*PlaceVariant'ın dönel ikizi: her sitede, her kopyası bir Koleksiyon'un bağımsız bir üyesi olan, Taban etrafında döndürülmüş bir rozet basar.*

<p align="center"><a href="../images/tr/diagrams/node-rotatevariant.png"><img src="../images/tr/diagrams/node-rotatevariant.png" width="334" alt="RotateVariant düğüm şeması"></a></p>

Dizin'e bir Rastgele Nokta-başına alanı bağlayın ve her sitedeki her yaprak yeni bir çekiliştir (örn. her döşemenin rastgele olduğu bir p6 sayfası). Açı/Tekrar/Orijinali koru rozeti şekillendirir

**Kategori:** [Dönüştür](nodes-transform) · **Ekle menüsü:** Dönüştür ▸ RotateVariant


## Girişler

- **Koleksiyon** (herhangi) — seçilecek üyeler kümesi.
- **Noktalar** (nokta) — siteler; her birine bir rozet basılır.
- **Taban noktası** (nokta) — her üyenin etrafında döndüğü ve üzerine indiği nokta; bağlı değilse ağırlık merkezine varsayılır.
- **Açı°** (herhangi) — dönme yuvası başına derece; k. kopya k × Açı°'de oturur (pozitif saat yönünde döner).
- **Tekrar** (sayı) — rozet başına kaç döndürülmüş kopya olacağı.
- **Orijinali koru** (açık/kapalı) — 0. yuvadaki döndürülmemiş seçimi de dahil eder.
- **Dizin** (herhangi) — her yuvanın hangi üyeyi çektiği (0 tabanlı, döngüsel); bir sayı, kopya başına bir alan ya da bir **liste** (kopya başına bir dizin).

## Çıkışlar

- **Geometri** (herhangi) — rozet kopyaları bir liste olarak, her biri kendi grubunda.

## Dizin girişi — tek bir üye mi, kopya başına bir çekiliş mi

**Dizin** (*herhangi* türünde) her rozet kopyasında **Koleksiyon**'ın hangi üyesinin kullanılacağını seçer:

- **Bir sayı** — her kopya o tek üyeyi kullanır (0 tabanlı, döngüsel).
- **Bir Rastgele "Nokta-başına" alanı** — her kopya kendi üyesini bağımsız olarak çeker, site başına yeni bir varyant.

## İlgili

- [Döndür](node-rotate) — tek şekilli sürüm · [PlaceVariant](node-placevariant) · [MirrorVariant](node-mirrorvariant) · [RotateMirrorVariant](node-rotatemirrorvariant) — aynı fikrin yerleştirilmiş, yansıtılmış ya da her ikisi birden hali.
- [Topla](node-collect) — Koleksiyon'u oluştur · [Rastgele](node-random) — **Dizin** üzerinden kopya başına farklı bir üye · [Listeler ve koleksiyonlar](lists-collections)
