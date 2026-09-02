<!-- breadcrumb -->
[Ana Sayfa](Home) › [Dönüştür](nodes-transform) › Ofset

‹ Önceki: [Simetri](node-mirror) | Sonraki: [Yuvarlatma](node-fillet) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-offset.png" width="60" alt="Ofset düğümü simgesi">&nbsp;&nbsp;&nbsp;Ofset (düğüm)</h1>

*Geometriyi işaretli bir mesafe kadar ötele; köşe 0 Keskin/1 Yuvarlak/2 Pah/3 Yok.*

<p align="center"><a href="../images/tr/diagrams/node-offset-effect.png"><img src="../images/tr/diagrams/node-offset-effect.png" width="470" alt="Ofset etkisi: bir beşgen ve dışa doğru ofsetlenmiş dış hattı, aralarındaki Mesafe alt kenarın orta noktasında işaretlenmiş."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-offset.png"><img src="../images/tr/diagrams/node-offset.png" width="334" alt="Ofset düğümü şeması"></a></p>

**Kategori:** [Dönüştür](nodes-transform) · **Ekle menüsü:** Dönüştür ▸ Ofset


## Girişler

- **Geometri** (herhangi) — büyütülecek ya da küçültülecek şekil(ler).
- **Mesafe** (herhangi) — **mm** cinsinden işaretli ofset mesafesi (bir sayı, bir değer alanı, ya da bir **liste** — öğe başına bir tane).
- **Köşe** (açılır liste) — dış köşelerin nasıl doldurulacağı: **Keskin** (gönye), **Yuvarlak**, **Pah** ya da **Yok**. Bağlı değilken açılır listeden seç, ya da bir 0–3 tam sayısı kabla.

## Çıkışlar

- **Geometri** (herhangi) — ofsetlenmiş geometri.

## Mesafe girişi — sayı mı, alan mı

- **Bir sayı** — geometrinin tamamı için tek bir ofset mesafesi.
- **Bir değer alanı** — her öğe, kendi ağırlık merkezinde alanın değerine göre ofsetlenir, böylece uzaydaki farklı yerler farklı ofsetler alır (görüntü güdümlü).

## İlgili

- [Görüntü Örnekleme](node-image-sample) · [Eğri Eşleyici](node-graph-mapper) — **Mesafe** girişi için değer-alanı kaynakları.
- [Alana duyarlı düğümler](field-nodes) — hangi girişlerin bir alan okuyabildiği · [Yarım ton hattı](pipeline)
