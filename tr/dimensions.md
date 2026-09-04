<!-- breadcrumb -->
[Ana Sayfa](Home) › Ölçüler

‹ Önceki: [Stil paletleri ve yeniden mürekkepleme](style-palettes) | Sonraki: [Cetveller](rulers) ›

# Ek Açıklama

<!-- /breadcrumb -->

# Ölçüler

*Çiziminize ölçü ek açıklamaları yerleştirin, her birinin neyi ölçtüğünü seçin, görünüşlerini yeniden stillendirin — ve onları sadakatle dışa aktarın.*

Bir ölçü, bir şeyin boyutunu belirtmek için doğrudan çizime yerleştirdiğiniz bir ölçümdür — teknik bir çizimde beklediğiniz türden, uzatma çizgileri ve ok başları olan bir ölçü çizgisi türü. Ölçümünüzü canlı okur ve sayıyla etiketler.

Bir yapının aksine, bir ölçü yalnızca bir ek açıklamadır: asla geometrinin bir parçası hâline gelmez ve inşa ettiğiniz hiçbir şey ona bağlı değildir — bir ölçümü iletmek için oradadır, birini sürmek için değil. Ancak **dışa aktarılır**. Ölçüler kendi **Ek Açıklamalar** katmanında temiz, taşınabilir geometri olarak çıkar, böylece Illustrator, DXF/CAD ve lazer hattında aynı şekilde işlenirler — ve kesim yolundan ayrılabilir kalırlar. Bkz. [SVG dışa aktarma](export-svg) ve [DXF dışa aktarma](export-dxf).

Bir ölçüyü **düğüm grafiğinde** de inşa edebilirsiniz — bkz. [Ölçü: Doğrusal](node-dimension-linear), [Ölçü: Açı](node-dimension-angle) ve [Ölçü: Radyal](node-dimension-radial). Düğümle yapılmış bir ölçü, elle çizilmiş biri gibi tam olarak davranır ve dışa aktarılır.

## Üç ölçü aracı

Ölçüler, her biri **Çiz** menüsünde olan üç özel araca ayrılır:

- **[Ölçü: Doğrusal](draw-dimension)** — iki nokta arasındaki düz-çizgi mesafesi (hizalı, yatay veya dikey).
- **[Ölçü: Açı](draw-dimension-angle)** — iki kenar arasındaki açı, ya da üç nokta boyunca.
- **[Ölçü: Radyal](draw-dimension-radial)** — bir çemberin veya yayın yarıçapı (veya çapı).

### Doğrusal bir ölçü yerleştirmek

**Ölçü: Doğrusal** ile, üç tıklamada çalışın:

1. Aralığın başlangıcına tıklayın. Orada bir nokta varsa, uç ona kilitlenir; aksi hâlde o noktaya düşer. İki serbest nokta yerine bir **doğru parçasına veya kenara** da tıklayabilirsiniz — bir doğru parçasının üzerine gelin, vurgulanır, uzunluğunu ölçmeye hazır.
2. Aynı şekilde aralığın bitişine tıklayın.
3. Ölçü çizgisinin nerede oturmasını istediğinize tıklayın — bu, ölçtüğü şeyin yanında ne kadar uzağa yüzeceğini ayarlar.

Ilerledikçe imlecinizi canlı bir önizleme izler. Bitmiş ölçü, uzatma çizgilerini, ok başlı ölçü çizgisini ve değeri doğru boyunca dik küçük bir çip üzerinde gösterir. Sayı, geçerli çalışma biriminizde (**milimetre**), **sondaki sıfırlar kırpılarak en fazla dört ondalık basamağa** yuvarlanarak okunur — böylece tam 25 mm `25` olarak okunur, `25.0000` olarak değil, hassasiyete ihtiyaç duyan bir değer ise onu gösterir. Aynı kural bir radyal ölçünün yarıçap/çap okumasına ve bir açısal ölçünün derece okumasına da uygulanır.

**Radyal** ve **Açısal**'ın her birinin kendi tıklama sırası vardır — sayfalarına bakın.

## Her ölçünün ölçtüğü şey

Bir ölçü bir **tür** taşır. Hangi türlerin mevcut olduğu araca bağlıdır:

**Doğrusal** (Ölçü: Doğrusal'dan) — sonradan değiştirilebilen üç tür:

- **Hizalı** (varsayılan) — iki noktayı birleştiren doğru boyunca, aralarındaki düz mesafe.
- **Yatay** — herhangi bir dikey ofseti yok sayarak, iki nokta arasındaki yalnızca X aralığı.
- **Dikey** — herhangi bir yatay ofseti yok sayarak, iki nokta arasındaki yalnızca Y aralığı.

Yatay ve Dikey tek bir ekseni okuduğundan, aynı nokta çifti üç farklı sayı verebilir — hizalı mesafe, genişlik veya yükseklik.

**Radyal** (Ölçü: Radyal'dan) — bir çemberin veya yayın **yarıçapı** veya **çapı**.

**Açısal** (Ölçü: Açı'dan) — iki kenar arasındaki **küçük** açı (≤ 180°), ya da onun **yansıma** tümleyeni (> 180°).

## Bir ölçünün türünü değiştirmek

Ailesi içinde geçiş yapmak için **mevcut bir ölçüye sağ tıklayın** — ölçüm aynı seçimlerden hemen yeniden okunur:

- bir **doğrusal** ölçü → hizalı ↔ yatay ↔ dikey;
- bir **radyal** ölçü → yarıçap ↔ çap;
- bir **açısal** ölçü → küçük ↔ yansıma açısı.

Değer çipi ve etiketi yeni türü izler. (Aileler *arası* geçiş yapmak — mesela doğrusal bir ölçüyü radyale — bir şey değildir; ölçtüğünüz şeye uyan aracı seçin.)

## Radyal yerleştirme: içeride veya dışarıda

Bir yarıçap ölçüsünün iki standart yerleşimi vardır ve Locus, **etiketi nereye yerleştirdiğinize** göre aralarında seçim yapar:

- Etiketi yayın **içine** yerleştirin, ölçü çizgisi merkezden dışarı yaya doğru koşar, ok başı yayın üzerinde dışa doğru işaret eder ve metin içeride oturur.
- **Dışarıya** yerleştirin, bir yön çizgisi dışarıdan içeriye yaya doğru koşar, ok başı içeri doğru işaret eder ve metin dışarıda oturur.

İkisi arasında geçiş yapmak için etiketi o sınırın üzerinden sürükleyin. Küçük bir **merkez işareti** ve kesikli bir radyal kılavuz, yarıçapın okunduğu geometriyi gösterir.

## Canlı ve çağrışımsal

Bir ölçü ucu bir noktaya kilitlendiğinde, o noktayı izler. Yapıyı taşıyın veya ölçekleyin, ölçünün değeri buna uyacak şekilde güncellenir — çizdiğiniz andaki değere donmak yerine tasarım değiştikçe dürüst kalır.

## Düzenleme

Bir ölçü seçin, tutamaçlar belirir. Ölçtüğü aralıktan ne kadar uzağa yüzdüğünü değiştirmek için ölçü çizgisini (veya uçlarını) sürükleyin; yeniden konumlandırmak için etiketi sürükleyin (ve radyal üzerinde, içeri/dışarı çevirmek için). O ucun neyi ölçtüğünü yeniden hedeflemek için bir uç tutamacını farklı bir noktaya sürükleyin — ona kilitlenmek için bir noktanın üzerinde bırakın. Bir ölçünün **tanımlayıcı noktaları** Katmanlar panelinde de yeniden atanabilir satırlar olarak görünür ve bir radyalin hedef çemberi / bir açısalın iki kenarı da orada yeniden atanabilir.

> [!NOTE]
> Ölçüler yalnızca Görünüm ▸ Ölçüleri Göster açıkken görünür. Bu ayar, ızgara ve eksen anahtarlarıyla birlikte oturumlar arasında hatırlanır.

## Bir ölçüyü stillendirmek

Bir ölçü seçin, stil şeridi onu diğer nesneler gibi yeniden stillendirmenize izin verir:

- Çizginin, ok başlarının ve sayının **rengi**.
- **Çizgi kalınlığı** — ölçü çizgisinin ne kadar kalın çizildiği.
- **Kesik çizgi** — isterseniz kesikli bir ölçüm çizgisi. Yalnızca ölçüm çizgisi kesiklenir; uzatma çizgileri, ok başları ve sayı düz kalır. (Kesikler SVG'de saygı görür; DXF onları düze çökertir, LightBurn'ün ve Illustrator'ın bir DXF'i nasıl okuduğuyla eşleşerek.)
- **Uçlar** — ok başlarının kendisi: **stili** seçin (dolu üçgen, açık ok veya mimari işaret), her uç için bir başı **açık ya da kapalı** yapın ve **milimetre cinsinden uzunluk × genişliğini** ayarlayın. Ayarladığınız şey, dışa aktarılan şeydir.

Renk, kalınlık, kesik çizgi ve uçlar hepsi geri almayla birlikte gider ve dosyanızla kaydedilir.

## Sadık dışa aktarma

Ölçüler gerçek, pişirilmiş geometri olarak dışa aktarılır — uzatma çizgileri, ölçü çizgisi, değer metni ve ok başları, hepsi bir **Ek Açıklamalar** grubu altında (bir SVG `<g>` / bir DXF katmanı). Ok başları, SVG işaretleri yerine gerçek dolu şekiller olarak pişirilir, böylece Illustrator, DXF/CAD ve lazer içe aktarıcılarına değişmeden aktarılırlar. Kendi katmanlarında yaşadıklarından, lazer kesim sırasında onları basitçe yok sayabilir.

> [!NOTE]
> Değer **metin boyutu** hâlâ sabit bir boyutta çizilir ve henüz ayarlanabilir değildir. Ancak ok başları **ayarlanabilir** — yukarıdaki **Uçlar** satırına bakın.
