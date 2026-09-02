<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Kontrol noktaları

‹ Önceki: [Köşeler](node-vertices) | Sonraki: [Türe göre ayır](node-separate-by-type) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-control-points.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-control-points.png" width="60" alt="Kontrol noktaları düğüm simgesi">&nbsp;&nbsp;&nbsp;Kontrol noktaları (düğüm)</h1>

*Herhangi bir kübik kenarın Bézier kontrol noktaları, nokta olarak.*

<p align="center"><a href="../images/tr/diagrams/node-control-points-effect.png"><img src="../images/tr/diagrams/node-control-points-effect.png" width="560" alt="İki boş çıpa noktası arasında kübik bir Bézier eğrisi; her çıpanın, eğrinin dışındaki dolu bir kontrol noktasına uzanan kesikli bir tutamaç çizgisi var."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-control-points.png"><img src="../images/tr/diagrams/node-control-points.png" width="334" alt="Kontrol noktaları düğüm şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Kontrol noktaları

## Girişler

- **Geometri** (herhangi) — eğri tutamaçlarını istediğiniz geometri.

## Çıkışlar

- **Noktalar** (nokta) — her kübik kenarın iki kontrol tutamacında birer nokta, liste olarak. Tutamacı olmayan doğru ve yay kenarları için **boş**.

## Kontrol noktaları ne işe yarar

[Köşeler](node-vertices) size bir şeklin *köşelerini* verirken, Kontrol noktaları size onun *eğri tutamaçlarını* verir — her kübik kenarı şekillendiren, eğrinin dışındaki Bézier kontrol noktaları. Düz ve yay kenarları tutamaç taşımaz, bu yüzden salt doğru/yay geometrisi için (örneğin temiz bir [Ayır](node-split) çıktısı) hiçbir şey döndürmez.

Köşelerden ayrı bir renk verin ve bir eğriyi okumak için ikisini birlikte önizleyin: yol üzerindeki köşeler, ondan çekilen tutamaçlar.

## İlgili

- [Köşeler](node-vertices) — köşe noktaları, tutamaçların eşlikçisi
- [Önizleme](node-preview) — bir eğrinin şeklini okumak için her iki nokta kümesini de gösterin
