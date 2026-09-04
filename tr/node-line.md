<!-- breadcrumb -->
[Ana Sayfa](Home) › [İlkeller](nodes-primitives) › Doğru

‹ Önceki: [Doğru parçası](node-segment) | Sonraki: [Işın](node-ray) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-line.png" width="60" alt="Doğru düğümü simgesi">&nbsp;&nbsp;&nbsp;Doğru (düğüm)</h1>

*İki noktadan geçen sonsuz doğru (uzun bir doğru, sonlu bir parça değil) — bir doğru listesi elde etmek için nokta listesini tek bir noktaya karşı kablolayın.*

<p align="center"><a href="../images/tr/diagrams/node-line-effect.png"><img src="../images/tr/diagrams/node-line-effect.png" width="480" alt="Üç noktalık bir listeyle paylaşılan tek bir nokta; sonsuz bir doğru, paylaşılan noktadan ve listedeki her noktadan geçer — üç doğrudan oluşan bir demet."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-line.png"><img src="../images/tr/diagrams/node-line.png" width="334" alt="Doğru düğümü şeması"></a></p>

**Kategori:** [İlkeller](nodes-primitives) · **Ekle menüsü:** İlkeller ▸ Doğru


## Girişler

- **Nokta 1** (nokta) — doğrunun içinden geçtiği birinci nokta.
- **Nokta 2** (nokta) — doğrunun içinden geçtiği ikinci nokta.

Nokta listeleri dizin dizine eşleşir. Bir *listeyi* bir tarafa, *tek* bir noktayı diğer tarafa kablolayın; o tek nokta listedeki her noktayla paylaşılır — liste girdisi başına bir doğru. Her ikisi de birden fazla nokta içeren, eşit olmayan uzunluktaki listeler, daha kısa listenin uzunluğuna kırpılır.

## Çıkışlar

- **Doğru** (eğri) — her nokta çiftinden geçen sonsuz doğru — bir liste kablolandığında tek bir doğru ya da bir doğru listesi.

## İlgili

- **Modelleme görünümünde:** [Doğru](draw-line) — aynı doğruyu doğrudan tuval üzerinde çizin.
