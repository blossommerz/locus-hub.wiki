<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Türe göre ayır

‹ Önceki: [Kontrol noktaları](node-control-points) | Sonraki: [Alana göre koru](node-filter-by-area) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1>Türe göre ayır (düğüm)</h1>
<!-- icon pending: ../images/icons/node-separate-by-type.png — Blossom to design + upload -->

*Geometriyi kendi serbest noktalarına, açık eğrilerine ve kapalı bölgelerine böl.*

<p align="center"><a href="../images/tr/diagrams/node-separate-by-type-effect.png"><img src="../images/tr/diagrams/node-separate-by-type-effect.png" width="560" alt="Karışık bir demet (bir nokta, açık bir eğri, kapalı bir bölge) Noktalar, Eğriler, Bölgeler adlı üç vurgu renkli akışa ayrılıyor."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-separate-by-type.png"><img src="../images/tr/diagrams/node-separate-by-type.png" width="334" alt="Türe göre ayır düğüm şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Türe göre ayır


Karışık bir geometri demetini türüne göre üç temiz akışa ayırır — böylece her birini farklı bir aşağı akış düğümüne yönlendirebilirsiniz (yalnızca bölgeleri doldurun, ya da yalnızca noktaları yinelenenlerden ayıklayın).

## Girişler

- **Geometri** (herhangi) — bölünecek karışık geometri.

## Çıkışlar

- **Noktalar** (nokta) — serbest noktalar.
- **Eğriler** (eğri) — açık (kapanmamış) konturlar
- **Bölgeler** (bölge) — kapalı konturlar
