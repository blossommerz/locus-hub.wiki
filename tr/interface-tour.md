<!-- breadcrumb -->
[Ana Sayfa](Home) › Arayüz turu

‹ Önceki: [Temel kavramlar](core-concepts) | Sonraki: [İlk desenin](first-pattern) ›

# Başlarken

<!-- /breadcrumb -->

# Arayüzün turu

*Menü çubuğu, Modelleme penceresi, Katmanlar paneli, Düğümler penceresi ve komut paleti.*

Locus açıldığında, iki çalışma alanı arasında bölünmüş **boş bir belge** alırsınız —
demo sahne yok. İşte ekranda neler var.

## Menü çubuğu

Masaüstü uygulamasında Locus, **gerçek bir yerel menü çubuğu** kullanır — macOS'ta
ekranın üstünde, Windows'ta pencerenin üstünde. Model penceresi odaktayken menüler
**Dosya · Düzen · Görünüm · Çiz · Yapı · Birleştir · Dönüştür · Seç · Pencere · Yardım**
şeklinde sıralanır (artı macOS'ta Uygulama menüsü). Çubuk **bağlama duyarlıdır**:
model penceresi odaktayken Modelleme menülerini, düğüm penceresi odaktayken Düğümler
menülerini gösterir.

<p align="center"><a href="../images/interface-tour/menubar-mac.png"><img src="../images/interface-tour/menubar-mac.png" width="100%" alt="macOS menü çubuğu: Apple menüsü, sonra Locus Studio, Dosya, Düzen, Görünüm, Çiz, Yapı, Birleştir, Dönüştür, Seç, Pencere, Yardım"></a></p>

<p align="center"><a href="../images/interface-tour/menubar-win.png"><img src="../images/interface-tour/menubar-win.png" width="100%" alt="Pencerenin başlık çubuğu içindeki Windows menü çubuğu: Dosya, Düzen, Görünüm, Çiz, Yapı, Birleştir, Dönüştür, Seç, Pencere, Yardım, her birinin erişim tuşu harfi altı çizili"></a></p>

Model penceresinin içinde ayrıca bir **simge menü çubuğu** vardır — aynı menüler,
dilden bağımsız simgeler olarak çizilir, böylece hangi dilde çalışırsanız çalışın araçlar
aynı şekilde okunur. Bir simgenin üzerine gelin, bir ipucu adını ve tek satırlık bir
açıklamasını verir.

<p align="center"><a href="../images/interface-tour/icon-menubar.png"><img src="../images/interface-tour/icon-menubar.png" width="100%" alt="Model penceresinin simge menü çubuğu — Dosya, Düzen, Görünüm, Çiz, Yapı, Birleştir, Dönüştür, Seç, Pencere ve bir Yardım diski, hepsi simge olarak — tam araç listesini gösteren açık Çiz menüsüyle (Seç, Nokta, Doğru Parçası, Doğru, Işın, Çember: Merkez Nokta, Çember: Merkez Yarıçap, Çember: 3 Noktadan, Cetvel, Pergel, Pergel: Yarıçap, Yay, Elips, Eliptik Yay, Dikdörtgen: XY Hizalı, Dikdörtgen: Yönlü, Kare, Ölçü) ve Çember: Merkez Nokta'yı adlandıran bir üzerine gelme ipucuyla"></a></p>

> [!NOTE]
> **Dosya, Modelleme tarafında yaşar**
> **Dosya** menüsü (yeni / aç / kaydet / dışa aktar) Modelleme penceresine aittir —
> belgenin sahibi odur. İki pencere kullanıyorsanız, düğüm penceresinin Dosya menüsü yoktur.

## Modelleme penceresi

<a href="../images/interface-tour/modeling-and-layers.png"><img src="../images/interface-tour/modeling-and-layers.png" width="100%" alt="Solda Modelleme penceresi — başlangıç eksenlerinde A ve B noktalarından geçen bir çember — sağda Katmanlar paneli, yapı hiyerarşisini listeler: dik bir doğru L2, MERKEZ A ve YARIÇAP B'ye sahip çember c1 (seçili), doğru L1, ve B ve A noktaları"></a>

Genellikle solda bulunan yapı tuvali. Burada araçlarla çizersiniz: bir araç seçin
(bir araç çubuğundan, bir menüden ya da komut paletinden), sonra nokta yerleştirmek
ve nesne inşa etmek için tuvale tıklayın. Tuvalde isteğe bağlı bir **ızgara** ve
**başlangıç eksenleri** vardır (Görünüm menüsünden açılıp kapatılır). Yakınlaştırmak
için kaydırın, kaydırmak için boş arka planı sürükleyin.

## Katmanlar paneli

<a href="../images/interface-tour/layers-panel.png"><img src="../images/interface-tour/layers-panel.png" width="360" alt="Bir yapıyı listeleyen Katmanlar paneli: dik bir doğru ve kaynakları, MERKEZ ve YARIÇAP noktalarına sahip bir çember, ve serbest noktalar A ve B, alt kısımda stil şeridiyle"></a>

Tuval boyunca, Katmanlar paneli yapınızdaki her şeyi hiyerarşisiyle listeler. Buradan
nesneleri seçebilir, **gruplayabilir**, **yeniden adlandırabilir**, yeniden
stillendirebilir (kontur, dolgu, saydamlık), **gizleyebilir/gösterebilir** ve —
başka nesnelerle tanımlanan nesneler için — **kaynaklarını yeniden tanımlayabilirsiniz**.
Seçim iki yönlüdür: panelde seçmek tuvalde vurgular, ve tam tersi.

Her simge, çip ve stil seçeneği, tam **[Katmanlar paneli](layers-panel)** sayfasında ayrıntılandırılmıştır.

> [!TIP]
> Tuval ve Katmanlar paneli aynı yapının iki görünümüdür. Tuvaldeki **c1** çemberi, paneldeki vurgulanmış **c1** satırıdır ve altındaki **MERKEZ** ve **YARIÇAP**, üzerine inşa edildiği **A** ve **B** noktalarıdır — birinde seçin, diğerinde yanar.

## Düğümler penceresi

<a href="../images/interface-tour/nodes-window.png"><img src="../images/interface-tour/nodes-window.png" width="100%" alt="Düğümler penceresi: bir Tile düğümü ve bir Offset Distance kaydırıcısı bir Offset düğümünü besler, çıkışı bir p1 Cluster'a (yığılmış bir cluster düğümü) akar, sonra bir Style düğümüne, ve son olarak bir Preview düğümüne (Geometry, Visible, Numbers). İki Color düğümü, Style düğümünün Fill ve Stroke girişlerine bağlanır. Kablolar veri türüne göre renk kodludur: geometri (bölgeler) için turuncu, sayılar için üzüm rengi ve renk için sarı."></a>

Genellikle sağda bulunan veri akışı düğüm grafiği. Düğümler, bir tarafında **giriş
soketleri**, diğer tarafında **çıkış soketleri** olan kutulardır; bir çıkıştan bir
girişe bir **kablo** sürükleyerek veriyi ona gönderirsiniz. Düğüm grafiği canlı olarak
hesaplanır — yukarı akışta bir değeri değiştirin ve aşağı akışın tamamı yeniden hesaplanır.

Soketler ve kabloları **veri türüne göre renk kodludur** — geometri, sayılar,
renk — böylece her bağlantının ne taşıdığını bir bakışta okuyabilirsiniz.

## Komut paleti

<a href="../images/interface-tour/command-palette.png"><img src="../images/interface-tour/command-palette.png" width="480" alt="'ci' yazılmış komut paleti, bulanık eşleşen komutlar: Çember: Merkez Nokta (vurgulu), Çember: Merkez Yarıçap, Çember: 3 Noktadan, Doğru: Çembere Teğet, Temizle: Çakışan Noktaları Birleştir, Görünümde Ortala ve daha fazlası"></a>

Her komut ve düğümün, kısa bir açıklamayla birlikte aranabilir bir listesi. Ayrıca
**çalışma tarzınızı öğrenir**, en çok kullandığınız komutları üste yüzdürür. Birkaç
komut öğrendikten ve palet nasıl çalıştığını öğrendikten sonra, onları neredeyse
anında verebilirsiniz — sadece birkaç harf yazın ve Enter'a basın. Ve bir şeyin hangi
menüde olduğunu hatırlayamadığınızda, palet içeri girmenin en hızlı yoludur.

## Durum çubuğu

Modelleme görüntü alanının altına sabitlenmiş, üç bölgeli bir **durum çubuğu** vardır:

<p align="center"><a href="../images/interface-tour/statusbar.png"><img src="../images/interface-tour/statusbar.png" width="100%" alt="Durum çubuğu: tema vurgu rengiyle dolu sol bölge 'Çember: Merkez Nokta — bir merkeze tıkla' yazıyor, orta bölge 'Kaydedildi' yazıyor, sağ bölge 'Locus Studio v0.1.335' gösteriyor"></a></p>

- **Sol — etkin komut.** Bir araç veya komut çalışırken, burası tema vurgu renginle dolar ve komutu ve sonraki giriş istemini gösterir ("bir merkeze tıkla", "ikinci noktaya tıkla"). Boştayken, sönük bir **Hazır** okunur. "Bir komut çalışıyor mu ve sonra ne istiyor?" sorusunun bir bakışta cevabıdır.
- **Orta — mesajlar.** Geçici bildirimler — kaydedildi, dışa aktarıldı, uyarılar — burada görünür ve solar.
- **Sağ — sürüm.** Çalıştırdığınız Locus Studio sürümü.

## Sırada

Bir şey inşa etmeye hazır mısınız? **[İlk desenin](first-pattern)** sayfasına gidin.

## İlgili

- [Topluluk ve destek](community) — soru sorun, çalışmanızı paylaşın ve bir lisans alın.
