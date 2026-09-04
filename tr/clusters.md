<!-- breadcrumb -->
[Ana Sayfa](Home) › Cluster'larla çalışma

‹ Önceki: [İncele](node-data-box) | Sonraki: [Giriş](node-cluster-input) ›

# Cluster'lar

<!-- /breadcrumb -->

<h1><img src="../images/icons/clusters.png" width="60" alt="Cluster'lar simgesi">&nbsp;&nbsp;&nbsp;Cluster'lar</h1>

*Bir tarifi düzenleyebileceğiniz, kaydedebileceğiniz ve damgalayabileceğiniz tek, yeniden kullanılabilir bir düğüme sıkıştırın.*

Bir **cluster**, tüm bir alt tarifi tek bir düğüme sıkıştırır. Bir düzine düğümün karmaşası yerine, yalnızca önemli soketleri olan tek, derli toplu bir düğüm alırsınız — ve onu tasarımlar arasında yeniden kullanabilirsiniz.

## Bir cluster oluşturmak

<p align="center"><a href="../images/tr/diagrams/cluster-before.png"><img src="../images/tr/diagrams/cluster-before.png" width="100%" alt="Bir orta dikme inşa eden bir düğüm grafiği: referans bir doğru parçası s1, Doğru Parçasını Ayrıştır'ı besler, onun Başlangıç ve Bitiş noktaları iki Çember: Merkez + Nokta düğümünü besler; iki çember Kesişim Noktaları'nı besler, onun iki noktası iki Dizindeki Öğe düğümüyle çekilir ve bir Doğru düğümüyle birleştirilir."></a></p>

<p align="center"><a href="../images/tr/diagrams/cluster-after.png"><img src="../images/tr/diagrams/cluster-after.png" width="100%" alt="Seçimi Grupla'dan sonra aynı grafik: sekiz yapı düğümü, yalnızca bir Doğru Parçası girişi ve bir Doğru çıkışını gösteren, Cluster etiketli, Perp Bisector adlı tek bir istiflenmiş cluster kartıyla değiştirilmiş, s1'den bir Önizleme'ye kablolanmış."></a></p>

İstediğiniz düğümleri seçin ve **Cluster menüsünden** (hem yerel menü çubuğunda hem de pencere içi menüde en üstteki düğmeler) ya da düğüm aramasından **Seçimi Grupla**'yı çalıştırın. Locus onları, düğüm grafiğinin geri kalanına giden her bağlantıyı koruyarak tek bir cluster düğümüne sarar. Tekrar parçalarına ayırmak için cluster'ı seçin ve **Seçim Grubunu Çöz**'ü çalıştırın — orijinal düğümleri, tam olarak eskisi gibi kablolanmış olarak geri alırsınız.

*Öncesi — bir orta dikme tarifi: bir doğru parçasını onu ikiye bölen doğruya dönüştüren sekiz düğüm.*

*Sonrası — **Seçimi Grupla** sonrası sekiz düğüm tek bir **Perp Bisector** cluster'ında birleşir, yalnızca önemli soketleri gösterir: bir **Doğru Parçası** giriş, bir **Doğru** çıkış.*

## Bir cluster'ın içini düzenlemek

<p align="center"><a href="../images/tr/diagrams/cluster-inside.png"><img src="../images/tr/diagrams/cluster-inside.png" width="100%" alt="Perp Bisector cluster'ının içi. Sol üstte Root, sonra Perp Bisector okuyan bir gezinti izi bulunur. Yapı, iki sınır düğümü arasında soldan sağa çalışır: solda bir Doğru Parçası Girişi düğümü ve sağda cluster'ın Doğru Parçası ve Doğru yüz soketlerini bildiren bir Doğru Çıkışı düğümü."></a></p>

Bir cluster'ın içine adım atıp alt düğümlerini yerinde düzenlemek için **cluster'ın gövdesine çift tıklayın**. Üstte bir gezinti izi (Kök ▸ Cluster ▸ …) ne kadar derinde olduğunu gösterir; bir kırıntıya tıklayın ya da geri çıkmak için **Esc**'e basın. Cluster'lar iç içe geçebilir, böylece birkaç seviye derinliğe inebilirsiniz.

*Cluster'ın içinde — gezinti izi (**Kök ▸ Perp Bisector**) nerede olduğunu gösterir ve sizi geri çıkarır. Her iki uçtaki **Giriş** ve **Çıkış** düğümleri, cluster'ın yüz soketlerini bildiren şeylerdir.*

Bir cluster içindeki düzenlemeler hemen dışarı akar — model penceresindeki desenin çalışırken güncellenmeye devam eder ve düzenleme ortasında bile kaydetme her zaman doğrudur.

## Giriş ve Çıkış soketleri

Bir cluster'ın soketleri, içinde yaşayan özel **Cluster Girişi** ve **Cluster Çıkışı** düğümlerinden gelir. Her Giriş, ebeveynden bir değer çeker; her Çıkış bir sonucu geri iter. Bir cluster'ın içindeyken bunları Cluster kategorisinden ekleyin, üstten alta sıraları cluster'ın yüzündeki soketlerin sırasını belirler — yeniden sıralamak için birini yukarı veya aşağı sürükleyin.

### Satır içi düzenlenebilir girişler

Bir cluster girişi içeride sade bir sayıyı — bir adedi, ya da aşağıdaki Düzelt seçeneğini — beslerse, soketi **satır içi düzenlenebilir** hâle gelir: çift tıklayın ve bir değer yazın, kablolama gerekmez. Geometri taşıyan girişler yalnızca kablolu kalır, çünkü bir şekil için yazacak bir şey yoktur.

## Tasarımlar arasında yeniden kullanım

Bitmiş bir cluster'ı bir kez kaydedin ve herhangi bir dosyaya damgalayın. Onu kaydetmek için **bir cluster'a sağ tıklayın** — **Kütüphaneye Kaydet** (yeniden kullanım için Locus'ta tutar) ya da **Dosyaya Kaydet** (paylaşmak için dışarı yazar). Bir kütüphane cluster'ı hem düğüm aramasında **Kütüphane: &lt;ad&gt;** olarak hem de her kaydedilmiş cluster'ı bırakmaya hazır listeleyen **Cluster menüsünün Kütüphane açılır menüsü** altında görünür. Masaüstü uygulamasında kütüphane **oturumlar arasında kalıcıdır**, böylece Locus'u bir sonraki açışında kayıtlı cluster'ların orada olur.

Bırakılan örnekler tamamen kendi kendine yeterlidir — tarif cluster'ın içinde seyahat eder, böylece kaydedilmiş bir dosya ihtiyaç duyduğu her şeyi dışarıdan bağımlılık olmadan taşır.

## Duvar kağıdı grubu cluster'larında Düzelt

Kafesi eğik olan duvar kağıdı grubu cluster'ları — p1, p2, cm, cmm, p3, p6, p3m1, p31m ve p6m — bir **Düzelt** girişi gösterir. Tekrar bloğunu eğik veya altıgen kafes açısını izlemek yerine sayfaya kare oturması için düzeltmek üzere açın. Her zaman dikdörtgen olan sekiz grup bunu sunmaz, çünkü bloğu zaten düzdür.

## Simetri grubu cluster'ları döşeme kenarlarını kaynaklar

Her duvar kağıdı grubu cluster'ı (17 grubun tümü, düz ve `rand`) **çakışan döşeme kenarlarını varsayılan olarak kaynaklar** — bir tekrarlanan kopyanın bir sonrakiyle buluştuğu dikişler, üst üste binen iki ayrı kenar olarak bırakılmak yerine tek bir kenarda eritilir. Bir lazer kesim veya çizgi tabanlı dışa aktarımı temiz tutan şey budur: iki kez izlenecek çift çizgi yok, kayan noktalı sayı yuvarlamasının döşemeler arasında bıraktığı kıl payı çatlak yok.

Kaynak, cluster'ın yüzünde gösterilmez — dahili döşeme düğümünde ayarlanır. Kaynaksız dikişlere ihtiyacınız varsa (örneğin, tek tek döşeme kenarlarını seçip incelemek için), cluster'ın içine çift tıklayın ve Kaynak'ı doğrudan o düğümde kapatın.

> [!CAUTION]
> **Sürüme karşı doğrulayın**
> Hangi grupların Düzelt'i sunduğu, kaynağın varsayılan olarak açık olup olmadığı ve mevcut duvar kağıdı grubu cluster'larının tam kümesi sürümünüzde farklı olabilir — önünüzdeki cluster'da gerçekte ne olduğunu kontrol edin.

## Cluster'a karşı Grup

İki şey benzer geliyor ama farklı işler yapıyor:

- Bir **cluster** işlevseldir: gerçek düğümleri kendi soketleriyle, içeride düzenlenebilir ve kütüphaneye kaydedilebilir tek bir yeniden kullanılabilir düğüme paketler.
- Bir **Grup** kozmetiktir: hiçbir şeyi sıkıştırmadan tuvali derli toplu tutan renkli bir arka plandır. Bkz. [Düğüm grafiğini düzenli tutmak](organizing).

## Cluster Giriş ve Çıkış düğümleri

Bir cluster içinde, bu iki düğüm soketlerini bildirir — yalnızca bir cluster'ı düzenlerken kullanılabilirler.

<img src="../images/icons/node-cluster-input.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Giriş](node-cluster-input)** — bir cluster giriş soketi bildir.

<img src="../images/icons/node-cluster-output.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Çıkış](node-cluster-output)** — bir cluster çıkış soketi bildir.
