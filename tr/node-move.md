<!-- breadcrumb -->
[Ana Sayfa](Home) › [Dönüştür](nodes-transform) › Taşı

‹ Önceki: [Dönüştür](nodes-transform) | Sonraki: [Öteleme XY](node-translate-xy) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-move.png" width="60" alt="Taşı düğümü simgesi">&nbsp;&nbsp;&nbsp;Taşı (düğüm)</h1>

*Geometriyi bir nereden→nereye vektörü boyunca adımlarla kopyala (n kopya); Öteleme XY'nin geometri-vektör ikizi.*

<p align="center"><a href="../images/tr/diagrams/node-move-effect.png"><img src="../images/tr/diagrams/node-move-effect.png" width="520" alt="Taşı etkisi: bir Nereden-Nereye vektörü boyunca adımlanan bir L şekli tekrarlanan kopyalar oluşturuyor, orijinal nötr mürekkeple ve taşınan kopyalar vurgu renginde."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-move.png"><img src="../images/tr/diagrams/node-move.png" width="334" alt="Taşı düğümü şeması"></a></p>

**Kategori:** [Dönüştür](nodes-transform) · **Ekle menüsü:** Dönüştür ▸ Taşı


## Girişler

- **Geometri** (herhangi) — kopyalara adımlanacak şekil.
- **Nereden** (nokta) — adım vektörünün başlangıcı.
- **Nereye** (nokta) — adım vektörünün sonu; adım Nereye − Nereden'dir.
- **Adet** (sayı) — kaç kopya yapılacağı; k. kopya adımın k katı kadar kaydırılır.
- **Orijinali koru** (açık/kapalı) — orijinali de kopyalarla birlikte tutar.

## Çıkışlar

- **Geometri** (herhangi) — kopyalar bir liste olarak, her biri kendi grubunda.

## İlgili

- **Modelleme görünümünde:** [Taşı](transform-move) — aynı taşımayı doğrudan tuval üzerinde uygulayın.
