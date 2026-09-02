<!-- breadcrumb -->
[Ana Sayfa](Home) › Shift ile kısıtlama

‹ Önceki: [Dikdörtgenler ve kareler](rectangles) | Sonraki: [Nesne seçme](selection) ›

# Modelleme — Çizim

<!-- /breadcrumb -->

# Shift ile oluşturmayı kısıtlamak

*Bir nokta yerleştirirken Shift'i basılı tutmak onu bir eksene kilitler ya da gerçek bir kare zorlar, kilidi gösteren kesikli bir kılavuzla.*

Bir şekil inşa etmek için noktalar yerleştirirken, genellikle bir sonraki noktanın düzgün inmesini istersiniz — tam karşıya, tam yukarı ya da sonuncusundan temiz bir dik açıda. O noktayı yerleştirirken **Shift**'i basılı tutmak tam olarak bunu yapar: noktayı, imlecin nerede olursa olsun düşmesine izin vermek yerine kısıtlanmış bir konuma yapıştırır.

## Shift neyi kilitler

Kısıtlama her zaman **önceki bekleyen noktaya göredir** — şu anda çizdiğiniz şekilde ayarladığınız son nokta. Shift, başlangıç noktasından veya ızgaranın tamamından değil, oradan ölçer.

Çoğu araç için, Shift'i basılı tutmak yeni noktayı o önceki noktaya göre bir **eksene** kilitler. Locus ne kadar yatay ne kadar dikey hareket ettiğine bakar ve yalnızca büyük yönü tutar, küçüğünü sıfırlar — böylece nokta başladığınız yerden temiz bir yatay veya dikey doğruya iner. Bu, Shift basılıyken mevcut bir noktayı sürüklediğinizde aldığınız eksen kilidinin yerleştirme-zamanı sürümüdür.

**XY hizalı dikdörtgen** özel durumdur. İkinci köşesini yerleştirirken Shift'i basılı tutmak gerçek bir **kare** zorlar — genişlik ve yüksekliği eşit yapar (sürüklediğiniz yönü koruyarak), böylece araç değiştirmeden ilk köşeden mükemmel bir kare elde edersiniz. Bu, aksi halde özel kare aracıyla inşa edeceğiniz karenin aynısıdır.

## Kesikli kılavuz

Kısıtlama etkinken, Locus çıpa noktasından kilitli imleç konumuna soft kesikli bir **kılavuz çizgi** çizer. Bunun amacı, tıklamayı onaylamadan önce kilidi gerçekleştiği gibi görmenizi — ve *hangi* ekseni yakaladığını görmenizi — sağlamaktır. Şeklin lastik-bant önizlemesi aynı kısıtlamayı izler, böylece gezinirken gördüğünüz şey, bıraktığınızda alacağınız şeydir.

## Hangi araçları etkiler

Shift ile kısıtlanmış yerleştirme, **sonraki tıklamada serbest bir nokta** düşüren çok tıklamalı araçlara uygulanır — sonraki noktanın herhangi bir yere gidebileceği ve bir kilidin anlamlı olduğu araçlara. Buna doğru parçaları, noktalardan geçen doğrular, ışınlar, çemberler, üç noktalı çemberler, yaylar, elipsler ve eliptik yaylar, hizalı dikdörtgen (kare olarak), kareler, orta noktalar, böl, orta dikmeler ve nokta modundaki açıortay dahildir.

Sade **Nokta** aracı da Shift'e uyar, ama bekleyen bir noktaya değil **şu anda seçili noktaya** göre: bir nokta seçiliyken, sonraki noktayı bıraktığınızda Shift'i basılı tutun ve o seçime eksen kilitler — aynı kesikli kılavuz, artı işareti üzerine çizilir.

**Yönlü dikdörtgen** kısmi bir durumdur: Shift yalnızca **ikinci köşesini** kilitler. Üçüncü tıklaması dikdörtgenin genişliğini — dik bir mesafe — ayarlar; bu, istediğiniz gibi boyutlandırabilmeniz için kasıtlı olarak serbest bırakılmıştır.

> [!NOTE]
> Başka bir noktaya göre serbest bir nokta yerleştirmeyen araçlar — seç, kayan nokta, yarıçap-değerli çember, dik, paralel, teğet ve kesişim — Shift'e yanıt vermez. Kısıtlamanın kilitleyecek hiçbir şeyi yoktur, bu yüzden Shift'i basılı tutmak onlarla basitçe hiçbir şey yapmaz.

İlgili kare kısayolu ve bağlandığı araçlar için bkz. [Dikdörtgenler ve kareler](rectangles).
