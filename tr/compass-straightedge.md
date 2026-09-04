<!-- breadcrumb -->
[Ana Sayfa](Home) › Pergel ve cetvel

‹ Önceki: [Elipsler](ellipses) | Sonraki: [Dikdörtgenler ve kareler](rectangles) ›

# Modelleme — Çizim

<!-- /breadcrumb -->

# Pergel ve cetvel yapısı

*Kağıt-geometri hamlesi: tam bir doğru veya çember çizin, önemsediğiniz geçişleri işaretleyin ve gerisinin kaybolmasına izin verin.*

<p align="center"><a href="../images/tr/diagrams/cs-construction.png"><img src="../images/tr/diagrams/cs-construction.png" width="52%" alt="Bitmiş bir yapı: taşıyıcı doğrular ve çemberler emekliye ayrılmış, geriye yalnızca işaretler ve çizilmiş yaylar — tutulan geçişler ve eğriler — taban doğrusunun üzerinde kalmış."></a></p>

Klasik pergel-cetvel yapıları hızla kalabalıklaşır — ihtiyacın olan tek şey bir geçişken her adım sayfada koca bir doğru veya çember bırakır. Locus'un cetvel-ve-pergel araçları **geçişleri** tutar ve **taşıyıcıları** derli toplu kaldırır.

Fikir şu: bir yapı doğrusu veya çemberi çizin, tutmaya değer kesişimlere tıklayarak onların üzerine **işaretler** düşürün, sonra bitirin — tam taşıyıcı gizli bir yardımcı gruba emekliye ayrılır, geriye yalnızca işaretlerin kalır.

## Üç araç

Üçü de **[Çiz menüsünde](menu-draw)** (ve komut paletinde) yaşar:

- **Cetvel** — iki noktadan geçen bir yapı **doğrusu**.
- **Pergel** — bir merkezden ve üzerindeki bir noktadan bir yapı **çemberi**.
- **Pergel: Yarıçap** — bir merkezden ve bir **boyut kaynağından** (mevcut bir çember, yay veya doğru parçası yarıçapı belirler) bir yapı çemberi. Bitmiş çemberi seçin, durum çubuğu kaynağını adlandırır ve o nesneyi hafifçe vurgular — bkz. [Pergel: Yarıçap](draw-compass-radius).

## Akış

<p align="center"><a href="../images/tr/diagrams/straightedge-steps.png"><img src="../images/tr/diagrams/straightedge-steps.png" width="100%" alt="Bir doğruyu kesen bir yapı çemberi üzerindeki üç adımlı akış: 1) taşıyıcıyı çiz (kesikli yapı çemberi); 2) geçişleri işaretle ve yayları sürükle — geçiş noktaları, işaret çizgileri ve çizilmiş bir yay canlı taşıyıcı üzerinde belirir; 3) bitir — taşıyıcı emekliye ayrılır, geriye yalnızca işaretler ve çizilmiş yay kalır."></a></p>

1. **Taşıyıcıyı çizin.** Bir araç seçin ve noktalarını yerleştirin — taşıyıcı, bir şeklin çizim ortasındaki hâliyle aynı görünümle kesikli önizlenir.
2. **Geçişleri işaretleyin.** Taşıyıcının başka geometriyle kesiştiği yere tıklayın. Her tıklama o geçişin ortasına kısa bir **işaret** çizgisi düşürür.
3. **Esc** veya **Enter** ile **bitirin.** Taşıyıcı — doğrusu/çemberi, tanımlayıcı noktaları ve işaretlediğiniz her geçiş — kalıcı gizli bir yardımcı gruba ("Gizli Doğrular" / "Gizli Çemberler") emekliye ayrılır. Yalnızca işaretler görünür kalır. Başlamadan önce çiziminizde zaten olan noktalar oldukları yerde bırakılır — yalnızca yapının kendisinin oluşturduğu iskele saklanır.

## Yay ve doğru parçası çizmek (strike)

<p align="center">
<a href="../images/tr/diagrams/cs-construct-compass.png"><img src="../images/tr/diagrams/cs-construct-compass.png" width="41%" alt="Canlı bir pergel çemberi (noktalı taşıyıcı) üzerinde işaretleme ve çizim: siyah işaret çizgileri geçiş noktalarında oturur — biri bir kesişimde (içi boş siyah halka), biri yapışmış bir noktada (yeşil yapışma halkası) — ve siyah çizilmiş bir yay alt çemberi boyunca uzanır. Yapı noktaları gösterilir; diğer çemberin çizilmiş yayı arka planda oturur."></a>
&nbsp;&nbsp;&nbsp;
<a href="../images/tr/diagrams/cs-construct-straightedge.png"><img src="../images/tr/diagrams/cs-construct-straightedge.png" width="24%" alt="Canlı bir cetvel doğrusu (noktalı, sonsuz) üzerinde işaretleme ve çizim: pergel işaretleri zaten yerindeyken, siyah çizilmiş bir doğru parçası doğru boyunca uzanır ve siyah işaret çizgileri onu keser, biri bir pergel yayıyla kesişimde. Yapı noktaları gösterilir."></a>
</p>

İşaretlemek bir geçişi işaretler; **çizmek (striking)** inşa ettiğiniz gerçek yayı veya doğru parçasını yerleştirir. İşaret modunda bir **tıklama** bir işaret düşürür — ama bir **sürükleme**, taşıyıcıya kilitli gerçek bir nesne çizer: bir pergel çemberi boyunca **çizilmiş bir yay**, bir cetvel doğrusu boyunca **çizilmiş bir doğru parçası**. Klasik pergel-cetvel hamlesinin üretken yarısı budur.

Kağıt üzerinde, pergel ucu yerleştirildikten sonra araç değiştirmek için durmazsınız — istediğiniz işaretleri düşürür ve istediğiniz tam yayları aynı geçişte, pergelin o tek ayarından çizersiniz. Locus bunları tam olarak bu nedenle birleştirir: işaretlemek ve çizmek ayrı modlar veya ayrı adımlar değil, aynı canlı taşıyıcı üzerinde yalnızca bir **tıklama** ile bir **sürükleme** arasındaki farktır.

1. Tıklamak yerine **taşıyıcı boyunca sürükleyin**. Önizleme taşıyıcı üzerinde gezinir — pergel çemberi boyunca kavis alan bir yay, cetvel üzerinde yatan bir doğru parçası — nereye demirleyeceğini işaretleyen her uçta bir nokta ile.
2. **Uçlar zaten orada olana yapışır.** Her uç sırayla şunu tercih eder: taşıyıcı üzerinde zaten bir nokta, sonra taşıyıcının başka geometriyle bir geçişi, sonra onun boyunca kayan yeni bir nokta — ve her iki uç da aynı muameleyi görür. **İlk** uç (bastığınız yer), ikincisiyle (bıraktığınız yer) tam olarak aynı şekilde yapışır, böylece mevcut bir nokta veya geçişin tam üzerinden başlayan bir çizim, yalnızca bittiğinde değil, ilk pikselden itibaren buna dair dürüsttür.
3. **Pergel yarıçapını korur.** Çizilmiş bir yay, taşıyıcı çemberin kendi merkezini alır, böylece yarıçapı *pergel yarıçapıdır* — ayarlanacak, senkronda tutulacak hiçbir şey yok. Her zaman kısa yoldan değil, sürüklediğiniz şekilde döner.

Sürükleyerek **oluşturduğunuz** bir uç, taşıyıcı üzerinde bir kayan noktadır — atılabilir iskele değil, gerçek, düzenlenebilir bir nokta. Çizdiğinizde yerinde gizlenir, yapının geri kalanıyla birlikte derli toplu hâle gelir, ama onu Katmanlar panelinden ortaya çıkarabilir ve çizimi daha sonra yeniden yerleştirmek için taşıyıcısı boyunca sürükleyebilirsiniz. **Yeniden kullandığınız** bir uç — mevcut bir nokta veya geçiş — görünür kalır. Çizilmiş bir nesne sıradan geometridir: stillendirilir, katmanlanır (**çizilmiş yay** / **çizilmiş doğru** olarak okunur) ve herhangi bir yay veya doğru parçası gibi dışa aktarılır, kendisi de işaretlenebilir ve onu seçmek tıpkı bir işaret gibi tüm taşıyıcı sistemini aydınlatır.

Bir tıklama ile bir sürükleme bırakma anında ayırt edilir, böylece küçük bir titreme yine de tıklama sayılır — ve sade bir tıklama yine yalnızca işaretler.

## İşaretler gerçek geometridir

Bir işaret özel bir ek açıklama değildir — uç noktaları taşıyıcı üzerinde giden sıradan bir kısa **doğru parçası** (cetvel) veya **yay**dır (pergel). Yani bir işaret diğer herhangi bir doğru parçası veya yay gibi **stillendirilir, katmanlanır, dışa aktarılır ve silinir** ve taşıyıcısı üzerinde canlı kalır: taşıyıcının inşa edildiği şeyi taşıyın, işaret onu izler.

Katmanlar panelinde bir işaret **işaret (doğru parçası)** veya **işaret (yay)** olarak okunur, böylece onu sıradan geometriden ayırt edebilirsiniz.

## Bir yapıyı seçmek

<p align="center">
<a href="../images/tr/diagrams/cs-select-compass.png"><img src="../images/tr/diagrams/cs-select-compass.png" width="41%" alt="Seçili bir pergel yapısı: emekli taşıyıcı çember mavi renkte ortaya çıkarılmış, işaretleri siyah, seçili çizilmiş yay kırmızı."></a>
&nbsp;&nbsp;&nbsp;
<a href="../images/tr/diagrams/cs-select-ruler.png"><img src="../images/tr/diagrams/cs-select-ruler.png" width="24%" alt="Seçili bir cetvel yapısı: taşıyıcı doğru mavi renkte ortaya çıkarılmış ve kenardan kenara uzanıyor, seçili çizilmiş doğru parçası kırmızı ve bir işaret siyah."></a>
</p>

Bir yapının herhangi bir parçasına — bir işarete, çizilmiş bir yaya, hatta emekli taşıyıcıya — tıklayın, Locus ait olduğu tüm sistemi aydınlatır. Taşıyıcı çember (veya doğru) ortaya çıkarılır ve üzerine inşa edilmiş işaretler ve çizimlerle birlikte **mavi** çizilir, tam tıkladığınız parça ise üstte **kırmızı** çizilir. Bir bakışta iki soruyu yanıtlar: hep birlikte tek bir yapı olarak ne hareket eder, ve gerçekte hangi işareti elinde tutuyorsunuz.

## Bir pergel veya cetvel sistemine ekleme yapmak

Bir yapı seçiliyken aracınızı yeniden çağırın — bir çember sistemi için **Pergel**, bir doğru sistemi için **Cetvel** — ve Locus yeni bir tane başlatmak yerine o sistemi yeniden açar: emekli taşıyıcı yeniden görünür ve daha fazla işaret ve çizilmiş yay eklemekte özgür olarak işaretle-ve-çiz moduna geri dönersiniz. Tekrar bitirerek onu tekrar saklarsınız.

## Gizli bir taşıyıcıya yapışmak

Taşıyıcı gizlendikten sonra bile, canlı bir **yapışma hedefi** olarak kalır — yeni noktaları hâlâ onun üzerine ve geçişlerinin üzerine yapıştırabilirsiniz. Sakladığınız bir yapının üzerine inşa etmeye devam etmenizi sağlayan şey budur. (Sıradan gizli nesneler yapışmaz; yalnızca bu yapı taşıyıcıları yapışır, tıpkı kılavuzların yapışabilir kalması gibi.)

## İşaretleri sonradan ayarlamak

- **Yeniden boyutlandırın:** bir veya daha fazla işaret seçin ve büyütmek veya küçültmek için **Yukarı / Aşağı**'ya basın. **Shift** on kat daha uzağa taşır, **Option** onda biri kadar. Tek bir geri alma adımıdır.
- **Daha fazla işaret ekleyin:** bir işaret sisteminin herhangi bir parçası seçiliyken eşleşen aracı yeniden çağırın (bir doğru sistemi için Cetvel, bir çember için Pergel) — Locus emekli taşıyıcıyı ortaya çıkarır ve sizi yeniden başlamak yerine işaretleme moduna geri bırakır.
- **Bir işareti seçmek onun sistemini yalıtır:** bir işarete tıklayın ve ilişkili her şey — çıpası, kardeş işaretleri, taşıyıcı ve taşıyıcının noktaları — geri soluklaşır, böylece yalnızca üstte opak çizilmiş seçili işaretle o yapıyı görürsünüz.

Varsayılan işaret uzunluğu [Ayarlar](preferences)'da belirlenir — pergel ve cetvel işaretleri için ayrı uzunluklar.

> [!CAUTION]
> **Sürümünüze karşı doğrulayın**
> Bu genç bir özellik. Araç adları, altında oturdukları menü ve işaret-ayarlama tuşları yazım anı itibarıyla günceldir — bir şey eşleşmezse sürümünüze karşı doğrulayın.

## İlgili

- [Çemberler ve yaylar](circles-arcs) · [Doğrular, ışınlar ve doğru parçaları](lines)
- [Ayarlar](preferences) — işaret uzunluğu
