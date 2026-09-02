<!-- breadcrumb -->
[Ana Sayfa](Home) › [İlkeller](nodes-primitives) › Çember: merkez + yarıçap

‹ Önceki: [Çember: merkez + nokta](node-circle-center-point) | Sonraki: [Çember: 3 nokta](node-circle-3-points) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-circle-center-radius.png" width="60" alt="Çember: merkez + yarıçap düğüm simgesi">&nbsp;&nbsp;&nbsp;Çember: merkez + yarıçap (düğüm)</h1>

*Her merkezde bir çember; yarıçap bir sayıdan, bir yay/çemberin yarıçapından veya bir doğru parçasının uzunluğundan gelir; ya da çember başına görüntü güdümlü yarım tonlar için Yarıçap'a bir Değer alanı bağlayın.*

<p align="center"><a href="../images/tr/diagrams/node-circle-center-radius.png"><img src="../images/tr/diagrams/node-circle-center-radius.png" width="334" alt="Çember: merkez + yarıçap düğüm şeması"></a></p>

**Kategori:** [İlkeller](nodes-primitives) · **Ekle menüsü:** İlkeller ▸ Çember: merkez + yarıçap


## Girişler

- **Merkez** (nokta) — her çemberin merkez noktası.
- **Yarıçap** (herhangi) — **mm** cinsinden yarıçap — bir sayı, bir **liste** (merkez başına bir yarıçap), bir değer alanı, ya da başka bir yay/çemberin yarıçapından veya bir doğru parçasının uzunluğundan alınır.

## Çıkışlar

- **Geometri** (bölge) — merkez başına tam bir çember, her biri kendi **bölgesi**. Üst üste binen çemberler ayrı şekiller olarak kalır, tek-çift kesim değil.

## Yarıçap girişi

**Yarıçap** soketi *herhangi* türündedir, bu yüzden bağladığınız her şeyin rengini ve şeklini alır — ve düğüm her türden yarıçapı kendi yöntemiyle okur.

### Bir sayı

<p align="center"><a href="../images/tr/diagrams/node-circle-radius-number.png"><img src="../images/tr/diagrams/node-circle-radius-number.png" width="380" alt="Bir sayıdan yarıçap"></a></p>

Bir sayı bağlayın — Yarıçap değerine doğrudan yazılabilir ya da bir [Kaydırıcı](node-slider), [Sayı](node-number) veya [Hesap](node-math) düğümünden beslenebilir. Her merkez tam olarak bu yarıçapta bir çember alır.

### Bir çember

<p align="center"><a href="../images/tr/diagrams/node-circle-radius-circle.png"><img src="../images/tr/diagrams/node-circle-radius-circle.png" width="380" alt="Bir çemberden yarıçap"></a></p>

Başka bir çember (bir *bölge*) bağlayın. Düğüm o çemberin tam yarıçapını okur ve yeniden kullanır — doğrudan okunur, asla ölçülmez veya örneklenmez — böylece birçok çember tek bir ana çembere uyabilir.

### Bir yay veya doğru parçası

<p align="center"><a href="../images/tr/diagrams/node-circle-radius-curve.png"><img src="../images/tr/diagrams/node-circle-radius-curve.png" width="380" alt="Bir yay veya doğru parçasından yarıçap"></a></p>

Bir *eğri* bağlayın. Bir **yay**dan düğüm yayın yarıçapını alır; düz bir **doğru parçası**ndan doğru parçasının uzunluğunu alır. Her iki durumda da bu mesafe yarıçap olur.

### İki veya daha fazla nokta

<p align="center"><a href="../images/tr/diagrams/node-circle-radius-points.png"><img src="../images/tr/diagrams/node-circle-radius-points.png" width="380" alt="İki veya daha fazla noktadan yarıçap"></a></p>

Bir *nokta* listesi bağlayın. İki noktayla düğüm aralarındaki mesafeyi kullanır; üç veya daha fazlasıyla ağırlık merkezinden ortalama mesafelerini kullanır — bir ortalama yarıçap.

### Bir değer alanı

<p align="center"><a href="../images/tr/diagrams/node-circle-radius-field.png"><img src="../images/tr/diagrams/node-circle-radius-field.png" width="380" alt="Bir değer alanından yarıçap"></a></p>

Bir değer *alanı* bağlayın (örneğin [Görüntü örnekleme](node-image-sample) → [Eğri eşleyici](node-graph-mapper)). Her çemberin yarıçapı, kendi merkezinde alandan örneklenir; böylece bir merkez ızgarası bir yarım tona dönüşür — noktalar yerel tona göre boyutlanır.

### Bir yarıçap listesi

Sayılardan oluşan bir **liste** bağlayın; çemberler merkezlerle dizin dizine eşlenerek her biri bir yarıçap alır — örneğin bir [Seri](node-series)'nin bir miktar [Hesap](node-math)tan geçirilmiş hali. Bir [Phyllotaxis](phyllotaxis) saçılımının çiçekçiklerini büyütme şekli de budur: noktaları yerleştiren √-dizin yarıçapları çemberleri de boyutlandırır.

## İlgili

- **Modelleme görünümünde:** [Pergel çemberi](draw-compass-circle) — aynı çemberi doğrudan tuval üzerinde çizin.
- [Görüntü örnekleme](node-image-sample) · [Eğri eşleyici](node-graph-mapper) · [Rastgele](node-random) — **Yarıçap** girişi için değer alanı kaynakları.
- [Alan-duyarlı düğümler](field-nodes) — hangi girişler bir alanı okuyabilir · [Yarım ton işlem hattı](pipeline)
