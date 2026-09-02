<!-- breadcrumb -->
[Ana Sayfa](Home) › [İlkeller](nodes-primitives) › Eliptik Yay

‹ Önceki: [Elips](node-ellipse) | Sonraki: [Dikdörtgen: XY Hizalı](node-rectangle-xy-aligned) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-elliptical-arc.png" width="60" alt="Eliptik Yay düğümü simgesi">&nbsp;&nbsp;&nbsp;Eliptik Yay (düğüm)</h1>

*Bir elips boyunca giden bir yay.*

<p align="center"><a href="../images/tr/diagrams/node-elliptical-arc-effect.png"><img src="../images/tr/diagrams/node-elliptical-arc-effect.png" width="420" alt="Vurgu renginde çizilmiş bir elips yayı."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-elliptical-arc.png"><img src="../images/tr/diagrams/node-elliptical-arc.png" width="334" alt="Eliptik Yay düğümü şeması"></a></p>

**Kategori:** [İlkeller](nodes-primitives) · **Ekle menüsü:** İlkeller ▸ Eliptik Yay

Merkez, büyük eksen noktası ve küçük eksen noktası, tıpkı [Elips](node-ellipse)'te olduğu gibi altta yatan bir elipsi tanımlar; **Başlangıç** ve **Bitiş** noktaları ise yayın o elips boyunca nerede başlayıp bittiğini işaretler. Sonuç kapalı bir bölge değil, açık bir **eğri**dir. Beş nokta listesinin tümünü dizin dizine eşler, küme başına bir yay.

## Girişler

- **Merkez** (nokta) — altta yatan elipsin merkezi.
- **Büyük Eksen** (nokta) — büyük eksen üzerinde bir nokta (büyük yarıçap + eğim).
- **Küçük Eksen** (nokta) — küçük eksen üzerinde bir nokta (küçük yarıçap).
- **Başlangıç** (nokta) — yayın elips boyunca nerede başladığı.
- **Bitiş** (nokta) — yayın nerede bittiği.

## Çıkışlar

- **Yay** (eğri) — nokta kümesi başına bir açık eliptik yay.

## İlgili

- **Modelleme görünümünde:** [Eliptik Yay](draw-elliptical-arc) — aynı eliptik yayı doğrudan tuval üzerinde çiz.
