<!-- breadcrumb -->
[Ana Sayfa](Home) › Kaynak ve dikişler

‹ Önceki: [Temizle](cleanup) | Sonraki: [Stil paletleri ve Yeniden mürekkeple](style-palettes) ›

# Modelleme — Düzenleme

<!-- /breadcrumb -->

# Kaynak ve dikişler

*Erimesi gereken sınır kenarlarını işaretleyerek döşenmiş kopyaları tek bir sürekli şekilde birleştirin.*

<p align="center"><a href="../images/tr/diagrams/weld-seams-stages.png"><img src="../images/tr/diagrams/weld-seams-stages.png" width="680" alt="Üç aşama: her kenarında kesilmiş bir çember ve kenarları dikiş olarak işaretlenmiş tek bir taban karo; kenar-çemberlerinin tam çemberlere buluşması için 2x2 dizilmiş dört karo, paylaşılan sınırlar dikiş olarak işaretlenmiş; ve iç dikişlerin eridiği, sürekli tam çemberler bırakan ve dış çevresi bozulmamış büyük, kaynaklanmış bir alan."></a></p>

Bir motifi döşenmiş veya dizilmiş bir alana çoğalttığınızda, her kopya kendi kenarlarını korur — bu yüzden iki kopyanın dokunduğu yerde, dikiş boyunca giden çift bir çizgi elde edersiniz. **Kaynak**, o paylaşılan sınırları eritir ve kopyaları tek bir sürekli bölgede birleştirir. Numara, Kaynağa hangi kenarların kopya sınırları olduğunu (onları eritsin) ve hangilerinin gerçek desen çizgileri olduğunu (onları korusun) söylemektir. **Dikişler** tam olarak bunun içindir.

## Dikiş nedir

Bir dikiş, *bu bir karo veya kopya sınırıdır* demek için işaretlediğiniz düz bir kenardır. Bunu — Locus'un sonradan tahmin etmesi yerine — açıkça işaretlemek, yoğun desenlerde kaynağı güvenilir kılan şeydir; tahmin etmek eskiden fazla eritip delikler açardı.

Bir kez işaretlendiğinde, bir dikiş **bütün boru hattı boyunca hayatta kalır**. Şunlar boyunca taşınır:

- dönüşümler ve çoğaltma — Döndür, Dizi ve Dizi: Yönlü işareti korur,
- mantıksal işlemler — bir deseni dikiş-işaretli bir sınırla kesiştirmek tam olarak sınırdan türetilen kenarları işaretler, desenin kendi kenarlarını yalnız bırakır,
- Kutupsal Büküm — düz bir radyal alan kenarı büküm boyunca bir dikiş olarak kalır,
- düğüm geometrisini modele geri gerçekleştirmek.

## Dikişleri işaretlemek

Geometrinin nerede yaşadığına bağlı olarak işaretlemenin birkaç yolu vardır.

- **Elle çizilmiş geometride** — düz bir doğru parçası seçin (ya da düz sınır kenarlarını işaretlemek için bir bölge seçin) ve stil paletindeki **Dikiş** anahtarını çevirin. Komut paletinden **Dikiş Olarak İşaretle** veya **Dikişi Kaldır** da yazabilirsiniz.
- **Düğüm-grafiği geometrisinde** — düğümlerden gerçekleştirilen geometri elle işaretlenemez, bu yüzden düğüm grafiğinde yukarı akışta işaretleyin. **Dış Kenarları Seç**, döşenmiş bir alanın çevresini (yalnızca bir karoya komşu olan her kenar) çeker ve **Dikiş Olarak İşaretle** düğümü o kenarları dikiş olarak damgalar. Birini diğerine besleyin ve bütün dış hattı tek hamlede işaretlemiş olursunuz.

Çalışmanızı kontrol etmek için **Görünüm ▸ Dikişleri Gör**'ü açın — hem modelinizde hem de canlı düğüm grafiği önizlemesinde, dikiş-işaretli her kenar parlak neon yeşille izlenir.

## Dikişler kaynağı nasıl yönlendirir

<p align="center"><a href="../images/tr/diagrams/weld-seams-conditions.png"><img src="../images/tr/diagrams/weld-seams-conditions.png" width="560" alt="Dört kenar durumunun bir kural kartı: bir dikişle buluşan bir dikiş (paylaşılan bir kopya sınırı) erir; bir dış çevre gibi eşi olmayan bir dikiş hayatta kalır; işaretsiz bir desen çizgisi hayatta kalır; ve asla dikiş olmayan herhangi bir yay veya eğri hayatta kalır."></a></p>

Kural kasıtlı olarak katıdır: Kaynak, düz bir kenarı **yalnızca başka bir dikişin üzerine oturan bir dikiş olduğunda** eritir. Geri kalan her şey hayatta kalır — işaretsiz iç desen çizgileri, yaylar ve eğriler (ki bunlar asla dikiş değildir) ve bir dış çevre gibi eşi olmayan bir dikiş. Yani kopya sınırlarını, ve yalnızca kopya sınırlarını işaretlemek, size dış çevresi bozulmamış ve delik olmayan temiz bir birleşme verir.

> [!TIP]
> **Kaynak Toleransı** ayarı, bir dikişin iki tarafı arasındaki küçük kayan-nokta hizasızlığı için küçük bir tolerans düğmesidir. Küçük tutun — bir "her şeyi kaynakla" düğmesi değildir. Onu çok fazla genişletmek, ilgisiz kenarların çarpışmasına ve birleşmenin bozulmasına neden olur.

## Alanın neden kare olması gerekir

<p align="center"><a href="../images/tr/diagrams/weld-seams-polar.png"><img src="../images/tr/diagrams/weld-seams-polar.png" width="560" alt="İki Kutupsal Büküm halkası. Eğri bir alan, kapanamayan bir halkaya bükülür: radyal bir dikiş, dış yarıçapa doğru genişleyen bir boşluğa açılır, böylece dikiş kaynaksız kalır. Kareleştirilmiş, eksene-hizalı bir alan, dikişleri erimiş sürekli bir halkaya bükülür."></a></p>

İki kopyanın kaynaklanabilmesi için, paylaşılan sınırlarının tam olarak hizalanması gerekir — kopya birin sağ profili, kopya ikinin sol profiliyle kenar kenara eşleşmelidir. Bu yalnızca döşediğiniz alan **eksene-hizalı ve kafes periyotlarının tam sayısını kapsıyorsa** olur.

Hafifçe eğri çizilmiş bir alan, bir kaynağın hiçbir şey yapmamasının olağan nedenidir: birkaç yüzde birlik bir eğim, dış yarıçapta iki sınırı bir birim onda biri kadar ayrık bırakabilir ve o kadar uzak hiçbir şey birleşmez. Çözüm, alanı kafes vektörünün tam bir katına boyutlandırılmış gerçek bir eksene-hizalı dikdörtgene dürtmektir. Alan kareleştirildiğinde, kopya dikişleri varsayılan toleransta erir ve desen halka boyunca sürekli çalışır.

> [!CAUTION]
> **Yapıya karşı doğrula**
> Alan kareleştirmesi en çok Kutupsal Büküm için önemlidir, burada kopyalar bir merkez etrafında sarılır ve küçük sınır uyumsuzlukları yarıçapla birlikte büyür. Bir büküm kaynağı dikişler bırakıyorsa, Kaynak Toleransı'na dokunmadan önce alan dikdörtgenini kontrol edin.
