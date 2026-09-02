<!-- breadcrumb -->
[Ana Sayfa](Home) › [Yapı](nodes-construct) › Ölçü: doğrusal

‹ Önceki: [İşaret](node-tick) | Sonraki: [Ölçü: açı](node-dimension-angle) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-dimension-linear.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-dimension-linear.png" width="60" alt="Ölçü: doğrusal düğüm simgesi">&nbsp;&nbsp;&nbsp;Ölçü: doğrusal (düğüm)</h1>

*İki nokta arasında doğrusal bir ölçü — bir ölçüm ek açıklamasını doğrudan grafikte oluştur.*

<p align="center"><img src="../images/tr/diagrams/node-dimension-linear.png" width="334" alt="Ölçü: doğrusal düğüm şeması"></p>

**Kategori:** [Yapı](nodes-construct) · **Ekle menüsü:** Yapı ▸ Ölçü: doğrusal

## Girişler

- **Nokta 1** (nokta) / **Nokta 2** (nokta) — ölçülecek aralık.
- **Mesafe** (herhangi, düzenlenebilir) — ölçü çizgisinin aralıktan ne kadar uzakta durduğu. Bir **nokta** bağla, çizgi ondan geçer (mesafe soketi, [Yönlü Dikdörtgen](node-rectangle-directed)'in Genişliği gibi), ya da bir **sayı** veya bir değer **alanı** ver.
- **Tür** — bir açılır menü: **Hizalı** (a→b boyunca mesafe), **Yatay** (|Δx|) veya **Dikey** (|Δy|). Bağlı bir tam sayı, bunu dizine göre (0/1/2) geçersiz kılar.

## Çıkışlar

- **Ölçü** (herhangi) — [Gerçekleştir](node-realize) tarafından gerçek bir model ölçüsüne dönüştürülen bir **ölçü** yükü. Çıktı bir **liste**dir (her girdi kendi noktalarını dizinler), bu yüzden birçok ölçüyü bir kerede toplamak için bunu [Topla](node-collect)'dan geçir.

## İlgili

- **Modelleme görünümünde:** [Ölçü: doğrusal](draw-dimension) — aynı ölçüyü elle çiz.
- [Ok stili](node-arrow-style) — gerçekleştirmeden önce ok başlarını ayarla.
- [Ölçüler](dimensions) — ölçülerin neyi ölçtüğü, nasıl stillendirildiği ve nasıl dışa aktarıldığı.
- Düğümle yapılan bir ölçü, aynı Ek Açıklamalar katmanında elle çizilmiş biri gibi davranır ve **dışa aktarılır**.
