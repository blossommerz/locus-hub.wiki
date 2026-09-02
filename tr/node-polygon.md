<!-- breadcrumb -->
[Ana Sayfa](Home) › [İlkeller](nodes-primitives) › Çokgen

‹ Önceki: [Kare](node-square) | Sonraki: [Izgara](node-grid) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-polygon.png, ../images/tr/diagrams/node-polygon.png -->
<h1><img src="../images/icons/node-polygon.png" width="60" alt="Çokgen düğümü simgesi">&nbsp;&nbsp;&nbsp;Çokgen (düğüm)</h1>

*Sıralı bir nokta listesinden kapalı, dolu bir bölge.*

<p align="center"><a href="../images/tr/diagrams/node-polygon-effect.png"><img src="../images/tr/diagrams/node-polygon-effect.png" width="440" alt="Çokgen düğümü, sıralı bir nokta listesini — 1'den 5'e kadar — düz parçalarla birbirine bağlar ve sonuncusunu ilkine kapatarak dolu bir bölge oluşturur. Şekli belirleyen şey, noktaların sırasıdır."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-polygon.png"><img src="../images/tr/diagrams/node-polygon.png" width="334" alt="Çokgen düğümü diyagramı"></a></p>

**Kategori:** [İlkeller](nodes-primitives) · **Ekle menüsü:** İlkeller ▸ Çokgen

Çokgen, sıralı bir **nokta** listesini kapalı, dolu bir **bölgeye** birleştirir — her nokta bir sonrakine düz bir doğru parçasıyla, sonuncusu da ilkine kapanarak. Bir nokta kümesini doğrudan bağlayın, ya da önce birkaç noktayı [Topla](node-collect). Üçten az nokta hiçbir şey oluşturmaz.

## Girişler

- **Points** (nokta) — çokgenin sıralı köşeleri, tek bir kablo üzerinde **tek bir liste** olarak alınır. Liste sırası *köşe sırasının kendisidir*: Çokgen onu 1 → 2 → 3 → … → sonuncu şeklinde dolaşır ve sonuncuyu ilkine kapatır, böylece noktaları yeniden sıralamak çokgeni yeniden şekillendirir. Zaten bir nokta listesi çıkaran her şey — bir [Izgara](node-grid), bir Ayrıştır, bir nokta alanı — doğrudan bağlanır. Bağımsız [Nokta](node-point) düğümlerinin her biri *tek* bir nokta yayar, bu yüzden ayrı noktalardan bir çokgen kurmak için, önce onları tek bir sıralı listede toplamak üzere [Topla](node-collect)'dan geçir, sonra onu bağla. Üçten az nokta hiçbir şey üretmez.

## Çıkışlar

- **Region** (bölge) — kapalı, dolu şekil.

## İlgili

- [Bölge](node-region) — noktalar yerine mevcut eğrileri kapat.
- [İlkeller düğümleri](nodes-primitives)
