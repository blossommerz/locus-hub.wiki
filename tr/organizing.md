<!-- breadcrumb -->
[Ana Sayfa](Home) › Düğüm grafiğini düzenli tutmak

‹ Önceki: [Kaydırıcılar ve sayı girişleri](sliders) | Sonraki: [Listeler ve koleksiyonlar](lists-collections) ›

# Düğümler Penceresi

<!-- /breadcrumb -->

# Düğüm grafiğini düzenli tutmak

*Gruplar, röleler, otomatik yerleşim ve okunabilir bir düğüm grafiği için diğer araçlar.*

Bir desen tarifi hızla büyür. Bu araçlar yoğun bir düğüm grafiğini okunabilir tutar — hepsi kozmetiktir, bu yüzden hiçbiri deseninizin neye eşitlendiğini değiştirmez.

## Gruplar

Bir dizi düğümü bir **Grup**'a sarın: arkalarına çizilen, üyelerinin etrafına kendini sığdıran renkli, etiketli bir kutu. Seçiminizi gruplamak için **⌘G**'ye, bir grubu kaldırmak için **⌘⇧G**'ye basın (Windows'ta bu sayfaların **⌘** gösterdiği her yerde **Ctrl** kullanın). Etiket çipinden veya sağ tık menüsünden yeniden renklendirin veya yeniden adlandırın. Gruplar dosyanızla birlikte kaydedilir ve bir grubu taşımak üyelerini de onunla birlikte taşır.

> [!NOTE]
> Buradaki bir Grup, tuvali düzenlemek için tamamen görsel bir arka plandır. Düğümleri tek bir yeniden kullanılabilir düğümde toplayan bir cluster'dan farklıdır — bkz. [Cluster'lar](clusters).

## Röleler

Bir **Röle**, bir kablonun değerini değiştirmeden onu yeniden yönlendiren ve etiketleyen küçük bir geçiş kapsülüdür. Bir tane araya eklemek için bir kabloya çift tıklayın, sonra sağ tıklayıp Ekle, Yeniden Adlandır veya Sil'i seçin. Uzun bir bağlantıya bir isim vermek veya onu diğer düğümlerin etrafından temiz bir şekilde bükmek için röleler kullanın.

## Yerleşimi Düzenle

<p align="center"><a href="../images/tr/diagrams/asanoha-recipe.png"><img src="../images/tr/diagrams/asanoha-recipe.png" width="100%" alt="Soldan sağa beş aşama: küçük bir A–E–C üçgeni tutan bir pergel-çember yapısı; o üçgenin içe doğru ince bir kaburgaya ofsetlenmesi; üçgenin üç-katlı bir birime döndürülmesi; tekrar döndürülerek altı-katlı bir rozete dönüştürülmesi; ve rozetin sürekli bir asanoha alanına döşenmesi."></a></p>

<p align="center"><a href="../images/tr/diagrams/organizing-before.png"><img src="../images/tr/diagrams/organizing-before.png" width="100%" alt="Karışık bir düğüm grafiği: kartlar üst üste binmiş ve yığılmış, kısa kablolar kendi üzerlerine geri dönüyor, net bir akış yönü yok."></a></p>

<p align="center"><a href="../images/tr/diagrams/organizing-after.png"><img src="../images/tr/diagrams/organizing-after.png" width="100%" alt="Düzenle'den sonra aynı düğüm grafiği: aynı kartlar ve kablolar temiz soldan sağa katmanlar halinde düzenlenmiş, soldaki kaynak düğümleri Ofset, Döndür, Doğru Parçası ve Dizi: Yönlü boyunca akıp sağdaki bir Önizleme'ye ulaşıyor, kablolar katmanlar arasında temizce yönlendiriliyor."></a></p>

Tüm düğüm grafiğini otomatik düzenlemek için **⌘L**'ye basın. Locus, düğümleri kabloların nefes alacak ve birbirlerinin etrafından yönlenecek yeri olsun diye bol boşluklu, temiz soldan sağa katmanlar halinde düzenler. Tek bir adımdır, bu yüzden sonucu beğenmezseniz tek bir **⌘Z** geri alır.

İşte bunun gerçek bir tarifte neye değdiği. Aşağıdaki düğüm grafiği bir *asanoha* (kenevir yaprağı) deseni inşa ediyor — bir üçgen, ince bir kaburgaya ofsetlenmiş, altı-katlı bir rozete döndürülmüş, sonra düzlem boyunca döşenmiş:

*Yapı → ofset → döndür ×3 → döndür ×6 → dizi — bir düzine kadar düğüm.*

Hiçbir tek adım kablolamak zor değil. Ama fikir şekillenirken tuvale bırakılan düğümler — buraya bir kaydırıcı, oraya bir referans, yer olan her yere — hızla birikir. Aceleyle inşa edilip büyüdüğü yerde bırakılınca, aynı tarif şöyle görünür:

*Önce — aceleyle kablolanmış tarif: kartlar üst üste binmiş, kablolar birbirinin üzerine geri dönüyor.*

Bir **⌘L**, ve aynı düğümler ile aynı kablolar temiz soldan sağa katmanlara yerleşiyor:

*Sonra **⌘L** — aynı düğümler ve aynı kablolar, temiz soldan sağa katmanlarda.*

## Kablo geçiş noktaları

Bir kabloyu elle şekillendirebilirsiniz:

- Bir kabloya **geçiş noktası** bırakmak için **Alt-tıklayın**.
- Eğriyi yeniden şekillendirmek için bir geçiş noktasını **sürükleyin**; kablo onun içinden pürüzsüzce akar.
- Bir geçiş noktasını seçip kaldırmak için **Delete**'e basın.

Tek bir düğümü taşıyın ve geçiş noktaları uçlar soketleri izlerken yerinde kalır. Bütün bir grubu veya çoklu seçimi taşıyın ve içerideki elle yönlendirilmiş kablolar düğümlerle birlikte hareket eder.

## Yukarı akış ve aşağı akışı seç

Bütün bir dalı yakalamak için, seçiminize *akan* her şeyi eklemek üzere **⌘U**'yu, ona *bağımlı* her şeyi eklemek üzere **⌘⇧U**'yu kullanın. İkisi de bir düğümün sağ tık menüsünde de var. Gruplamadan veya taşımadan önce bir alt-tarif seçmek için kullanışlı.

## Bir kablo demetini marki ile seç

Düğüm grafiği boyunca bir marki sürüklediğinizde normalde düğümleri süpürürsünüz. Ama kutu **hiçbir düğüm** yakalamadığında, bunun yerine üzerinden geçtiği **kabloları** seçer — böylece gevşek bir bağlantı demetini lastik bantla toplayıp her birini tek tek aramadan tek hamlede silebilirsiniz. Sürüklemeyi boş tuvalde başlatın, kutuyu yalnızca istediğiniz kabloların üzerine çizin ve onları kesmek için **Delete**'e basın.

## Bir düğümü kilitle

Bir düğümü yerinde tutmak için sağ tıklayın ve **Kilitle**'yi seçin. Kilitli bir düğüm taşınamaz veya düzenlenemez, bu yüzden üzerinde çalıştığınız etrafında ayarladığınız bir grafik parçası yerinde kalır.

Kilitleme **bağımlılık farkındadır ve modele kadar uzanır**: bir düğümü kilitlemek, o düğümün bir Referans aracılığıyla yönlendirdiği model nesnelerini de kilitler. Düğüm kilitliyken, o nesneler tuvalde onun altından taşınamaz veya düzenlenemez — tarif ve ürettiği geometri birbiriyle uyumlu kalır. Düğümün kilidini açın ve tekrar özgür olurlar.

## Düğüm grafiği için geri alma

Düğüm düzenleyicisi, modelinkinden ayrı, **kendi** geri alma geçmişini tutar — 100 adıma kadar. Bütün bir sürükleme veya düzenleme tek bir adım sayılır ve her tür değişiklik kapsanır: ekleme, silme, kablolama, bir değeri düzenleme, gruplama ve geçiş noktalarını yeniden şekillendirme. Düğümler paneli etkinken geri almak için **⌘Z**, yinelemek için **⌘⇧Z** kullanın.

## Bir düğümü devre dışı bırak

Bir düğümü silmeden atlamak için sağ tıklayın ve **Devre dışı bırak**'ı seçin. Devre dışı bırakılmış bir düğüm kesikli bir kenarla grileşir ve girişini, sanki orada değilmiş gibi, doğrudan çıkışına geçirir — bir deseni bir adımlı ve adımsız karşılaştırmak için harika. Tekrar sağ tıklayıp **Etkinleştir**'i seçerek geri açın.

> [!TIP]
> Birkaç giriş alan düğümler — mantıksal işlemler gibi — devre dışı bırakıldığında hepsini geçirir, bu yüzden birini atlamak asla geometrinin bir kısmını sessizce düşürmez.

## Bir düğümün bağlantısını kes

**Bağlantıyı kes**, bir düğümü silmeden bir kablodan çeker: düğümün ilk girişini besleyen şey, doğrudan ilk çıkışının hedeflerine bağlanır, böylece akış düğüm sanki bir kenara çekilmiş gibi kapanır. Bir düğümü bir kablonun üzerine bırakmanın tam tersidir. Devre dışı bırak'ın yanında, bir düğümün sağ tık menüsünde bulursunuz.

Bağlantıyı kes düğümü korur — onu yalnızca geçiş yolundan ayırır, yeniden inşa etmek yerine başka bir kabloya sürüklemen için tuvalde bırakır. Diğer girişlerinden birine kablolanmış bir kaynak (bir Ofset'in Mesafe'sinde bir Kaydırıcı, diyelim) onunla birlikte gider. Ve yeniden birleşme, elle çizilmiş bir kablo gibi tür denetimlidir: eğer düğümün girişi ve çıkışı farklı türlerse — Uzunluk geometri alır ve bir sayı verir — komşuları yanlış kablolanmak yerine bağlantısız bırakılır.
