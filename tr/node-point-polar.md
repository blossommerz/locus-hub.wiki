<!-- breadcrumb -->
[Ana Sayfa](Home) › [İlkeller](nodes-primitives) › Nokta: Kutupsal

‹ Önceki: [Nokta](node-point) | Sonraki: [Doğru Parçası](node-segment) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-point-polar.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-point-polar.png" width="60" alt="Nokta: Kutupsal düğümü simgesi">&nbsp;&nbsp;&nbsp;Nokta: Kutupsal (düğüm)</h1>

*Bir merkez etrafında bir yarıçap ve bir açıdan bir nokta — bir halka veya spiral üzerine yerleştirmenin temiz yolu.*

<p align="center"><a href="../images/tr/diagrams/node-point-polar.png"><img src="../images/tr/diagrams/node-point-polar.png" width="334" alt="Nokta: Kutupsal düğümü diyagramı"></a></p>

**Kategori:** [İlkeller](nodes-primitives) · **Ekle menüsü:** İlkeller ▸ Nokta: Kutupsal


## Girişler

- **Radius** (sayı) — merkezden mesafe, **mm** cinsinden (varsayılan 50). Listeye duyarlı.
- **Angle** (sayı) — **derece** cinsinden, Rotate'in Angle°'siyle aynı kural (varsayılan 0). Listeye duyarlı.
- **Center** (nokta) — her şeyin ölçüldüğü nokta (varsayılan olarak orijin).

## Çıkışlar

- **Point** (nokta) — ortaya çıkan nokta. Radius ve/veya Angle **listeler** olduğunda, bu bir **nokta listesidir**, dizin dizine eşlenir — böylece bir yarıçap listesi ve bir açı listesi bir defada bütün bir halka veya spiral yerleştirir.

## Noktayı nasıl yerleştirdiği

**Nokta: Kutupsal**, noktasını merkezden dışa doğru kurar:

`P = Center + (Radius·cos(Angle°), Radius·sin(Angle°))`

Radius ve Angle listeye duyarlı olduğundan, bir tek düğümde birçok noktayı bir eğri boyunca yerleştirmek için [Seri](node-series)'yi (bir [Hesap](node-math) üzerinden) bunlara besle — [Phyllotaxis](phyllotaxis) tarifinin kalbi budur.

Literal X/Y alan [Nokta](node-point) ile karşılaştır — yerleşim doğal olarak "ne kadar dışarıda, hangi açıda" ile tanımlandığında Nokta: Kutupsal'a yönel.

## İlgili

- [Seri](node-series) — Radius ve Angle'ı sürecek dizin dizisi
- [Nokta](node-point) — X/Y sürümü
- [Döndür](node-rotate) — aynı derece kuralı
- [Phyllotaxis](phyllotaxis) — amiral gemisi tarif
