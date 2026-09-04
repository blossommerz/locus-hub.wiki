<!-- breadcrumb -->
[Ana Sayfa](Home) › Noktalar

‹ Önceki: [Tuval temelleri](canvas) | Sonraki: [Koordinat yazma](coordinate-entry) ›

# Modelleme — Çizim

<!-- /breadcrumb -->

# Noktalar

*Serbest noktalar, nesneler üzerinde kaydırıcılar, kesişimler, orta noktalar, aralıkları bölmek ve ok tuşlarıyla hareket ettirmek.*

<p align="center"><a href="../images/tr/diagrams/points-kinds.png"><img src="../images/tr/diagrams/points-kinds.png" width="100%" alt="Yan yana beş nokta türü: dört sürükleme oku olan serbest bir nokta; eğri boyunca giden yeşil bir seyahat yayı ile bir çember üzerinde kayan nokta; iki doğrunun kesiştiği yerde bir kesişim noktası, artı işaretiyle işaretli; A ve B noktaları arasında bir orta nokta; ve A'dan B'ye, üç iç nokta ile dört eşit parçaya bölünmüş bir aralık. Tanımlayıcı noktalar koyu çizilir; hesaplanan noktalar (kesişim, orta nokta, böl) mavidir."></a></p>

Noktalar, diğer her şeyin üzerine inşa edildiği çıpalardır. Locus birkaç tür nokta tutar ve aralarındaki fark *her birinin nasıl konumlandırıldığıdır* — bazılarını serbestçe sürüklersiniz, bazıları bir eğriye tutturulmuştur, bazıları diğer nesnelerden hesaplanır ve kendi kendine güncellenir.

## Serbest noktalar

Serbest bir nokta, herhangi bir yere yerleştirip istediğiniz gibi sürüklediğiniz bir noktadır. En temel yapı taşıdır ve tasarımınızın bir parametresi gibi davranır: onu taşıyın, ve üzerine inşa edilen her şey onu takip eder.

Katmanlar panelinde serbest bir noktanın satırını genişletin, düzenlenebilir **X** ve **Y** alanları bulacaksınız. Bir koordinatı tam olarak ayarlamak için bir sayı yazın. Bu alanlar ayrıca basit `+` ve `−` ifadelerini kabul eder, böylece toplamak için `12 + 5` gibi bir şey yazabilir ya da çıkarmak için eksi ile başlayabilirsiniz — bir koordinatı aritmetiği kendiniz yapmadan bilinen bir miktar kadar kaydırmak için kullanışlıdır. Düzenlemeler Enter ile işlenir ve tek bir geri alma adımıdır.

> [!TIP]
> Bir noktayı tam koordinatlara **tek hamlede** yerleştirmek için — bırakıp sonra düzenlemek yerine — koordinatları doğrudan komut paletine yazın. Bkz. [Koordinat yazma](coordinate-entry).

> [!NOTE]
> Yalnızca elle yapılmış serbest noktalar bu şekilde düzenlenebilir. Bir düğümün oluşturduğu ya da türetilmiş (kaydırıcılar, kesişimler, orta noktalar) noktalar koordinatlarını salt okunur gösterir — onlar ebeveynleri tarafından yönlendirilir, bu yüzden onları tanımlayan şeyi değiştirerek değiştirirsiniz.

### Üst üste binen noktalar arasında seçim yapmak

İki veya daha fazla gerçek, seçilebilir nokta aynı noktaya düştüğünde — örneğin gerçekleştirilmiş bir düğüm noktasının tam üzerine oturan elle yerleştirilmiş bir nokta — Nokta aracıyla oraya tıklamak, sessizce üstte olan hangisiyse onu kapmaz. Gerçekte kastettiğinizi seçebilmeniz için her adayı listeleyen küçük bir seçici belirir; bu, başka yerlerde üst üste binen bir seçim için kullanılan aynı belirsizlik giderme seçicisidir (bkz. [Tuvalde gezinmek](canvas#selecting-objects)). Tek bir nokta, sade bir kesişim veya boş alan bundan etkilenmez — seçici yalnızca seçilecek gerçek bir yığın olduğunda belirir.

## Bir nesne üzerindeki noktalar (kaydırıcılar)

Bir doğru parçası, ışın, doğru, çember, yay veya elipse bir nokta bırakın; o eğriye bağlanır, **boyunca** kaymakta serbesttir ama asla dışına çıkamaz. Bunlara sık sık kayan noktalar denir. Birini sürüklediğinizde, sahibinin üzerine izdüşümlü kalır; bir yay veya eliptik yay üzerinde taramaya sıkışır, tam bir çember veya elips üzerinde ise etrafını sarar.

Bunu nesne-üzerinde aracıyla kasıtlı olarak oluşturabilirsiniz, ya da çizerken bir eğriye sadece bir nokta bırakabilirsiniz — yeşil-halka yapışma ipucu (bkz. [tuval kılavuzu](canvas)) bağlanmanın olacağını söyler.

## Kesişim noktaları

İki nesnenin kesiştiği yere tıklayın, Locus **ikisine de** bağlı bir kesişim noktası oluştursun. Her karede yeniden hesaplanır, bu yüzden her iki nesne de hareket ederken kesişimi takip eder — bir çemberin yarıçapını sürükleyin, kesişim onu izler. Bu, doğru parçaları, doğrular, ışınlar, çemberler ve yayların her kombinasyonunda çalışır.

Bir kesişim noktası iki kaynak nesnesini hatırlar ve Katmanlar panelinden ikisinden birini değiştirebilirsiniz: nokta, yeni çiftin en yakın kesişimine kendini yeniden yerleştirir.

## Orta noktalar

Orta nokta aracı, iki nokta arasına tam olarak yarı yolda bir nokta bırakır ve ikisini de hareket ettikçe izler. Ayrıca bir **tek-doğru-parçası biçimi** vardır: bir doğru parçasına tıklayın ve iki uç noktayı ayrı ayrı seçmeden doğrudan orta noktasını alın.

Orta nokta **çift-biçimli** bir yapıdır — ya iki gevşek noktayla *ya da* bir doğru parçasıyla tanımlanabilir ve daha sonra ikisi arasında yeniden tanımlayabilirsiniz. Referans satırına çift tıklayın ve doğru parçası tanımlısına geçmek için bir doğru parçası seçin, ya da geri değiştirmek için noktalar seçin. (Orta dikme de aynı şekilde çalışır — bkz. [Doğrular, ışınlar ve doğru parçaları](lines).)

## Böl: n eşit parça

Böl, orta noktanın büyük kardeşidir. İki nokta — ya da tek bir doğru parçası — seçin, sonra bir parça sayısı girin; Locus aralığı o kadar eşit parçaya bölen iç noktaları bırakır. Dört parça isteyin, uçlar arasındaki üç noktayı alırsınız. İki sayısıyla, Böl size tam olarak tek bir orta nokta verir, bu yüzden aynı fikrin temiz bir genellemesidir.

## Ok tuşlarıyla hareket ettirme

<p align="center"><a href="../images/tr/diagrams/points-nudge.png"><img src="../images/tr/diagrams/points-nudge.png" width="100%" alt="Ok tuşuyla hareket ettirme. Serbest bir nokta serbest X ve Y'de hareket eder — dört ok tuşu onu yukarı, aşağı, sola veya sağa adımlar. Kayan bir nokta bunun yerine sahibi eğri boyunca hareket eder: tuşa basma, serbest X/Y yerine teğeti izleyerek onu eğri boyunca yönlendirir."></a></p>

Modelleme paneli odaklanmışken (ve bir alana yazmıyorken), ok tuşları seçili noktayı küçük bir adımla hareket ettirir. Yukarı onu yukarı taşır ve dört tuş bariz yönlere eşlenir. Kaba bir sıçrama için on kat daha uzağa hareket etmek üzere Shift'i, ince ayar için adımın onda biri kadar hareket etmek üzere Option'ı basılı tutun. Birkaç seçili noktayı aynı anda hareket ettirmek tek bir geri alma adımıdır.

Adım boyutu Ayarlar'da belirlenir ve mevcut çalışma biriminde ifade edilir, bu yüzden varsayılan bir milimetrenin onda biridir ve birim değiştirirseniz mantıklı şekilde ölçeklenir.

Kayan noktalar da hareket eder, ama serbest X/Y yerine **sahiplerinin boyunca** hareket ederler. Bastığınız ok, noktayı eğri boyunca giden hangi yöndeyse o yönde sürer — bu yüzden sığ bir eğride sol/sağ tuşları onu hareket ettirir, dik bir eğride ise yukarı/aşağı hareket ettirir. Eğriyi doğrudan kesen bir tuş bile bir şey yapmak yerine yine de noktayı hareket ettirir. Kayan bir nokta sahibinin sıkışmış ucuna doğru hareket ettirildiğinde, tuşa basma basitçe hiçbir şey yapmaz (boşa geri alma adımı yok).

> [!NOTE]
> Ok tuşuyla hareket ettirme, serbest noktalara ve kayan noktalara uygulanır. Hesaplanmış noktalar — kesişimler, orta noktalar, böl noktaları — ve kilitli noktalar hareket ettirilmez, çünkü konumları ebeveynlerinden gelir.

## Otomatik gizleme

[Ayarlar](preferences#auto-hide-points)'da **Noktaları otomatik gizle**'yi açın; bir yapının bıraktığı iskele noktaları tamamlanır tamamlanmaz kendilerini derli toplu hâle getirir — oldukları yerde gizlenirler, silinmezler ve Katmanlar panelindeki kendi göz anahtarlarından her zaman yeniden erişilebilirler.

Buna, yanında başka bir şey inşa edilmeden tek başına oluşturulmuş bir **Orta Nokta veya Kesişim noktası** da dahildir — bunlar çizimin kendisi değil, çizime hizmet eden yapı yardımcılarıdır, bu yüzden ayar onları, bir eğri çizmekten arta kalan bir noktayı gizlediği gibi gizler. Otomatik gizlemenin ne olursa olsun dokunmadığı tek nokta türü, Nokta aracıyla bırakılan sade bir **serbest nokta**dır — çünkü serbest bir nokta yerleştirmek zaten *tüm* eylemdir, derlenecek bir şey yoktur. Böl noktaları ve işlemden önce zaten sahip olduğunuz noktalara her iki durumda da hiç dokunulmaz.

## İlgili

- **Düğüm grafiğinde:** [Nokta](node-point) — aynı noktayı bir düğüm olarak kurun.
