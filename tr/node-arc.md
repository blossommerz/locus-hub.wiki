<!-- breadcrumb -->
[Ana Sayfa](Home) › [İlkeller](nodes-primitives) › Yay

‹ Önceki: [Çember: 3 Noktadan](node-circle-3-points) | Sonraki: [Elips](node-ellipse) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-arc.png" width="60" alt="Yay düğümü simgesi">&nbsp;&nbsp;&nbsp;Yay (düğüm)</h1>

*Bir merkez, bir başlangıç noktası ve bir bitiş noktasından oluşan dairesel bir yay.*

<p align="center"><a href="../images/tr/diagrams/node-arc-effect.png"><img src="../images/tr/diagrams/node-arc-effect.png" width="400" alt="Merkez, Başlangıç ve Bitiş noktalarından üretilen bir yay; vurgu renginde, kesikli çizgili yarıçap ışınlarıyla."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-arc.png"><img src="../images/tr/diagrams/node-arc.png" width="334" alt="Yay düğümü diyagramı"></a></p>

**Kategori:** [İlkeller](nodes-primitives) · **Ekle menüsü:** İlkeller ▸ Yay

Yay, **Merkez**'de merkezlenmiş bir çemberin, **Başlangıç** noktasından **Bitiş** noktasına kadar uzanan parçasıdır. Yarıçap, merkezden başlangıca olan mesafedir; bitiş noktası yayın nerede durduğunu belirler. Üç nokta listesini dizin sırasına göre eşleştirir, her üçlü için bir yay. Kapalı çember düğümlerinin aksine, çıktısı açık bir **eğri**dir.

## Girişler

- **Merkez** (nokta) — altta yatan çemberin merkezi.
- **Başlangıç** (nokta) — yayın başladığı yer; merkeze olan mesafesi yarıçaptır.
- **Bitiş** (nokta) — yayın süpürdüğü yön, bittiği yer.

## Çıkışlar

- **Yay** (eğri) — her nokta üçlüsü için bir açık yay.

## İlgili

- **Modelleme görünümünde:** [Yay](draw-arc) — aynı yayı doğrudan tuval üzerinde çiz.
