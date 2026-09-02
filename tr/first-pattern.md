<!-- breadcrumb -->
[Ana Sayfa](Home) › İlk deseniniz

‹ Önceki: [Arayüz turu](interface-tour) | Sonraki: [Tuval temelleri](canvas) ›

# Başlarken

<!-- /breadcrumb -->

# İlk deseniniz

*Kısa, uygulamalı bir tur — küçük bir yapı kurun, sonra düğüm grafiğinden yönlendirin.*

Bu iki bölümlük tur, elle küçük bir yapı kurar ve sonra onu düğüm grafiğine besler. Taze, boş bir belge varsayar ve hassasiyet henüz önemli değildir — amaç, parçaların nasıl bağlandığını hissetmektir.

## Bölüm 1: İlk yapınız

Bölüm 1, Locus'u çalıştıran iki fikri gösterir: geometri **ilişkisel** kalır — girişleri hareket ettiği anda güncellenir — ve bir nokta bir **eğriye tutturulabilir**, böylece onun boyunca kayar.

### İki nokta çizin

<p align="center"><a href="../images/first-pattern/two-points.png"><img src="../images/first-pattern/two-points.png" width="100%" alt="Tuval üzerinde iki serbest nokta, A ve B"></a></p>

**Çiz ▸ Nokta**'yı seçin ve iki nokta bırakmak için tuvale iki kez tıklayın. Sonra **Esc**'e basın.

> [!IMPORTANT]
> **Komutlar arasında Escape'e basın.** Escape iki şey yapar: içinde bulunduğunuz aracı bitirir *ve* mevcut seçiminizi temizler. İkinci kısım önemlidir — çoğu Locus komutu, zaten seçili olan geometriyi alıp mümkünse girişi olarak kullanır, bu yüzden geriye kalmış bir seçim sessizce bir sonraki komutuna sızıp onun ne yaptığını değiştirebilir. Önce **Esc**'e basmak her komuta temiz bir sayfa verir. Şimdi alışkanlığı kurun: **komut → Escape → sonraki komut.**

### Çemberi çizin

<p align="center"><a href="../images/first-pattern/circle.png"><img src="../images/first-pattern/circle.png" width="100%" alt="İki noktadan kurulan bir çember — merkezde A, kenarda B"></a></p>

**Çiz ▸ Çember: Merkez + Nokta**'yı seçin. Merkezi belirlemek için ilk noktaya, sonra yarıçapı belirlemek için ikinci noktaya tıklayın — o ikinci noktadan geçen bir çember belirir. Sonra **Esc**'e basın.

### Bağlı kaldığını gözlemleyin

Noktalardan birini tutun ve hareket ettirin. Çember onu takip eder — merkezi sürükleyin, tüm çember kayar; dış noktayı sürükleyin, çember büyür veya küçülür. Bu **ilişkiselliktir**: çember, o iki nokta tarafından tanımlandığını hatırlar, bu yüzden onlar her değiştiğinde güncellenir.

### Çembere bir nokta tutturun

<p align="center"><a href="../images/first-pattern/glider.png"><img src="../images/first-pattern/glider.png" width="100%" alt="Çember üzerindeki kayan nokta C'den B noktasına bir doğru parçası"></a></p>

1. Herhangi bir seçimi temizlemek için **Esc**'e basın, sonra **Çiz ▸ Doğru Parçası**'nı seçin.
2. Çemberin **üzerinde** oturan noktaya tıklayın, sonra doğru parçasının uzak ucu için **çemberin herhangi bir yerine** tıklayın. Bu ikinci tıklama çemberin üzerine indiği için, Locus yeni noktayı ona bağlar — bir **kayan nokta** — ve iki nokta arasında bir doğru parçası çizer. Sonra **Esc**'e basın.

### Kayan noktanın kilitli kaldığını gözlemleyin

Yeni noktayı tutun ve hareket ettirin. Serbestçe hareket etmek yerine, **çember boyunca kayar** — uzayda sabit bir noktaya değil, o eğriye kilitlidir.

Şimdi çemberi yeniden boyutlandırmak için orijinal dış noktayı tekrar sürükleyin. Kayan nokta boyutu değiştikçe çember üzerinde kalır — eğriye tutturulmuştur, bu yüzden eğri nereye giderse oraya gider.

Küçük bir eskizde tüm fikir bu: her nesne kendini tanımlayan şeyi hatırlar ve bir nokta bir eğrinin gittiği her yere onunla birlikte gidebilir.

## Bölüm 2: Geometrinizi düğümlerde kullanma

Bölüm 1, Modelleme penceresinde kaldı. Bölüm 2, o geometriyi Düğümler penceresine gönderir; orada onu tekrarlayabilir ve dönüştürebilirsiniz — ve hepsi çizdiğiniz yapıyla bağlı kalır.

### Geometriyi düğüm grafiğine gönderin

<a href="../images/first-pattern/reference.png"><img src="../images/first-pattern/reference.png" width="100%" alt="s1 doğru parçası ve A noktası, Düğümler penceresine iki Referans düğümü olarak referanslanmış (solda çentikli)"></a>

1. Seçiminizi temizlemek için **Esc**'e basın. Sonra çemberin **merkez noktasını** ve çizdiğiniz **doğru parçasını** **Shift-tıklayarak** ikisi de seçili olsun.
2. **Düzen ▸ Düğümlerde Referansla**'yı seçin. Düğümler penceresinde, her nesne için bir tane olmak üzere iki düğüm belirir. Her biri sol kenarında küçük bir **çentik** taşır — Modelleme penceresinden geldiğinin işareti. (Bunlar **[Referans](reference)** düğümleridir: yapınıza geri dönen canlı işaretçiler.)

> [!TIP]
> Düğümler penceresinde bir Referans düğümüne tıklayın, nesnesi Modelleme penceresinde parlar — bir giriş düğümünün hangi yapı nesnesine işaret ettiğinden emin olmanın hızlı bir yolu.

### Düğüm grafiğinde döndürün

<a href="../images/first-pattern/rotate.png"><img src="../images/first-pattern/rotate.png" width="100%" alt="s1 doğru parçasına (Geometri) ve A noktasına (Merkez) bağlı Döndür düğümü, Açı 45 — model orijinal doğru parçasını ve döndürülmüş bir kopyasını gösteriyor"></a>

1. Düğümler penceresine tıklayın, sonra bir Döndür düğümü bırakmak için **Dönüştür ▸ Döndür**'ü seçin.
2. Doğru parçanın düğümündeki **geometri** soketinden Döndür düğümündeki **geometri** soketine sürükleyin. Sonra merkez noktasının düğümünü Döndür düğümünün **merkez** soketine sürükleyin.
3. Döndür, doğru parçasını o merkez noktası etrafında döndürür — belirlenen bir **açı** kadar, belirlenen bir sayı kadar tekrarlanarak — **Tekrar** değeri.

> [!NOTE]
> **Hangi yön pozitif?** **Pozitif bir açı saat yönünde döner**, **negatif bir açı saat yönünün tersine döner** — matematik dersinden alışık olabileceğiniz saat yönünün tersinin tam tersi.

### Bir düğümün ne yaptığını görün

**Döndür** düğümüne tıklayın. Sonucu Modelleme penceresinde parlar, böylece döndürülmüş kopyaları görebilirsiniz. Açısını ve **Tekrar** değerini değiştirmek için düğüme çift tıklayın ve bunu yaparken vurgunun güncellendiğini izleyin.

Düğümden tıklamayı bırakın, vurgu kaybolur. Genel kural bu: **çıktısını önizlemek için herhangi bir zamanda herhangi bir düğümü seçin**, modelde vurgulanır — her adımın ne ürettiğini böyle kontrol edersiniz.

### Önizlemeyi ekranda tutun

<a href="../images/first-pattern/preview.png"><img src="../images/first-pattern/preview.png" width="100%" alt="Döndür düğümünün Geometri çıkışı bir Önizleme düğümüne bağlanmış, sonucu ekranda tutuyor"></a>

1. Hiçbir şey seçili olmadığında bile bir sonucu görünür tutmak için, bir Önizleme düğümü eklemek üzere **Görüntüleme ▸ Önizleme**'yi seçin.
2. **Döndür**'den akan geometriyi **Önizleme** düğümüne takın. Döndürülmüş kopyalar artık Modelleme penceresinde kendi başlarına gösterilmeye devam eder.

### Hâlâ hepsi canlı

Modelleme penceresine geri dönün ve noktalarından birini sürükleyin. Çember yeniden boyutlanır, doğru parçası ve kayan noktası onu takip eder, döndürülmüş kopyalar da tam onlarla birlikte güncellenir — tüm zincir, yerleştirdiğiniz ilk noktadan düğüm grafiğinin sonuna kadar bağlı kalır.

## Bölüm 3: Kaydırıcılarla değişiklikleri etkileşimli yapma

<a href="../images/first-pattern/slider.png"><img src="../images/first-pattern/slider.png" width="100%" alt="Değer 3, Min 1, Maks 10, Adım 1'e ayarlı Kaydırıcı, Döndür düğümünün Tekrar soketine bağlanmış — model C'den yelpaze gibi açılan üç çizgi gösteriyor"></a>

Şu anda Döndür düğümünün **Tekrar** değeri elle düzenlediğiniz sabit bir sayı. Bir **Kaydırıcı**, onu sürükleyebileceğiniz bir denetime dönüştürür — ve tüm zincir canlı olduğu için, desen onu hareket ettirdikçe tepki verir.

1. Düğümler penceresine geri dönün, bir Kaydırıcı düğümü bırakmak için **Giriş ▸ Kaydırıcı**'yı seçin.
2. Kaydırıcının sayısını çift tıklayarak yapılandırmasını açın ve **Değer 3, Min 1, Maks 10, Adım 1**'i ayarlayın — 1'den 10'a kadar, 3'e ayarlı, tam sayılı bir kaydırıcı.
3. Döndür düğümüne çift tıklayın ve **açısını** **10°**'ye ayarlayın.
4. Kaydırıcının çıkışından Döndür düğümünün **Tekrar** soketine sürükleyin.
5. Şimdi kaydırıcıyı sürükleyin. Döndürülmüş kopyaların sayısı gerçek zamanlı değişir — onu hareket ettirdikçe kopyaların Önizleme'de belirip kaybolmasını izleyin.

Akıştaki her şey hâlâ geçerlidir: Modelleme penceresinde bir noktayı hareket ettirin, kopyalar onun etrafında yeniden döner; değeri kaydırın, sayı onunla değişir — yapı, düğüm grafiği ve kaydırıcı hepsi tek bir bağlı sistemdir.

## Bölüm 4: Düğüm sisteminde gerçek programlama

<a href="../images/first-pattern/program.png"><img src="../images/first-pattern/program.png" width="100%" alt="Kaydırıcı (8), Döndür açısına 360 ÷ 8 = 45° hesaplayan bir Hesap düğümünü besliyor, modelde sekiz çizgi eşit bir yıldız oluşturuyor"></a>

Kaydırıcı kaç kopya alacağını belirler — ama çoğu değerde bu kopyalar çemberi eşit doldurmaz. Bunu biraz aritmetikle düzeltelim ve tüm sistemi küçük bir programa dönüştürelim.

Fikir şu: bir çember **360°**'dir. 360'ı sahip olduğunuz çizgi sayısına bölün, her çizginin tamamen etrafını eşit doldurmak için dönmesi gereken tam açıyı elde edersiniz. Sekiz çizgi → her biri 45°; on iki çizgi → her biri 30°. Düğüm grafiği bu matematiği sizin için canlı olarak yapabilir.

1. Düğümler penceresinde, bir Hesap düğümü bırakmak için **Veri ▸ Hesap**'ı seçin.
2. **Üst sayısını 360**'a ayarlayın ve işlemini **Böl**'e ayarlayın.
3. **Kaydırıcınızı** Hesap düğümünün **ikinci sayısına** sürükleyin — düğüm grafiği artık 360 ÷ (kaydırıcı) hesaplıyor.
4. Kaydırıcıyı **8**'e ayarlayın, sonra kontrol etmek için Hesap düğümünün çıkışının üzerine gelin: çemberi 8 parçaya bölmek her biri için **45°** verir.
5. Hesap düğümünün çıkışını Döndür düğümünün **açı** soketine sürükleyin.

Şimdi açı sabit bir sayı değil — sayıyı belirleyen aynı kaydırıcıdan *hesaplanıyor*. Kaydırıcıyı sürükleyin, çember her değerde eşit şekilde çizgilerle dolu kalır: daha fazla çizgi daha küçük bir açı, daha az çizgi daha geniş bir açı demektir, her zaman tam 360°'yi doldurarak.

> [!TIP]
> Tuval üzerindeki öğe numaraları gözünüze engel oluyorsa, Önizleme düğümündeki **Sayılar** anahtarını kapatın.

Ekstra eğlence için, Modelleme penceresine geri dönün ve orijinal noktalarından herhangi birini hareket ettirin. Tüm çizgi yelpazesi değişikliği izler — yapı, aritmetik ve kaydırıcı hepsi tek bir bağlı sistemdir.

> [!TIP]
> **Tebrikler — az önce bir program yazdınız.** Bir ilişki tanımladınız — *kopyalar, sayı ne olursa olsun her zaman çemberi doldurmalı* — bir kez bağladınız ve artık ne değiştirirseniz değiştirin geçerliliğini koruyor. Düğüm grafiğinde kurmak bu demek: bir sonucu çizmek değil, sonucun nasıl davranması gerektiğini tanımlamak.

## Bölüm 5: Devreyi tamamlama

Çizgi yelpazeniz bitmiş görünüyor — ama Modelleme penceresinde döndürülmüş kopyalardan birine tıklamayı deneyin. Yapamazsınız. İmlecinizin tam yanından kayıp giderler. O kopyalar **hayaletlerdir**: Döndür düğümünün ürettiğinin canlı bir önizlemesi, tutabileceğiniz, ölçebileceğiniz veya üzerine inşa edebileceğiniz gerçek geometri değil. Onları kalıcı olarak modele getirmek için **Gerçekleştirirsiniz**.

<a href="../images/first-pattern/realize.png"><img src="../images/first-pattern/realize.png" width="100%" alt="Döndür düğümünün çıkışı bir Gerçekleştir düğümüne bağlanmış, model görünümünde sekiz dolu doğru parçasından oluşan yeni bir grup beliriyor"></a>

1. Düğümler penceresinde **Önizleme düğümünü silin** — onu gerçek geometri yapan bir şeyle değiştirmek üzeresiniz.
2. Bir **Gerçekleştir** düğümü bırakmak için **Görüntüleme ▸ Gerçekleştir**'i seçin.
3. Döndür düğümünün çıkışını Gerçekleştir düğümüne sürükleyin ve Modelleme penceresini izleyin: **yeni bir geometri grubu** belirir — bu sefer hayalet değil, dolu.

Şimdi Modelleme penceresine geri dönün ve o çizgilerden birine tıklayın. Seçilir ve **vurgu izi** nereden geldiğini göstermek için yanar: grup vurgulanır, Düğümler penceresinde de onu oluşturan Gerçekleştir düğümü vurgulanır. **Gerçekleştir düğümünü** seçin, gerçekleştirilen geometrinin *tamamı* aynı anda vurgulanır — düğüm ve geometri aynı şeyin iki ucudur.

### Gerçekleştirilmiş geometri üzerine inşa etme

Gerçekleştirilmiş çizgiler gerçek nesneler olduğundan, üzerlerine inşa edebilirsiniz — birinin üzerine merkezlenmiş bir çember çizin, başka birine bir nokta tutturun — ve o yeni nesneler tutturulmuş kalır, yapınız akış yukarısında değiştikçe gerçekleştirilmiş geometriyi izler.

<a href="../images/first-pattern/realize-build.png"><img src="../images/first-pattern/realize-build.png" width="100%" alt="Gerçekleştirilmiş geometrinin üzerine inşa edilen, ona tutturulmuş kalan yeni bir çember"></a>

> [!CAUTION]
> Buna henüz güvenmeyin. Gerçekleştirilmiş geometri **sayı her değiştiğinde yeniden yapılır** — bu yüzden üzerine inşa ettiğiniz her şey ayaklarınızın altından yeniden inşa edilebilir, kaydırıcıyı sürüklediğinizde beklenmedik sonuçlar verir. Bunu, bugün üzerine bitmiş bir desen inşa edecek bir temel olarak değil, daha fazla deneyim kazandığınızda mümkün olacakların bir önizlemesi olarak düşünün.

Şimdi devrenin tamamını dolaştınız: Modelleme penceresinde bir yapı, düğüm grafiğine gönderildi, döndürüldü, bir kaydırıcıyla yönlendirildi, küçük bir aritmetikle şekillendirildi ve gerçek geometri olarak modele geri getirildi. Locus Studio uçtan uca bu.

## İlgili

- [Topluluk ve destek](community) — soru sorun, çalışmanızı paylaşın ve bir lisans alın.
