<!-- breadcrumb -->
[Ana Sayfa](Home) › [Dönüştür](nodes-transform) › PlaceVariant

‹ Önceki: [Yerleştir](node-place) | Sonraki: [RotateVariant](node-rotatevariant) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-placevariant.png" width="60" alt="PlaceVariant düğümü simgesi">&nbsp;&nbsp;&nbsp;PlaceVariant (düğüm)</h1>

*Bir Koleksiyon'un bir üyesini her siteye damgala, Dizin'e göre seçilir (0 tabanlı, döngüsel).*

<p align="center"><a href="../images/tr/diagrams/node-placevariant-effect.png"><img src="../images/tr/diagrams/node-placevariant-effect.png" width="540" alt="PlaceVariant etkisi: 3 üyeli bir koleksiyon (üçgen, kare, beşgen, 0-1-2 dizinli), 3'e 2'lik bir ızgara boyunca site başına bir üye damgalanmış, dizin döngüye girerek her siteye farklı bir varyant düşüyor."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-placevariant.png"><img src="../images/tr/diagrams/node-placevariant.png" width="334" alt="PlaceVariant düğümü şeması"></a></p>

Site başına farklı bir varyant için Dizin'e bir Rastgele Nokta-başına alanı bağla (kafes hücresi başına bir döşeme); düz bir sayı her siteye aynı üyeyi verir. Döndürme/Ölçek, her biri kopyanın indiği yerde örneklenen bir sayı ya da bir değer alanı alır

**Kategori:** [Dönüştür](nodes-transform) · **Ekle menüsü:** Dönüştür ▸ PlaceVariant


## Girişler

- **Koleksiyon** (herhangi) — seçilecek üyeler kümesi.
- **Noktalar** (nokta) — hedef siteler; her birine bir üye iner.
- **Dizin** (herhangi) — hangi üyenin damgalanacağı (0 tabanlı, döngüsel); bir sayı, site başına bir çekiliş için bir alan, ya da bir **liste** (site başına bir dizin).
- **Taban Noktası** (nokta) — seçilen üyenin her siteye inen yeri; varsayılan olarak ağırlık merkezidir.
- **Döndürme°** (herhangi) — taşımadan önce taban etrafında döndür; bir sayı, kopyanın indiği yerde örneklenen bir değer alanı, ya da bir **liste** (kopya başına bir tane).
- **Ölçek** (herhangi) — taşımadan önce taban etrafında yeniden boyutlandır; bir sayı, kopyanın indiği yerde örneklenen bir değer alanı, ya da bir **liste** (kopya başına bir tane).

## Çıkışlar

- **Geometri** (herhangi) — damgalanan kopyalar bir liste olarak, her biri kendi grubunda.

## Dizin girişi — tek bir üye mi, site başına bir çekiliş mi

**Dizin** (*herhangi* türünde), kablolu **Koleksiyon**'un hangi üyesinin her siteye düştüğünü seçer:

- **Bir sayı** — her site o tek üyeyi damgalar (0 tabanlı; döngüye girer, negatifler sondan sayar).
- **Bir Rastgele "Nokta-başına" alanı** — her site kendi dizinini bağımsız olarak çeker, böylece her kafes hücresi farklı bir varyant alır.
- **Başka herhangi bir değer alanı** — site başına örneklenir, böylece uzamsal bir desen üyeyi seçer.

**Döndürme°** ve **Ölçek**, [Yerleştir](node-place)'inkiler gibi davranır: bir sayı tekdüze uygulanır, bir değer alanı ise her kopyanın indiği yerde örneklenir.

## İlgili

- [Yerleştir](node-place) — tek şekilli sürüm · [RotateVariant](node-rotatevariant) · [MirrorVariant](node-mirrorvariant) · [RotateMirrorVariant](node-rotatemirrorvariant) — aynı fikrin döndürme ve yansımayla hali.
- [Topla](node-collect) — Koleksiyon'u oluştur · [Rastgele](node-random) — **Dizin** üzerinden site başına farklı bir üye · [Listeler ve koleksiyonlar](lists-collections)
