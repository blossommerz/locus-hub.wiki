<!-- breadcrumb -->
[Ana Sayfa](Home) › [Yapı](nodes-construct) › Böl

‹ Önceki: [Orta Nokta](node-midpoint) | Sonraki: [Eğri Üzerinde Nokta](node-point-on-curve) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-divide.png" width="60" alt="Böl düğümü simgesi">&nbsp;&nbsp;&nbsp;Böl (düğüm)</h1>

*Her A→B aralığını n eşit parçaya bölen n−1 nokta (Parçalar düzenlenebilir; listeleri dizin dizine eşler). Doğru Parçası'na kablolanan bir yay veya çember üzerinde de çalışır.*

<p align="center"><a href="../images/tr/diagrams/node-divide-effect.png"><img src="../images/tr/diagrams/node-divide-effect.png" width="100%" alt="Böl etkisi: Nokta A'dan Nokta B'ye bir doğru parçası, dört eşit aralıklı noktayla beş eşit parçaya bölünüyor."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-divide.png"><img src="../images/tr/diagrams/node-divide.png" width="334" alt="Böl düğümü şeması"></a></p>

**Kategori:** [Yapı](nodes-construct) · **Ekle menüsü:** Yapı ▸ Böl


## Girişler

- **Doğru Parçası** (eğri) — aralığı bölünecek bir doğru parçası, yay veya çember; bunu *ya da* aşağıdaki iki noktayı kablayın. Kablolu bir doğru parçası/yay/çember, Nokta A / Nokta B'ye göre önceliklidir ve kablolanan her düz doğru parçası, yay ve çember bölünür. Açık bir yay, düz bir aralıkla aynı şekilde n−1 iç noktasını düşürür; tam bir çemberin uç noktası olmadığından, başlangıç açısından saat yönünün tersine giderek eşit aralıklı tüm n noktasını alır.
- **Nokta A** (nokta) / **Nokta B** (nokta) — hiçbir doğru parçası kablolu değilken kullanılan aralık uçları. Nokta listeleri dizin dizine eşleşir; bir taraftaki tek bir nokta, diğer taraftaki her noktayla paylaşılır.
- **Parçalar** (herhangi) — her aralığın kaç eşit parçaya bölüneceği (düzenlenebilir, varsayılan 4 → 3 iç nokta). Bir sayı ya da bir değer alanı alır.

## Çıkışlar

- **Noktalar** (nokta) — tek bir nokta değil, bir **liste**: her aralığın n−1 iç bölme noktası, tek düz bir listede birleştirilmiş (tüm aralıklar sırayla). Bir doğru parçasını 5 parçaya bölün, 4 noktalık bir liste elde edersiniz. Belirli tek bir noktayı çekmek için — ilk bölmeyi ya da ortadakini — bunu bir [Dizindeki Öğe](node-item-at-index) düğümüne kablayın ve onun **Dizin**'ini ayarlayın (0 tabanlı: 0, A'ya en yakın nokta, B'ye doğru sayarak). Aşağı akışta bir nokta listesi kabul eden her şey (Yerleştir, [Topla](node-collect) yoluyla Çokgen ve benzerleri) tüm listeyi bir kerede alabilir.

## İlgili

- **Modelleme görünümünde:** [Böl](construct-divide) — aynı bölme noktalarını doğrudan tuval üzerinde oluşturun.
