<!-- breadcrumb -->
[Ana Sayfa](Home) › [Görüntüleme](nodes-display) › İncele

‹ Önceki: [Gerçekleştir](node-realize) | Sonraki: [Cluster'larla çalışma](clusters) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-data-box.png" width="60" alt="İncele düğüm simgesi">&nbsp;&nbsp;&nbsp;İncele (düğüm)</h1>

*İçeri akan her türlü verinin metin okumasını gösterin — her veri türü uygun, türe özgü bir açıklama alır ve bir satıra tıklamak o parçayı Modelleme penceresinde vurgular.*

<p align="center"><a href="../images/tr/diagrams/node-data-box.png"><img src="../images/tr/diagrams/node-data-box.png" width="334" alt="İncele düğüm şeması"></a></p>

**Kategori:** [Görüntüleme](nodes-display) · **Ekle menüsü:** Görüntüleme ▸ İncele


## Girişler

- **Veri** (herhangi) — metin olarak gösterilecek değer.

## Ne gösterir

İncele, gelen değerin türüne göre okumasını uyarlar — tek bir değer veya bir liste:

- **Sayı** — değer, düz biçimlendirilmiş.
- **Mantıksal** — `true` veya `false`.
- **Dize** — tırnak içinde metin, ya da `(empty string)`.
- **Nokta** — her noktanın `(x, y)` koordinatları, satır başına bir tane. Çoklu noktalı bir değer ayrıca bir sınırlayıcı kutu özet satırı da alır.
- **Eğri** — her kontur `closed`/`open` · doğru parçası sayısı · uzunluk olarak, her ışın da başlangıç noktası olarak. Sonsuz bir yapı doğrusu `infinite line` olarak okunur ve özetin toplam uzunluğundan hariç tutulur. Özet, kontur sayısını, doğru parçası sayısını ve toplam uzunluğu toplar.
- **Bölge** — her kontur `fill`/`hole` · alan · eğri sayısı olarak. Özet, grupları, net alanı, brüt alanı ve delik sayısını toplar.
- **Renk** — hex artı `rgb(...)`, renk tam opak değilse bir `α` yüzdesi eklenir.
- **Görüntü** — piksel boyutları ve opaklık yüzdesi; özet, dünya-uzayı sınırlarını verir.
- **Ölçü** — her ölçünün türü ve ölçülen değeri (bir uzunluk, derece cinsinden bir açı ya da bir yarıçap/çap). Çoklu ölçü değeri, özetinde bir sayı alır.
- **Alan** ([Görüntü örnekleme](node-image-sample)'nin çıkardığı şey) — örnekleme çözünürlüğü; bir önizleme mevcut olduğunda özet, dünya-uzayı sınırlarını verir.
- **Boş** (hiçbir şey kablolanmamış, ya da boş bir sonuç) — bir tire.

## Listeler

Bir liste kablolayın, İncele her öğeyi kendi satırında numaralandırır. Her öğe aynı türü paylaştığında, altındaki bir özet bloğu bunları toplar — sayılar min/maks/toplam/ortalama alır, mantıksallar bir doğru/yanlış bölünmesi alır, diğer türler bir sayı alır. Türleri karışık bir liste `mixed` olarak işaretlenir ve her satır kendi öğesinin türüyle etiketlenir.

## Vurgulamak için tıklama

İncele düğümünün gövdesindeki bir satıra tıklayarak Modelleme penceresinde o belirli geometri parçasını vurgulayın — bir listeden bir nokta, çok konturlu bir eğrinin tek bir konturu, bir bölge, birkaçından bir ölçü, ya da bir bütün liste öğesi. Bu yalnızca geometri taşıyan verileri (noktalar, eğriler, bölgeler, ölçüler, görüntüler) hayaletleştirir; bir skaler, renk veya alan satırının vurgulanacak bir şeyi yoktur.

## Çıkışlar

_Yukarıdaki açıklamaya bakın._
