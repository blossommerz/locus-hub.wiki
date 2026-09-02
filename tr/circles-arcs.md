<!-- breadcrumb -->
[Ana Sayfa](Home) › Çemberler ve yaylar

‹ Önceki: [Doğrular, ışınlar ve doğru parçaları](lines) | Sonraki: [Elipsler](ellipses) ›

# Modelleme — Çizim

<!-- /breadcrumb -->

# Çemberler ve yaylar

*Çemberleri merkez-ve-nokta ile, pergel yarıçapıyla ya da üç noktadan çizin, ve tam yaylar tarayın.*

<p align="center"><a href="../images/tr/diagrams/circle-methods.png"><img src="../images/tr/diagrams/circle-methods.png" width="100%" alt="Bir çember oluşturmanın üç yolu. Çember: Merkez + Nokta — bir merkez ve çember üzerinde bir nokta, bir yarıçap iğnesiyle birleşir. Çember: Merkez + Yarıçap — yarıçap başka bir nesneden alınır: bir kaynak çember yarıçapını yeni çembere aktarır. Çember: 3 Nokta — üç noktadan geçen çevrel çember. Üretilen çember mavi; tanımlayıcı noktalar ve kaynak geometri koyudur."></a></p>

Locus'ta çemberler ve yaylar tamdır — birçok kısa kenarla yaklaştırılmak yerine baştan sona gerçek dairesel geometri olarak kalırlar. Bu hassasiyet mantıksal işlemlerin, ofsetlerin ve dışa aktarımın temiz çıkmasını sağlayan şeydir.

## Merkez ve noktayla çember

En doğrudan çember: bir merkeze tıklayın, sonra çember üzerinde oturan ikinci bir noktaya tıklayın. Aralarındaki mesafe yarıçaptır. İkisi de canlı nokta olduğundan, birini sürüklemek çemberi yeniden boyutlandırır veya taşır ve üzerine inşa edilen her şey onu izler.

## Merkez ve yarıçapla çember (pergel)

Pergel çemberi yarıçapını çember üzerinde bir noktadan değil, bir **değerden** ayarlar. Bir merkeze tıklayın, sonra yarıçapı iki yoldan birinde verin:

- Bir **sayı** yazın.
- Yarıçapı mevcut bir nesneden çekin — bir doğru parçasına tıklayın (uzunluğu yarıçap olur) ya da başka bir çember veya yaya (yarıçapı yarıçap olur).

Yarıçapı başka bir nesneden çektiğinizde, bağlantı canlı kalır: o kaynağı yeniden boyutlandırın, ondan inşa edilen her pergel çemberi de yeniden boyutlanır. Paylaşılan, düzenlenebilir bir boyuta kilitli bir çember ailesini bu şekilde tutarsınız.

## Üç noktadan çember (çevrel çember)

Üç noktaya tıklayın, Locus hepsinden geçen tek çemberi — çevrel çemberi — çizer. Merkezi ve yarıçapı üç noktadan türetilir, böylece onları sürüklerken canlı kalır. Üç nokta düz bir doğru üzerinde düşerse çizilecek bir çember yoktur ve bu durum basitçe atlanır.

## Yay aracı

<p align="center"><a href="../images/tr/diagrams/arc-winding.png"><img src="../images/tr/diagrams/arc-winding.png" width="70%" alt="Her iki panelde de aynı merkez, başlangıç ve bitiş noktaları. Küçük yay: imleci kısa yoldan döndürmek daha kısa yayı işler (alternatif, daha uzun yay kesikli gösterilir). Büyük yay: uzun yoldan döndürmek daha uzun yayı işler (kısa olan kesikli). Bir ok, işlenen yay boyunca dönme yönünü gösterir."></a></p>

Bir yay, kısmi bir çemberdir. Bir merkeze, sonra bir başlangıç noktasına tıklayın, sonra yayı bitişine kadar taramak için **imleci döndürün** — yay hareket ettikçe canlı önizlenir ve tıklama onu onaylar. Yarıçap merkez-başlangıç mesafesinden gelir.

Döndürme, yayın hangi yöne gideceğini kontrol etmenizi sağlayan şeydir. Küçük yay için kısa yoldan tarayın, ya da büyük yayı onaylamak için imleci uzun yoldan gezdirin. (Bir yay bunun yerine sabit bir üç noktadan inşa edildiğinde, aralarındaki kısa yolu alır.)

## Bir çemberi veya elipsi doldurmak

Tam bir çember (veya [elips](ellipses)) birinci sınıf bir **doldurulabilir** nesnedir — ona dolgu vermek için bir bölge döngüsüne sarmanız gerekmez. Bunu yapmanın iki yolu:

- Çemberi seçin ve **Bölge** aracını kullanın, ya da
- **Dolgu** aracını seçin ve çemberin **içine** tıklayın.

Her iki durumda da Locus kapalı eğriyi olduğu yerde doldurur. Dolgu örneği daha sonra Katmanlar stil şeridinde görünür, iç kısmı tıklanarak seçilebilir hâle gelir ve dolgu **SVG'ye dışa aktarılır** (bkz. [SVG dışa aktarma](export-svg)). Çemberler iç içe olduğunda, Dolgu aracıyla tıklamak tıklamayı çevreleyen **en küçük** çemberi doldurur.

> [!TIP]
> Çemberler ve yaylar tam kaldığından, aralarındaki bir mantıksal işlem çokgen yaklaşıklığı değil yay olarak geri döner — ve ofsetler ile SVG dışa aktarımı da tam kalır. Hassasiyet önemli olduğunda çok kenarlı çokgenler yerine gerçek yaylara başvurun.

## İlgili

- **Düğüm grafiğinde:** [Çember: Merkez + Nokta](node-circle-center-point) · [Çember: Merkez + Yarıçap](node-circle-center-radius) · [Çember: 3 Nokta](node-circle-3-points) · [Yay](node-arc) — aynı çemberleri ve yayları düğüm olarak inşa edin.
