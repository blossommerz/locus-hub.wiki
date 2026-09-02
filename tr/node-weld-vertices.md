<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Köşeleri Kaynakla

‹ Önceki: [Yinelenenleri Kaldır](node-dedupe) | Sonraki: [Temizle](node-cleanup) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-weld-vertices.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-weld-vertices.png" width="60" alt="Köşeleri Kaynakla düğümü simgesi">&nbsp;&nbsp;&nbsp;Köşeleri Kaynakla (düğüm)</h1>

*Bir kontur içindeki çakışan köşeleri birleştir ve bıraktıkları sıfır uzunluklu kenarları kaldır.*

<p align="center"><a href="../images/tr/diagrams/node-weld-vertices-effect.png"><img src="../images/tr/diagrams/node-weld-vertices-effect.png" width="620" alt="İki çakışan köşenin bir kıl payı ayrı durduğu, sıfır uzunluklu bir kenarla birleştiği bir köşe; sağa doğru bir Weld oku, aynı köşeyi tek bir temiz köşe olarak gösterir."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-weld-vertices.png"><img src="../images/tr/diagrams/node-weld-vertices.png" width="334" alt="Köşeleri Kaynakla düğümü diyagramı"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Köşeleri Kaynakla

## Girişler

- **Geometry** (herhangi) — temizlenecek geometri.
- **Tolerance** (sayı, düzenlenebilir — varsayılan 0.02) — iki köşenin bire birleştirilmek için ne kadar yakın olması gerektiği, milimetre cinsinden.

## Çıkışlar

- **Geometry** (herhangi) — her konturun çakışan köşeleri birleştirilmiş ve aralarındaki sıfır uzunluklu kenarlar kaldırılmış aynı geometri.

## Köşeleri Kaynakla ne için

Bu, üst üste yığılmış **yinelenen noktalar** taşıyan bir konturun hedefli düzeltmesidir — [Yuvarlatma](node-fillet)'yı, [Pah](node-chamfer)'ı ya da bir mantıksalı bir köşede başarısız kılan kusur. Her konturu dolaşır, **Tolerance**'tan daha yakın duran herhangi iki köşeyi birleştirir ve birleştirmenin arkasında bıraktığı sıfır uzunluklu kenarları kaldırır.

Kendi başına köşe-birleştirme geçişidir. Daha geniş bir temizlik için — sivri uçlar, ince dilimler ve minimum-altı alan konturları da dahil — bunu bir geçişi olarak içine katan [Temizle](node-cleanup)'ye yönelin. Kaynaklamadan önce yinelenenleri *görmek* istiyorsanız önce [Köşeler](node-vertices)'i kullanın.

## İlgili

- [Temizle](node-cleanup) — tam kusur taraması; Köşeleri Kaynakla, onun tek başına köşe-birleştirme geçişidir
- [Yinelenenleri Kaldır](node-dedupe) — yinelenen köşeleri değil, tüm yinelenen *şekilleri* kaldır
- [Yuvarlatma](node-fillet) — en sık önce bir kaynak gerektiren işlem
- [Köşeler](node-vertices) — kaynaklanacak yinelenenler için bir konturu incele
