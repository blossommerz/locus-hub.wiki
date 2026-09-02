<!-- breadcrumb -->
[Ana Sayfa](Home) › [Dönüştür](nodes-transform) › Döndür

‹ Önceki: [Öteleme XY](node-translate-xy) | Sonraki: [Ölçekle](node-scale) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rotate.png" width="60" alt="Döndür düğümü simgesi">&nbsp;&nbsp;&nbsp;Döndür (düğüm)</h1>

*Bir merkez nokta etrafında geometrinin N döndürülmüş kopyası; ya da her öğeyi görüntüye göre yerinde döndürmek için Angle'a bir değer Alanı bağla (bir akış/yön alanı).*

<p align="center"><a href="../images/tr/diagrams/node-rotate-effect.png"><img src="../images/tr/diagrams/node-rotate-effect.png" width="420" alt="Saat 9 yönünde bir L-şekli, bir merkez etrafında saat yönünde 90 derecelik adımlarla döndürülmüş."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-rotate.png"><img src="../images/tr/diagrams/node-rotate.png" width="334" alt="Döndür düğümü diyagramı"></a></p>

**Kategori:** [Dönüştür](nodes-transform) · **Ekle menüsü:** Dönüştür ▸ Döndür


## Girişler

- **Geometry** (herhangi) — döndürülecek şekil.
- **Center** (nokta) — kopyaların etrafında döndüğü pivot.
- **Angle°** (herhangi) — adım başına derece (pozitif saat yönünde döner); dizi için bir sayı, her öğeyi yerinde döndürmek için bir değer alanı, ya da bir **liste** (öğe başına bir açı).
- **Repeat** (sayı) — kaç döndürülmüş kopya yapılacağı; k. kopya k × Angle° kadar döndürülür.
- **Add OG** (açık/kapalı) — kopyaların yanında orijinali de tut.

## Çıkışlar

- **Geometry** (herhangi) — döndürülmüş kopyalar bir liste olarak, her biri kendi grubunda.

## Angle° girişi — sayı ve alan

**Angle°**, *herhangi* olarak tiplenmiştir ve düğümün tüm davranışı buna göre değişir:

- **Bir sayı** — döndürme dizisi: **Center** noktası etrafında her biri Angle° daha fazla döndürülmüş **Repeat** kopya (**Add OG**, orijinali yanlarında tutar).
- **Bir değer alanı** — her öğe bunun yerine kendi ağırlık merkezi etrafında, alanın oradaki değeri kadar **yerinde** döndürülür. **Repeat**, **Center** ve **Add OG** göz ardı edilir — bu bir görüntüden çıkan bir akış/yön alanıdır. (Bir çember gibi döner-simetrik bir öğe hiçbir değişiklik göstermez.)

## İlgili

- **Modelleme görünümünde:** [Döndür](transform-rotate) — aynı döndürmeyi doğrudan tuval üzerinde uygulayın.
- [RotateVariant](node-rotatevariant) — her döndürme yuvasına sabit bir şekil yerine bir Koleksiyon'un farklı bir üyesini döndür.
- [Dönüştür düğümleri](nodes-transform)
