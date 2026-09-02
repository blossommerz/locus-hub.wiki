<!-- breadcrumb -->
[Ana Sayfa](Home) › [Dönüştür](nodes-transform) › Dizi

‹ Önceki: [Pah](node-chamfer) | Sonraki: [Dizi: Yönlü](node-array-directed) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-array.png" width="60" alt="Dizi düğümü simgesi">&nbsp;&nbsp;&nbsp;Dizi (düğüm)</h1>

*Geometriyi Boşluk X / Y aralığında bir countX × countY ızgarasına kopyala.*

<p align="center"><a href="../images/tr/diagrams/node-array-effect.png"><img src="../images/tr/diagrams/node-array-effect.png" width="560" alt="Dizi etkisi: 3'e 2'lik bir ızgaraya tekrarlanan bir L şekli, Boşluk X ve Boşluk Y ölçüleri orijinalin sol alt köşesinden çıkıyor."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-array.png"><img src="../images/tr/diagrams/node-array.png" width="334" alt="Dizi düğümü şeması"></a></p>

**Kategori:** [Dönüştür](nodes-transform) · **Ekle menüsü:** Dönüştür ▸ Dizi


## Girişler

- **Geometri** (herhangi) — ızgara boyunca döşenecek şekil.
- **Sayım X** (sayı) — sütun sayısı.
- **Sayım Y** (sayı) — satır sayısı.
- **Boşluk X** (sayı) — hücreler arası yatay mesafe, **mm** cinsinden.
- **Boşluk Y** (sayı) — hücreler arası dikey mesafe, **mm** cinsinden.
- **Merkezle** (açık/kapalı) — kapalıyken (varsayılan) ızgara çıpadan tek bir yönde büyür; açıkken ızgara çıpa üzerinde ortalanır.
- **Kaynakla** (açık/kapalı) — dokunan kopyaları birleşik bölgeler halinde kaynaklar.
- **Kaynak Toleransı** (sayı) — kaynaklama için mesafe toleransı.

## Çıkışlar

- **Geometri** (herhangi) — kopyaların ızgarası, bir liste olarak; her hücre kendi grubudur.
