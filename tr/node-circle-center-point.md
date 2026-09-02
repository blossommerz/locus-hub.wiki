<!-- breadcrumb -->
[Ana Sayfa](Home) › [İlkeller](nodes-primitives) › Çember: Merkez + Nokta

‹ Önceki: [Işın](node-ray) | Sonraki: [Çember: Merkez + Yarıçap](node-circle-center-radius) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-circle-center-point.png" width="60" alt="Çember: Merkez + Nokta düğümü simgesi">&nbsp;&nbsp;&nbsp;Çember: Merkez + Nokta (düğüm)</h1>

*Her merkezde, üzerindeki ikinci bir noktadan geçen bir çember — yarıçap ikisi arasındaki mesafedir.*

<p align="center"><a href="../images/tr/diagrams/node-circle-center-point-effect.png"><img src="../images/tr/diagrams/node-circle-center-point-effect.png" width="340" alt="Bir Merkez ve üzerindeki bir Noktadan üretilen bir çember; vurgu renginde, kesikli bir yarıçap oku ile."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-circle-center-point.png"><img src="../images/tr/diagrams/node-circle-center-point.png" width="334" alt="Çember: Merkez + Nokta düğümü şeması"></a></p>

**Kategori:** [İlkeller](nodes-primitives) · **Ekle menüsü:** İlkeller ▸ Çember: Merkez + Nokta

Ona bir merkez ve çember üzerinde yer alan bir nokta ver, o noktadan geçen çemberi çizer — böylece yarıçap, iki nokta hareket ettikçe onları izler, hiçbir sayı gerekmez. Merkez ve çember-üzeri nokta listeleri bağla, indeks indekse eşleştirir, her çift için bir çember üretir. Bir sayı, bir yay ya da bir değer alanıyla belirlenen bir yarıçap için, bunun yerine [Çember: Merkez + Yarıçap](node-circle-center-radius) kullan.

## Girişler

- **Merkez** (nokta) — çemberin merkezi.
- **Çember Üzerinde** (nokta) — çemberin geçtiği bir nokta; merkeze olan mesafesi yarıçaptır.

## Çıkışlar

- **Geometri** (bölge) — her merkez/nokta çifti için bir çember.

## İlgili

- **Modelleme penceresinde:** [Çember](draw-circle) — aynı çemberi doğrudan tuval üzerinde çiz.
