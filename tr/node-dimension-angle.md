<!-- breadcrumb -->
[Ana Sayfa](Home) › [Yapı](nodes-construct) › Ölçü: açı

‹ Önceki: [Ölçü: doğrusal](node-dimension-linear) | Sonraki: [Ölçü: radyal](node-dimension-radial) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-dimension-angle.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-dimension-angle.png" width="60" alt="Ölçü: açı düğüm simgesi">&nbsp;&nbsp;&nbsp;Ölçü: açı (düğüm)</h1>

*Üç noktadan açısal bir ölçü — tepe artı iki kol.*

<p align="center"><img src="../images/tr/diagrams/node-dimension-angle.png" width="334" alt="Ölçü: açı düğüm şeması"></p>

**Kategori:** [Yapı](nodes-construct) · **Ekle menüsü:** Yapı ▸ Ölçü: açı

## Girişler

- **Tepe** (nokta) — açının açıldığı köşe.
- **Kol 1** (nokta) / **Kol 2** (nokta) — her kol üzerinde bir nokta.
- **Yarıçap** (herhangi, düzenlenebilir) — yay yarıçapı (ölçü yayının ne kadar dışa çizileceği). Bir **nokta** bağla, yarıçap onun tepeden uzaklığı olur, ya da bir **sayı** veya bir değer **alanı** ver.
- **Yansıyan** (mantıksal) — küçük açı yerine **yansıyan** açıyı (> 180°) ölçmek için bir [Anahtar](node-toggle) bağla.

## Çıkışlar

- **Ölçü** (herhangi) — [Gerçekleştir](node-realize) tarafından gerçekleştirilen bir **ölçü** yükü. Bir **liste**dir, bu yüzden [Topla](node-collect) birçoğunu toplar.

## İlgili

- **Modelleme görünümünde:** [Ölçü: açı](draw-dimension-angle) — aynı ölçüyü elle çiz.
- [Ok stili](node-arrow-style) — yayın ok başlarını ayarla.
- [Ölçüler](dimensions) — ölçme, stillendirme ve dışa aktarma.
