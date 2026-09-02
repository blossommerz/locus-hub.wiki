<!-- breadcrumb -->
[Ana Sayfa](Home) › [Birleştir](nodes-combine) › Ayır (Pişir)

‹ Önceki: [Fark](node-difference) | Sonraki: [Ayır (Elle)](node-split-manual) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-split.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-split.png" width="60" alt="Ayır düğüm simgesi">&nbsp;&nbsp;&nbsp;Ayır (Pişir)</h1>

*Örtüşen bölgeleri, ayrı ayrı düzenlenebilir bölgelerden oluşan bir gruba parçalayın.*

<p align="center"><a href="../images/tr/diagrams/node-split-effect.png"><img src="../images/tr/diagrams/node-split-effect.png" width="620" alt="Solda iki örtüşen çember; bir Ayır oku sağa, aynı çift üzerinde şimdi üç tonlanmış yüze oyulmuş halini gösteriyor — sol ay dilimi (1), örtüştükleri mercek (2) ve sağ ay dilimi (3), her biri kendi bölgesi olarak dış hatlanmış."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-split.png"><img src="../images/tr/diagrams/node-split.png" width="334" alt="Ayır düğüm şeması"></a></p>

**Kategori:** [Birleştir](nodes-combine) · **Ekle menüsü:** Birleştir ▸ Ayır (Pişir)

## Girişler

- **Bölgeler** (bölge) — parçalanacak bir veya daha fazla bölge. Örtüştükleri her yerde, paylaşılan alan kendi başına bir yüz olarak kesilir.

## Çıkışlar

- **Bölge** (bölge) — girişlerin oyduğu her ayrık yüz, parça parça stillendirebileceğiniz, koruyabileceğiniz veya dönüştürebileceğiniz **ayrı, bağımsız olarak düzenlenebilir bölgelerden** oluşan bir grup olarak geri verilir.

## Ayır (Pişir) ne yapar

Ayır, *her şeyi* koruyan mantıksal işlemdir. Birleşim, Kesişim ve Fark örtüşmenin bir kısmını atarken, Ayır girişleri her kesişimden boyunca keser ve **her örtüşmeyen parçayı** geri verir. İki örtüşen çember üç yüz olur — iki dış ay dilimi ve aralarındaki mercek.

Geriye **bağımsız bölgelerden** oluşan bir grup verir — tek bir canlı mantıksal sonuç yerine her yüz kendi nesnesi olarak — böylece parçaları teker teker stillendirebilir, koruyabilir, dönüştürebilir veya elle düzenleyebilirsiniz. Parçalama Rust mantıksal-işlem çekirdeğinde çalışır, bu yüzden yaylar yay kalır — örnekleme yok.

Her yüz kendi bölgesidir, bu yüzden çıkış parça parça üzerinde işlem yapabileceğiniz bir listedir: bazı yüzleri düşürmek için bir koru-ailesi düğümüne, ya da ayrı ayrı renklendirmek için [Stil](node-style)'e bağlayın. Aynı işlem çizim tuvalinde **Birleştir ▸ Ayır** olarak da mevcuttur (bkz. [Bölgeler ve mantıksal işlemler](regions-booleans)).

> [!TIP]
> Büyük bir parçalama — yüzlerce örtüşen bölge — çözmesi pahalıdır. Yalnızca bir tetikleyicide çalışmasını, sonucu darbeler arasında parklamasını istediğinizde [Ayır (Elle)](node-split-manual)'ye başvurun.

## İlgili

- [Ayır (Elle)](node-split-manual) — aynı parçalama, yalnızca bir tetikleyici ateşlendiğinde çalışır
- [Birleşim](node-union) · [Kesişim](node-intersect) · [Fark](node-difference) — örtüşmenin bir kısmını koruyan mantıksal işlemler
- [Bölgeler ve mantıksal işlemler](regions-booleans) — genel bakış, ve model-penceresi Ayır aracı
- [Alana göre koru](node-filter-by-area) — bir parçalamanın bırakabileceği ince kıymık yüzleri düşürün
