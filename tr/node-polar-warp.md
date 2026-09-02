<!-- breadcrumb -->
[Ana Sayfa](Home) › [Dönüştür](nodes-transform) › Kutupsal Büküm

‹ Önceki: [RotateMirrorVariant](node-rotatemirrorvariant) | Sonraki: [Görüntü ve Alanlar](nodes-image-fields) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-polar-warp.png" width="60" alt="Kutupsal Büküm düğümü simgesi">&nbsp;&nbsp;&nbsp;Kutupsal Büküm (düğüm)</h1>

*Bir geometrinin sınırlayıcı kutu alanını bir halkaya (iç/dış yarıçap) sar; X'i açı olur (kenarlar +Y'de buluşur), Y'si yarıçap olur.*

<p align="center"><a href="../images/tr/diagrams/node-polar-warp-effect.png"><img src="../images/tr/diagrams/node-polar-warp-effect.png" width="500" alt="Kutupsal Büküm efekti: düz bir L-şekli ızgarası bir Merkez etrafında, İç ve Dış Yarıçap arasında bir halkaya bükülüyor, L'ler bükülürken yelpazeleniyor ve kıvrılıyor."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-polar-warp.png"><img src="../images/tr/diagrams/node-polar-warp.png" width="334" alt="Kutupsal Büküm düğümü diyagramı"></a></p>

Uç noktalar hareket eder, doğrular düz kalır. Power radyal aralığı yumuşatır; elle şekillendirmek için Radial'e bir Eğri Eşleyici bağla

**Kategori:** [Dönüştür](nodes-transform) · **Ekle menüsü:** Dönüştür ▸ Kutupsal Büküm


## Girişler

- **Geometry** (herhangi) — sınırlayıcı kutusu bükülecek düz alan olan şekil.
- **Center** (nokta) — halkanın etrafında kurulduğu merkez.
- **Inner Radius** (sayı) — alanın alt kenarındaki yarıçap, **mm** cinsinden.
- **Outer Radius** (sayı) — alanın üst kenarındaki yarıçap, **mm** cinsinden.
- **Power** (sayı) — satırların radyal aralığını yumuşatır.
- **Start Angle°** (sayı) — dikişin sabitlendiği açı.
- **Turns** (sayı) — devir cinsinden bir kopyanın açısal genişliği.
- **Repeat** (sayı) — halka etrafına kaç kopya sarılacağı.
- **Clockwise** (açık/kapalı) — açıkken saat yönünde tarar.
- **Weld Seams** (açık/kapalı) — kopyalar arasındaki paylaşılan kenarları çözer.
- **Weld Tol** (sayı) — dikişleri kaynaklamak için mesafe toleransı.
- **Radial** (herhangi) — radyal aralığı şekillendiren bir Eğri Eşleyici alanı.

## Çıkışlar

- **Geometry** (herhangi) — halka üzerinde bükülmüş geometri.

## İlgili

- [Eğri Eşleyici](node-graph-mapper) — **Radial** girişinin bükümü şekillendirmek için okuduğu eğri.
- [Alana duyarlı düğümler](field-nodes) — hangi girişlerin bir alan okuyabildiği
