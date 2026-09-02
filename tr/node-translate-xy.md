<!-- breadcrumb -->
[Ana Sayfa](Home) › [Dönüştür](nodes-transform) › Öteleme XY

‹ Önceki: [Taşı](node-move) | Sonraki: [Döndür](node-rotate) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-translate-xy.png" width="60" alt="Öteleme XY düğümü simgesi">&nbsp;&nbsp;&nbsp;Öteleme XY (düğüm)</h1>

*Geometriyi yazılan bir X/Y kaymasıyla adımlanan kopyalara çoğalt (n kopya), her biri ayrı bir grup; Taşı'nın sayısal ikizi.*

<p align="center"><a href="../images/tr/diagrams/node-translate-xy-effect.png"><img src="../images/tr/diagrams/node-translate-xy-effect.png" width="520" alt="Öteleme XY efekti: önce sayısal bir X sonra Y kaymasıyla adımlanan, tekrarlanan kopyalara dönüşen bir L-şekli, kayma sağ alt köşeden bir dik-açı ölçüsü olarak gösterilir."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-translate-xy.png"><img src="../images/tr/diagrams/node-translate-xy.png" width="334" alt="Öteleme XY düğümü diyagramı"></a></p>

**Kategori:** [Dönüştür](nodes-transform) · **Ekle menüsü:** Dönüştür ▸ Öteleme XY


## Girişler

- **Geometry** (herhangi) — kopyalara adımlanacak şekil(ler).
- **X** (sayı) — ardışık kopyalar arasındaki yatay kayma, **mm** cinsinden.
- **Y** (sayı) — ardışık kopyalar arasındaki dikey kayma, **mm** cinsinden.
- **Count** (sayı) — kaç kopya yapılacağı; k. kopya k × (X, Y)'ye iner.
- **Add OG** (açık/kapalı) — kopyaların yanında orijinali de yerinde tut.

## Çıkışlar

- **Geometry** (herhangi) — kopyalar bir liste olarak, her biri ayrı bir grup.
