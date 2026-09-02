<!-- breadcrumb -->
[Ana Sayfa](Home) › Düğümlere Dönüştür

‹ Önceki: [Pişir](bake) | Sonraki: [İki pencere modu](two-window) ›

# Modelleme ve Düğümleri Köprüleme

<!-- /breadcrumb -->

# Düğümlere Dönüştür

*Elle inşa edilmiş bir yapıyı canlı, parametrik bir düğüm grafiğine dönüştür.*

<p align="center"><a href="../images/tr/diagrams/convert-before-after.png"><img src="../images/tr/diagrams/convert-before-after.png" width="100%" alt="Solda, Modelleme penceresi: elle bir yapı — noktalar, soluk bir pergel çemberi ve vurgulu seçili bir şekil. Sağa işaret eden Düğümlere Dönüştür etiketli bir ok, Düğümler penceresine gider: iki Referans düğümü (A ve B) ve bir Kaydırıcı bir Macro cluster'ı besler, onun çıktısı bir Gerçekleştir düğümüne akar."></a></p>

Tuval üzerinde elle bir motif çizersiniz — noktalar, doğrular, çemberler, tam bir yapı. **Düğümlere Dönüştür**, seçtiğiniz nesne(ler)i alır ve *onları*, kaydırıcılarla ve referans noktalarıyla sürebileceğiniz bir **düğüm grafiği** olarak yeniden inşa eder. Seçimin dayandığı ama sizin seçmediğiniz her şey — üzerindeki noktalar, doğrular veya eğriler — tuvalde canlı kalır ve bir **referans** olarak içeri akar. Seçim sınırdır: daha fazla dönüştürmek için daha fazla seçin; bir şeyi seçilmemiş bırakın, canlı bir giriş olarak kalır. Elle çizmenin parametrik karşılığıdır: bir kez taslağınızı çıkarın, sonra düğüm sisteminde tekrarlayın ve çeşitlendirin.

## Ne elde edersiniz

<p align="center"><a href="../images/tr/diagrams/convert-anatomy.png"><img src="../images/tr/diagrams/convert-anatomy.png" width="100%" alt="Oluşturulan düğüm grafiği. Solda, 'kökler, kaydırıcılar ve anahtarlar — tuvalde kalır, grafiği sürer' etiketli kesikli bir kutunun içinde, iki Referans düğümü (A, B), bir Kaydırıcı ve bir Anahtar. Bunlar ortadaki istiflenmiş bir Macro cluster düğümünü ('paketlenmiş yapı') besler — girişleri Kaydırıcı'dan bir sayı t ve Anahtar'dan bir mantıksal 'side' içerir — onun Pattern çıkışı sağdaki bir Gerçekleştir düğümüne akar ('seçili nesne başına bir Gerçekleştir')."></a></p>

Sonuç üç parça hâlinde gelir:

- **Dışarıda tutulan kök noktalar, kaydırıcılar ve anahtarlar.** Yapının üzerine astığınız serbest noktalar tuvalde kalır ve **Referans düğümleri** aracılığıyla grafiği besler — böylece tuvaldeki bir kök noktayı sürüklemek tüm grafiği canlı olarak sürer. Seçmediğiniz yukarı akıştaki başka her şey — seçimin dayandığı bir doğru veya eğri — yeniden inşa edilmek yerine canlı kalarak aynı şekilde referanslanır. Nokta olmayan serbest değerler (bir noktanın bir eğri boyunca konumu, bir bölme sayısı, bir ofset mesafesi) **Kaydırıcılar** olarak gelir; ve yapının yaptığı ya-ya-da seçimleri — bir yayın dönüşü, bir teğetin veya açıortayın hangi tarafı aldığı — **Anahtarlar** olarak çıkar. İkisi de cluster'ın dışında oturur, böylece istediğiniz zaman ayarlayabilir veya çevirebilirsiniz.
- **Bir cluster olarak paketlenmiş yapı.** O köklerden türetilen her şey — orta noktalar, teğetler, kesişimler, mantıksal işlemler vb. — gerçek düğümler olarak yeniden inşa edilir ve **Macro** adlı tek bir cluster'a sarılır. İç kablolamayı görmek veya düzenlemek için açın; grafiği derli toplu tutmak için kapalı bırakın.
- **Seçili nesne başına bir Gerçekleştir düğümü.** Seçtiğiniz her nesne, onu tekrar modele somutlaştıran kendi **Gerçekleştir** düğümünü alır — net bir bire bir eşleme, her biri ayrı ayrı adlandırılabilir.

Soldan sağa okunduğunda, grafik şudur: **kök noktalar (+ kaydırıcılar) → Macro cluster → Gerçekleştir**.

## Orijinalin yerinde kalır

Elle çizilmiş yapı yok edilmez. Dönüştürdüğünüz nesneler **gizlenir** — **Dönüştürülmüş Kaynak** adlı bir gruba tıkılır, ihtiyaç duyduğunuzda kurtarılabilir. Canlı bir giriş olarak kalan her şey — kök noktalar ve seçimin yalnızca referansladığı yukarı akış — yeni grafiği süren şey olduğu için tuvalde görünür ve düzenlenebilir kalır.

## Sadık, sadece geçerli değil

Düğümlere Dönüştür, çalışan herhangi bir yapıyı değil **aynı** yapıyı yeniden üretir. Yapının yaptığı seçimleri korur — bir kesişimin hangi geçişi aldığı, bir yayın dönüş yönü, bir teğetin tarafı — böylece yeniden inşa edilen geometri tam olarak orijinalin indiği yere iner.

Tam yelpazedeki çizim ve yapı araçlarını işler — noktalar, doğrular, ışınlar, çemberler, yaylar, elipsler, dikdörtgenler ve kareler, bölgeler ve mantıksal işlemler, kayan noktalar, yansımalar, orta noktalar ve bölmeler, teğetler ve açıortaylar, hatta işaret çizgileri ve referans görüntüleri. Ölçüler ve kılavuzlar gibi ek açıklamalar bir yapının geometrisinin parçası değildir, bu yüzden basitçe olduğu yerde bırakılır; ve nadir bir durumda yukarı akıştaki bir şey hâlâ yeniden inşa edilemiyorsa, Locus onu yalnızca kısmen dönüştürmek yerine bunu açıkça söyler.

## Notlar

- Onu **komut paletinden** çalıştırın — bir Modelleme-penceresi komutudur.
- [İki pencere modunda](two-window), **önce pencereleri birleştirin**; Düğümlere Dönüştür düğüm grafiğine inşa eder ve şimdilik iki pencerenin bir arada olmasına ihtiyaç duyar.

> **Düğümlere Dönüştür, eski Macro özelliğinin yerini alır.** Eskiden bir yapı makrosunu tanımlayıp tekrar oynattığınız yerde, şimdi onu canlı bir düğüm grafiğine dönüştürüyorsunuz — daha esnek ve düğüm sisteminin yapabildiği her şeye doğrudan bağlanıyor.
