<!-- breadcrumb -->
[Ana Sayfa](Home) › [Yapı](nodes-construct) › İşaret

‹ Önceki: [Dik Ofset](node-perpendicular-offset) | Sonraki: [Ölçü: Doğrusal](node-dimension-linear) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-tick.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-tick.png" width="60" alt="İşaret düğümü simgesi">&nbsp;&nbsp;&nbsp;İşaret (düğüm)</h1>

*Bir doğru veya çember üzerinde duran bir noktada ortalanmış bir işaret — bir doğru üzerinde kısa bir doğru parçası, bir çember üzerinde kısa bir yay.*

<p align="center"><img src="../images/tr/diagrams/node-tick.png" width="334" alt="İşaret düğümü diyagramı"></p>

**Kategori:** [Yapı](nodes-construct) · **Ekle menüsü:** Yapı ▸ İşaret

## Girişler

- **Anchor** (nokta) — işaretin ortalandığı, ana nesne üzerindeki temel nokta.
- **Host** (herhangi) — işaretin üzerinde durduğu doğru veya çember.
- **Length** (sayı, düzenlenebilir) — işaretin tüm uzunluğu.

## Çıkışlar

- **Tick** (eğri) — işaret:
  - bir **doğru** ana nesnesinde, doğrunun yönü boyunca, çıpa üzerinde ortalanmış kısa bir **doğru parçası**;
  - bir **çember** ana nesnesinde, çıpanın açısında ortalanmış o çemberin kısa bir **yayı** (açısal yarı genişliği Length ÷ 2 ÷ yarıçaptır).

## İlgili

- **Modelleme görünümünde:** [Cetvel](draw-straightedge) ve [Pergel](draw-compass) ile yapılan işaret çizgileri.
- [Düğümlere Dönüştür](convert-to-nodes), dönüştürülmüş bir işaret için bunu üretir; **Length** dışarıda bir **Kaydırıcı** olarak çıkar — tuval üzerinde ok tuşlarının ittiği aynı boyut.
