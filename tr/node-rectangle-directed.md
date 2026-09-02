<!-- breadcrumb -->
[Ana Sayfa](Home) › [İlkeller](nodes-primitives) › Dikdörtgen: Yönlü

‹ Önceki: [Dikdörtgen: XY Hizalı](node-rectangle-xy-aligned) | Sonraki: [Kare](node-square) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rectangle-directed.png" width="60" alt="Dikdörtgen: Yönlü düğümü simgesi">&nbsp;&nbsp;&nbsp;Dikdörtgen: Yönlü (düğüm)</h1>

*Bir kenardan ve dik bir genişlikten bir dikdörtgen — herhangi bir açıda.*

<p align="center"><a href="../images/tr/diagrams/node-rectangle-directed.png"><img src="../images/tr/diagrams/node-rectangle-directed.png" width="334" alt="Dikdörtgen: Yönlü düğümü diyagramı"></a></p>

**Kategori:** [İlkeller](nodes-primitives) · **Ekle menüsü:** İlkeller ▸ Dikdörtgen: Yönlü

**Corner 1** ve **Corner 2**, bir kenarı — taban çizgisini — belirler ve dikdörtgen buna dik olarak dışa doğru kurulur, böylece o kenarı eğmek tüm dikdörtgeni eğer. Karşı kenarın taban çizgisinden ne kadar uzakta durduğu ise **genişliktir**. Köşe listelerini dizin dizine eşler, çift başına bir dikdörtgen. Asla eğilmeyen dik bir dikdörtgen için [Dikdörtgen: XY Hizalı](node-rectangle-xy-aligned)'yı kullanın.

## Genişliği ayarlamak

Tek **Width** girişi uzak kenarı belirler ve *nasıl* olduğu neyi bağladığına bağlıdır — bir nokta, bir sayı ya da bir değer alanı.

### Bir nokta üzerinden

<p align="center"><a href="../images/tr/diagrams/node-rectangle-directed-through.png"><img src="../images/tr/diagrams/node-rectangle-directed-through.png" width="380" alt="Width girişine bağlanan bir noktadan genişlik"></a></p>

**Width**'e bir **nokta** bağlayın ve uzak kenar ondan geçecek şekilde yerleştirilir — genişlik, taban çizgisinden o noktaya olan dik mesafe olur. Dikdörtgenin belirli bir noktaya ulaşması gerektiğinde buna yönelin. Bağlanan bir nokta önceliklidir; aksi halde bir sayı ya da alan okunur.

### Bir sayı

<p align="center"><a href="../images/tr/diagrams/node-rectangle-directed-width-number.png"><img src="../images/tr/diagrams/node-rectangle-directed-width-number.png" width="380" alt="Bir sayıdan genişlik"></a></p>

**Width**'e bir sayı bağlayın — yazılmış, ya da bir [Kaydırıcı](node-slider) veya [Sayı](node-number)'dan. Her dikdörtgen o sabit dik genişliği alır; negatif bir değer onu taban çizgisinin diğer tarafında kurar.

### Bir değer alanı

<p align="center"><a href="../images/tr/diagrams/node-rectangle-directed-width-field.png"><img src="../images/tr/diagrams/node-rectangle-directed-width-field.png" width="380" alt="Bir değer alanından genişlik"></a></p>

**Width**'e bir değer alanı bağlayın (örneğin [Görüntü Örnekleme](node-image-sample) → [Eğri Eşleyici](node-graph-mapper)). Her dikdörtgenin genişliği, taban çizgisinin orta noktasında alandan örneklenir, böylece bir taban çizgileri satırı görüntüden yükseklik okuyan çubuklara dönüşür.

## Girişler

- **Corner 1** (nokta) / **Corner 2** (nokta) — taban çizgisi kenarı.
- **Width** (herhangi) — uzak kenarı dört şekilde belirler: bir **nokta** (kenar ondan geçer), bir **sayı** (**mm** cinsinden), bir **değer alanı**, ya da bir **liste** (dikdörtgen başına bir genişlik). Nokta ve sayı listeleri köşelerle dizin dizine eşlenir.

## Çıkışlar

- **Geometry** (bölge) — köşe çifti başına bir dikdörtgen.

## İlgili

- **Modelleme görünümünde:** [Dikdörtgen (yönlü)](draw-rect-directed) — aynı dikdörtgeni doğrudan tuval üzerinde çizin.
- [Görüntü Örnekleme](node-image-sample) · [Eğri Eşleyici](node-graph-mapper) — **Width** girişi için değer-alanı kaynakları (görüntü güdümlü çubuklar).
- [Alana duyarlı düğümler](field-nodes) — hangi girişlerin bir alan okuyabildiği · [Yarım ton hattı](pipeline)
