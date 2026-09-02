<!-- breadcrumb -->
[Ana Sayfa](Home) › Elipsler

‹ Önceki: [Çemberler ve yaylar](circles-arcs) | Sonraki: [Pergel ve cetvel](compass-straightedge) ›

# Modelleme — Çizim

<!-- /breadcrumb -->

# Elipsler

*Bir merkez ve iki eksen noktasından tam elipsler ve eliptik yaylar çiz.*

<p align="center"><a href="../images/tr/diagrams/ellipse-tools.png"><img src="../images/tr/diagrams/ellipse-tools.png" width="72%" alt="Solda: üç noktadan bir elips — bir merkez, bir Büyük Eksen noktası (ona giden çubuk uzun yarıçapı ve eğimi belirler) ve bir Küçük Eksen noktası (kısa yarıçap). Sağda: aynı elips üzerinde, bir sarma okuyla bir başlangıç noktasından bir bitiş noktasına taranan eliptik bir yay; elipsin geri kalanı kesikli gösterilir."></a></p>

Elipsler, Locus'ta çemberler ve yayların hemen yanında birinci sınıf yapı nesneleridir. Onları üç noktadan kurarsın, tam olarak render edilirler ve tamamen canlı kalırlar — tanımlayıcı noktalardan herhangi birini yeniden hedefle, elips yeniden şekillenir.

## Elips aracı

Bir elips üç noktayla tanımlanır: bir **merkez**, **büyük eksen** üzerinde bir nokta (uzun yarıçapı ve eğimi belirler) ve bir **küçük eksen noktası** (büyük eksenden uzaklığı kısa yarıçapı belirler). Bu üçüne sırayla tıkla, Locus dolu elipsi çizer.

Üç nokta da düzenlenebilir ve yeniden hedeflenebilir kalır, bu yüzden elips asla "pişirilmez" — merkezi sürükle, taşısın; büyük eksen noktasını sürükle, uzasın veya dönsün; küçük noktayı sürükle, şişsin veya yassılaşsın.

## Eliptik Yay aracı

Eliptik yay, bir elipsin açık bir dilimidir. Aynı üç şekil noktasıyla başlar — merkez, büyük, küçük — sonra elips üzerinde bir **başlangıç** noktası ve bir **bitiş** noktası alır. Üç şekil noktasına, sonra bir başlangıç noktasına tıkla, sonra yayı kısa ya da uzun yoldan taramak için imleci döndür ve onaylamak için tıkla. Dairesel Yay aracını tam olarak yansıtır.

## Bir elipsi doldurma

Kapalı bir elips, tıpkı bir çember gibi birinci sınıf **doldurulabilir** bir nesnedir: seç ve **Bölge** aracını kullan, ya da **Dolgu** aracıyla içine tıkla, Locus eğriyi olduğu yerde doldurur — bir bölge döngüsü gerekmez. Dolgu, Katmanlar stil şeridinde görünür ve SVG'ye aktarılır. Bkz. [Bir çemberi veya elipsi doldurma](circles-arcs#filling-a-circle-or-ellipse).

## Tam render ve kesişimler

Elipsler ekranda küçük düz kenar zincirleri olarak değil, gerçek elipsler olarak çizilir. Kesişimler de tamdır: bir **doğru, ışın veya doğru parçası** bir elips veya eliptik yayla buluştuğunda, Locus kesin kesişim noktalarını hesaplar ve yayın taraması dikkate alınır — çizilen yayın dışındaki bir kesişim doğru şekilde bağlanmaz.

> [!CAUTION]
> **Yapıya karşı doğrula**
> Akılda tutulması gereken birkaç sınır var. Bir elips bir **çember, yay veya başka bir elipsle** buluştuğunda, kesişim çok yüksek hassasiyetle çözülür ama kapalı form yerine sayısal bir yöntemle. Ve elipsler henüz taşkın-doldurma düzenlemesinin parçası değildir, bu yüzden bir elips sınırına karşı bir bölgeyi taşkın-dolduramazsın. Bir tasarım bunlara dayanıyorsa, sürümüne karşı doğrula.

## İlgili

- **Düğüm grafiğinde:** [Elips](node-ellipse) · [Eliptik Yay](node-elliptical-arc) — aynı elipsleri düğüm olarak kur.
