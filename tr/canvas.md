<!-- breadcrumb -->
[Ana Sayfa](Home) › Tuval temelleri

‹ Önceki: [İlk desenin](first-pattern) | Sonraki: [Noktalar](points) ›

# Modelleme — Çizim

<!-- /breadcrumb -->

# Tuvalde gezinmek

*Modelleme penceresinde kaydırın, yakınlaştırın, ızgara ve eksenleri açın/kapatın, çizerken yapışın ve nesne seçin.*

Modelleme penceresi geometri çizdiğiniz ve düzenlediğiniz yerdir. Arka planda bir ızgara ve başlangıç noktasından geçen bir eksen çifti bulunan canlı bir çizim yüzeyi gösterir. İnşa ettiğiniz her şey düzenlenebilir kalır, bu yüzden hareket etmeyi ve temiz seçim yapmayı öğrenmek geri kalan her şeyin temelidir.

## Kaydırma ve yakınlaştırma

Görünümü hareket ettirmek için orta fare düğmesiyle sürükleyin. Bu, tuvali çiziminizi veya seçiminizi bozmadan kaydırır, böylece istediğiniz an ona başvurabilirsiniz — bir noktayı yerleştirmenin ortasında bile.

Kaydırma tekerleği yakınlaştırır ve **imlece doğru** yakınlaştırır: incelemek istediğiniz ayrıntıya nokta atın ve içeri kaydırın, o nokta görünüm ölçeklenirken işaretçinin altında kalır. Diğer yöne kaydırın, geri çıkın. Yakınlaştırma imleci izlediğinden, kaydırma ve yakınlaştırmayı nadiren ayrı adımlar olarak yapmanız gerekir — hedefleyin, sonra yakınlaştırın. Yakınlaştırma derine gider — 800×'e kadar — böylece geometri hassasiyetini kaybetmeden ince ayrıntıda çalışabilirsiniz.

Pencere ortadan ikiye bölünür, solda modelleme yüzeyi, sağda düğüm düzenleyicisi. Aralarındaki ayırıcı sürüklenebilir: onu tutun ve kaydırın, herhangi bir tarafa daha fazla yer verin. Her iki tuval de sürüklerken içeriklerini canlı olarak yeniden sığdırır, bu da bir ekran görüntüsü için bir tasarımı çerçevelemek istediğinizde işine yarar.

## Izgara ve eksenler

Arka plan, hafif ikincil çizgileri ve vurgulanmış ana çizgileri olan bir dünya-uzayı ızgarası artı başlangıç noktasından geçen iki ekseni gösterir — X ekseni soluk bir kırmızı, Y ekseni soluk bir yeşildir. Izgara **uyarlanabilir ve birim duyarlıdır**: aralığı, geçerli görüntüleme biriminde (mm, in, ft veya m) cetvellerle aynı düzgün 1 / 2 / 5 adımlarını izler, böylece bir ızgara çizgisi her zaman yuvarlak bir sayıya iner. Yakınlaştırdıkça daha ince bir adıma bölünür, uzaklaştıkça kabalaşır ve ızgara çizgileri tam olarak cetvel işaretleriyle hizalanır — böylece ızgara her yakınlaştırmada gerçek bir cetvel işlevi de görür.

> [!NOTE]
> Izgara ve eksenler yalnızca referans kılavuzlarıdır. Dışa aktarımlarda hiç görünmezler ve geometrinizi etkilemezler.

## Şematik mod

<p align="center"><a href="../images/tr/diagrams/schematic-mode.png"><img src="../images/tr/diagrams/schematic-mode.png" width="72%" alt="Aynı rozet iki kez gösteriliyor. Solda, normal modda: dolu bölgeler, değişen kalınlıkta renkli konturlar ve kesikli bir kılavuz çember. Sağda, şematik modda: her dolu şekil düz açık griye boyanmış, her kenar sabit genişlikte tek ince siyah bir çizgiye indirgenmiş, kesikler kaybolmuş — çizim düz gri yer tutucular ve temiz sınırlar olarak okunuyor."></a></p>

**Şematik mod** (Görünüm ▸ Şematik, **⌘Y**) çizimi basitleştirilmiş bir şemaya indirger — dolu şekiller temiz ince çizgili düz gri yer tutuculara dönüşür, böylece *yapıyı* stilin önünde okursunuz. Açıkken:

- **Gri yer tutucu dolgular.** Her dolu şekil düz, açık nötr griye boyanır — kendi dolgusu ve rengi bir kenara bırakılır — böylece katılar stilize edilmiş sanat eseri değil, düz dolu bloklar olarak okunur.
- **Tek sabit ince çizgi.** Her kenar, her nesnenin saklı kalınlığını *ve* yakınlaştırma seviyesini yok sayarak aynı genişlikte tek ince bir çizgi olur — böylece 0,13 mm'lik bir uç ile 2 mm'lik bir uç aynı okunur ve yakınlaştırdıkça hiçbir şey kalınlaşmaz.
- **Kesik çizgi yok.** Kesikli stiller düz çizilir; şematik mod şekille ilgilidir, süslemesiyle değil.
- **Temaya karşı okunur.** İnce çizgi açık bir tuvalde siyah, koyu bir tuvalde beyazdır ve hayalet önizlemeler düz griye döner — böylece her zaman öne çıkar.

Seçim yine bir çizgiyi yeniden renklendirir, böylece şematik açıkken normal şekilde seçip düzenleyebilirsiniz. Bu bir *görünümdür* — geometriniz veya stilleriniz hakkında hiçbir şeyi değiştirmez ve tekrar kapatmak her dolguyu, kalınlığı ve kesik çizgiyi tam olarak eskisi gibi geri getirir.

## Çizerken yapışma

<p align="center"><a href="../images/tr/diagrams/node-edit-snap-points-effect.png"><img src="../images/tr/diagrams/node-edit-snap-points-effect.png" width="33%" alt="Noktaya yapış: turuncu bir nokta, yeni noktanın mevcut bir noktaya nereye ineceğini işaretler"></a><a href="../images/tr/diagrams/node-edit-snap-intersections-effect.png"><img src="../images/tr/diagrams/node-edit-snap-intersections-effect.png" width="33%" alt="Kesişime yapış: iki nesnenin kesiştiği yerde mavi bir artı işareti"></a><a href="../images/tr/diagrams/node-edit-snap-objects-effect.png"><img src="../images/tr/diagrams/node-edit-snap-objects-effect.png" width="33%" alt="Nesneye yapış: noktayı altındaki nesneye bir kaydırıcı olarak bağlayan yeşil bir halka"></a></p>

Bir nokta yerleştirme aracı etkinken, tuval imlecinin nereye indiğini izler ve noktayı bırakmak için en akıllıca yeri önizler. Tıklamanın onları tercih ettiği sırayla üç ipucundan birini görürsünüz:

- **Turuncu bir nokta**, noktanın mevcut bir noktaya yapışacağı anlamına gelir.
- **Mavi bir artı işareti**, noktanın tam olarak iki nesnenin kesiştiği yere ineceği ve her ikisine de bağlanacağı anlamına gelir — böylece hangi nesne hareket ederse etsin kesişimde kalır.
- **Yeşil bir halka**, noktanın altındaki nesneye bir kaydırıcı olarak bağlanacağı, yalnızca o nesne boyunca hareket etmekte özgür olacağı anlamına gelir.

Bunlardan hiçbiri geçerli değilse, sade bir serbest nokta alırsın. Kesişim her zaman bir kaydırıcıya tercih edilir, böylece bir geçiş güvenilir bir şekilde tek bir nesneye takılı bir noktadan ziyade iki ebeveynli bir kesişim noktası verir.

## Nesne seçme

Sade bir tıklama bir nesne seçer. Boş alana tıklamak seçimi kaldırır. Seçim **sıralıdır** ve birden çok nesneyi destekler, bu da nesneleri seçtiğiniz sıranın sonucu değiştirdiği araçlar için önemlidir (örneğin mantıksal işlemler).

Bir seçim oluşturmak için Shift'i basılı tutup daha fazla eklemek üzere tıklayın, ya da tek bir öğeyi açıp kapamak için Command'ı (Windows'ta Control) basılı tutun. İmlecin altında birkaç nesne üst üste bindiğinde, önce noktalar, sonra en üstteki diğer nesneler olmak üzere her adayı listeleyen küçük bir seçici belirir, böylece tahmin etmek yerine tam olarak kastettiğiniz şeyi seçebilirsiniz.

### Çerçeveyle seçim

<p align="center"><a href="../images/tr/diagrams/node-draw-select-effect.png"><img src="../images/tr/diagrams/node-draw-select-effect.png" width="100%" alt="Çerçeveyle seçim: yalnızca tamamen içine alınan nesneleri yakalayan katı mavi bir pencere kutusu, dokunduğu her şeyi yakalayan yeşil kesikli bir geçiş kutusuna karşı"></a></p>

Boş alan üzerinde sürükleyerek bir kutu çizin, sürükleme yönünüz kuralı belirler:

- **Soldan sağa** bir *pencere* seçimidir (katı mavi bir kutu olarak çizilir) — yalnızca tamamen içine düşen nesneleri yakalar.
- **Sağdan sola** bir *geçiş* seçimidir (yeşil kesikli bir kutu olarak çizilir) — kutunun kısmen bile olsa dokunduğu her şeyi yakalar.

Çerçevenin yakaladıklarını mevcut seçiminizi değiştirmek yerine ona eklemek için sürüklerken Shift'i basılı tutun.

> [!TIP]
> Seçtiğiniz her şey vurgulu kalır, ve seçtiğiniz gizli bir nesne, neyi seçtiğinizi görebilmeniz için yine de gösterilir. Aynı nesneleri seçmek çoğu yapı aracı için de başlangıç noktasıdır — bkz. [Noktalar](points) ve [Doğrular, ışınlar ve doğru parçaları](lines).

## Son komutu tekrarlama

En son kullandığınız çizim aracını yeniden başlatmak için **boş tuvale sağ tıklayın** — hiçbir şey seçili değilken sağ tıklamadan beklediğiniz aynı AutoCAD tarzı tekrar. Bu yalnızca boş alanın üzerinde tetiklenir: bir nesneye sağ tıklarsanız bunun yerine o nesnenin kendi bağlam menüsünü alırsınız (örneğin bir ölçü, türünü değiştirmeyi önerir).

**Return / Enter** klavyeden aynı şeyi yapar ve önce **Esc**'e basmaya da dayanır — Locus, Escape sizi Seç'e geri döndürdükten sonra bile en son çizdiğiniz aracı hatırlar, böylece Return onu hemen geri getirir. Her iki durumda da, bir komut yarım bir hareketin ortasındayken (çok tıklamalı bir seçim, bir işaret oturumu, kısmen yerleştirilmiş bir ölçü) tekrar engellenir, böylece asla yarım kalmış geometri bırakılmaz. Tam liste için bkz. [Klavye kısayolları](shortcuts).
