<!-- breadcrumb -->
[Ana Sayfa](Home) › Doğrular, ışınlar ve doğru parçaları

‹ Önceki: [Koordinat yazma](coordinate-entry) | Sonraki: [Çemberler ve yaylar](circles-arcs) ›

# Modelleme — Çizim

<!-- /breadcrumb -->

# Doğrular, ışınlar ve doğru parçaları

*Sonlu doğru parçaları, sonsuz doğrular ve yarı-doğru ışınlar, artı üzerlerine inşa edilen yapılar — paraleller, dikler, açıortaylar ve teğetler.*

Locus üç düz kenar nesnesini kesin olarak birbirinden ayrı tutar, çünkü onlarla herhangi bir şeyi kestiğiniz anda farklı davranırlar.

## Doğru parçası, doğru ve ışın

<p align="center"><a href="../images/tr/diagrams/line-kinds.png"><img src="../images/tr/diagrams/line-kinds.png" width="100%" alt="Her satırda aynı iki tanımlayıcı nokta A ve B ve aynı üç kesişen duvar. Doğru parçası: yalnızca A ile B arasındaki duvar bir kesişim kaydeder (mavi nokta); her ucun ötesindeki duvarlar kaydetmez (gri ✕), ve nesnenin tam uzantısı kesikli gösterilir. Doğru: her iki yönde sonsuz, bu yüzden üç duvarın hepsi kaydeder, her iki uçta ok başlarıyla. Işın: yalnızca A'dan ileri, bu yüzden başlangıcın arkasındaki duvar kaydetmez ama ilerideki duvarlar kaydeder."></a></p>

Bir **doğru parçası** sonludur — iki nokta arasındaki kenar, ve ötesinde hiçbir şey yok. Bir **doğru** tamamen sonsuzdur, her iki yönde sonsuza uzanır. Bir **ışın** yarı-doğrudur: bir noktada *başlar* ve ikinci bir noktanın içinden sonsuza doğru fırlar.

Bu ayrım kozmetik değildir. Kesişimlerin nerede sayıldığına karar verir:

- Bir **doğru parçası**, başka bir nesneyi yalnızca **iki uç noktası arasında** — gerçekten çizildiği yerde — keser.
- Bir **doğru**, tüm sonsuz uzantısı boyunca keser.
- Bir **ışın**, yalnızca **ileri** yarıda, başlangıç noktasının ötesinde keser, asla arkasında değil.

Bu yüzden iki kısa kenarın uçlarının ötesinde bir kesişim kaydetmesini istiyorsanız, bir doğru parçası yerine o noktalardan geçen bir **doğru** inşa edin. Üçü de düzenlenebilir tanımlayıcı noktalar taşır, böylece uçlarını daha sonra yeniden hedefleyebilir ve üzerlerine inşa edilen her şey canlı olarak güncellenir.

## Paralel ve dik doğrular

<p align="center"><a href="../images/tr/diagrams/line-constructions.png"><img src="../images/tr/diagrams/line-constructions.png" width="100%" alt="Beş doğru yapısı. Paralel: bir taban doğrusuna paralel giden, dış bir P noktasından geçen inşa edilmiş bir doğru. Dik: P'den tabana dik açıyla düşen bir doğru. Orta dikme: A–B doğru parçasının orta noktasından dik açıyla geçen, her iki yarısında eşit uzunlukta işaretlere sahip bir doğru. Açıortay: V tepesindeki açıyı, iki eşit alt açı yayıyla bölen bir doğru. Bir noktadan teğetler: bir çembere değen P'den iki teğet doğru. Her birinde, giriş geometrisi koyu ve inşa edilen doğru mavi."></a></p>

Paralel aracına bir taban doğrusu (veya doğru parçası) ve bir nokta verin, o noktadan geçen, tabana paralel giden sonsuz doğruyu çizer. Dik aracı, tabana dik açıda aynısını yapar. İkisi de canlı kalır — tabanı veya noktayı taşıyın, sonuç yeniden yönlenir.

## Orta dikme

Orta dikme, bir doğru parçasına orta noktasından dik açıda geçen doğrudur — her iki uçtan eşit uzaklıkta olan noktalar kümesi. Onu iki noktadan veya tek bir doğru parçasından inşa edin.

Orta nokta gibi, o da **çift biçimli** bir yapıdır: ya iki serbest noktayla ya da bir doğru parçasıyla tanımlanabilir ve referans satırına çift tıklayıp diğer türü seçerek ikisi arasında daha sonra yeniden tanımlayabilirsiniz. Bir doğru parçasından inşa edildiğinde, o doğru parçasını hatırlar ve uç noktaları hareket ettikçe onları izler.

## Açıortay

Açıortay, iki kol arasındaki açıyı böler. Her kol bir **nokta** veya bir **nesne** (bir doğru parçası, ışın veya doğru) olabilir ve onları karıştırabilirsiniz:

- İki nokta kolu, seçilen bir tepedeki açıyı ortadan böler.
- İki nesne kolu, o iki nesnenin kesiştiği noktadaki açıyı ortadan böler — tepe sizin için bulunur.
- Her birinden biri, tepedeki noktanın yönü ile nesnenin yönü arasında böler.

Varsayılan olarak sonuç sonsuz bir doğrudur. **Yalnızca Işın**'ı açın, bunun yerine tepede başlayıp açıortay yönünde çıkan bir yarı-doğru alırsınız — açıortayı yalnızca bir yöne istediğinizde kullanışlıdır.

## Çembere teğet

Teğet aracı, bir çembere (veya yaya) tam değen, dış bir noktadan bir doğru çizer. Her zaman biri her tarafta olan iki böyle teğet vardır. Onu çizdiğinizde, dış noktaya sonra çembere tıklayın, Locus çember üzerine **sürüklenebilir bir teğet noktası** bırakır — hangi iki teğeti aldığını değiştirmek için sürükleyin, imlecinizi izler ve bıraktığınızda tam değme noktasına yapışır. Çemberin içindeki bir noktanın teğeti yoktur, bu yüzden onlar atlanır.

## Bir doğruyu ışına çevirme

Herhangi bir doğru nesnesi, Katmanlar panelindeki satırında küçük bir **DOĞRU / IŞIN** anahtarı taşır. O nesneyi tam sonsuz bir doğru olarak çizmek ile çıpasından bir yarı-doğru olarak çizmek arasında geçiş yapmak için ona tıklayın. Bu, açıortayın Yalnızca Işın seçeneğinin panel tarafındaki karşılığıdır — istediğiniz zaman çevirebileceğiniz bir denetim olarak sunulan aynı nesne başına seçim.

> [!TIP]
> Bu nesnelerin çemberler ve elipslerle kesişimleri nerede kaydettiği için [Çemberler ve yaylar](circles-arcs) ve [Elipsler](ellipses) sayfalarına bakın.

## İlgili

- **Düğüm grafiğinde:** [Doğru](node-line) · [Doğru parçası](node-segment) · [Işın](node-ray) — aynı doğruları düğüm olarak kurun.
