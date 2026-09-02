<!-- breadcrumb -->
[Ana Sayfa](Home) › Veri

‹ Önceki: [Kesişim Noktaları](node-intersection-points) | Sonraki: [Doğru Parçasını Ayrıştır](node-explode-segment) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-data.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Veri düğümleri</h1>

*Düğüm paletinin Veri kategorisi.*

Bunları düğüm menüsünde **Veri**'den ekleyin. Her biri kendi sayfasına bağlanır.

<img src="../images/icons/node-explode-segment.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Doğru Parçasını Ayrıştır](node-explode-segment)** — bir doğru parçasının iki uç noktası (Start, End).

<img src="../images/icons/node-explode-line.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Doğruyu Ayrıştır](node-explode-line)** — sonsuz bir doğrunun iki tanımlayıcı noktası.

<img src="../images/icons/node-explode-ray.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Işını Ayrıştır](node-explode-ray)** — bir ışının kökeni ve üzerindeki bir nokta.

<img src="../images/icons/node-explode-arc.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Yayı Ayrıştır](node-explode-arc)** — bir yayın merkezi, uç noktaları ve yarıçapı.

<img src="../images/icons/node-explode-circle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Çemberi Ayrıştır](node-explode-circle)** — bir çemberin merkezi ve yarıçapı.

<img src="../images/icons/node-explode-polygon.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Dikdörtgeni / Çokgeni Ayrıştır](node-explode-polygon)** — kapalı bir şeklin köşe noktaları ve kenar doğru parçaları.

<img src="../images/icons/node-vertices.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Köşeler](node-vertices)** — bir bölge veya eğrinin köşe noktaları, noktalar olarak; köşeleri incelemek veya yinelenenleri bulmak için Preview'a bağla.

<img src="../images/icons/node-control-points.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Kontrol Noktaları](node-control-points)** — herhangi bir kübik kenarın Bézier kontrol noktaları, noktalar olarak (doğru/yay kenarları için boş).

<img src="../images/icons/node-separate-by-type.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Türe Göre Ayır](node-separate-by-type)** — geometriyi kendi gevşek noktalarına, açık eğrilerine ve kapalı bölgelerine böl.

<img src="../images/icons/node-filter-by-area.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Alana Göre Filtrele](node-filter-by-area)** — kapalı bölgeleri alana göre koru veya reddet (Min/Max; Max 0 = üst sınır yok); noktalar ve açık eğriler Kept'e geçer.

<img src="../images/icons/node-filter-by-index.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Her N'inciyi Koru](node-filter-by-index)** — her N'inci öğeyi koru, gerisini reddet (Every adımı belirler, Offset fazı); her iki çıkış da canlıdır.

<img src="../images/icons/node-keep-range.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Aralığı Koru](node-keep-range)** — öğelerin bitişik bir dizisini koru (Start'tan Start+Count'a); gerisi Rejected'e gider.

<img src="../images/icons/node-keep-by-pattern.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Desene Göre Koru](node-keep-by-pattern)** — öğeleri bir metin maskesiyle (0/1 veya T/F) ya da bir Text düğümünden bağlanan bir dizin listesiyle koru; gerisi Rejected'e gider.
<img src="../images/icons/node-math.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Hesap](node-math)** — satır içi bir açılır menüden iki sayıyı birleştir (Add / Subtract / Multiply / Divide); sıfıra bölmeye ve sonsuz olmayan sonuçlara karşı korur.

<img src="../images/icons/node-separate-xy.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[XY Ayır](node-separate-xy)** — bir noktayı X ve Y sayılarına böl (iki sayı çıkışı).

<img src="../images/icons/node-distance.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Mesafe](node-distance)** — iki nokta arasındaki düz çizgi mesafesi, sayı olarak; türetmek yerine bir aralığı ölç (bir altıgenin ikinci köşesi gibi).

<img src="../images/icons/node-length.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Uzunluk](node-length)** — giriş eğrilerinin toplam uzunluğu: bir doğru parçası, bir yay, ya da bütün bir konturun çevresi (doğru + yay parçaları toplanır).

<img src="../images/icons/node-angle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Açı](node-angle)** — iki kol arasında bir tepedeki iç açı (Vertex→A, Vertex→B), derece cinsinden 0-180; Rotate'in Angle'ıyla aynı birimler.

<img src="../images/icons/node-radius.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Yarıçap](node-radius)** — bir çember veya yayın yarıçapı (tam), ya da bir doğru parçasının uzunluğu, sayı olarak çekilir.

<img src="../images/icons/node-area.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Alan](node-area)** — giriş bölgelerinin toplam kapalı alanı, sayı olarak (delikler çıkarılır, yaylar tamdır); Length'in alan ikizi.

<img src="../images/icons/node-collect.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Topla](node-collect)** — girişleri tek bir listede topla; her öğe ayrı kalır (bağladıkça bir soket ekler).

<img src="../images/icons/node-item-at-index.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Dizindeki Öğe](node-item-at-index)** — bir listeden konumuna göre bir öğe çek (0 tabanlı; negatif sondan sayar).

<img src="../images/icons/node-list-length.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Liste Uzunluğu](node-list-length)** — bir listenin/koleksiyonun kaç öğe tuttuğu (her bölge, eğri, nokta veya ışın bir öğedir, Dizindeki Öğe'nin kullandığı aynı bölme); onu bir Random Max'ına veya bir Array adedine besle.

<img src="../images/icons/node-reverse.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Ters Çevir](node-reverse)** — bir listedeki öğelerin sırasını ters çevir.

<img src="../images/icons/node-shift.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Kaydır](node-shift)** — liste sırasını Amount kadar döngüsel olarak döndür (pozitif, öndeki öğeleri sona taşır).

<img src="../images/icons/node-sort.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Sırala](node-sort)** — öğeleri Area, X, Y, Radius veya Angle'a göre sırala; Descending sırayı ters çevirir.

<img src="../images/icons/node-dedupe.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Yinelenenleri Kaldır](node-dedupe)** — işlevsel olarak özdeş yinelenen şekilleri kaldır (aynı şekil, aynı yer, bir tolerans içinde), ilkini koruyarak; örn.

<img src="../images/icons/node-weld-vertices.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Köşeleri Kaynakla](node-weld-vertices)** — her kontur içindeki çakışan köşeleri birleştir ve bıraktıkları sıfır uzunluklu kenarları kaldır (Tolerance ne kadar yakın olacağını belirler); yuvarlatmaların yinelenen noktalarda başarısız olmasının çözümü.

<img src="../images/icons/node-cleanup.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Temizle](node-cleanup)** — iğne/kıymık artıklarını kaldır: çakışan köşeleri kaynakla, sivri uçları kaldır (neredeyse teğet bir mantıksal kırpmanın bıraktığı bıyıklar) ve minimum alanın altındaki konturları at.

<img src="../images/icons/node-select-outer-edges.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Dış Kenarları Seç](node-select-outer-edges)** — girişin çevresi: yalnızca bir komşusu olan her kenar (iç/paylaşılan kenarların iki tane vardır).

<img src="../images/icons/node-mark-as-seam.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Dikiş Olarak İşaretle](node-mark-as-seam)** — verilen kenarları (örn. Dış Kenarları Seç'ten) dikiş olarak işaretleyin, böylece Kaynakla döşeme/kopya sınırlarını çözebilir.
