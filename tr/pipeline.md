<!-- breadcrumb -->
[Ana Sayfa](Home) › Yarım ton hattı

‹ Önceki: [Phyllotaxis](phyllotaxis) | Sonraki: [Alan-duyarlı düğümler](field-nodes) ›

# Görüntü-Güdümlü Alanlar

<!-- /breadcrumb -->

# Yarım ton hattı

*Bir görüntüden geometriyi yönlendirmek — Görüntü → Görüntü örnekleme → Eğri eşleyici → alan-duyarlı bir düğüm → Gerçekleştir.*

Locus, geometriyi bir **görüntüden** yönlendirebilir; böylece bir fotoğraf veya gradyan, değişen noktalardan, çizgilerden veya döşemelerden oluşan bir alana — bir yarım tona — dönüşür. Bu, düğümlerden oluşan küçük, birleştirilebilir bir hattır.

## Zincir

1. **Görüntü** — düğüm grafiğine bir raster görüntü yükleyin.
2. **Görüntü örnekleme** — görüntünün parlaklığını (ya da belirli bir kanalı) bir
   **değer alanına** okuyun: uzaydaki herhangi bir nokta için, oradaki piksele dayanarak bir sayı döndüren bir işlev. Görüntünün tasarımınızın üzerinde nasıl sarıldığını veya uzadığını yönetir.
3. **Eğri eşleyici** — bu değerleri, çıkış min/maks ile düzenlenebilir bir eğri üzerinden (Photoshop'un Eğrileri gibi) yeniden eşler — böylece parlaklığın efektine nasıl eşlendiğini kontrol edersiniz. Tuval üzerindeki alan hayaleti için bir önizleme anahtarı vardır.
4. **Alan-duyarlı bir düğüm** — bir alanı kabul eden bir düğüme (Ölçek, Ofset, Çember yarıçapı, Döndür açısı, Yerleştir, …) alanı besleyin. Düğüm, alanı **öğe başına** örnekler ve her şekle bulunduğu yere göre bir değer verir.
5. **[Gerçekleştir](realize)** — ortaya çıkan geometri alanını gerçek yapın.

## Kanonik örnek

<p align="center"><a href="../images/tr/diagrams/pipeline-placement.png"><img src="../images/tr/diagrams/pipeline-placement.png" width="70%" alt="Modelleme tuvali: LL ve LR olarak etiketlenmiş iki alt köşe noktasıyla yerleştirilmiş yumuşak bir radyal-gradyan görüntüsü, başlangıç noktasında tek küçük bir kare dış hattıyla"></a></p>

<p align="center"><a href="../images/tr/diagrams/pipeline-array.png"><img src="../images/tr/diagrams/pipeline-array.png" width="70%" alt="Görüntü alanını kaplayan 21x21'lik bir kare ızgarasına dizilmiş tek kare, LL ve LR köşe noktaları işaretli"></a></p>

<p align="center"><a href="../images/tr/diagrams/pipeline-graph.png"><img src="../images/tr/diagrams/pipeline-graph.png" width="100%" alt="Düğüm grafiği: referanslanmış LL ve LR noktaları, gradyan küçük resmini gösteren bir Görüntü düğümüne, oradan Görüntü örneklemeye; referanslanmış bir Kare Bölge Dizi'ye; Dizi, Ölçek'in geometrisine ve görüntü alanı Ölçek'in ölçek girişine; Ölçek bir Önizleme'ye — önizlemeler görüntü ve dizi üzerinde de var"></a></p>

<p align="center"><a href="../images/tr/diagrams/pipeline-result.png"><img src="../images/tr/diagrams/pipeline-result.png" width="70%" alt="Yarım ton sonucu: parlak merkezde büyük, karanlık kenarlara doğru küçücük noktalara incelen siyah kareler alanı, LL ve LR köşe noktaları işaretli"></a></p>

Küçük şekillerden oluşan bir ızgara → bir görüntü alanı tarafından yönlendirilen **Ölçek** → her şekil yerel parlaklığa göre boyutlandırılır = klasik bir yarım ton. Ölçek'i Döndür veya Ofset ile değiştirin, aynı görüntü farklı bir efekti yönlendirsin. İşte baştan sona.

**1 — Görüntüyü yerleştirin ve motifi çizin.** Görüntünün alt köşeleri (LL, LR) olarak iki noktayı referanslayın, sonra başlangıç noktasında tekrarlanacak şekil olarak küçük bir kare çizin.

**2 — Kareyi görüntü boyunca dizin.** Bir **Dizi** düğümü, görüntünün alanını kopyalarla doldurur — burada 11 mm aralıklı 21×21'lik bir ızgara.

**3 — Düğüm grafiği.** Referanslanmış **Kare Bölge**, **Dizi**'ye beslenir; görüntünün parlaklığı (**Görüntü → Görüntü örnekleme**) **Ölçek**'in *Ölçek* girişine beslenir; **Dizi**, **Ölçek**'in *Geometri*sine beslenir. Ölçek, alanı kopya başına örnekler. (Bu minimal örnek her aşamayı önizler ve isteğe bağlı Eğri eşleyiciyi atlar.)

**4 — Sonuç.** Her kopya altındaki parlaklığa göre ölçeklenir — görüntü parlak olduğu yerde büyük, karanlık olduğu yerde hiçliğe küçülür. Bir yarım ton.

## Sırada

Hangi girişlerin bir alan okuduğu için [Alan-duyarlı düğümler](field-nodes)e bakın.
