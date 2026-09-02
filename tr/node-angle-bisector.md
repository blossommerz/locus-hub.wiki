<!-- breadcrumb -->
[Ana Sayfa](Home) › [Yapı](nodes-construct) › Açıortay

‹ Önceki: [Orta Dikme](node-perpendicular-bisector) | Sonraki: [Teğet](node-tangent) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-angle-bisector.png" width="60" alt="Açıortay düğümü simgesi">&nbsp;&nbsp;&nbsp;Açıortay (düğüm)</h1>

*Bir açıyı ikiye böler: tepe noktası + iki kol (noktalar veya doğru parçaları/ışınlar/doğrular).*

<p align="center"><a href="../images/tr/diagrams/node-angle-bisector-effect.png"><img src="../images/tr/diagrams/node-angle-bisector-effect.png" width="620" alt="İki kare. Solda, Doğru (varsayılan): iki kollu bir tepe noktası ve tepe noktasından her iki yöne uzanan tam bir doğru olarak çizilmiş vurgu renkli açıortay; eşit açı işaretleri iki yarının eşit olduğunu gösterir. Sağda, Sadece Işın: aynı açı, ama açıortay tepe noktasına sabitlenmiş ve yalnızca ileri doğru uzanan bir ışın."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-angle-bisector.png"><img src="../images/tr/diagrams/node-angle-bisector.png" width="334" alt="Açıortay düğümü diyagramı"></a></p>

Tepe noktası olmayan iki doğru, kesişimlerini ikiye böler. 'Sadece Işın' anahtarı, tam bir doğru yerine tepe noktasından bir ışın çıktısı verir.

**Kategori:** [Yapı](nodes-construct) · **Ekle menüsü:** Yapı ▸ Açıortay


## Girişler

- **Tepe Noktası** (nokta) — açıortayın üzerinde durduğu köşe noktası (iki doğru biçiminde yok sayılır).
- **Kol 1** (herhangi) — bir nokta ya da bir doğru/ışın/doğru parçası olarak ilk kol.
- **Kol 2** (herhangi) — bir nokta ya da bir doğru/ışın/doğru parçası olarak ikinci kol.
- **Sadece Işın** (açık/kapalı) — tam bir doğru yerine tepe noktasından ileri doğru bir ışın çıktısı ver.

## Çıkışlar

- **Doğru** (eğri) — açıortay doğrusu (Sadece Işın açıkken bir ışın).

## Kolları vermenin iki yolu

**Kol 1** ve **Kol 2**, *herhangi* türündedir ve düğümün ne olduklarına bağlı iki biçimi vardır:

- **İki nokta + bir Tepe Noktası** — açıortay Tepe Noktasında durur ve Tepe Noktası→Kol 1 ile Tepe Noktası→Kol 2 yönleri arasındaki açıyı ikiye böler. (Nokta listeleri dizin sırasına göre eşleşir.)
- **Tepe Noktası olmadan iki doğru / ışın / doğru parçası** — açıortay, iki doğrunun kesişiminden geçer; Tepe Noktası girişi yok sayılır. (Paralel doğrular, aralarındaki ortadaki doğruya bölünür.)
- **Karma** — bir doğru kolu ve bir nokta kolu, bir Tepe Noktasıyla birlikte — her kol, Tepe Noktasından dışarı doğru bir yön katkısında bulunur ve açıortay Tepe Noktasında durur.

Tam bir doğru yerine sabit noktadan bir ışın çıkarmak için **Sadece Işın**'ı aç.

## İlgili

- **Modelleme görünümünde:** [Açıortay](construct-angle-bisector) — aynı açıortayı doğrudan tuval üzerinde oluştur.
