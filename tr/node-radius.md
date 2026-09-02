<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Yarıçap

‹ Önceki: [Açı](node-angle) | Sonraki: [Alan](node-area) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-radius.png" width="60" alt="Yarıçap düğümü simgesi">&nbsp;&nbsp;&nbsp;Yarıçap (düğüm)</h1>

*Bir çember veya yayın yarıçapı (tam), ya da bir doğru parçasının uzunluğu, sayı olarak çekilir.*

<p align="center"><a href="../images/tr/diagrams/node-radius-effect.png"><img src="../images/tr/diagrams/node-radius-effect.png" width="340" alt="Vurgu renginde bir yarıçap çubuğu olan bir çember ve yarıçapının 14.0 mm olarak okunması."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-radius.png"><img src="../images/tr/diagrams/node-radius.png" width="334" alt="Yarıçap düğümü diyagramı"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Yarıçap


## Girişler

- **Geometry** (herhangi) — ölçülecek çember, yay, doğru parçası veya noktalar.

## Çıkışlar

- **Radius** (sayı) — yarıçap (veya doğru parçası uzunluğu), sayı olarak, **mm** cinsinden.

## Radius'un okuduğu

**Radius**, beslediğiniz geometriden bir uzunluk çeker, bir Çember'in Radius girişiyle aynı kuralı kullanarak:

- **Bir çember veya yay** — tam yarıçapı.
- **Bir doğru parçası, ya da iki nokta** — uçlar arasındaki mesafe.
- **Üç veya daha fazla nokta** — ağırlık merkezinden ortalama mesafeleri.
