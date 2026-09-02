<!-- breadcrumb -->
[Ana Sayfa](Home) › Nesne seçmek

‹ Önceki: [Shift ile kısıtlama](constrain) | Sonraki: [Dönüştürme araçları](transform-tools) ›

# Modelleme — Düzenleme

<!-- /breadcrumb -->

# Nesne seçmek

*Geometriyi seçmek için tıklayın, shift-tıklayın ve marki-sürükleyin, artı sizin için serbest noktaları, kökleri ve dış kenarları seçen akıllı komutlar.*

## Temel seçim

Herhangi bir nokta, kenar veya şekli seçmek için tıklayın. Seçtiğiniz şey aydınlanır, böylece bir sonraki komutun tam olarak neyi etkileyeceğini görebilirsiniz.

- **Tıklayın** — önceden seçili olan her şeyin yerine, tek bir nesne seçin.
- **Shift-tıklayın** — mevcut seçime ekleyin (veya ondan çıkarın), böylece bir nesne kümesini birer birer oluşturabilirsiniz.
- **Marki sürükleyin** — boş alana basın ve birkaç nesneyi bir kerede seçmek için bir kutu sürükleyin.

Marki, hangi yöne sürüklediğinize göre farklı davranır:

- **Sağa sürükleme** (pencere seçimi, katı bir kutu olarak gösterilir) — yalnızca kutunun **tamamen içine düşen** nesneleri seçer.
- **Sola sürükleme** (geçiş seçimi, kesikli bir kutu olarak gösterilir) — kutunun **dokunduğu** herhangi bir nesneyi, kısmen bile olsa, seçer.

<p align="center"><a href="../images/tr/diagrams/node-draw-select-effect.png"><img src="../images/tr/diagrams/node-draw-select-effect.png" width="100%" alt="Marki seçimi: katı mavi bir pencere kutusu (soldan sağa sürüklenmiş) yalnızca tamamen kapatılmış nesneleri yakalar, buna karşılık dokunduğu her şeyi yakalayan yeşil kesikli bir geçiş kutusu (sağdan sola sürüklenmiş)."></a></p>

> [!TIP]
> Yalnızca tamamen çevrelenmiş şeyleri istediğinizde sağa bir pencere sürüklemesi, gevşek bir kutunun fırçaladığı her şeyi süpürmek istediğinizde sola bir geçiş sürüklemesi kullanın.

### Kilitli nesneler atlanır

Kilitli bir nesne tuvalde seçilemez. Ona tıklamak, üzerinden bir marki sürüklemek ve Tümünü Seç, hepsi onu es geçer, böylece kilitli bir arka plan veya referans şekli kastetmediğiniz bir seçime asla dahil olmaz. Onu geri almak için [Katmanlar paneli](layers-panel#locking-objects)'ndeki satırından kilidini açın.

## Akıllı seçim komutları

Tıklamanın ötesinde, Locus sizin için anlamlı bir seçim çıkarabilir. Bunlar Seç menüsünde ve komut paletinde yaşar.

### Serbest Noktaları Seç

Yapınızdaki gerçekten sürükleyebileceğiniz, elle yerleştirilmiş kontrol noktalarının her birini seçer. Kasıtlı olarak rolleriyle kilitlenmiş noktaları atlar: bir düğüm tarafından yönetilen noktalar, türetilmiş noktalar (bir kesişim veya bir eğri üzerinde kayan bir nokta gibi) ve başka bir nesneye ait noktalar (içe aktarılmış SVG köşeleri, referans görüntü tutamaçları ve benzerleri). Gizli serbest noktalar da dahildir.

Bunu çalıştırmanın olağan nedeni: tüm serbest noktalarını bir kerede yakalayın, sonra bütün bir yapıyı tek bir hamlede yeniden boyutlandırmak için ölçekleyin.

<p align="center"><a href="../images/tr/diagrams/node-select-free-points-effect.png"><img src="../images/tr/diagrams/node-select-free-points-effect.png" width="60%" alt="Üç serbest noktadan inşa edilmiş bir üçgen, Serbest Noktaları Seç bunları yakalar (mavi); içindeki türetilmiş bir nokta gri kalır ve atlanır, çünkü konumu diğer nesneler tarafından yönlendirilir."></a></p>

### Kökleri Seç

Bir seçimden başlayın, bu her nesnenin geçmişinde geriye yürüyerek onun **köklerini** — her şeyin üzerine inşa edildiği temel parçaları — bulur. İki tür kök sayılır: elle yerleştirdiğiniz serbest noktalar ve içe aktarılmış SVG geometrisinin doğrudan üzerinde duran herhangi bir nesne (bir yapıyı SVG'sinden kesmek için hedefleyeceğiniz parçalar). SVG köşelerinin kendileri zemin olarak kabul edilir ve asla seçilmez.

Serbest Noktaları Seç ölçeklemek için her serbest noktayı yakalarken, Kökleri Seç yalnızca başladığınız alt-ağaçtan erişilebilen kökleri yakalar.

<p align="center"><a href="../images/tr/diagrams/selection-roots.png"><img src="../images/tr/diagrams/selection-roots.png" width="80%" alt="İki serbest noktadan A ve B bir kare inşa eden bir yapı — büyük bir çember ve dik doğrular hesaplanmış C, D ve E noktalarını (mavi) verir. O zincirin sonunda daha küçük bir çember c2 (altın, seçim) oturur. Kökleri Seç, tüm geçmişi geriye yürür ve üzerinde durduğu yalnızca serbest noktaları, A ve B'yi (altın) seçer; hesaplanmış noktalar atlanır."></a></p>

### Dış Kenarları Seç

Döşenmiş veya dizilmiş bir alanın **çevresini** bulan bir düğüm-grafiği operatörü — paylaşılan her iç kenarı yok sayarak dışarıdaki dış hat kenarları. Herhangi bir çoğaltıcıdan sonra çalışır, böylece dış hattı önizleyebilir veya doğrudan bir dikiş komutuna besleyebilirsiniz. O sonraki adım için bkz. [Dikiş Olarak İşaretle](weld-seams).

<p align="center"><a href="../images/tr/diagrams/node-select-outer-edges-effect.png"><img src="../images/tr/diagrams/node-select-outer-edges-effect.png" width="60%" alt="2×2 döşenmiş bir alan: yalnızca dış çevre kenarları yeşil vurgulanmış, komşu döşemeler arasındaki paylaşılan iç kenarlar ise gri bırakılmış ve yok sayılmış."></a></p>

> [!NOTE]
> Seçim her yerde senkronize kalır. Tuvalde neyi seçerseniz seçin, Katmanlar panelinde ve düğüm grafiğinde de yansır, böylece uygulamanın tamamında her zaman aynı seçimi görürsünüz.
