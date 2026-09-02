<!-- breadcrumb -->
[Ana Sayfa](Home) › [Yapı](nodes-construct) › Ölçü: radyal

‹ Önceki: [Ölçü: açı](node-dimension-angle) | Sonraki: [Ok stili](node-arrow-style) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-dimension-radial.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-dimension-radial.png" width="60" alt="Ölçü: radyal düğüm simgesi">&nbsp;&nbsp;&nbsp;Ölçü: radyal (düğüm)</h1>

*Bir merkez noktası ve bir kenar noktasından bir yarıçap (veya çap) ölçüsü.*

<p align="center"><img src="../images/tr/diagrams/node-dimension-radial.png" width="334" alt="Ölçü: radyal düğüm şeması"></p>

**Kategori:** [Yapı](nodes-construct) · **Ekle menüsü:** Yapı ▸ Ölçü: radyal

## Girişler

- **Merkez** (nokta) — çemberin merkezi.
- **Kenar** (nokta) — çember üzerinde bir nokta; yarıçap `|Kenar − Merkez|`dir ve kılavuz çizgi ona işaret eder. Hedef bir çembere gerek yoktur — iki nokta onu tanımlar.
- **Mesafe** (herhangi, düzenlenebilir) — etiketin merkezden uzaklığı; bu, **içeri** (< yarıçap) veya **dışarı** yerleşimi belirler. Bir **nokta** bağla (merkezden mesafe), ya da bir **sayı** veya **alan** ver; varsayılan, etiketi kenara oturtur.
- **Çap** (mantıksal) — yarıçap yerine **çapı** (⌀) etiketlemek için bir [Anahtar](node-toggle) bağla.

## Çıkışlar

- **Ölçü** (herhangi) — [Gerçekleştir](node-realize) tarafından gerçekleştirilen bir **ölçü** yükü. Bir **liste**dir, bu yüzden [Topla](node-collect) birçoğunu toplar.

## İlgili

- **Modelleme görünümünde:** [Ölçü: radyal](draw-dimension-radial) — aynı ölçüyü, aynı içeri/dışarı yerleşimiyle elle çiz.
- [Ok stili](node-arrow-style) — kılavuz çizgisinin ok başını ayarla.
- [Ölçüler](dimensions) — ölçme, stillendirme ve dışa aktarma.
