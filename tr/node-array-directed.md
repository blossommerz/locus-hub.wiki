<!-- breadcrumb -->
[Ana Sayfa](Home) › [Dönüştür](nodes-transform) › Dizi: Yönlü

‹ Önceki: [Dizi](node-array) | Sonraki: [Yerleştir](node-place) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-array-directed.png" width="60" alt="Dizi: Yönlü düğümü simgesi">&nbsp;&nbsp;&nbsp;Dizi: Yönlü (düğüm)</h1>

*İki temel vektör boyunca kafes dizisi; Vektör 1/2 bir doğru parçası (a→b) ya da bir uç nokta + Taban noktası (uç − taban) olarak; eğik / çarpık / altıgen kafesler için; Dik dur (0/1/2) yamulmasını engeller.*

<p align="center"><a href="../images/tr/diagrams/node-array-directed-effect.png"><img src="../images/tr/diagrams/node-array-directed-effect.png" width="540" alt="Dizi: Yönlü etkisi: iki yön vektörü (Vektör 1 ve Vektör 2) boyunca döşenen bir L şekli, çarpık bir ızgara oluşturuyor."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-array-directed.png"><img src="../images/tr/diagrams/node-array-directed.png" width="334" alt="Dizi: Yönlü düğümü şeması"></a></p>

**Kategori:** [Dönüştür](nodes-transform) · **Ekle menüsü:** Dönüştür ▸ Dizi: Yönlü


## Girişler

- **Geometri** (herhangi) — kafes boyunca döşenecek şekil.
- **Sayım X** (sayı) — Vektör 1 boyunca adım sayısı.
- **Sayım Y** (sayı) — Vektör 2 boyunca adım sayısı.
- **Çarpıklığı Gider** (açılır liste) — vektörler çarpık olsa bile bloğu dikdörtgen tutar: **0** kapalı, **1** Vektör 1'i sütunlar boyunca doğrultur, **2** Vektör 2'yi satırlar boyunca doğrultur. Bağlı değilken bir açılır liste olarak gösterilir.
- **Vektör 1** (herhangi) — birinci temel adım; bir doğru parçası (a→b) ya da Taban ile eşleştirilmiş bir uç nokta.
- **Vektör 2** (herhangi) — ikinci temel adım; bir doğru parçası (a→b) ya da Taban ile eşleştirilmiş bir uç nokta.
- **Taban** (nokta) — uç nokta olarak verilen bir Vektörün ölçüldüğü nokta (uç − taban).
- **Merkezle** (açık/kapalı) — kapalıyken (varsayılan) kafes Taban'dan tek bir yönde büyür; açıkken Taban üzerinde ortalanır.
- **Kaynakla** (açık/kapalı) — dokunan kopyaları birleşik bölgeler halinde kaynaklar.
- **Kaynak Toleransı** (sayı) — kaynaklama için mesafe toleransı.

## Çıkışlar

- **Geometri** (herhangi) — kopyaların kafesi, bir liste olarak; her hücre kendi grubudur.

## Vektör 1 ve Vektör 2 — bir doğru parçası, ya da bir nokta + Taban

Her temel vektör *herhangi* türündedir ve geometriye özgü iki şekilde verilebilir:

- **Bir doğru parçası** — a→b yer değiştirmesi vektördür (yön ve uzunluk içinde yerleşiktir).
- **Düğümün Taban noktasıyla eşleştirilmiş bir nokta** — vektör *uç − taban*'dır. Tek başına bir nokta bir *konumdur*, vektör değildir; bu yüzden bir Taban noktası olmadan hiçbir şey üretmez (orijinden bir tahmin yürütülmez).
