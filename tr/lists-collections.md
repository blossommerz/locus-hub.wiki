<!-- breadcrumb -->
[Ana Sayfa](Home) › Listeler ve koleksiyonlar

‹ Önceki: [Düğüm grafiğini düzenli tutma](organizing) | Sonraki: [Sabitler ve birim dönüşümleri](constants) ›

# Düğümler Penceresi

<!-- /breadcrumb -->

# Listeler ve koleksiyonlar

*Düğüm grafiğinin listeleri nasıl taşıdığı ve bunları toplayan, sayan, indeksleyen düğümler.*

Kablolar yalnızca tekil şeyler taşımaz — **listeler** de taşırlar. Bir liste, bir nokta kümesi, bir eğri grubu ya da bir karo grubu olabilir. Listelerin düğüm grafiği boyunca nasıl hareket ettiğini anlamak, küçük bir tarifin tüm bir deseni üretmesini sağlayan şeydir.

## Tek işlem, koca bir liste

<p align="center"><a href="../images/tr/diagrams/lists-collect-trio.png"><img src="../images/tr/diagrams/lists-collect-trio.png" width="100%" alt="Bir Topla düğümünün Öğe, Öğe 2 ve Öğe 3 girişlerine kablolanmış üç şekil; Topla'nın Liste çıkışı bir Dizindeki Öğe düğümünü (Dizin 1, bir Öğe döndürür) ve bir Liste Uzunluğu düğümünü (bir Adet döndürür) besler"></a></p>

Bir liste bir düğüme aktığında, düğüm **listedeki her öğeye** uygulanır. Bir karo listesini döndürün, her karo döner; bölge listesine ofset uygulayın, her bölge ofsetlenir. Hiçbir şeyi elle döngüye sokmaz ya da tekrarlamazsınız — işlemi bir kez yerleştirmek yeterlidir, çünkü liste onun içinden akar.

Görsel ipucu **kalın kablodur**: bir bağlantı birden fazla öğe taşıdığında kalın çizilir, böylece bir listenin nerede hareket ettiğini bir bakışta görebilirsiniz. Soket ve kablo temelleri için bkz. [Düğüm grafiği nasıl çalışır](overview).

*Üç liste düğümü birlikte: **Topla** ayrı beslemeleri tek bir listede toplar, ardından **Dizindeki Öğe** bir öğeyi geri çeker ve **Liste Uzunluğu** onları sayar.*

## Liste farkındalıklı düğümler

Bir liste **kalın bir kablo** üzerinde ilerler. Birçok düğüm girişi artık **liste farkındalıklıdır**: tek bir değer almak yerine, bir liste üzerinde eşleme yapar ve listedeki her öğe için bir kez çalışır.

<img src="../images/icons/node-series.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Seri](node-series)**, sade bir sayı listesinin kaynağıdır — tek bir kablo üzerinde ardışık sayılar. **[Hesap](node-math)**, işlemini bir liste üzerinde eşler: bir liste bir skalere karşı **yayınlanır** — tek değer her öğeye uygulanır — iki liste ise **dizin dizine eşleşir**, öğe 0'ı öğe 0 ile, öğe 1'i öğe 1 ile eşleştirir ve bu şekilde daha kısa listenin uzunluğuna kadar devam eder.

Dönüştürmeler ve şekiller genelindeki öğe başına girişler de liste farkındalıklıdır. Döndür, Ölçek ve Ofset'in miktarı; Yerleştir ve PlaceVariant'ın Döndürme, Ölçek ve Dizin değerleri; **[Çember: Merkez + Yarıçap](node-circle-center-radius)**'ın Yarıçapı; **[Dikdörtgen: Yönlü](node-rectangle-directed)**'nün Genişliği — her biri artık tek bir sayı ya da alan kadar kolayca bir **liste** de kabul ediyor. Bir çembere yarıçap listesi besleyin, her yarıçap için bir çember elde edersiniz; bir döndürmeye açı listesi besleyin, her kopya kendi miktarınca döner.

Bir **listeyi** bir **alanla** karşılaştırmakta fayda var. Bir alan — bir görüntüden örneklenen — uzaydaki **konuma** göre okunur: bir nesneyi taşıyın, alanın orada tuttuğu değeri alır. Bir liste ise **öğe sırasına** göre okunur: üçüncü öğe, nerede olursa olsun üçüncü değeri alır. İkisi de tek bir girdinin birçok çıktıyı yönlendirmesine izin verir — biri konum tabanlı, diğeri dizin tabanlı.

Panel göstergeleri bir kablonun ne taşıdığını belirtir: bir sayı listesi `values · N` yazar, bir nokta listesi `points · N` yazar — `N` sayısı kablo üzerinde kaç öğe olduğunu bir bakışta söyler.

## Topla

**Topla**, birkaç girdiyi tek bir listede toplar. Tek bir öğe soketiyle başlar ve sonuncusunu her doldurduğunuzda yeni bir tane büyütür; böylece ihtiyacınız kadar besleme eklemeye devam edebilirsiniz. Topla, her girdinin öğelerini ayrı tutar — onları birleştirmez veya kaynaştırmaz — sadece aşağı akışa taşımak için tek bir listede paketler.

## Dizindeki Öğe

**Dizindeki Öğe**, bir listeden tek bir öğeyi geri çeker. Ona listeyi ve bir dizin numarası verin, yalnızca o öğeyi döndürür. Dizinler **0 tabanlıdır** — ilk öğe 0'dır — ekranda gösterilen numaralı rozetlerle eşleşir. Negatif bir dizin sondan sayar, bu yüzden −1 son öğedir; sonun ötesindeki bir dizin hiçbir şey döndürmez.

## Liste Uzunluğu

**Liste Uzunluğu**, bir listedeki öğeleri sayar ve sayıyı çıktı olarak verir. Her şeyin saydığı gibi sayar — her bölge, eğri, nokta veya ışın bir öğedir. Sayıyı, o kadar varyant arasından seçim yapması için bir Rastgele düğümüne besleyin, ya da bir sayıyı otomatik olarak eşleştirmek için bir diziye besleyin.

Sayı canlı bir değer olduğundan, listeyi takip eder: yukarı akışta bir öğe ekleyin veya kaldırın, Liste Uzunluğu tarafından yönlendirilen her şey kendiliğinden ayarlanır.

> [!TIP]
> Bir karo kümesini dağıtmak için Liste Uzunluğu'nu bir rastgeleleştiriciyle eşleştirin: sayı, seçiciye kaç seçenek olduğunu söyler, böylece kümeye bir karo eklemek onu dahil etmek için yeterlidir.

## Bir listeyi seçme ve yeniden sıralama

Bir liste akmaya başladığında, küçük bir düğüm ailesi, listeyi hiç elle açmadan **hangi öğelerin tutulacağını** ve **hangi sırada olacaklarını** seçmenize olanak tanır.

Bazılarını tutun, gerisini bırakın (her birinin canlı bir **Reddedilen** çıkışı vardır, böylece hiçbir şey kaybolmaz):

- **[Her N'inciyi Koru](node-filter-by-index)** — listeyi sabit bir adımla seyreltin (her 2.'yi, her 3.'yü…).
- **[Aralığı Koru](node-keep-range)** — Başlangıç'tan Başlangıç + Adet'e kadar ardışık bir blok alın.
- **[Desene Göre Koru](node-keep-by-pattern)** — bir **[Metin](node-text)** düğümünden beslenen bir metin maskesine (`110`, `FTF`) veya bir dizin listesine (`0,2,5`) göre seçin.
- **[Alana Göre Koru](node-filter-by-area)** — alanı bir aralığa düşen bölgeleri tutun.

Listenin tamamını yeniden sıralayın:

- **[Ters Çevir](node-reverse)** — uçtan uca çevirin.
- **[Kaydır](node-shift)** — bir deseni yeniden fazlamak için sırayı, sarmalayarak, döndürün.
- **[Sırala](node-sort)** — ölçülen bir anahtara göre sıralayın: Alan, X, Y, Yarıçap veya Açı.

Bunlar birleşir: Alana göre **Sırala**, ardından `Başlangıç 0, Adet 3` ile **Aralığı Koru** — en büyük üç öğeyi tutmuş oldunuz, döngü yok, elle indeksleme yok.

## Bir kademe iç içe geçme: bir grup listesi

Bazen bir öğenin kendisi birkaç parçadan oluşur — birkaç bölgeden yapılmış bir karo gibi. Locus, **bir kademe iç içe geçmeyi** destekler; böylece bir liste, her şeyi ayrık bölgelere düzleştirmek yerine, üyeleri olarak çok bölgeli karoları bütün halinde tutabilir.

Bu, üyeleriniz bileşik şekiller olduğunda önem kazanır. İç içe geçmeyle, Liste Uzunluğu (iç bölgelerini değil) **karoları** sayar, Dizindeki Öğe size bütün bir karoyu olduğu gibi verir ve bir dağıtım, karoları yerleştirirken her karonun bölgelerini bir arada tutar. Düz, tek bölgeli bir koleksiyon tam olarak öncekiyle aynı şekilde davranır.

> [!CAUTION]
> **Sürümle karşılaştırarak doğrulayın**
> İç içe geçme şu anda bir kademe derinliğe iner — bir grup listesi. Daha derin ağaçlar ve noktalar ile ışınlar üzerindeki yollar sürümünüzde bulunmayabilir; düğüm grafiğinizin bildirdikleriyle karşılaştırarak doğrulayın.
