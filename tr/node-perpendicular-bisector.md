<!-- breadcrumb -->
[Ana Sayfa](Home) › [Yapı](nodes-construct) › Orta Dikme

‹ Önceki: [Paralel](node-parallel) | Sonraki: [Açıortay](node-angle-bisector) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-perpendicular-bisector.png" width="60" alt="Orta Dikme düğümü simgesi">&nbsp;&nbsp;&nbsp;Orta Dikme (düğüm)</h1>

*AB doğru parçasına, orta noktasından dik olan doğru.*

<p align="center"><a href="../images/tr/diagrams/node-perpendicular-bisector-effect.png"><img src="../images/tr/diagrams/node-perpendicular-bisector-effect.png" width="440" alt="A ve B noktaları AB doğru parçasıyla birleştirilmiş; düğüm, AB'nin orta noktasından 90 derecede geçen doğruyu çiziyor, iki yarımda eşit işaretler ve orta noktada bir dik açı işaretiyle."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-perpendicular-bisector.png"><img src="../images/tr/diagrams/node-perpendicular-bisector.png" width="334" alt="Orta Dikme düğümü şeması"></a></p>

**Kategori:** [Yapı](nodes-construct) · **Ekle menüsü:** Yapı ▸ Orta Dikme

Bölünecek doğru parçasını düğüme vermenin iki yolu vardır ve **ikisinden birini** kullanırsınız: hazır bir **Doğru Parçası** kablayın, ya da iki ucu **Nokta A** ve **Nokta B** olarak verin. Bir doğru parçası kablolanmışsa önceliklidir ve iki nokta girişi yok sayılır; Doğru Parçası'nda hiçbir şey yokken düğüm A ve B'ye döner.

## Girişler

- **Doğru Parçası** (eğri) — uçları bölünecek doğru parçasını belirleyen bir doğru parçası (ya da düz doğru parçaları içeren herhangi bir geometri). Bu şekilde kurulduğunda, orta dikme hareket ederken bu uçları takip eder. Kablolanan her düz doğru parçası kendi orta dikmesini verir.
- **Nokta A** (nokta) / **Nokta B** (nokta) — yalnızca hiçbir doğru parçası kablolu değilken kullanılan yedek: orta dikme, A→B'nin orta noktasından dik açıyla geçer. Nokta listeleri dizin dizine eşleşir, çift başına bir doğru.

## Çıkışlar

- **Doğru** (eğri) — orta dikme doğrusu.

## İlgili

- **Modelleme görünümünde:** [Orta Dikme](construct-perpendicular-bisector) — aynı orta dikmeyi doğrudan tuval üzerinde inşa edin.
